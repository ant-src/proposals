# Proposal: internal files of a package

2026-12-06 · accepted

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
  root is named `internal`, in any letter case: `internal/scan.ant`, `json/internal/num.ant` and
  `Internal/x.ant` are, `internals/x.ant` is not. A file named `internal.ant` is not. Letter case
  does not count because a file system that ignores it opens `internal/scan.ant` for
  `toml/Internal/scan.ant`, and the rule would then hold on Linux and not on macOS or Windows.
- **Who imports it.** A file of the same package, by a relative path, as today. That includes its
  test files, which also reach its private names (section 10, Tests). The same package is the same
  tree, as section 10, Tests, counts it: another line of the same path is another package.
- **Who does not.** A file of another package or of a program, by a name (`toml/internal/scan.ant`)
  or by a pin (`github.com/ant-src/toml@0.1.0/internal/scan.ant`). The import is a load error with
  the code `import`, and its message names the file and the package. The same holds for a dependency
  that reaches into another package's internal file. A relative path cannot reach one, since it may
  not leave its package.
- **`main`.** A `main` that names an internal file is an error in `ant.json`, since `import "toml"`
  would then reach it from outside. It is a rule of the form of `main` (`packages.md` section 1), so
  it holds for the project at hand as well as for a dependency, and the author meets it before a
  release. A file in `bin` may be internal: a command is run, not imported.
- **Types and values that leave.** An exported function of a public file may take or return a type
  of an internal file. The user holds such a value and cannot name its type, as section 10 already
  allows for a private type of the module. An interface is different: an importer must be able to
  name an interface it is asked to satisfy. So an export of a public file that names an interface of
  an internal file of its package is the compile error that section 10 gives for a private
  interface, with the code `not-exported`. An exported alias does not help,
  `export type Shape = Scan.Shape`, since an alias stands for what it names and the check looks
  through it, as it does for a private interface today. An interface that belongs to the API is
  declared in a public file, which the internal files import: in a file of its own when the main
  file imports them, so that the imports make no cycle.
- **The project at hand.** A program's own files are imported by nothing outside, so the import rule
  has nothing to stop there. The interface rule does hold in them, with the directory of the project
  file as the root: the package's repository is the project its author checks and tests, and
  `ant check` there has to report what a user would meet. A script with no project file has no root,
  and a directory named `internal` means nothing in it.
- **Running one.** The rule is about imports. A root is not imported, so `ant run` of an internal
  file of a package runs it, as a command in `bin` is run.

## Tools

- The language server leaves the internal files of another package out when it completes a path
  after a name, and its diagnostic for an import of one is the load error above.
- `ant check` and `ant test` on the package itself see nothing new in its imports, which are all
  relative. They report the interface rule.

## Spec changes

- `ant-lang.md` section 10, Packages: a bullet "Internal files" after Containment, with the rule,
  the project at hand, and the interface case. Section 10, Modules: the interface rule names an
  interface of an internal file beside a private one.
- `check.md` section 3: the `import` row adds "an internal file of another package", and the
  `not-exported` row an interface of an internal file.
- `packages.md` section 1: `main` names no internal file, in the rules for the form of a file.
- The packages guide: "Every library is public" becomes "Every library outside `internal/` is
  public".

## Costs

- The loader knows, for each module, its package and its path from the package root, and for each
  import the importing module's package. The check is a path test beside the one for a test file of
  another package, about 20 lines with its message. It marks a file of the project at hand from the
  directory of the project file, which the loader already finds.
- The checker's set of interfaces that an export may not name gains the exported interfaces of the
  internal files of the module's package, for a module that is not internal itself.
- One rule in the form of `main`, and a filter in the server's path completion.
- Corpus cases in `tests/packages`: an import of an internal file by name, by pin, from a
  dependency, and from the package's own files. Also `Internal/` in another letter case, `main` in
  `internal/`, an interface that leaves, and `internals/` as a negative case.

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

## Settled in review

1. **Letter case.** `internal` counts in any letter case, since a file system that ignores case
   would otherwise let `toml/Internal/scan.ant` through.
2. **Aliases.** An exported alias of an internal interface is the same error as the interface
   itself. The fix is to declare the interface in a public file.
3. **`main` in `internal/`.** A rule of the form of `main`, so the project at hand meets it.
4. **Declaration files.** A `.d.ant` for a package is Later in `packages.md`; whether it lists
   internal declarations is decided there. Leaning: leave them out.
5. **The REPL** imports by name as a file of a program does, so an internal file of a package is an
   error there too.
6. **`ant run path@version` and overrides** are in `packages-2.md`, not yet in the spec. When they
   land, a tree they read is a package and the rule holds in it.
