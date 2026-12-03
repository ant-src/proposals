# Proposal: packages

2026-12-02 · draft

## Summary

A package is a git repository of Ant files with an `ant.json` at its root, published by pushing a
version tag. A project lists the packages it uses in its own `ant.json`, each under a short name,
and imports them by that name. There is no registry, no account, no version range, and nothing runs
when a package is fetched.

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
- `ant.lock` holds one line per package: its path, its version, a hash of its file tree, and the
  built-in namespaces its source names among `Cmd`, `File`, `Http`, `Net` and `Os`.
- A script with no `ant.json` writes the version in the import,
  `import "github.com/ant-src/yaml@1.2.0" Yaml`, and may have a lock of its own beside it.
- Packages are fetched with Go's module proxy protocol, from Google's public proxy for now, and kept
  once per machine in a store that the loader reads in place.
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
  as the scripts were switched off; that is the case Ant has to cover.

## Prior art

- **Go modules.** A module is a repository path, each `go.mod` names minimum versions, and the build
  takes the highest minimum (minimal version selection): no solver, no lock, and a new release is
  never picked up unasked. A proxy serves each version as static files, `go.sum` holds a hash of the
  file tree, and a public checksum log records the first hash seen for every version. This proposal
  takes the selection rule, the proxy protocol, the tree hash and the log. It leaves the `/v2` path
  suffix, the line-based file, and `+incompatible`, which exists because a package without a
  manifest was allowed and which one of Go's maintainers has said should have been done otherwise.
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
  version management, duplicate copies, and availability tied to the weakest host. A manifest,
  selection and a proxy answer them. A single file still pins inline, `jsr:@std/x@1.2.3`, and Typst
  does the same for every import, `@preview/name:0.1.0`, with no manifest and no lock. That is the
  script form here. Typst's registry is a git repository with review by pull request, which its
  maintainers plan to leave.
- **Cargo.** `0.3` and `0.4` are incompatible lines as `1` and `2` are, and incompatible lines of
  one crate coexist. Taken.
- **Zig.** A dependency is known by the hash of its file tree, not by its URL. Its most cited gap is
  having no way to override a dependency.
- **Capslock, capcheck, Cackle, LavaMoat.** Tools that list what each dependency can reach (files,
  network, processes). capcheck commits the list and fails when it grows. None is part of a package
  manager, and in Go the analysis over-approximates: capcheck's own sample configuration ignores
  files and network. A study of 604,000 npm packages (Ferreira et al., 2021) found that 27 of 5,042
  updates gained a permission, and that a coarse permission set contained the three real attacks it
  replayed.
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
| Go's hash of the file tree                                         | Archive bytes change; the tree hash is the same from any source and is what the checksum log holds |
| A script pins in the import and may have a lock beside it          | The import already holds the string and binds the name; a script stays one file                    |
| One read-only store per machine, read in place                     | The loader maps names to places, so nothing has to be laid out per project                         |
| Go's proxy protocol, Google's proxy by default for now             | Static files, usable from a browser, nothing to host; another proxy is a setting                   |
| A column of effectful namespaces in the lock                       | The list of names is exact in Ant and cheap; a parser that starts to name `Cmd` shows in review    |
| No `name`, `version` or language version in `ant.json`             | The path is the name and the tag is the version                                                    |
| `main` and `bin` are fields, not conventions                       | Ant names files; a tool reads one small file to know what a package offers                         |
| Go code comes only inside the binary, as a built-in package        | Nothing native is fetched or built; it is how a host already adds a namespace                      |
| A built-in package has a major version only, and it never breaks   | A binary holds one copy, so a finer number could select nothing; a redesign is a second version    |

## Packages and `ant.json`

A **package** is a git repository with an `ant.json` at its root. Its **path** is the host and the
repository, `github.com/ant-src/yaml`. A **version** of it is a tag `v1.2.0`, written `1.2.0`
everywhere in Ant; a prerelease is `1.2.0-rc.1`. A repository holds one package, and a repository
without an `ant.json` is not a package: `ant add` refuses it. `{}` is a complete `ant.json`.

| Field             | Value                                                                        |
| ----------------- | ---------------------------------------------------------------------------- |
| `main`            | The library file that `import "name"` reads, as a path from the package root |
| `bin`             | Command names mapped to script files (Running a package, below)              |
| `dependencies`    | Names mapped to `path@version`                                               |
| `devDependencies` | The same, for test files                                                     |

- A name starts with a letter and holds letters, digits, `_` and `-`. It has no `.`, `/` or `@`, so
  the first segment of a repository path is never a name.
- A name appears once across `dependencies` and `devDependencies`, and so does a path with a line.
- An unknown field is an error in the `ant.json` of the project at hand and is ignored in a
  dependency's, so a later field such as `scripts` does not break an older `ant`.
- The package's own version is not in the file. A tag says it, and a file that also said it could
  disagree.
- A package written in Go is the exception to all of this: it is part of the `ant` command, with no
  repository to fetch and no `ant.json` (Built-in packages, below).

**Dev dependencies.** A name in `devDependencies` may be imported only from a test file
(`ant-lang.md` section 10, Tests). Only a test file may import a test file, so nothing a consumer
can load reaches a dev dependency, and the `devDependencies` of a dependency are never read or
fetched.

## Imports

The path of an `import` takes one of four forms, told apart by how it starts:

| Path                                                 | Names                                                              |
| ---------------------------------------------------- | ------------------------------------------------------------------ |
| `./file.ant`, `../dir/file.ant`                      | A file, relative to the importing file, as today                   |
| `yaml`                                               | The `main` file of the dependency named `yaml`                     |
| `yaml/dir/file.ant`                                  | That file of the dependency                                        |
| `github.com/ant-src/yaml@1.2.0`, or with `/file.ant` | A pinned package, in a program with no `ant.json` (Scripts, below) |

Anything else is an error. That includes an absolute path, which the loader accepts today though the
spec does not mention it, and `"util.ant"`, whose message offers `"./util.ant"`. Every import in
Ant's tests and docs already starts with `./` or `../`.

- **The project file.** A program's project file is the `ant.json` in the directory of its root
  module or the nearest directory above. Every file of the program outside the store reads names
  through it. A file in the store reads names through the `ant.json` at the root of its own package,
  `dependencies` only. So `yaml` may mean different packages in two packages.
- **Containment.** A file in a package imports files of the same package by relative path, and its
  declared dependencies by name, and nothing else. A relative path may not leave the package root, a
  path after a name has no `..`, and a package holds no symlinks.
- **Identity.** A module in a package is identified by the package's path, its line and the file's
  path. Two names for one package are one module and one set of types.
- **Errors.** `missing-module`: a name the project file does not declare, a dependency with no
  `main`, a file the package does not hold. `import`: a dev dependency outside a test file, a pinned
  path in a program that has a project file, a path that leaves its package.
- **Traces.** A frame in a package names its file as `github.com/ant-src/yaml@1.2.0/parser.ant`, not
  by its place in the store.
- **Warnings.** `ant check` reports errors in a package from the store and not warnings.

## Versions and selection

The **line** of a version is its major number, or `0.` and its minor number below 1.0: `1.2.0` and
`1.9.3` are line `1`, `0.3.1` is line `0.3`, `0.4.0` is line `0.4`. Versions of one line are
expected to be compatible. A requirement `path@version` asks for at least that version in its line.

Selection walks the requirements from the project file. Each requirement reached brings in the
requirements of that package at that version. For each path and line, the highest version reached is
selected. This is Go's minimal version selection, applied per line.

```
project    requires  yaml@1.2.0, httpx@0.4.1
httpx      requires  yaml@1.4.0
yaml has   1.2.0, 1.4.0, 1.9.0, 2.0.1

selected   yaml 1.4.0, httpx 0.4.1
```

- Nobody asked for `1.9.0`, so it is not taken. A version enters a program only when someone writes
  it in an `ant.json`, which is why a release published an hour ago cannot arrive by itself.
- The result depends only on the `ant.json` files, and a version never changes, so two machines
  select the same and a deleted lock is written again the same.
- Two lines of one package are two packages. A value of `Yaml.Node` from line `2` is not a
  `Yaml1.Node`.
- To raise a dependency of a dependency, for a fix, add it to the project's own `dependencies`.

## `ant.lock`

```
# ant lock v1
github.com/ant-src/yaml 1.2.0 h1:Xq3bK…=
github.com/ant-src/yaml 2.0.1 h1:9fPzT…=
github.com/someone/golden 0.3.0 h1:u1Yc0…= File
github.com/someone/httpx 0.4.1 h1:Zk3qM…= Http Net
```

- The first line names the format. A command that reads a higher number stops.
- Then one line per selected package: path, version, the hash of its file tree (Integrity, below),
  and the effectful namespaces its source names (Namespaces in the lock, below), sorted. Fields are
  separated by one space. Lines are sorted by path, then version.
- It holds no dependency edges, since each package's `ant.json` has them, and no dates, tool version
  or dev marker.
- It lies beside the project file and is committed. The `ant.lock` of a dependency is not read.
- It is **in date** when every requirement of the project file and of every locked package is met by
  a line of that path and line with at least that version.
- `ant run`, `ant check`, `ant test` and the editor tools read it and never write it. A project with
  dependencies and no lock, or a lock out of date, is a load error with status 2 whose message names
  `ant lock`.
- A merge conflict is settled by keeping the lines of both sides and running `ant lock`.

## Scripts

A program with no project file pins its packages in its imports:

```ant
#!/usr/bin/env ant
import "github.com/ant-src/yaml@1.2.0" Yaml
import "github.com/ant-src/yaml@1.2.0/schema.ant" Schema
```

- The pins of the program's files are its requirements, and selection is the same. Two pins of one
  path and line must agree.
- It runs with no lock. The first run fetches, checking each hash against the checksum log, and
  later runs read the store.
- `ant lock tool.ant` writes `tool.ant.lock` beside the script, in the format above. When that file
  exists, `ant run` requires it to be in date and checks every hash against it. It is found beside
  the script's real path, so a symlink to the script finds it, and no command but `ant lock` writes
  it.
- In a program with a project file a pinned path is an error, and its message names `ant add`.
  Versions then have one place.

## Commands

| Command                                    | Does                                                                                |
| ------------------------------------------ | ----------------------------------------------------------------------------------- |
| `ant add [--dev] [name:]path[@version]...` | Adds or changes a dependency in the project file, selects, fetches, writes the lock |
| `ant remove name...`                       | Removes it and writes the lock                                                      |
| `ant update [name...]`                     | Raises the named dependencies, or all, to the highest release of their line         |
| `ant lock [file.ant]`                      | Selects again and writes `ant.lock`, or the lock of a script                        |

- These four are the only commands that write `ant.json` or a lock. Every other command fetches what
  a lock names when the store lacks it, and changes nothing.
- `ant add` uses the project file of the current directory and creates `ant.json` there when there
  is none. With no version it takes the highest release the source lists, or the highest prerelease
  when there is no release. The name is the last segment of the path; when that is taken or is not a
  name, the command asks for `name:`.
- `ant update` never changes line. `ant add path@2.0.0` does.
- Each prints the lines of the lock it added, removed or changed, and stops for an answer when a
  package gains a namespace (below).
- Status is 0 on success, 1 when a package cannot be fetched or is refused, and 2 for wrong usage.

## Fetching

A package is fetched with Go's module proxy protocol, three requests on static files:

| Request                         | Gives                                           |
| ------------------------------- | ----------------------------------------------- |
| `$proxy/$path/@v/list`          | The versions, one per line                      |
| `$proxy/$path/@v/$version.info` | The version and the time of its commit, as JSON |
| `$proxy/$path/@v/$version.zip`  | The file tree                                   |

- `ANT_PROXY` is a comma-separated list of proxies, tried in order. Its default is
  `https://proxy.golang.org`.
- On the wire a version is `v1.2.0`, and from major version 2 up `v2.0.1+incompatible`, Go's name
  for such a tag in a repository without a `go.mod`. Ant translates; nobody writes or sees it.
- Measured on 2026-12-02 with a public repository that holds no Go code: Google's proxy serves its
  list, info and zip, sends cross-origin headers on all three, and the checksum log holds its hash.
- What the proxy imposes: one package per repository, at its root; Go's limits on a module zip (no
  symlinks, no two names that differ only in case, 500 MiB); a directory named `vendor` is left out.
- What using Google's proxy means: it never removes a version, which is also what stops a moved tag;
  the first request for a package makes a permanent public record of it; it sees every path asked
  for; it keeps a zip for good only when the repository has a license it recognizes, so a package
  should carry a `LICENSE`; and no policy says this use is allowed or not.
- A private repository cannot be fetched this way, and its path should not be sent. Fetching from
  the forge directly is phase 2 (Phases, below).

## The store

`ANT_STORE`, or `ant/store` in the directory `Os.cacheDir()` gives. It holds one directory per
package version, named by path, version and tree hash, with the files unpacked:

```
github.com/ant-src/yaml@1.2.0-5ead7b3c…/
  ant.json
  yaml.ant
  schema.ant
```

- **Entry.** A zip is unpacked into a temporary directory of the store, its tree is hashed and
  compared (Integrity), its files are made read-only, and the directory is renamed into place. A
  directory that is there was verified.
- **Read in place.** The loader reads a package from the store. A project has no directory of
  packages, no links and no copies.
- **By hash.** The same version with other content would be another directory, so one cannot stand
  in for the other.
- **Read-only files.** An editor that opens a dependency cannot change it for every project.
  Directories stay writable, so the store is deleted with `rm -rf`, and deleting it is always safe.
- Nothing is removed from the store by itself in phase 1.

## Integrity

The hash of a package is Go's `h1:` hash: SHA-256 over the sorted list of each file's SHA-256 and
name. It is a hash of the tree, not of an archive, whose bytes a forge may change, as GitHub did in
January 2023. It is computed as Go computes it for the module zip, so it equals the value in the
checksum log.

A tree that changed under an existing version is caught in three places:

1. **The project.** The lock line does not match, and the package is refused.
2. **The machine.** The store directory is named by the hash.
3. **Everyone.** `sum.golang.org` holds the first hash recorded for that version. Ant asks it
   whenever a hash is first written to a lock, and when a script without a lock fetches a package.
   `ANT_SUMDB=off` turns it off, for a proxy that serves packages the log does not know.

The log proves that everyone gets the same bytes, not that the bytes are good: a malicious version
that reaches it stays there. Its client is subtle, and Go's had two security fixes in 2026, so Ant
uses Go's library for it (`golang.org/x/mod/sumdb`, v0.40.0 or later).

## Namespaces in the lock

A lock line ends with the names of the **effectful namespaces** the package's source names: `Cmd`,
`File`, `Http`, `Net` and `Os`. They are the ones that hand out authority: a process, a file, a
connection, the environment. `ant add` and `ant update` show what changed, so a YAML parser whose
next version names `Cmd` is seen in the diff of the lock.

- **Own code.** The names in the package's own library and script files, test files left out. What
  it reaches through its dependencies is on their lines. In a study of 5,400 Deno packages, 237
  called the network themselves and about 2,700 reached it through others, so a column of reach
  would say nearly the same on every line.
- **Every position.** A name counts wherever it stands: in an expression, in a type, as the head of
  a record literal. A type is enough to make a value by reflection.
- **Namespace level.** Not functions, not read against write. The message of `ant add` and
  `ant update` names the function and the place; the lock stays one word per namespace.
- **Built-in packages.** The column also holds the path of each built-in package the source imports,
  `sqlite` or `postgres` (Built-in packages, below).
- **On a gain.** When a package that is already in the lock names a namespace it did not, the
  command prints the place and asks. With standard input not a terminal it fails, and `-y` answers
  yes.

```
$ ant update yaml
github.com/ant-src/yaml 1.2.0 to 1.3.0
  gains Cmd: parser.ant:41:12 Cmd.run
accept? [y/N]
```

**What it means.** A package whose line names none of the five cannot, by its own source, open a
file, make a connection, start a process or read the environment. It can still use what its caller
passes in (a handle, a function, a `Cmd`, or a type that holds one, from which reflection builds
it), and call what other packages export. Clock, sleep, randomness, printing, panics and loops are
open to all code. A package that names `File` for a good reason can misuse it: two npm attacks of
2024 and 2025 used no new capability. So the column is a signal for review, not a sandbox.

**What it needs.** The list of names is exact, and about 110 lines (a prototype pass, measured). But
`ant run` does no checking, and on master today a package that names none of the five can still
cause effects. Five things make the statement above true:

1. Imports are contained (Imports, above). Today `../..`, an absolute path and `/dev/stdin` load.
2. A built-in cannot be assigned. Today `Path.join = func...` in a dependency runs, and the program
   then gets the dependency's `Path.join`. `ant check` rejects it.
3. A value's namespace is found by its type and not by a name. Today a module file named `Os.ant`,
   imported as `O`, sends `O.platform()` to the real `Os`.
4. Three rules of the checker become load errors for every program: no assignment to an import or
   through one; a namespace, built-in or imported, is not a value; an import reads only what its
   module exports, except in a test file. All three can be told from the syntax tree and the names
   the loader already resolves.
5. The pass reads types and literal heads as well as expressions.

Items 2 and 3 are bugs whatever becomes of this proposal.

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
- **A script** pins it as any package: `import "sqlite@1" Sqlite`.
- **Scope.** This proposal says how such a package is named, versioned and locked. Which packages
  are built in, and the API of each, are proposals of their own.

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
  does: in `ant check`, at load for `Sqlite.backup(db)` (Namespaces in the lock, item 4), and when
  the line runs for `db.backup()`. The message names the version of `ant`.

**Compatibility.** From `sqlite@1` on, a version never breaks: a release of Ant only adds to it. A
changed API is the next version, `sqlite@2`, and the binary carries both, as Go carries `math/rand`
beside `math/rand/v2` and `encoding/json` beside `encoding/json/v2`. A project moves when it
chooses, and until then can hold both, each under its own name:

```json
{ "dependencies": { "sqlite": "sqlite@2", "sqlite1": "sqlite@1" } }
```

- Two versions need not be two implementations. In Go 1.27 `encoding/json` is built on
  `encoding/json/v2`. Here an old version can be a layer over the new one, with one engine in the
  binary.
- `sqlite@0` makes no promise. A package may start there, and its API may then change with any
  release of Ant. It is one version, where another package has a line for each minor version below
  1.0.

**In the lock.**

```
github.com/someone/orm 0.2.0 h1:Zk3qM…= sqlite
sqlite 1 builtin
```

- The line of a built-in package has the word `builtin` in place of the hash.
- A built-in package counts as an effectful namespace. A package whose own source imports one has
  that path in its namespaces column, and gaining one is asked about as gaining `File` is. `sqlite`
  opens files and `postgres` opens connections, and the package that calls them names neither `File`
  nor `Net`.

**Other hosts.** The mechanism is the one a host uses today to add a namespace to the prelude
(`ant.WithNamespace`: signatures and a map of Go functions), bound by an import and not in every
module.

- A Go program that embeds Ant has no built-in package until it adds one, with
  `ant.WithPackage(sqlite.Package)`. Embedding Ant does not link a database engine.
- A host can build in packages of its own in the same way, under a path with a dot that it owns.
- The wasm build has none. A browser gives no sockets and no files, and size counts most there.
- A program that requires a built-in package its host does not have fails to load, with
  `missing-module` and a message that names the host and not a missing file.

## Phases

1. **Core.** The import forms, `ant.json`, selection, `ant.lock`, the four commands, fetching from a
   proxy with the checksum log, the store, script pins and script locks, the namespaces column and
   what it needs.
2. **Reach.** Fetching from the forge directly, which also covers private repositories;
   `ant run path@version` and `bin`; `ant vendor`, which writes the selected packages as a tree in
   the project, for an embedding host and the wasm build; overrides.
3. **After.** `ant install`, a waiting period for new releases, retractions, a proxy of Ant's own.

Direct fetching needs no git client on the three forges measured (GitHub, GitLab, Codeberg): the
tags are one request to the git endpoint and a tag's tree is one archive request, both without a
login. Those archives send no cross-origin headers, so a browser needs a proxy either way.

Until `ant vendor`, a program with dependencies cannot be loaded through an `fs.FS`, so the
playground and the online editor run without packages.

Built-in packages need nothing that fetches: only the import by name, `ant.json`, selection and the
lock. The mechanism is part of phase 1, and each package comes when its own proposal is accepted.

## Spec changes

- `ant-lang.md` section 10: the four forms of an import path in place of "a file path relative to
  the importing file"; the project file; identity and containment of a module in a package; dev
  dependencies in Tests; the load errors of Scripts gain an unknown dependency and a lock that is
  missing or out of date. Section 4, Checking and running: the three rules that become load errors.
  Section 8: the path of a frame in a package.
- `packages.md`, new: `ant.json`, lines and selection, `ant.lock`, the commands, fetching, the
  store, integrity, the namespaces column, built-in packages.
- `ant-lang.md` section 10, Declaration files: a declaration file as the source of a built-in
  package, whose unqualified names are the module's exports and not names of the prelude.
- The Go API: `ant.Package` and `ant.WithPackage`, beside `ant.Namespace` and `ant.WithNamespace`.
- `check.md`: the new cases of `missing-module` and `import`; no warnings for a package in the
  store.
- `test.md`: a test file imports dev dependencies; the lock is read before any test runs.
- `ant/docs`: `guide/modules.md` says "no packages and no search path"; a guide to packages; the
  notes for agents.
- The editors resolve a name through the project file and open a dependency from the store.

## Costs

Sizes are estimates, except where a prototype is named.

- A new dependency of the `ant` command, `golang.org/x/mod`, for versions, path encoding, the zip
  rules, the tree hash and the checksum log's client. The module has only `golang.org/x/text` today.
- Selection is small when copied in its plain form; Go's own, with parallel loading and downgrades,
  is about 820 lines.
- The namespaces pass is about 110 lines (prototype). The lock is a line format with one reader and
  one writer.
- Selection downloads the whole zip of every version it reaches, selected or not, since a package's
  requirements are in its `ant.json` and the protocol has no request for one file. Packages are
  source, so this is small, and it happens only in the four commands that select.
- At run time a program with a project file reads `ant.json`, `ant.lock`, and the `ant.json` of each
  package it loads, with no network when the store has them. A program without one looks for
  `ant.json` in the directories above it.
- The wasm build gains the import forms and nothing that fetches.
- Three checker rules are enforced a second time, at load.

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
- **Enforcing the namespaces at run time,** and permissions declared by a package's author. The
  first would also stop a package from using a handle its caller passed.
- **`ant doc` for a dependency's name,** and a site that lists packages.

## Later

- **Overrides.** A way for the project at hand to read a package from a local directory. Until then
  a fork under another path replaces a direct dependency, since names are local, but not an indirect
  one.
- **A waiting period.** `ant add`, `ant update` and `@latest` are the only places that ask for the
  newest release, so a rule such as "not younger than three days" would live there. The proxy's time
  is the commit's, which its author sets, so the rule needs a source for when a version was first
  seen.
- **Retractions.** A warning when a locked version was withdrawn; it never changes a locked program.
- **A language version** in `ant.json`, when a release changes what existing source means.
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
- **A commit in each lock line.** It would let a direct fetch ask the forge for the exact commit
  after a tag moved. The hash already catches the move, and the proxy keeps the original.
- **A store addressed per file, with links into each project,** as pnpm. It saves disk across
  thousands of JavaScript packages and exists for Node's resolution; here it would add only the
  failure modes.
- **A directory of packages in each project,** as `node_modules` or Zig's `zig-pkg`. Easy to inspect
  and to patch. `ant vendor` gives it to those who need it without making it the default.
- **Checking a package when it enters the store,** in place of the three load rules. It would reuse
  `ant check` whole. But a package would be checked against the versions it names and run against
  the versions selected, so a rule that depends on what another package exports would not hold, and
  every fetch would run the checker.
- **Recording reach,** a read and write split, or a client and server split, in the column. Reach
  saturates, and where tools split read from write the measured difference is small.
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
  compiled to WASI cannot open a connection, which two of the three clients must. In all three the
  namespaces column has no Ant source to read.
- **A build of `ant` per project,** with the Go packages the project names, as xcaddy builds Caddy
  and xk6 builds k6. It needs a Go toolchain wherever `ant` is used, or a service that builds. A
  program that embeds Ant is that build, for those who want one.
- **The database clients in Ant,** over `Net.dial` and `Crypto`. No Go code and no size. But SQLite
  is an engine and could not be one of them, `Net` has no TLS for the other two, and each protocol's
  client would be written a second time.

## Open questions

1. **The three load rules.** They make `ant run` refuse what only `ant check` refused. Accept that,
   or check a package on entry to the store? Leaning: the load rules, for the reason in
   Alternatives.
2. **Private functions on a type.** `p.secret()` on a value of another package's type is found at
   run time, where privacy is not checked, so the third load rule cannot see it. Check it in the
   interpreter's dot call, or leave it? Leaning: check it there, one comparison when the function is
   not exported.
3. **`bin` or `cmd/`, and `ant install`.** Leaning: `bin`, and `ant install` later as a launcher on
   the `PATH` that calls `ant run path@version`.
4. **Asking on a gain.** Is a question right for `ant update`, or should it only print? Leaning:
   ask; in the npm study a gain was one update in two hundred.
5. **Google's proxy as the default.** It works and nothing forbids it, but nothing allows it either,
   and the records are permanent. Leaning: use it, keep `ANT_PROXY`, and add direct fetching in
   phase 2 so that Ant never depends on it alone.
6. **Paths that differ only in case.** `github.com/Ant-Src/yaml` and `github.com/ant-src/yaml` are
   one repository on GitHub and two packages here. Requiring lower case would settle it if every
   forge matches paths without regard to case, which is not verified for GitLab and Codeberg.
7. **A repository that also has a `go.mod`.** Go's rules then apply to it on the proxy, and from
   major version 2 they want `/v2` in the module path. Not measured.
8. **A package written for a host.** Its source names what a host's declaration file declares. Where
   does that file live in a package, and are a host's namespaces in the column? Leaning: by name,
   since nothing is known about what they can do. The same question holds for a host's own built-in
   packages: the `ant` command has no declarations to check their callers with.
9. **The REPL.** Does it read names through the project file of the current directory?
10. **Which packages are built in, and how much may they add.** Three database clients add 4.8 to
    8.7 MiB to a binary of 11.5. Leaning: each package's proposal states its size and its Go
    library, and this proposal sets no limit.
11. **A script and a built-in package.** Must a script write `import "sqlite@1"`, or may it write
    `import "sqlite"` and take what the binary has, since nothing is fetched? Leaning: pin. One rule
    for every package, and the version says which API the script was written for.
12. **Dropping a version.** A version of a built-in package that leaves the binary breaks the
    programs on it. Leaning: a version from 1 on leaves only with a major release of Ant.
13. **An Ant part in a built-in package.** Some of a package's API may be easier to write in Ant
    over a few Go functions. Leaning: not now; declarations and Go only, as the prelude.

## Sources

Measured on 2026-12-02: the proxy, checksum log and forge requests in Fetching and Phases, and the
three failures in Namespaces in the lock (items 1 to 3). Measured on 2026-12-03: the sizes, start-up
times and module counts of Costs, and that Go 1.27.1 builds `encoding/json` on `encoding/json/v2`.
Everything else is from the pages below.

- Go modules, the proxy protocol and the checksum database: <https://go.dev/ref/mod>
- Google's proxy, what it keeps and logs: <https://proxy.golang.org/>
- `+incompatible` in hindsight: <https://github.com/golang/go/issues/34217>
- The sumdb client fix: <https://pkg.go.dev/vuln/GO-2026-6179>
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
- Permissions in 5,400 Deno packages:
  <https://www.ndss-symposium.org/wp-content/uploads/2025-284-paper.pdf>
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
