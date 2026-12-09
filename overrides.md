# Proposal: overrides

2026-12-08 · draft · split from `packages-2.md`

## Summary

A project replaces a package, wherever it is required, with a directory: a patched copy or a
checkout of the package that is being changed.

```json
{
  "dependencies": { "httpx": "github.com/someone/httpx@0.4.1" },
  "overrides": { "github.com/ant-src/yaml": "./patched/yaml" }
}
```

`httpx` requires `github.com/ant-src/yaml`. With the override, `httpx` and every other package of
the program get the files in `patched/yaml`.

## Motivation

A fork under another path replaces a direct dependency, since names are local. Nothing replaces an
indirect one, and nothing lets a project run against a checkout of a package that is being changed.

## Prior art

- **Go's `replace`,** Cargo's `[patch]` and npm's `overrides` all replace a dependency wherever it
  is required, and all three count only in the project at hand: "`replace` directives only apply in
  the main module's `go.mod` file and are ignored in other modules". A replacement by a local path
  "must contain a `go.mod` file" and names no version. Go later added `go.work`, a file of its own
  for replacements that are not committed. Taken: the first two rules.
- **Zig** has no override, which is its most cited gap.

## Decisions

| Decision                                        | Why                                                                           |
| ----------------------------------------------- | ----------------------------------------------------------------------------- |
| An override is a directory, in the project file | It covers a patched copy and a checkout, and a fork is a clone in a directory |
| An override counts only in the project at hand  | A dependency cannot redirect what another package gets                        |
| An override is in the digest of the lock        | A lock in date still means it was selected for the project file as it is      |

## Overrides

- **The field.** `overrides` is an object of the project file. A key is a package path. A value is a
  directory: a path from the directory of the project file that starts with `./` or `../`, with `/`
  between its segments and no `\` or `:`. The directory holds an `ant.json`, which makes it a
  package: a checkout of the package, or a copy with a fix in it.
- **What it replaces.** Every requirement of that path, by the project file or by any package. No
  version of the path is selected, read or fetched, and the path has no line in the lock. So an
  override also works when the repository is gone. The version that a requirement asks for is not
  checked against the directory, which has none.
- **Its requirements.** The `dependencies` of the directory's `ant.json` take part in selection in
  place of the package's own. That `ant.json` is read as a dependency's is: unknown fields are
  ignored, and its `devDependencies` and `overrides` are not read.
- **One line.** A directory stands for one line of a package. When a program requires the path in
  two lines, the commands that select stop with an error that names both.
- **Only the project at hand.** The `overrides` of a dependency are never read. When a package of
  the store is the root, as under `ant run path@version`, its own are read, and each directory has
  to lie inside the package.
- **The digest** of the lock (`packages.md` section 3) gains one line for each override: its path,
  `=>`, the directory as it is written, and a newline, sorted with the other lines. So an override
  that is added, removed or changed puts the lock out of date, and `ant lock` selects again. A
  project with no override has the digest it has today.
- **Loading.** A name gives a path, as before. When the path is overridden, the file is in the
  directory: the `main` of its `ant.json`, or the file that the import names.
  - A file under the directory is a file of that package however an import reaches it. It reads
    names through the directory's `ant.json`, and versions through the project's lock.
  - A relative import in it may not leave the directory. A test file of the project reaches only its
    exports, as with any other package.
  - Its modules are identified by their real paths, and a trace shows them as it shows the program's
    own files. They get no warnings.
  - The files are read as they are at each load. Nothing hashes them and nothing makes them
    read-only.
- **Faults.** A directory that is not there, or holds no `ant.json` or a malformed one, is a fault
  about the project file.
- **The four commands** keep the field when they write the file, after `devDependencies`, and none
  of them changes it: an override is written by hand. `ant update` leaves an entry alone whose path
  is overridden.
- **`ant vendor`** does not copy the directory. A package that is overridden has no line in the
  lock, so it has no tree in `vendor`.
- **Through an `fs.FS`** the directory has to lie inside the file system that was given.

## Spec changes

- `packages.md` section 1: the field `overrides` and its form; the order of the fields that a
  command writes.
- Section 3: the lines that overrides add to the digest.
- Section 5: an import of an overridden path.
- Section 6: `ant update` and an overridden entry; `ant vendor` and an overridden path.
- `ant-lang.md` section 10: a file of an override directory, its identity and its containment.
- `ant/docs`: the guide to packages and the notes for agents.

## Implementation

- **`pkg.Manifest`** gains the field, `pkg.Digest` the lines, and `Manifest.Format` writes the field
  last. `pkg.Select` asks `Requirements(path, version)` for each version: an overridden path answers
  from the directory, whatever the version.
- **A module of a package has a `*pkg.Package`** with a version and a hash, and a second name for
  traces (`Package.Name`). A module of an override has a package with a directory and no version,
  and no second name.
- **`resolver.version`** takes a tree from the store by the lock line. An overridden path returns
  before it.

**Tests:** an indirect dependency replaced; a lock out of date after the field changed; two lines of
one path; a directory with no `ant.json`; an override in a dependency that is not read; a relative
import that leaves the directory; `ant update` with the repository gone.

## Costs

About 250 lines of Go without tests, an estimate. Nothing unless used.

- **An override changes two files,** `ant.json` and the lock. One that is only for a day's work has
  to be kept out of a commit by hand.
- **An override is outside the lock.** Nothing records what the directory held, and the version that
  a requirement asks for is not checked against it.

## Later

- **An override to another repository,** `"path": "github.com/me/yaml@1.2.1"`. It would be fetched
  and locked as any package. Until then a clone of the fork in a directory does it.
- **Overrides that are not committed,** in a file of their own beside `ant.json`, as Go's `go.work`.

## Alternatives considered

- **An override by name,** in `dependencies`: `"yaml": "./patched/yaml"`. No new field. But a name
  is local to one `ant.json`, so it could not reach an indirect dependency, which is the case that
  has no other answer.
- **An override for every line of a path.** No error to explain. But two lines are two sets of
  types, and one directory cannot be both.
- **Overrides left out of the digest.** An override could be added with no change to the lock. But
  the lock would then keep what the replaced package had required, and a lock in date would no
  longer mean that it was selected for the project file as it is.

## Sources

Read on 2026-12-04, with the sentences in quotation marks taken from them:

- Go's `replace`: <https://go.dev/ref/mod>
- Cargo's `[patch]`: <https://doc.rust-lang.org/cargo/reference/overriding-dependencies.html>
- npm's `overrides`: <https://docs.npmjs.com/cli/v11/configuring-npm/package-json>
