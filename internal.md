# Proposal: internal files of a package

2026-12-05 · draft

## Summary

A file of a package whose path from the package root has a directory named `internal` is an
**internal file**. Files of the same package import it as any other file. Nothing outside the
package can: an import through a name or a pin that reaches it is an error.

```text
toml/
  ant.json        { "main": "toml.ant" }
  toml.ant        the API: parse, decode, encode, stringify
  internal/
    scan.ant      the scanner, exported to toml.ant
    write.ant     the writer, exported to toml.ant
```

```ant
// toml.ant
import "./internal/scan.ant" { Parser }   // ok: a file of the same package
```

```ant
// a project that depends on toml
import "toml" Toml                       // ok
import "toml/internal/scan.ant" Scan     // error: toml/internal/scan.ant is internal to github.com/ant-src/toml
```

The rule is checked where imports are resolved. It adds no syntax and no field to `ant.json`.

## Motivation

A package splits its code across files the way a program does. A helper in one file that another
file needs has to be exported, since `export` is the only line between modules (section 10). In a
package, every exported name of every file is then API. Spec section 10 lets a user import any file
of a dependency, `yaml/dir/file.ant`, and the packages guide says so directly: "Every library is
public."

The TOML package showed the cost. Its parser, its decoder and its writer share a tree type, a dozen
helpers and the formatting of keys. Split into files, all of that would be importable as
`toml/parser.ant`, and a later release could not rename a helper without breaking a user who found
it. So the package is one file of 1,300 lines. Every package larger than a few hundred lines makes
this choice, between one file and a public surface that is mostly accidental.

Line compatibility (`packages.md` section 2) makes this worse. "Versions of one line are expected to
be compatible", so whatever a file exports is a promise for the whole line. Without a way to say
"this is not API", the promise covers the package's internals too.

## Prior art

- **Go**, `internal/` directories, enforced by the `go` command since Go 1.5. A package under
  `a/b/internal/` may be imported only by code rooted at `a/b`. It is the model here, scoped to the
  whole package rather than to the parent directory, since Ant's containment rule is already per
  package.
- **Node**, the `exports` field of `package.json`. Once present, a path it does not list cannot be
  imported (`ERR_PACKAGE_PATH_NOT_EXPORTED`). JSR's `jsr.json` has the same field. It is explicit,
  but it is a second list of files to keep in step with the tree.
- **Rust**, `pub(crate)`, and **Swift** and **Kotlin**, `internal`. The visibility is on each
  declaration, so a public file can hold package-only items. It needs a new modifier and a rule for
  each kind of declaration.
- **Dart**, `lib/src/` by convention. Not enforced; a lint (`implementation_imports`) warns.
- **Python**, a leading `_` by convention. Not enforced.

## The design

- **Internal file.** A file of a package is internal when a directory on its path from the package
  root is named `internal`, in that letter case: `internal/scan.ant` and `json/internal/num.ant`
  are, `internals/x.ant` and `Internal/x.ant` are not. A file named `internal.ant` is not.
- **Who imports it.** A file of the same package, by a relative path, as today. That includes its
  test files, which also reach its private names (section 10, Tests).
- **Who does not.** A file of another package or of a program, by a name (`toml/internal/scan.ant`)
  or by a pin (`github.com/ant-src/toml@0.1.0/internal/scan.ant`). The import is a load error with
  the code `import`, and its message names the file and the package. The same holds for a dependency
  that reaches into another package's internal file. A relative path cannot reach one, since it may
  not leave its package.
- **`main`.** An `ant.json` whose `main` names an internal file is malformed (`packages.md` section
  1), since `import "toml"` would then reach it from outside. A file in `bin` may be internal: a
  command is run, not imported.
- **Types and values that leave.** An exported function of a public file may take or return a type
  of an internal file. The user holds such a value and cannot name its type, as section 10 already
  allows for a private type of the module. An interface is different: an importer must be able to
  name an interface it is asked to satisfy. So an export of a public file that names an interface of
  an internal file is a compile error, the one section 10 gives for a private interface.
- **A program's own files** are no package, and nothing imports them from outside. A directory named
  `internal` there means nothing. The rule applies wherever a tree is a package: in the store, as
  the root under `ant run path@version`, and in a directory that `overrides` names
  (`packages-2.md`).

## Tools

- The language server leaves internal files out when it completes a path after a name, and its
  diagnostic for an import of one is the load error above.
- `ant doc yaml/internal/x.ant` still shows the file. `ant doc` reads files, not imports, and a
  maintainer reads internal docs too.
- `ant check` and `ant test` on the package itself see nothing new: every import there is relative.

## Spec changes

- `ant-lang.md` section 10, Packages: a bullet "Internal files" after Containment, with the rule and
  the interface case.
- `check.md` section 3: the `import` row adds "an internal file of another package".
- `packages.md` section 1: `main` names no internal file, in the rules for a dependency's
  `ant.json`.
- The packages guide: "Every library is public" becomes "Every library outside `internal/` is
  public".

## Costs

- The loader already knows, for each import through a name or a pin, the package it resolves into
  and the importing file's package. The check is a path test where it resolves the file, about 20
  lines with its message.
- One rule in the `ant.json` check for `main`, and a filter in the server's path completion.
- Corpus cases in `tests/packages`: an import of an internal file by name, by pin, from a
  dependency, and from the package's own test file. Also `main` in `internal/`, an interface that
  leaves, and `internals/` as a negative case.

## Alternatives

- **An `exports` list in `ant.json`,** as Node and JSR have. It is explicit, and lets a package hide
  a file anywhere. But it is a second list of files that a move or a rename must keep in step, and a
  file left off it is hidden by mistake. A directory says it in the path, where every import shows
  it.
- **Only `main` is importable.** This is the smallest rule. But it takes away `yaml/schema.ant`,
  which the import forms were designed for, and pushes everything into one entry file again.
- **A visibility on declarations,** `export(package)` or a `package` keyword, as Rust's
  `pub(crate)`. Finer: a public file could hold package-only items. But it is new syntax, a third
  level beside private and `export`, and a rule for each kind of declaration, interfaces included.
  It also leaves no sign in an import path, so a user cannot tell from `toml/write.ant` whether it
  is API.
- **A naming convention,** `_scan.ant` or `src/`, not enforced. It costs nothing, but a convention
  that a release can break by renaming is the problem this proposal is about.
- **Go's parent scoping,** where `a/internal/` is visible only under `a/`. It would let a large
  package wall off parts from each other. Ant's containment is per package, and a package is one
  repository, so the whole package is the natural scope. It can be narrowed later without breaking
  anyone.

## Open questions

1. **Declaration files.** Does a `.d.ant` for a package (Later, in `packages.md`) mark its internal
   declarations, or leave them out? Leaning: leave them out, since nothing outside may import them.
2. **The REPL in the store.** The REPL started in a directory of a package in the store reads names
   as a file of that package. Should it import that package's internal files? Leaning: yes, as a
   file of the package would.
