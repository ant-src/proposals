# Proposal: packages

2026-12-02 · draft

## Summary

A package is a git repository of Ant files with an `ant.json` at its root, published by pushing a
version tag. A project lists the packages it uses in its own `ant.json`, each under a short name,
and imports them by that name. There is no registry, no account, no version range, and no code of a
package runs when it is fetched.

```sh
ant add github.com/ant-src/yaml                # under the name yaml
ant add yaml1:github.com/ant-src/yaml@1.2.0    # another major version, under its own name
ant add --dev github.com/someone/golden        # for test files only
```

```json
{
  "dependencies": {
    "yaml": "github.com/ant-src/yaml@2.0.1",
    "yaml1": "github.com/ant-src/yaml@1.2.0"
  },
  "devDependencies": {
    "golden": "github.com/someone/golden@0.3.0"
  }
}
```

```ant
import "yaml" Yaml                // the package's main file
import "yaml/schema.ant" Schema   // another file of it
import "./config.ant" { Config }  // a file of the project, as today
```

- The version in `ant.json` is a minimum. For each package the highest minimum anyone asks for is
  selected, never the newest release, so a lock that is deleted is written again the same.
- `ant.lock` holds one line per package: its path, its version and a hash of its file tree.
- A script with no `ant.json` writes the version in the import,
  `import "github.com/ant-src/yaml@1.2.0" Yaml`, and may have a lock of its own beside it.
- A package is fetched from its repository with the `git` command, the same way from any git server.
  The first version has no proxy. A package is kept once per machine in a store that the loader
  reads in place.
- A package written in Go, such as `sqlite`, is built into the `ant` command and is imported under a
  name like any other, at a major version: `sqlite@1`. No native code is fetched, and from 1 on a
  version never breaks.

## Motivation

"There are no packages: a program is the files it imports" (`ant-lang.md` section 10). That has
three costs:

1. **Code is shared by copying files.** A copy has no version, no source, and no way to take a fix.
2. **The prelude is the only shared library.** Whatever many programs need has to become a built-in,
   which is permanent and ships in every binary, the wasm build included.
3. **A script cannot say what it needs.** A single file with a `#!` line is how Ant is used most,
   and it can use only the prelude.

Four facts about Ant decide the shape:

- A type is its tag, and a module's state belongs to its canonical path. Two copies of one package
  in a program are two sets of types with the same names, so a program gets one copy of a package,
  or of each incompatible line of it.
- An import names a file, extension included, and binds a local name. A long path would be written
  once per file, but a short name reads better and is what `ant.json` gives.
- Sources reach an embedding host and the wasm build through an `fs.FS`. Whatever the command line
  does, a package has to be available as a plain tree of files.
- Code from a package runs only when the program runs, and what it can do then is what the prelude
  lets it do. The incidents of 2025 and 2026 moved from install scripts to code that runs at import
  as the scripts were switched off. Showing what a package can reach is left for later (Later).

## Prior art

- **Go modules.** A module is a repository path, each `go.mod` names minimum versions, and the build
  takes the highest minimum (minimal version selection): no solver, no lock, and a new release is
  never picked up unasked. A proxy serves each version as static files, `go.sum` holds a hash of the
  file tree, and a public checksum log records the first hash seen for every version. This proposal
  takes the selection rule and the form of the tree hash. A proxy comes later, as it did in Go:
  modules fetched from the repositories with the `git` command in Go 1.11, and the proxy and the log
  became the default in Go 1.13. It leaves the `/v2` path suffix, the line-based file, and
  `+incompatible`, which exists because a package without a manifest was allowed and which one of
  Go's maintainers has said should have been done otherwise.
- **npm, pnpm, Yarn.** `add`, `--dev`, a JSON manifest that maps names to sources, and aliases for a
  second version of one package. Taken as the surface. Left: ranges that resolve to the newest
  match, lifecycle scripts, and `node_modules`. pnpm keeps one store per machine and links files
  into each project; the links, the virtual store and the per-file addressing exist because Node
  finds modules by walking directories, and they are where its failures come from (Docker,
  cross-filesystem copies, an edit through a hard link that changed every project, reported in 2021
  and fixed in 2026).
- **`yarn.lock` and `go.sum`.** Text, sorted, one entry per package, so an upgrade is a small diff.
  Yarn merges a conflicted lock by parsing both sides. The lock here is the `go.sum` shape, since it
  needs no dependency edges.
- **uv and PEP 723.** A script carries its requirements in a comment block, `uv lock --script x.py`
  writes `x.py.lock` beside it, and `uv run` uses that lock when it exists. Taken: the lock beside
  the script. Two flaws are avoided: `uv run` silently rewrites a stale script lock, and it finds
  the lock by the path the script was started with, so a symlinked script misses it. Deleting
  `uv.lock` resolves again to the newest allowed versions, which minimum selection does not do.
- **Deno and Typst.** Deno's retrospective on URL imports names four problems: long URLs, tedious
  version management, duplicate copies, and availability tied to the weakest host. A manifest and
  selection answer the first three. The fourth stays until there is a proxy, and the store limits it
  to the first fetch on a machine. A single file still pins inline, `jsr:@std/x@1.2.3`, and Typst
  does the same for every import, `@preview/name:0.1.0`, with no manifest and no lock. That is the
  script form here. Typst's registry is a git repository with review by pull request, which its
  maintainers plan to leave.
- **Cargo.** `0.3` and `0.4` are incompatible lines as `1` and `2` are, and incompatible lines of
  one crate coexist. Taken.
- **Zig.** A dependency is known by the hash of its file tree, not by its URL. Its most cited gap is
  having no way to override a dependency.
- **Bun and Node.** Both carry database clients in the binary: Bun has `bun:sqlite` and `Bun.sql`
  (Postgres since 1.2, MySQL since 1.2.21), and Node compiles SQLite in for `node:sqlite`. They are
  versioned by the runtime alone, and Bun 1.3 changed two behaviors of its SQL client in place.
  Taken: the client in the binary. Left: having no version of its own.
- **Go's `/v2` packages.** `math/rand/v2` (Go 1.22) and `encoding/json/v2` (Go 1.27) stand beside
  the first versions. A program may import either or both, the first stays supported, and where it
  can it becomes a thin layer over the second. Taken, as the rule for a package written in Go.
- **k6, Caddy, Terraform, Nushell.** Four ways to add native code to a tool that is already
  installed. xk6 and xcaddy build a new binary and need Go. Since 1.2 k6 fetches one from a build
  service, for listed extensions only. Terraform fetches a provider binary per platform, and its
  lock needs hashes for every platform a team uses. A Nushell plugin is a process of its own, and
  before Nushell 1.0 it has to be built for the same minor version. None is taken.

## Decisions

| Decision                                                           | Why                                                                                                |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| A repository path is the identity, a name in `ant.json` the handle | Short imports without a registry; no accounts and no upload credentials to steal                   |
| The written version is a minimum; the highest minimum wins         | No solver; the lock can be written again the same; no release is taken that nobody named           |
| A line is a major version, or a minor version below 1.0            | Incompatible lines coexist, each with its own types, and neither silently breaks a dependent       |
| A second line gets a second name                                   | Names are local to a package, so `yaml` and `yaml1` are two entries of one `ant.json`              |
| One file, `ant.lock`, one line per package                         | An upgrade changes one line; a conflict is settled by running `ant lock`                           |
| A hash of the file tree, in the form of Go's                       | Archive bytes change; the tree hash is the same whatever the source, with `git` now, a proxy later |
| A script pins in the import and may have a lock beside it          | The import already holds the string and binds the name; a script stays one file                    |
| One read-only store per machine, read in place                     | The loader maps names to places, so nothing has to be laid out per project                         |
| Fetched with the `git` command from any git server; a proxy later  | One way for every host, with the credentials a user already has, and nobody in between             |
| No `name`, `version` or language version in `ant.json`             | The path is the name and the tag is the version                                                    |
| `main` and `bin` are fields, not conventions                       | Ant names files; a tool reads one small file to know what a package offers                         |
| Go code comes only inside the binary, as a built-in package        | Nothing native is fetched or built; it is how a host already adds a namespace                      |
| A built-in package has a major version only, and it never breaks   | A binary holds one copy, so a finer number could select nothing; a redesign is a second version    |

## Packages and `ant.json`

A **package** is a git repository with an `ant.json` at its root. Its **path** is the host and the
repository: `github.com/ant-src/yaml`, or `git.example.org/yaml` on a plain git server. A
**version** of it is a tag `v1.2.0`, written `1.2.0` everywhere in Ant; a prerelease is
`1.2.0-rc.1`. A repository holds one package, and a repository without an `ant.json` is not a
package: it is refused wherever it is fetched. `{}` is a complete `ant.json`.

| Field             | Value                                                                        |
| ----------------- | ---------------------------------------------------------------------------- |
| `main`            | The library file that `import "name"` reads, as a path from the package root |
| `bin`             | Command names mapped to script files (Running a package, below)              |
| `dependencies`    | Names mapped to `path@version`                                               |
| `devDependencies` | The same, for test files                                                     |

The words above, exactly:

- **A path** is a host and one or more segments, joined by `/`, in ASCII. The host holds lower-case
  letters, digits, `-` and `.`, has a `.`, and starts with a letter or a digit. A segment holds
  letters, digits, `-`, `_`, `.` and `~`. Neither starts nor ends with `.`. A segment is not a
  device name of Windows, alone or before a `.`, in any letter case: `con`, `prn`, `aux`, `nul`,
  `com1` to `com9`, `lpt1` to `lpt9`. Nor does it end in `~` and digits. So a path has no `@`, `:`,
  space or `..`, and is safe in an address and as a directory. A port or a user name is not written
  in a path; git's own settings give them (Fetching).
- **A version** is three numbers and an optional prerelease, `1.2.0` or `1.2.0-rc.1`, written and
  ordered as Semantic Versioning 2.0.0 says, with no `v` and no build part: `1.2.0-rc.1` is below
  `1.2.0`, and `1.10.0` is above `1.9.3`. Its tag is `v` and the version. Any other tag is not a
  version, `v1.2` and `v1.2.0+build` among them.
- **A name** starts with a letter and holds letters, digits, `_` and `-`, in ASCII. It has no `.`,
  `/` or `@`, so the first segment of a repository path is never a name. A command name in `bin` has
  the same form.
- **A file,** in `main`, in `bin` and after a name or a pin in an import, is a path from the package
  root: segments joined by `/`, none of them empty, `.` or `..`.
- **`ant.json`** is one JSON object in UTF-8. `main` is a string, and the other three fields are
  objects whose values are strings. A field or a name written twice is an error.

And the rules for the file as a whole:

- A name appears once across `dependencies` and `devDependencies`, and so does a path with a line.
- A path is used as it is written, and letter case counts: `github.com/Ant-Src/yaml` and
  `github.com/ant-src/yaml` are two paths. GitHub, GitLab and Codeberg serve one repository under
  both (measured on 2026-12-04), and a plain git server follows its file system. A program may not
  hold both (Versions and selection).
- An unknown field is an error in the `ant.json` of the project at hand and is ignored in a
  dependency's, so a later field such as `scripts` does not break an older `ant`.
- A dependency's `ant.json` is checked when the package is fetched: `main`, `bin` and `dependencies`
  by the rules above. A package that fails is refused, as one with no `ant.json` is. Its
  `devDependencies` are not read. Whether `main` names a file that exists is found at the import
  that needs it.
- The package's own version is not in the file. A tag says it, and a file that also said it could
  disagree.
- A command that changes the file writes it whole, in one form: two spaces of indentation, the
  fields in the order of the table, a field with nothing in it left out, the names of each object in
  byte order, and a newline at the end.
- A package written in Go is the exception to all of this: it is part of the `ant` command, with no
  repository to fetch and no `ant.json` (Built-in packages, below).

**Dev dependencies.** A name in `devDependencies` may be imported only from a test file
(`ant-lang.md` section 10, Tests). Only a test file may import a test file, so nothing a consumer
can load reaches a dev dependency, and the `devDependencies` of a dependency are never read or
fetched.

## Imports

The path of an `import` takes one of four forms, told apart by its first segment, the text before
the first `/`:

| First segment      | Path                                                 | Names                                                              |
| ------------------ | ---------------------------------------------------- | ------------------------------------------------------------------ |
| `.` or `..`        | `./file.ant`, `../dir/file.ant`                      | A file, relative to the importing file, as today                   |
| A name             | `yaml`                                               | The `main` file of the dependency named `yaml`                     |
| A name             | `yaml/dir/file.ant`                                  | That file of the dependency                                        |
| A host, with a `.` | `github.com/ant-src/yaml@1.2.0`, or with `/file.ant` | A pinned package, in a program with no `ant.json` (Scripts, below) |

In the pinned form the package path runs to the `@`, and the version from there to the next `/` or
to the end. A file may follow. Without one the `main` file is meant.

Anything else is an error. That includes an absolute path, which the loader accepts today though the
spec does not mention it, and `"util.ant"`, whose message offers `"./util.ant"`. Every import in
Ant's test programs and docs already starts with `./` or `../`. Three tests of the session in Go
write `"lib.ant"`, and change.

- **The project file.** A program's project file is the `ant.json` in the directory of its root
  module or the nearest directory above, up to the root of the file system. The search starts from
  the root module's real path, so a symlink to a script finds the project of the script. Every file
  of the program outside the store reads names through it. A file in the store reads names through
  the `ant.json` at the root of its own package, `dependencies` only. So `yaml` may mean different
  packages in two packages.
- **The REPL** has no root module. It reads names as a file in the current directory would: through
  the `ant.json` there or the nearest above and that project's lock, or with pinned imports when
  there is none. A relative path is resolved against the current directory, as today. The REPL
  writes neither file, and an import that fails ends the input and not the session.
- **Containment.** A file in a package imports files of the same package by relative path, and its
  declared dependencies by name, and nothing else. A relative path may not leave the package root, a
  path after a name has no `..`, and a package holds no symlinks.
- **Identity.** A module in a package is identified by the package's path, its line and the file's
  path. Two names for one package are one module and one set of types.
- **Errors at an import.** `missing-module`: a name the project file does not declare, also when
  there is no project file; a dependency with no `main`; a file the package does not hold. When `./`
  before such a path would name a file, the message offers it. `import`: a path in none of the four
  forms, a dev dependency outside a test file, a pinned path in a program that has a project file or
  in a file of a package, a path that leaves its package, two pins of one line that disagree. What
  is wrong with a project as a whole is reported once and not at each import (Loading a program).
- **Traces.** A frame in a package names its file as `github.com/ant-src/yaml@1.2.0/parser.ant`, not
  by its place in the store: in the report of a panic and in `Panic.Frame`. So a trace reads the
  same on every machine.
- **Diagnostics** name a file of the store by its real path, and so do the language server and the
  debugger. A tool opens the file by that path, and `ant check` reads the source lines it prints
  from it.
- **A file of the store as a root,** as when an editor opens a dependency, is read as a file of its
  own package. Its project file is the package's `ant.json`, with unknown fields ignored, and its
  lock is the package's own `ant.lock`, when the tree holds one. `ant run path@version` will use the
  same rule (Running a package). The language server reports nothing for such a file.
- **Through an `fs.FS`,** as an embedding host and the wasm build read sources, there is no project
  file and no store until `ant vendor` (Phases). The first form works as today, and a name or a
  pinned path is `missing-module`, with a message that says packages cannot be loaded there.
- **Warnings.** `ant check` reports errors in a package from the store and not warnings.
- **Host names.** A package written for a host names what that host adds to the prelude. Its modules
  are checked as every module of the program is: with the host's own signatures, or with the
  declaration file beside the program's root (`ant-lang.md` section 10, Declaration files). A
  declaration file inside a package is read only when a file beside it is the program's root.

## Versions and selection

The **line** of a version is its major number, or `0.` and its minor number below 1.0: `1.2.0` and
`1.9.3` are line `1`, `0.3.1` is line `0.3`, `0.4.0` is line `0.4`. A prerelease is in the line of
its numbers, so `2.0.0-rc.1` is line `2`. Versions of one line are expected to be compatible. A
requirement `path@version` asks for at least that version in its line.

Selection walks the requirements from the project file. Each requirement reached brings in the
requirements of that package at that version. For each path and line, the highest version reached is
selected. This is Go's minimal version selection, applied per line.

1. It starts from the requirements of the project file, `dependencies` and `devDependencies` alike,
   or from the pins of a script (Scripts).
2. For each version it reaches it reads that version's `ant.json`, once, and goes on to its
   `dependencies`. The file is read from the store, and the version is fetched first when the store
   lacks it.
3. It follows the requirements of a version that a higher one of its line replaces too, as Go does.
   So the result does not depend on the order of the walk.
4. For each path and line it selects the highest version reached.

```
project    requires  yaml@1.2.0, httpx@0.4.1
httpx      requires  yaml@1.4.0
yaml has   1.2.0, 1.4.0, 1.9.0, 2.0.1

selected   yaml 1.4.0, httpx 0.4.1
```

- Nobody asked for `1.9.0`, so it is not taken. A version enters a program only when someone writes
  it in an `ant.json`, which is why a release published an hour ago cannot arrive by itself.
- The result depends only on the `ant.json` files, so two machines select the same and a deleted
  lock is written again the same, unless a tag was moved in between (Integrity).
- Two lines of one package are two packages. A value of `Yaml.Node` from line `2` is not a
  `Yaml1.Node`.
- Two paths that differ only in letter case are refused in one program, with an error that names
  both, as Go refuses two such import paths in one build. Otherwise one repository could enter a
  program twice, as two sets of types.
- To raise a dependency of a dependency, for a fix, add it to the project's own `dependencies`.

## `ant.lock`

```
# ant lock v1
github.com/ant-src/yaml 1.2.0 h1:Xq3bK…=
github.com/ant-src/yaml 2.0.1 h1:9fPzT…=
github.com/someone/golden 0.3.0 h1:u1Yc0…=
github.com/someone/httpx 0.4.1 h1:Zk3qM…=
```

- The first line is `# ant lock v1` and names the format. A command that reads a higher number
  stops, with a message that asks for a newer `ant`.
- Then one line per selected package: path, version, and the hash of its file tree (Integrity,
  below). Fields are separated by one space. Lines are sorted by path in byte order, then by
  version. Every line ends with a newline, and the file holds nothing else: no blank line and no
  other comment.
- It holds no dependency edges, since each package's `ant.json` has them, and no dates, tool version
  or dev marker.
- It lies beside the project file and is committed. The `ant.lock` of a dependency is not read.
- A project whose `ant.json` has no dependencies needs no lock, and `ant lock` then removes the
  file.
- It is **in date** when all of these hold:
  - No two lines have the same path and line, and no two paths differ only in letter case.
  - Every requirement of the project file, in both sections, is met by a line of that path and line
    with at least that version.
  - So is every requirement in the `dependencies` of every locked package.
- `ant run`, `ant check`, `ant test` and the editor tools read it and never write it. In a project
  with dependencies and no lock, or a lock out of date, a program that imports a package does not
  load: a load error with status 2 whose message names `ant lock` (Loading a program).
- A reader takes the lines in any order, skips a blank line, and takes a line that ends in a
  carriage return and a newline, as a checkout on Windows may give, or a last line with no newline.
  Any other line that is not three fields makes the lock malformed.
- So a merge conflict is settled by keeping the lines of both sides and running `ant lock`, which
  keeps the hash of every line it still needs. Two lines with one path and version and two hashes
  are an error that names both.

## Scripts

A program with no project file pins its packages in its imports:

```ant
#!/usr/bin/env ant
import "github.com/ant-src/yaml@1.2.0" Yaml
import "github.com/ant-src/yaml@1.2.0/schema.ant" Schema
```

- The pins of the program's files are its requirements, and selection is the same. The program's
  files are the root and what it imports by relative path, at any depth. Two pins of one path and
  line must agree.
- A package that is pinned reads names through its own `ant.json`, as in a project.
- It runs with no lock. The first run fetches, and later runs read the store. Nothing checks what
  that first fetch brings (Integrity); a lock beside the script does.
- `ant lock tool.ant` writes `tool.ant.lock` beside the script, in the format above. When that file
  exists, `ant run` requires it to be in date and checks every hash against it. It is found beside
  the script's real path, so a symlink to the script finds it, and no command but `ant lock` writes
  it.
- In a program with a project file a pinned path is an error, and its message names `ant add`.
  Versions then have one place.

## Loading a program

Every command that loads a program takes these steps before it reads a module of a package:
`ant run`, `ant check`, `ant test`, `ant dap` and the REPL fetch what is missing, and `ant lsp` and
`ant code` take the steps without fetching. None writes `ant.json` or a lock. `ant doc` and
`ant fmt` read one file and load no program.

1. **Read the program's own files:** the root and what it imports by relative path, at any depth.
   When none of them imports a package, the steps end here and the program loads as today, whatever
   state the project is in.
2. **Find the project file** (Imports). With one, the lock is the `ant.lock` beside it, which has to
   exist when the project file has dependencies. With none, the pins of the program's files are its
   requirements, and the lock is the file beside the script, when there is one (Scripts).
3. **With a lock,** make sure the store holds every package it names, under the hash it gives. A
   missing one is fetched, and its tree must have that hash (Integrity). Then check that the lock is
   in date (`ant.lock`).
4. **With no lock,** which only a script may lack, select (Versions and selection), reading from the
   store and fetching what it lacks.

After that an import is three lookups. A name gives a path and a line, through the `ant.json` of the
importing file's project or package. The path and line give a version, through the lock or the
selection. The version gives a directory of the store.

- **A failure** of a step is a load error: status 2 from `ant run`, `ant check` and `ant test`. Its
  code is `missing-module`, since a module could not be had. It is reported once, about a file and
  with no position. The imports it leaves unresolved report nothing more.

  | Fault                                                                                       | The file it is about   |
  | ------------------------------------------------------------------------------------------- | ---------------------- |
  | The project's `ant.json` cannot be read or is malformed, or it has dependencies and no lock | That `ant.json`        |
  | The lock is malformed or out of date                                                        | The lock               |
  | A package the lock names cannot be fetched, does not match its line, or is refused          | The lock               |
  | The same of a package, in a script with no lock                                             | The script at the root |

- **A package is refused** when its repository has no `ant.json` or a malformed one, or its tree
  breaks a rule for file names (Fetching).
- **Once per run.** A command that loads many programs of one project, as `ant check` and `ant test`
  do, checks its lock once.
- **Programs apart.** `ant check` checks the files it is given together when they have the same
  project file. A script with pins is a program of its own, since two scripts may pin differently.
- **A fetch says so,** in one line on standard error: `ant: fetching github.com/ant-src/yaml 1.2.0`.
- **The language server does not fetch,** and `ant code` reads as it does. A package that the store
  lacks is the same error there, and its message names `ant check`, which fetches. The server shows
  a failure of a step on every import of a package in the open file, since a diagnostic about
  another file would not be seen.
- **The REPL** takes the steps at each input that imports a package, not when it starts, so a
  dependency added from another terminal is seen. A package that is loaded keeps its version for the
  session: an input that would change it is an error whose message names `:reset`.

## Commands

| Command                                    | Does                                                                                |
| ------------------------------------------ | ----------------------------------------------------------------------------------- |
| `ant add [--dev] [name:]path[@version]...` | Adds or changes a dependency in the project file, selects, fetches, writes the lock |
| `ant remove name...`                       | Removes it and writes the lock                                                      |
| `ant update [name...]`                     | Raises the named dependencies, or all, to the highest release of their line         |
| `ant lock [file.ant]`                      | Selects again and writes `ant.lock`, or the lock of a script                        |

- These four are the only commands that write `ant.json` or a lock. The commands that load a program
  fetch what a lock names when the store lacks it, and change nothing (Loading a program).
- Each works on the project file of the current directory: the `ant.json` there or the nearest
  above. `ant add` creates `ant.json` in the current directory when there is none. `ant lock` with a
  file works on that script.
- Each changes all or nothing. `ant.json` and the lock are written only after everything was
  selected and fetched.
- Each prints what changed in the lock to standard output: `+ path version` for a line added and
  `- path version` for a line removed. A version that changed is one of each. The lines are in the
  order of the lock, by path and then version. A line never changes its hash alone, since a version
  that the lock names keeps it.
- Status is 0 on success and 2 for wrong usage: an unknown flag, a missing argument, or an argument
  that is not a name, a path or a version in form, as `ant add yaml` and `ant add host/x@v1.2` are.
- Status is 1 for any other failure: no project file where one is needed, a package that cannot be
  fetched or is refused, a name that is not a dependency, a version that has no tag.

**`ant add`** takes one or more of `[name:]path[@version]`.

- With no version it takes the highest release among the repository's tags, or the highest
  prerelease when there is no release. A version that is written has to be a tag.
- With no name it looks for the path in the project file:
  - An entry with this path and the version's line is changed to the version.
  - Otherwise, when one entry has this path, that entry is changed, and so moves to another line.
  - When no entry has it, a new one is named by the last segment of the path.
  - When that name is taken or is not a name, or several entries have the path, the command stops
    and asks for `name:`.
- With a name, the entry of that name is replaced, or a new one is added.
- A change that would give one path and line two names is refused, with a message that names the
  entry that has it. To rename an entry, remove it and add it again.
- The entry goes to `devDependencies` with `--dev` and to `dependencies` without, and leaves the
  other section.

**`ant remove`** takes names of the project file and removes their entries.

**`ant update`** takes names of the project file, or none for every entry.

- For each it reads the tags and writes the highest release of the entry's line, or the highest
  prerelease when the line has no release.
- It never lowers a version and never changes line. `ant add path@2.0.0` does.
- Only the project's own entries are raised. A dependency of a dependency stays at the minimum that
  is asked for.

**`ant lock`** selects again and writes `ant.lock` beside the project file, or `file.ant.lock`
beside the real path of a script. When nothing is required it writes no file and removes one that
exists. A file that has a project file above it is not a script of its own: `ant lock file.ant` is
then an error whose message names `ant lock`.

**The hash of a lock line** is found the same way by all four:

1. A version that the lock already names keeps its hash. The store has to hold that tree, or the
   fetch has to bring it.
2. Otherwise, when the store holds one tree of the version, its hash is written.
3. When the store holds none, the version is fetched and the hash of what came is written.
4. When the store holds several, the tag has moved. The version is fetched again, the hash of what
   the server serves now is written, and a warning on standard error names the hashes.

## Fetching

A package is fetched from its repository with the `git` command. It is the same from every git
server: a forge, a company's own, or a plain one with no web pages. Ant runs `git` as Go does when
Go has no proxy:

```sh
# The tags, for what asks for the newest release.
git ls-remote -q --tags --refs --end-of-options $url

# One version: into an empty repository of its own, then out as a tar stream.
git init -q --bare $dir
git -C $dir fetch -q -f --depth=1 --no-tags --end-of-options $url refs/tags/v$version:refs/tags/v$version
git -C $dir -c core.autocrlf=input -c core.eol=lf archive --format=tar --end-of-options refs/tags/v$version
```

- **The address** `$url` is `https://` and the path: `git.example.org/yaml` is fetched from
  `https://git.example.org/yaml`. When `git` fails at that address, Ant tries once more with `.git`
  at the end, and reports the first failure when both fail.
- **One commit, or all.** `--depth=1` fetches the one commit of the tag. A plain server that only
  serves files cannot do that, so when that fetch fails, Ant runs it again without `--depth=1`, as
  Go does. The tree is the same.
- **Credentials are git's.** Ant asks for none and keeps none. A private repository is fetched with
  what `git` on the machine already uses: a credential helper, a `.netrc`, or SSH in place of HTTPS
  through `url.<base>.insteadOf`. Prompts are off, so a refusal is an error and not a question: Ant
  sets `GIT_TERMINAL_PROMPT=0` and `GCM_INTERACTIVE=never` where the user has set neither, as Go
  does.
- **Nothing is checked out.** The tag is fetched into an empty repository with no working tree, its
  files are read from `git archive`, and the repository is deleted. Submodules are not fetched.
- **`git` has to be installed** where a package is fetched, and is not needed to run from the store.
  Without it, a fetch is an error whose message names `git`. When `git` fails, the message holds the
  package, the version and what `git` wrote to standard error.
- **Tags.** A tag `v1.2.0` is the version `1.2.0`, and a tag that is not a version is ignored. The
  list is read only by what asks for the newest release: `ant add` with no version, `ant update` and
  `@latest`. Everything else asks for a tag it already knows.
- **The tree.** The package is the tree of the tag as `git archive` gives it, without what the
  repository marks `export-ignore`. Only its regular files count: a symlink is left out, and so is a
  directory with nothing in it, which is what a submodule leaves.
- **File names.** A tree is refused whole when a machine could not hold it. A file's path has to be
  one that every system can write, by Go's rule for a file of a module (`module.CheckFilePath` of
  `golang.org/x/mod`). Each segment holds letters of any script, digits, spaces and
  `!#$%&()+,-.=@[]^_{}~`, does not end in `.`, and is not a device name of Windows. And no two paths
  may differ only in letter case, since a disk that does not tell case apart could not hold both. A
  package that one machine can store, every machine can.

What fetching directly means:

- Nobody stands between a project and its packages. No service but the repository's own server sees
  which paths a machine asks for, and a fetch makes no public record.
- The owner of a repository can move a tag, delete it, or delete the repository. The lock catches a
  moved tag (Integrity). A deleted one cannot be fetched by a machine whose store lacks it.
- A server that is down stops a first fetch. On 2026-12-04 Codeberg answered 503 to `git` for at
  least ten minutes, while its pages loaded.
- Every machine that fetches needs `git`, also a container image that otherwise holds only `ant`.
- A browser cannot fetch a package.

A proxy of Ant's own answers the last four. It is left for later (Later).

## The store

`ANT_STORE`, or `ant/store` in the directory `Os.cacheDir()` gives. It holds one directory per
package version, named by path, version and tree hash, with the files unpacked:

```
github.com/ant-src/yaml@1.2.0-5ead7b3c…/
  ant.json
  yaml.ant
  schema.ant
```

- **The name** of a directory is the path, `@`, the version, `-`, and the hash as 64 hexadecimal
  digits in lower case: the SHA-256 that the `h1:` form holds in base64 (Integrity). The segments of
  the path are directories above it.
- **Entry.** The tar stream is unpacked into a new directory under `tmp` in the store. Each file is
  created new and never over one that is there, so a tree that the disk cannot hold as it is fails
  here. The tree is hashed from the bytes of the stream, and the hash is compared with the lock when
  a lock names the version (Integrity). A tree that does not match is dropped and never enters the
  store. Then the files are made read-only and the directory is renamed into place. When another
  process got there first, the rename fails and the new directory is dropped.
- **Trusted.** A directory that is there is whole and holds what its name says. It is not hashed
  again.
- **Read in place.** The loader reads a package from the store. A project has no directory of
  packages, no links and no copies.
- **By hash.** The same version with other content would be another directory, so one cannot stand
  in for the other. The trees of a version that the store holds are the directories whose names
  differ only in the hash.
- **Letter case.** In a directory name an upper-case letter of a path or of a version is written as
  `!` and the lower-case letter, as in Go's module cache: `github.com/!ant-!src/yaml@…`. Two
  spellings of a path stay apart on a disk that does not tell case apart.
- **Read-only files.** An editor that opens a dependency cannot change it for every project.
  Directories stay writable, so the store is deleted with `rm -rf`, and deleting it is always safe.
- Nothing is removed from the store by itself in phase 1.

## Integrity

The hash of a package is SHA-256 over the sorted list of each file's SHA-256 and its path from the
package root. It is the algorithm of Go's `h1:` hash and is written the same way. It is a hash of
the tree, not of an archive, whose bytes a forge may change, as GitHub did in January 2023. So it
does not depend on how the tree was fetched: with `git` now, from a proxy later.

Exactly:

1. Each file of the tree gives one line: the SHA-256 of its bytes as 64 hexadecimal digits in lower
   case, two spaces, its path from the package root with `/` between segments, and a newline.
2. The lines are sorted by path, in byte order.
3. The hash is `h1:` and the SHA-256 of the lines together, in standard base64 with its padding.

File modes and empty directories do not count. This is `dirhash.Hash1` of `golang.org/x/mod`, given
each path as it is, with no module name before it. A tree to test with:

| Path        | Bytes                                  |
| ----------- | -------------------------------------- |
| `ant.json`  | `{}` and a newline                     |
| `lib.ant`   | `export let answer = 42` and a newline |
| `lib/a.ant` | `export let name = "a"` and a newline  |

```
ca3d163bab055381827226140568f3bef7eaac187cebd76878e0b63e9e442356  ant.json
f22fbe54de1f9cabcf2760f9686b1cf50bd165d7cda4c99a70cb2245014622e0  lib.ant
3f446a071614278c2fb9344b2de454869abb9c4cbdce0ddee5677b70976f4237  lib/a.ant
```

Its hash is `h1:AO1yx/v9C3zBo5RDHQ26HmitS7tF3n56nJOYdBN/nEU=`, and as version `1.0.0` of
`example.test/lib` its directory in the store is
`example.test/lib@1.0.0-00ed72c7fbfd0b7cc1a394431d0dba1e68ad4bbb45de7e7a9c939874137f9c45`.

A tree that changed under an existing version is caught in two places:

1. **The project.** The lock line does not match, and the package is refused.
2. **The machine.** The store directory is named by the hash.

Nothing catches it the first time a version is fetched. `ant add`, `ant update` and a script with no
lock record what the server serves at that moment, so two people who add the same version on
different days get the same tree only if the tag did not move in between. A machine that meets both
trees has two directories for the version in its store. There a script with no lock is refused until
`ant lock` writes one, and the commands that write a lock ask the server again and warn (Commands).

A public log of the first hash seen for every version would close that gap. The first version has
none. A proxy of Ant's own could keep one (Later).

## Running a package

```json
{ "main": "serve.ant", "bin": { "serve": "cli.ant" } }
```

`main` is a library and `bin` names scripts, since a script cannot be imported and one file cannot
be both.

```sh
ant run github.com/ant-src/serve@1.2.0 --port 8080    # its one command
ant run github.com/ant-src/serve@1.2.0/cli.ant        # any script of it, by path
```

- The argument is what a script writes in an import. With no file, it runs the package's only `bin`
  entry; with several, the error lists them.
- A version is required: `@1.2.0`, or `@latest` written out, as `go run` asks.
- The package is the program's root, so its own `ant.json` and its own `ant.lock` apply. The lock is
  inside the package, so the package's hash covers it, and one hash pins the command and everything
  under it.

## Built-in packages

Some packages are not written in Ant: an SQLite engine, a Postgres client, a MySQL client. They
exist in Go. A **built-in package** is a package written in Go and compiled into the `ant` command,
as the standard library is. Unlike the standard library it is not in the prelude: a program imports
it, under a name, at a major version.

```sh
ant add sqlite
```

```json
{ "dependencies": { "sqlite": "sqlite@1" } }
```

```ant
import "sqlite" Sqlite
```

- **Path.** One word: `sqlite`, `postgres`, `mysql`. A path whose first segment has no dot is
  reserved for built-in packages, as Go reserves such paths for its standard library, so it is never
  a repository.
- **One module.** The package is a declaration file (`ant-lang.md` section 10) and a Go function for
  each `func` in it. The file's unqualified names are the module's exports. `ant check` and the
  editors read it from the binary, as they read `prelude.d.ant`. There is no other file to import,
  and a member cannot be assigned.
- **Not fetched.** It is not in the store and has no hash. A program whose packages are all built in
  needs no network, also on its first run.
- **A script** pins it as any package: `import "sqlite@1" Sqlite`. Nothing is fetched, but the
  version says which API the script was written for. A bare `import "sqlite"` in a script is an
  error whose message offers `sqlite@1`.
- **Scope.** This proposal says how such a package is named, versioned and locked, and builds in
  none. The packages come later, each with a proposal of its own that states its API, its Go library
  and what it adds to the binary (Costs). No limit on size is set here.

**Versions.** The version of a built-in package is one number, `sqlite@1`. It is the package's own,
apart from the version of `ant`, and it changes only when the API changes in a way that breaks a
program. There is no minor or patch number: a binary holds one copy of each version, so a finer
number could select nothing.

- What a version holds grows with releases of Ant, as the prelude does. A function added to
  `sqlite@1` changes no number.
- `ant add sqlite` writes the highest version the binary has. `ant update` has nothing to do for a
  built-in package, and its lock line changes only when a project moves to another version.
- A binary that lacks the version is a load error with status 2: `this ant has no sqlite@2`.
- Nothing records which release of Ant a program needs, for a built-in package as for the prelude. A
  program that uses a function added later fails on an older `ant` as any use of an unknown member
  does: in `ant check`, and under `ant run` when the line runs. The message names the version of
  `ant`.

**Compatibility.** From `sqlite@1` on, a version never breaks: a release of Ant only adds to it. A
changed API is the next version, `sqlite@2`, and the binary carries both, as Go carries `math/rand`
beside `math/rand/v2` and `encoding/json` beside `encoding/json/v2`. A project moves when it
chooses, and until then can hold both, each under its own name:

```json
{ "dependencies": { "sqlite": "sqlite@2", "sqlite1": "sqlite@1" } }
```

- A version from 1 on leaves the binary only with a major release of Ant.
- Two versions need not be two implementations. In Go 1.27 `encoding/json` is built on
  `encoding/json/v2`. Here an old version can be a layer over the new one, with one engine in the
  binary.
- `sqlite@0` makes no promise. A package may start there, and its API may then change with any
  release of Ant. It is one version, where another package has a line for each minor version below
  1.0.

**In the lock.** A built-in package has a line as any package, so the lock lists everything the
program requires, with the word `builtin` in place of the hash:

```
github.com/someone/orm 0.2.0 h1:Zk3qM…=
sqlite 1 builtin
```

**Other hosts.** The mechanism is the one a host uses today to add a namespace to the prelude
(`ant.WithNamespace`: signatures and a map of Go functions), bound by an import and not in every
module.

- A Go program that embeds Ant has no built-in package until it adds one, with
  `ant.WithPackage(sqlite.Package)`. Embedding Ant does not link a database engine.
- A host can build in packages of its own in the same way, under a path with a dot that it owns. A
  script that imports one is checked only inside that host: the `ant` command does not have the
  package, and a declaration file cannot describe one yet (Later).
- The wasm build has none. A browser gives no sockets and no files, and size counts most there.
- A program that requires a built-in package its host does not have fails to load, with
  `missing-module` and a message that names the host and not a missing file.

## Phases

1. **Core.** The import forms, `ant.json`, selection, `ant.lock`, the four commands, fetching with
   `git`, the store, script pins and script locks. `bin` is read and its form is checked, and
   nothing runs it yet.
2. **Reach.** `ant run path@version` and `bin`; `ant vendor`, which writes the selected packages as
   a tree in the project, for an embedding host and the wasm build; overrides.
3. **After.** A proxy of Ant's own, `ant install`, a waiting period for new releases, retractions.

Until `ant vendor`, a program with dependencies cannot be loaded through an `fs.FS`, so the
playground and the online editor run without packages.

Built-in packages are in no phase. Their mechanism is built with the first of them, when its
proposal is accepted. It needs nothing that fetches: only the import by name, `ant.json`, selection
and the lock, which phase 1 brings. Until then a path whose first segment has no dot is not a
package path: `ant add` and `ant.json` refuse it with a message that says so, and
`import "sqlite@1"` is in none of the four forms.

## Spec changes

For phase 1:

- `ant-lang.md` section 10: the four forms of an import path in place of "a file path relative to
  the importing file"; the project file, also for the REPL; identity and containment of a module in
  a package; dev dependencies in Tests; the load errors of Scripts gain an unknown dependency and a
  lock that is missing or out of date. Section 8: the path of a frame in a package.
- `packages.md`, new: `ant.json`, lines and selection, `ant.lock`, loading a program, the commands,
  fetching, the store, integrity.
- The Go API: `ant.WithStore(dir)`, which lets `Load`, `Check` and a session read the project file,
  the lock and the store in that directory, and fetch. Without it a program has relative imports
  only, as a host has today.
- `check.md`: the new cases of `missing-module` and `import`; no warnings for a package in the
  store.
- `test.md`: a test file imports dev dependencies; the lock is read before any test runs.
- `ant/docs`: `guide/modules.md` says "no packages and no search path"; a guide to packages; the
  notes for agents; the four commands in the help and in shell completion.
- The editors resolve a name through the project file and open a dependency from the store.

With the first built-in package:

- `packages.md`: built-in packages.
- `ant-lang.md` section 10, Declaration files: a declaration file as the source of a built-in
  package, whose unqualified names are the module's exports and not names of the prelude.
- The Go API: `ant.Package` and `ant.WithPackage`, beside `ant.Namespace` and `ant.WithNamespace`.

## Implementation

Phase 1, in an order that keeps each step testable. The spec comes first, as for every change, and
the proposal is removed when the last step lands.

1. **The spec:** `packages.md` and the changes above, written from this proposal.
2. **The plain parts,** in a new internal package that runs no `git` and reaches no network: paths,
   versions and names; reading and writing `ant.json` and a lock; the check that a lock is in date;
   the tree hash; selection, over an interface that gives the `ant.json` of a version.
3. **The store and fetching:** entry from a tar stream, the directory names, the `git` commands.
4. **The loader** (`internal/loader`): the four forms where `visit`, `canonical` and `join` take a
   path today, the first pass over the program's own files, and the lookups of Loading a program
   behind one interface in `loader.Config`. With none set, an import of a package is
   `missing-module`, which is all an `fs.FS` gets.
5. **The Go API and the commands:** `ant.WithStore(dir)` sets that interface, and the `ant` command
   passes it wherever it loads a program. Then the four commands in `cmd/ant`.
6. **The language server** (`internal/lsp`): `imports.go`, `references.go` and `completion.go` join
   an import path to a directory, and each has to take the other forms. Completion writes `"m.ant"`
   for a file beside the document today, and has to write `"./m.ant"`. It completes the names of the
   project file, goes to a file in the store, never fetches, and refuses a rename that would change
   a file of the store.
7. **The docs** in `ant/docs`.

Notes on the code as it is:

- **`ant.WithStore` is opt-in.** A host that runs scripts it does not trust must not read an
  `ant.json` above them, or run `git` for them. The host gives the directory, and the `ant` command
  gives `ANT_STORE` or its default, so the library reads no setting of its own. `git` runs with the
  environment of the process, not with what `WithEnv` gives the program. Beside `WithFS` the option
  does nothing, since sources then come from the `fs.FS` alone.
- **`ant check` groups its roots** by the declaration files beside them today (`ant.Check`). It
  groups them by project file as well.
- **A module's path stays a real path.** `ast.File.Path` is what messages show, and it is also the
  path that `ant check`, the language server and the debugger open the file by. So for a file of the
  store it stays the path in the store, and the module gets a second name, `path@version/file`, used
  only where a trace is written and where `Panic.Frame` is filled.
- **The session keeps an import in force** by writing the module's absolute path into it (`remember`
  in `session.go`) and giving it to every later load. An absolute path is no longer a form, so the
  loader has to take such an import as one that is resolved already.
- **`golang.org/x/mod`** has the version order (`semver`), the tree hash (`sumdb/dirhash`), the `!`
  form of a path (`module.EscapePath`) and the rule for file names (`module.CheckFilePath`). Its
  `semver` takes `v1.2` as a version, so a tag is a version only when it is its own canonical form.
  Its rule for a module path is not Ant's: it refuses a path that ends in `/v1`.

**Tests.**

- Without `git`: the example tree of Integrity, the example of Versions and selection, a lock read
  and written again, each rule for a path, a version and a name.
- Fetching and the four commands run against repositories that the tests make in a temporary
  directory. Git's own settings point an address at them, so no test needs a network and Ant needs
  no setting for it:

  ```sh
  GIT_CONFIG_COUNT=1
  GIT_CONFIG_KEY_0=url.file:///tmp/repos/.insteadOf
  GIT_CONFIG_VALUE_0=https://example.test/
  GIT_CONFIG_GLOBAL=/dev/null
  GIT_CONFIG_NOSYSTEM=1
  ```

  `ant add example.test/yaml` then fetches `/tmp/repos/yaml.git`. The last two lines keep the
  machine's own git settings out, and `ANT_STORE` points at a temporary store.

- The conformance programs in `ant/tests` need no `git` either: a store that is filled in advance
  and given to `ant.WithStore`.
- Cases that are easy to miss: a tag that moved between two fetches; a tree with a symlink, and one
  with two names that differ only in case; a server that cannot fetch one commit; two processes that
  fetch one version at once; a lock that holds the lines of both sides of a merge; no `git` on the
  `PATH`; a tag made with a message, which `git ls-remote` lists a second time unless `--refs` is
  given.

## Costs

Sizes are estimates, except where measured.

- A new dependency of the `ant` command, `golang.org/x/mod`, for versions, the tree hash and the
  rule for file names. The module has only `golang.org/x/text` today.
- `git` is a second program, run on what a server sends, and it has to be installed wherever a
  package is fetched. Measured on small repositories: 1.4 to 2.0 s for a version (tags, fetch,
  archive).
- A tree fetched with `git` passes through the git settings of that machine. Ant fixes the
  line-ending settings as Go does. A filter that a repository asks for and the machine has, such as
  LFS, is not measured.
- Selection is small when copied in its plain form; Go's own, with parallel loading and downgrades,
  is about 820 lines.
- The lock is a line format with one reader and one writer.
- Selection downloads the whole archive of every version it reaches, selected or not, since a
  package's requirements are in its `ant.json`. Packages are source, so this is small, and it
  happens only in the four commands and in a script that runs with no lock.
- At run time a program that imports a package reads `ant.json`, `ant.lock`, and the `ant.json` of
  each package the lock names, with no network when the store has them. A program that imports none
  reads nothing more than today.
- The first program a machine loads in a project fetches every package of the lock, those of
  `devDependencies` too.
- The wasm build gains the import forms and nothing that fetches.

**Built-in packages.** The mechanism is small: a host namespace that is bound by an import. The
packages are not. Measured on 2026-12-03 with ant master `ec9547ab` and Go 1.27.1, built as a
release is (no cgo, `-trimpath`, `-s -w`), for darwin/arm64, with the driver registered in
`database/sql` and called through it:

| Linked into `ant`                              | Size     | Added    |
| ---------------------------------------------- | -------- | -------- |
| Nothing more, as today                         | 11.5 MiB |          |
| `database/sql` alone                           | 11.7 MiB | +0.2 MiB |
| SQLite, `modernc.org/sqlite` 1.64.0            | 15.2 MiB | +3.7 MiB |
| SQLite, `github.com/ncruces/go-sqlite3` 0.38.2 | 16.3 MiB | +4.8 MiB |
| Postgres, `github.com/jackc/pgx/v5` 5.13.0     | 15.2 MiB | +3.7 MiB |
| Postgres, `github.com/lib/pq` 1.12.3           | 12.3 MiB | +0.8 MiB |
| MySQL, `github.com/go-sql-driver/mysql` 1.11.0 | 12.1 MiB | +0.6 MiB |
| All three, the smaller library of each         | 16.3 MiB | +4.8 MiB |
| All three, the larger library of each          | 20.3 MiB | +8.7 MiB |

- The libraries are candidates that size the decision, not choices. All are pure Go, and both sets
  build for the six targets of a release.
- `ant version` starts in 4.2 ms today and in 4.7 ms with three drivers linked.
- `ant` links one module outside Go's standard library today, `golang.org/x/text`. With three
  drivers it links 12 to 18. Each is code in every user's `ant`, to be watched for vulnerabilities
  and updated by an Ant release.
- A version that is superseded stays in the binary. When it is a layer over the new one, it costs
  its layer.

## Non-goals

- **A registry.** No accounts, no upload, no names to squat or moderate. Publishing is a tag.
- **Version ranges.** A requirement is a minimum in a line.
- **Code at fetch time.** No install scripts, no build step, no native code. Go code comes inside
  the binary or not at all (Built-in packages).
- **Go packages published by anyone,** for the `ant` command to load. A Go program that embeds Ant
  builds in what it wants.
- **Several packages in one repository,** and workspaces.
- **An untagged commit as a version.**
- **Signatures and provenance.** Provenance says which workflow built a release, not that its source
  was the intended one, and malicious releases of 2026 were published through trusted publishing.
- **A sandbox or permissions for a package.** What a package may reach is neither declared nor
  limited. A list of what it does reach is in Later.
- **`ant doc` for a dependency's name,** and a site that lists packages.

## Later

- **Overrides.** A way for the project at hand to read a package from a local directory. Until then
  a fork under another path replaces a direct dependency, since names are local, but not an indirect
  one.
- **A waiting period.** `ant add`, `ant update` and `@latest` are the only places that ask for the
  newest release, so a rule such as "not younger than three days" would live there. A commit's time
  is set by its author, so the rule needs a source for when a version was first seen, which a proxy
  or a log would be.
- **A proxy of Ant's own.** It serves what `git` would fetch: the tags of a package and the tree of
  each. The tree is the same, so the hash is, and no lock changes.
  - What it brings: a version stays after its tag or its repository is gone, a fetch works while the
    server is down, no machine needs `git`, and a browser can fetch.
  - It could keep a public log of the first hash seen for every version, which catches a tag that
    moved before anyone locked it. Such a log proves that everyone gets the same bytes, not that the
    bytes are good: a malicious version that reaches a proxy stays there.
  - It has to be hosted, and it sees every path that is asked of it.
- **Retractions.** A warning when a locked version was withdrawn; it never changes a locked program.
- **A language version** in `ant.json`, when a release changes what existing source means.
- **What a package can reach.** A lock line could end with the effectful namespaces the package's
  own source names, among `Cmd`, `File`, `Http`, `Net` and `Os`. A YAML parser whose next version
  names `Cmd` would then show in the diff of the lock, and `ant update` could ask before taking it.
  Ant can list them cheaply, since a namespace is always written by its name (a prototype pass is
  about 110 lines), and capcheck commits such a list for Go. In a study of npm, 27 of 5,042 updates
  gained a permission (Ferreira et al., 2021). It is left out for what it brings with it. `ant run`
  would have to refuse three things that only `ant check` refuses today, or the list can be got
  around: an assignment to or through an import, a namespace used as a value, and a read of what a
  module does not export. Every later feature would have to keep an effect from being reached
  without its name. And it stays a signal for review, not a sandbox: a package that names `File` for
  a good reason can misuse it, as two npm attacks of 2024 and 2025 did with no new capability. The
  format number of the lock lets the column come later.
- **An Ant part in a built-in package.** A built-in package is a declaration file and Go functions,
  as the prelude is. Some of an API is shorter in Ant over a few Go functions, and Ant source in the
  binary could hold it. Until then such a layer is an ordinary package that requires the built-in
  one. Adding it later breaks nothing, since a caller cannot tell which language a function is in.
- **A declaration file for a package.** A way to give the `ant` command the signatures of a package
  that only a host has, as a declaration file beside the root gives it a host's namespaces today.
- **`ant install`.** A launcher on the `PATH` that calls `ant run path@version` for a `bin` entry.
- **Removing unused packages from the store,** raising the pins of a script, and JSON output for the
  four commands.

## Alternatives considered

- **The repository path in every import,** with versions in an `ant.mod` and hashes in an `ant.sum`
  (the first draft, after Go). One meaning per string everywhere, and no per-package table of names.
  Dropped for short names; the long path would be written once per file.
- **`/v2` in the path** for a second major version. It needs no names, and Go's tools assume it. But
  the version is then in two places, and an alias already says which line an import means.
- **Ranges that take the newest match,** as npm, Cargo and uv do. Then the lock is the only thing
  that keeps a program the same, a deleted lock resolves differently, and a fresh install picks up a
  release from an hour ago; the waiting periods several such tools have added since 2025 patch that.
- **A registry with global short names.** Shorter `ant add`, and names anyone can read. It needs
  hosting, accounts and credentials, which is where most 2025 and 2026 incidents began, and a policy
  for names.
- **The script's requirements in a comment block,** as PEP 723, with `ant add --script`. Imports
  would read the same in a script and a project. But it says twice what the import says once, and
  gives a comment a meaning.
- **Google's Go proxy, and Go's rules to fit it** (earlier drafts). Nothing to host, versions that
  cannot be withdrawn, and Go's checksum log. Measured on 2026-12-02: the proxy serves a repository
  that holds no Go code, with cross-origin headers, and the log records its hash. Measured on
  2026-12-04 on GitHub, GitLab and Codeberg: with Go's rules for a module's files and Go's names in
  the hash, the tree that `git` fetches has the hash in that log, so the proxy could have come later
  with no lock changed. But the first fetch of a package by anyone makes a permanent public record
  of it, and no policy says the use is allowed. And Go's rules for modules would be rules for
  packages: a directory under one named `vendor` is left out, a directory with a `go.mod` of its own
  is left out, and version 2 of a repository is refused when its `go.mod` does not say `/v2`. A
  proxy of Ant's own needs none of them.
- **HTTPS requests of Ant's own for the large forges,** with `git` for the rest (an earlier draft).
  A public package on `github.com`, `gitlab.com` or `codeberg.org` would need no `git`: its tags are
  one request to the git endpoint and its tree is the forge's archive of the tag, about 0.5 s
  against 1.4 to 2.0 s. Measured on the three: the archive gives the same hash as `git`. But it is a
  second way to fetch, with an address per forge that the forge can change. A proxy later does the
  same for every host.
- **Lower case only in a path.** Two spellings of one repository could then not exist. But a git
  server on a disk that tells case apart may hold a repository that a lower-case path does not
  reach.
- **A commit in each lock line.** It would let a fetch ask for the exact commit after a tag was
  moved or deleted. The hash already catches the move, and nothing says a server keeps a commit that
  no branch or tag names.
- **A store addressed per file, with links into each project,** as pnpm. It saves disk across
  thousands of JavaScript packages and exists for Node's resolution; here it would add only the
  failure modes.
- **A directory of packages in each project,** as `node_modules` or Zig's `zig-pkg`. Easy to inspect
  and to patch. `ant vendor` gives it to those who need it without making it the default.
- **`cmd/` as the place for commands,** as Go. It needs no field, but telling a script from a
  library means parsing each file, and a command's name would be its file's.
- **Go packages as namespaces of the prelude,** `Sqlite` beside `Http`. No import, no `ant.json`, no
  version. But a prelude name is in every module, every host and the wasm build, and it is
  permanent: a redesign would have nowhere to go but a second name.
- **A built-in package with no version,** a plain `import "sqlite"`, as `node:sqlite` and
  `bun:sqlite` are. Simplest. But a project could not say which API it was written for, and a
  changed API would change under every program at once, as Bun's SQL client did in 1.3.
- **A full version for a built-in package,** `sqlite@1.2.0`, as a floor that the binary is checked
  against (an earlier draft). An older `ant` would then refuse with a message that names the version
  it lacks. But the number could never select, every release of Ant would have to raise it for each
  added function, and `ant add` would write the newest, which refuses a teammate on an older `ant`
  whose program uses nothing new. The prelude has the same exposure and is not pinned.
- **Go code that is fetched.** It would make the lock exact and let anyone publish a Go package.
  There are three ways, and none is taken now. Go's `plugin` loads only on Linux, FreeBSD and macOS,
  needs cgo, which `ant` is built without, and its documentation asks for the same toolchain and the
  same source of every shared dependency in the program and the plugin. A binary per platform that
  runs as a process beside `ant`, as a Terraform provider does, needs a build and a release per
  package and platform, a hash per platform in the lock, and a protocol between the two. A
  WebAssembly module is one file for every platform, but needs an engine in every `ant`, and Go
  compiled to WASI cannot open a connection, which two of the three clients must.
- **A build of `ant` per project,** with the Go packages the project names, as xcaddy builds Caddy
  and xk6 builds k6. It needs a Go toolchain wherever `ant` is used, or a service that builds. A
  program that embeds Ant is that build, for those who want one.
- **The database clients in Ant,** over `Net.dial` and `Crypto`. No Go code and no size. But SQLite
  is an engine and could not be one of them, `Net` has no TLS for the other two, and each protocol's
  client would be written a second time.

## Sources

Measured on 2026-12-02: Google's proxy and Go's checksum log, in Alternatives. Measured on
2026-12-03: the sizes, start-up times and module counts of Costs, and that Go 1.27.1 builds
`encoding/json` on `encoding/json/v2`. Measured on 2026-12-04: the times in Costs, the hashes and
times in Alternatives, Codeberg's answer in Fetching, and how the three forges answer a path in
another case. Also on 2026-12-04, with git 2.54.0 and a repository on the same machine: the commands
of Fetching, that a server of plain files needs `.git` in the address and refuses `--depth=1`, that
both ways of fetching give one tree, and the settings under Tests. The hash of the example tree in
Integrity is from `dirhash.Hash1` of `golang.org/x/mod` 0.41.0, and so is what Implementation says
of that module. The commands Go runs are read from `cmd/go/internal/modfetch/codehost/git.go` of Go
1.27.1, and its settings for prompts from `cmd/go/internal/modload/init.go`. Everything else is from
the pages below.

- Go modules, the proxy protocol and the checksum database: <https://go.dev/ref/mod>
- The proxy and the log as Go's default: <https://go.dev/doc/go1.13>
- Go on HTTPS, credentials and SSH for `git`: <https://go.dev/doc/faq#git_https>
- Google's proxy, what it keeps and logs: <https://proxy.golang.org/>
- `+incompatible` in hindsight: <https://github.com/golang/go/issues/34217>
- A moved tag served for three years:
  <https://socket.dev/blog/malicious-package-exploits-go-module-proxy-caching-for-persistence>
- GitHub's archive bytes:
  <https://github.blog/open-source/git/update-on-the-future-stability-of-source-code-archives-and-hashes/>
- Deno on URL imports: <https://deno.com/blog/http-imports>
- Typst packages: <https://typst.app/blog/2023/package-manager> and
  <https://github.com/typst/packages/issues/2024>
- uv scripts and locks: <https://docs.astral.sh/uv/guides/scripts/>,
  <https://github.com/astral-sh/uv/issues/11064>, <https://github.com/astral-sh/uv/issues/19222>
- pnpm's store and its hard-link bug: <https://pnpm.io/settings/store>,
  <https://github.com/pnpm/pnpm/issues/3445>
- Lock file formats: <https://nesbitt.io/2026/01/17/lockfile-format-design-and-tradeoffs>
- Capslock and capcheck: <https://github.com/google/capslock/blob/main/docs/capabilities.md>,
  <https://github.com/git-pkgs/capcheck>
- Ferreira et al., a permission system for npm packages: <https://arxiv.org/abs/2103.05769>
- Attacks with no new capability:
  <https://tag-security.cncf.io/community/catalog/compromises/2024/solana_web3js/>,
  <https://www.aikido.dev/blog/npm-debug-and-chalk-packages-compromised>
- Incidents and responses of 2026:
  <https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/>,
  <https://pnpm.io/blog/releases/11.0>, <https://socket.dev/blog/npm-12>
- Go's `/v2` packages: <https://go.dev/blog/randv2>, <https://go.dev/doc/go1.27>
- Database clients in Bun and Node: <https://bun.com/blog/bun-v1.2>,
  <https://bun.com/blog/bun-v1.2.21>, <https://bun.com/blog/bun-v1.3>,
  <https://nodejs.org/api/sqlite.html>
- Go plugins and Go on WASI: <https://pkg.go.dev/plugin>, <https://go.dev/blog/wasi>
- Terraform's lock and its platforms:
  <https://developer.hashicorp.com/terraform/language/files/dependency-lock>
- k6 and Caddy extensions: <https://grafana.com/docs/k6/latest/extensions/run/>,
  <https://github.com/grafana/xk6>, <https://caddyserver.com/docs/build>
- Nushell plugins: <https://www.nushell.sh/contributor-book/plugin_protocol_reference.html>
