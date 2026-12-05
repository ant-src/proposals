# Proposal: packages, part two

2026-12-04 · draft · follows `packages.md`

## Summary

The first proposal on packages is built as far as its phase 1. The import forms, `ant.json`,
selection, `ant.lock`, the four commands, fetching with `git` and the store are in the spec
(`packages.md` there) and in `ant` 0.6.0. This proposal holds what that one described and did not
build, so the first can be removed. Three parts are made exact enough to build, two small rules are
left from building phase 1, and built-in packages are carried over as they were.

```sh
ant run github.com/ant-src/serve@1.2.0 --port 8080   # a command of a package
ant vendor                                           # the project's packages, beside ant.json
```

```json
{
  "dependencies": { "httpx": "github.com/someone/httpx@0.4.1" },
  "overrides": { "github.com/ant-src/yaml": "./patched/yaml" }
}
```

- **`ant run path@version`** runs a script of a package with no project around it. The package is
  the program's root, so its own `ant.json` and its own `ant.lock` apply.
- **`ant vendor`** copies the packages the lock names into `vendor` beside the project file, in the
  layout of the store. A project that has the directory reads its packages from there and fetches
  nothing. That holds on any machine and through an `fs.FS`, so an embedding host and the wasm build
  can load a program that has dependencies.
- **`overrides`** in the project file maps a package path to a directory. Every requirement of that
  path, also one of a dependency, is met by the directory.
- **Two small rules.** An `ant.json` or a lock above 1 MiB is refused, and a fetch removes what a
  killed fetch left in the store.
- **Built-in packages** are as the first proposal had them: Go code compiled into `ant`, imported by
  name at a major version. They are still built with the first of them.

## Motivation

Phase 1 left three things that a project cannot do:

1. **Run a command that a package offers.** `bin` is read, its form is checked, and nothing runs it.
   A tool written in Ant has to be cloned before it runs.
2. **Load without the store.** A program with dependencies needs the store of the machine and, the
   first time, `git` and the server. An embedding host and the wasm build give a program its sources
   through an `fs.FS` and get `missing-module` for every package, so the online editor runs no
   project that has a dependency. And a tag or a repository that is deleted stops every machine
   whose store lacks the version (`packages.md` section 7).
3. **Replace a dependency.** A fork under another path replaces a direct dependency, since names are
   local. Nothing replaces an indirect one, and nothing lets a project run against a checkout of a
   package that is being changed.

## Prior art

- **`go install pkg@version`.** It builds "ignoring the `go.mod` file in the current directory", and
  no module is the main one. The module that is named must not hold `replace` or `exclude`
  directives that would change its meaning, and vendor directories are not used. Go has no lock, so
  the versions come from selection and are checked against the checksum log. Taken: the current
  directory's project does not count. Here the package has a lock of its own to apply.
- **`cargo install`** "uses the `Cargo.lock` file included with the package if it is available".
  Taken: a command runs with the versions its author locked.
- **`go mod vendor`** writes the packages a build needs into `vendor`, with `vendor/modules.txt` as
  the list. From `go 1.14` the `go` command uses the directory when it is there, and reports an
  error when `go.mod` changed since. It removes the directory before it writes it again. Go "does
  not check that packages in the `vendor` directory have not been modified": the check is to run
  `go mod vendor` and see that nothing changed. Taken: the directory is used when it is there, only
  one command writes it, and running that command is the check.
- **`cargo vendor`** writes the crates into a directory and prints the settings that make Cargo read
  them. Each crate gets a `.cargo-checksum.json`, "to protect against accidental modifications",
  which the documentation says is not a security mechanism.
- **`go:embed`** takes a directory tree into a Go program. It refuses a file whose name holds one of
  ``" * < > ? ` ' | / \ :``, and it leaves out a file whose name begins with `.` or `_` unless the
  pattern begins with `all:`. An embedding host is expected to embed a vendored program this way.
- **Go's `replace`,** Cargo's `[patch]` and npm's `overrides` all replace a dependency wherever it
  is required, and all three count only in the project at hand: "`replace` directives only apply in
  the main module's `go.mod` file and are ignored in other modules". A replacement by a local path
  "must contain a `go.mod` file" and names no version. Go later added `go.work`, a file of its own
  for replacements that are not committed. Taken: the first two rules.
- **Zig** has no override, which is its most cited gap (the first proposal).

## Decisions

| Decision                                                      | Why                                                                                 |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `ant run path@version` takes what an import of a script takes | One form for a package at a version, with one set of rules                          |
| The package that is run is the root, with its own lock        | One hash pins the command and everything under it                                   |
| `vendor` has the layout of the store                          | One layout and one reader; a tree that is out of step is missing by its name        |
| `vendor` is used whenever it is there                         | A checkout runs with no store, no `git` and no server, and no flag has to be passed |
| Only `ant vendor` writes `vendor`                             | The four commands keep changing two files, all or nothing                           |
| An override is a directory, in the project file               | It covers a patched copy and a checkout, and a fork is a clone in a directory       |
| An override counts only in the project at hand                | A dependency cannot redirect what another package gets                              |

## Running a package

```json
{ "main": "serve.ant", "bin": { "serve": "cli.ant" } }
```

`main` is a library and `bin` names scripts, since a script cannot be imported and one file cannot
be both.

```sh
ant run github.com/ant-src/serve@1.2.0 --port 8080    # its one command
ant run github.com/ant-src/serve@1.2.0/cli.ant        # any script of it, by path
ant run github.com/ant-src/serve@latest               # the highest release
```

- **The argument.** An argument of `ant run` in the pinned form of an import path (`ant-lang.md`
  section 10) names a package: a path, `@`, a version, and a file or none. Anything else is a file,
  as today. A file on the disk whose path has that form is run as `./github.com/…`. An argument that
  is a package path with no version, and names no file, is an error that offers `@latest`.
- **`@latest`** is read only here. It lists the tags and takes the highest release, or the highest
  prerelease when there is no release, as `ant add` with no version does. So it asks the server on
  every run, and a version that is written does not.
- **Which file.** With a file, that file of the package. With none, the package's one `bin` entry. A
  package with no `bin` has no command, and the error says so and names `main` as a library when
  there is one. With several entries the error lists each name with its file, and one is run by its
  file.
- **Which tree.** By rules 2 to 4 for the hash of a lock line (`packages.md` section 6). When the
  store holds one tree of the version, it is run. When it holds none, the version is fetched. When
  it holds several, the tag has moved: the version is fetched again, what the server serves now is
  run, and a warning names the hashes. Nothing outside the package records its hash, so the first
  fetch is trusted as that of a script with no lock is (section 9).
- **The program.** The file is the root, and it is a file of the store as a root (section 5). It
  reads names through the package's `ant.json`. Its lock is the package's own `ant.lock`, when the
  tree holds one. The lock is inside the package, so the package's hash covers it. With no lock it
  selects, as a script with no lock does.
- **The current directory** is the user's, as for any script. Its project file, its lock and its
  `vendor` are not read.
- **Arguments** after the package go to the program, as after a file.
- **Failures** before the program runs are status 2, as for a file that cannot be loaded: a package
  that cannot be fetched or is refused, a version that has no tag, a file that the package does not
  hold, a package with no command or with several.
- Only `ant run` takes a package. `ant check`, `ant test` and the `#!` line take files (Later).

## `ant vendor`

```sh
ant vendor
```

```
ant.json
ant.lock
vendor/
  .gitattributes
  github.com/ant-src/yaml@1.2.0-5ead7b3c…/
    ant.json
    yaml.ant
```

`ant vendor` copies the tree of every line of the lock into `vendor`, beside the project file. The
directory is committed with the project, or built into an image or a binary.

- **The layout is the store's** (`packages.md` section 8): one directory for each lock line, named
  by the path, `@`, the version, `-` and the hash as 64 hexadecimal digits, with the segments of the
  path as directories above it and an upper-case letter written as `!` and the lower-case one.
- **What it needs.** A project file and a lock in date. A lock that is missing or out of date is an
  error with status 1 whose message names `ant lock`. A script with pins has no `vendor`.
- **Which trees.** Every line of the lock, those that only test files reach too, since the lock does
  not tell them apart. A package that is overridden has no line and is not copied.
- **Where a tree comes from.** A directory that is there is hashed, and it is kept when its files
  have the hash of its name. Otherwise the tree is taken from the machine's store, and fetched into
  it first under the hash of the line when the store lacks it. So on a checkout whose `vendor` is
  whole, the command reads no store and no server.
- **Entry.** A tree is written under `vendor/tmp` and renamed into place, as a tree enters the
  store. Its files are not made read-only: git does not keep that, and a later run has to remove
  them.
- **What it removes.** A directory under `vendor` that has the form of a tree's name and that no
  lock line names, and a directory that is left empty. It removes no other file. When the lock has
  no line, that leaves no `vendor`.
- **`vendor/.gitattributes`** is written with the one line `* -text`, so that a checkout changes no
  byte of a tree. Without it git may rewrite line endings, and the text of a string that spans lines
  would differ between machines.
- **Output.** `+ path version` for a tree that was written and `- path version` for one that was
  removed, in the order of the lock. A run that changes nothing prints nothing.
- **The check** that `vendor` holds what the lock names, and that nobody edited it, is to run
  `ant vendor` and see that it prints nothing.
- Status is 0 on success, 2 for wrong usage, as an argument is, and 1 for any other failure.

**Loading.** Step 2 of loading a program (section 5) finds the project file. When a `vendor`
directory lies beside it, that directory stands in for the store for this program:

- A package is taken from `vendor` under the version and the hash of its lock line. The machine's
  store is not read and nothing is fetched. `ANT_STORE` does not count.
- A tree that `vendor` lacks is a fault about the lock, with the code `missing-module` and a message
  that names `ant vendor`.
- A tree that is there is trusted and not hashed again, as a tree of the store is.
- A module of it is a module of its package as one from the store is: the same identity, the same
  name in a trace, the same containment, the same rule for test files, and no warnings.
- **A file under `vendor` as a root,** as when an editor opens it, is read as it is when the
  project's program imports it: names through its package's `ant.json`, `dependencies` only, and
  versions through the project's lock. The language server reports nothing for such a file.
- **A package's own `vendor`** is read when the package is the root, as its lock is. So
  `ant run path@version` of a package that was published with `vendor` fetches one tree, and one
  hash covers everything it runs. The `vendor` of a dependency is not read, as its lock is not.

**The four commands** that write a lock read the store and the servers as before, and do not write
`vendor`. When the project has one and the new lock names a tree it lacks, the command says so in
one line on standard error: `ant: vendor lacks github.com/ant-src/yaml 1.4.0: run ant vendor`.

**A host with an `fs.FS`.** `ant.WithFS` gives a program its sources, and today it gets
`missing-module` for every package. With this proposal the steps of loading run inside the file
system that was given:

- The project file is the `ant.json` in the directory of the root module or the nearest above, up to
  the root of the `fs.FS`. The lock and `vendor` lie beside it, and all three are read from the
  `fs.FS`.
- With `vendor`, the program loads as from the disk. With a project file and no `vendor`, an import
  of a package is `missing-module` with a message that names `ant vendor`. With no project file, it
  is the message of today.
- Nothing is fetched, and `ant.WithStore` still does nothing beside `ant.WithFS`. A script with pins
  cannot be loaded this way.
- A Go program embeds the directory with `//go:embed all:app`. Without `all:` Go leaves out a file
  whose name begins with `.` or `_`, and a package may hold one. Every name in a tree passes Go's
  rule for a file of a module (section 7), which admits none of the characters `go:embed` refuses.
- The online editor loads a project that has `vendor` in its folder. It cannot write one, since it
  has no `git`. The playground runs one file and has no packages, as before.

## Overrides

```json
{
  "dependencies": { "httpx": "github.com/someone/httpx@0.4.1" },
  "overrides": { "github.com/ant-src/yaml": "./patched/yaml" }
}
```

`httpx` requires `github.com/ant-src/yaml`. With the override, `httpx` and every other package of
the program get the files in `patched/yaml`.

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
- **The digest** of the lock (section 3) gains one line for each override: its path, `=>`, the
  directory as it is written, and a newline, sorted with the other lines. So an override that is
  added, removed or changed puts the lock out of date, and `ant lock` selects again. A project with
  no override has the digest it has today.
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
  is overridden. `ant vendor` does not copy the directory.
- **Through an `fs.FS`** the directory has to lie inside the file system that was given.

## Two rules from building phase 1

A review of phase 1 found four things that the spec does not decide. Two are proposed here, and two
are left as they are (Non-goals).

- **A limit of 1 MiB** on an `ant.json` and on a lock. A larger project file or lock is malformed,
  and a package whose `ant.json` is larger is refused. Every tool reads these files whole, the
  language server too, and an `ant.json` of 96 MiB of spaces packs into 97 KiB of a repository and
  took 352 MiB of memory to read. A lock of 1 MiB holds about 10,000 lines.
- **`tmp` of the store.** A fetch that is killed leaves its directory under `tmp`. Before a fetch
  makes its own, it removes the entries of `tmp` that are older than a day. This is the one thing
  that is removed from the store by itself.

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

1. **Core** is built: the spec has it, and `ant` 0.6.0 ships it.
2. **Reach** is this proposal, in the order of Implementation: the two rules,
   `ant run path@version`, `ant vendor`, `vendor` through an `fs.FS`, overrides.
3. **After.** A proxy of Ant's own, `ant install`, a waiting period for new releases, retractions
   (Later).

Built-in packages are in no phase. Their mechanism is built with the first of them, when its
proposal is accepted. It needs nothing that fetches: only the import by name, `ant.json`, selection
and the lock, which phase 1 brought. Until then a path whose first segment has no dot is not a
package path: `ant add` and `ant.json` refuse it with a message that says so, and
`import "sqlite@1"` is in none of the four forms.

## Spec changes

For phase 2:

- `packages.md` section 1: the field `overrides` and its form; the order of the fields that a
  command writes; the limit on the size of `ant.json`.
- Section 3: the lines that overrides add to the digest; the limit on the size of a lock.
- Section 5: `vendor` in step 2 and in the lookups; the fault of a tree that `vendor` lacks; a file
  under `vendor` as a root; an import of an overridden path; a host with an `fs.FS`, in place of
  "has no project file and no store".
- Section 6: `ant vendor`; the line that the four commands print when `vendor` lacks a tree;
  `ant update` and an overridden entry.
- Section 8: what a fetch removes from `tmp`.
- A new section, Running a package.
- `ant-lang.md` section 10: the project file of a program that an `fs.FS` gives; a file of an
  override directory, its identity and its containment.
- `ant/docs`: the guide to packages, `tools/run.md`, a page for `ant vendor`, the notes for agents,
  the help and shell completion.
- `@ant-lang/wasm` and the online editor pass `ant.json`, `ant.lock` and `vendor` of a folder to the
  loader.

With the first built-in package:

- `packages.md`: built-in packages.
- `ant-lang.md` section 10, Declaration files: a declaration file as the source of a built-in
  package, whose unqualified names are the module's exports and not names of the prelude.
- The Go API: `ant.Package` and `ant.WithPackage`, beside `ant.Namespace` and `ant.WithNamespace`.

## Implementation

In an order that keeps each step testable. The spec comes first, as for every change, and this
proposal is removed when the last step lands, or cut down to built-in packages and Later.

1. **The spec,** written from this proposal.
2. **The two rules:** the limit where `ant.json` and a lock are read, and the sweep of `tmp` in
   `Fetch`.
3. **`ant run path@version`** in `cmd/ant`.
4. **`ant vendor` on the disk:** the command, and the loader's use of the directory.
5. **`vendor` through an `fs.FS`:** the reading parts of the store and of the project over a file
   system, then `ant.WithFS`, the wasm package and the online editor.
6. **Overrides.**
7. **The docs** in `ant/docs`.

Notes on the code as it is:

- **A file of the store as a root is built.** `project.Packages.Open` finds the package of a root
  with `Store.Locate` and reads its `ant.json` and its own lock (`openPackage`).
  `ant run path@version` is what comes before: the argument is read with `pkg.ParseImport`, the tags
  with `Store.Versions`, and the tree with the rules that `trees` applies for the four commands,
  with `ask` set. Then the file is loaded as any root.
- **A store that does not fetch reads `vendor` as it is.** `store.New(dir)` with `Offline` set has
  `Has`, `Open`, `Trees`, `Manifest` and `Locate` for a directory in the store's layout. Today one
  store serves every program of a `project.Packages`. With `vendor`, the store is chosen for each
  project, and `Locate` has to know the `vendor` of the project as well as the machine's store.
- **The error of an offline store** names `ant check` today (`fetchError`). For `vendor` it names
  `ant vendor`.
- **The store and the project read with `os`.** `ProjectFile`, `readProject`, `readLock`,
  `Store.Manifest` and `Store.Locate` take real paths and resolve links. Step 5 gives them a file
  system to read: the disk, or the host's `fs.FS`, where a path has `/` and no links. The loader has
  both ways of reading already (`Config.FS`).
- **`config.loading`** in `ant.go` gives no packages when an `fs.FS` is set. It then gives a
  `Packages` that reads that file system and never fetches.
- **`pkg.Manifest`** gains the field, `pkg.Digest` the lines, and `Manifest.Format` writes the field
  last. `pkg.Select` asks `Requirements(path, version)` for each version: an overridden path answers
  from the directory, whatever the version.
- **A module of a package has a `*pkg.Package`** with a version and a hash, and a second name for
  traces (`Package.Name`). A module of an override has a package with a directory and no version,
  and no second name.
- **`resolver.version`** takes a tree from the store by the lock line. An overridden path returns
  before it.

**Tests.**

- The programs under `ant/tests/packages` run against a store that is filled in advance, with no
  `git`. A project there gets its `vendor` from `ant vendor`, and its programs then run with
  `ANT_STORE` set to an empty directory.
- The same directory, read into an `fstest.MapFS`, loads through `ant.WithFS`. A Go test package
  embeds it with `//go:embed all:` and runs it.
- `ant vendor` twice prints nothing the second time. After one byte of a vendored file is changed it
  writes that tree again. After a line leaves the lock it removes the tree and nothing else.
- A directory `vendor` that holds other files, as one that Go wrote, keeps them.
- `ant run path@version`: one command, several, none; a file by path; `@latest`; a package with a
  lock of its own, with one that is out of date, and with none; a tag that moved; a project file in
  the current directory that is malformed and is not read.
- Overrides: an indirect dependency replaced; a lock out of date after the field changed; two lines
  of one path; a directory with no `ant.json`; an override in a dependency that is not read; a
  relative import that leaves the directory; `ant update` with the repository gone.

## Costs

Nothing here is measured yet. The numbers are estimates from phase 1, where the plain parts, the
store and the project came to about 2,800 lines of Go without tests, 0.4 MiB in `ant` and about 0.1
MiB in the wasm build.

| Part                        | Code, without tests | What it costs a user                                         |
| --------------------------- | ------------------- | ------------------------------------------------------------ |
| The two rules               | about 40 lines      | Nothing                                                      |
| `ant run path@version`      | about 150 lines     | Nothing unless used                                          |
| `ant vendor` on the disk    | about 250 lines     | One look for `vendor` in each program that imports a package |
| `vendor` through an `fs.FS` | about 300 lines     | The wasm build gains the reading of `ant.json` and a lock    |
| Overrides                   | about 250 lines     | Nothing unless used                                          |

- **`vendor` is in the repository:** every file of every package of the lock, tests and docs too,
  under directory names with 64 hexadecimal digits. A raised version shows as a tree removed and a
  tree added.
- **`vendor` is a name that Go uses.** `go mod vendor` removes the directory before it writes it
  again. A project file at the root of a Go module that vendors its own packages cannot have a
  `vendor` of Ant's. It has to lie in a directory of its own.
- **Two steps after a change:** `ant add` and then `ant vendor`. Until the second, a program that
  imports the new package does not load.
- **A vendored tree that is edited is not noticed by a load.** `ant vendor` notices it, and writes
  the tree again.
- **An override changes two files,** `ant.json` and the lock. One that is only for a day's work has
  to be kept out of a commit by hand.
- **An override is outside the lock.** Nothing records what the directory held, and the version that
  a requirement asks for is not checked against it.
- **`@latest` asks the server on every run** and runs a release that nobody read.
- **A package that is run has more trust than a dependency.** Its own lock and its own `vendor` are
  read, where those of a dependency are not.
- The wasm build gains the reading of a project file, a lock and `vendor`, and nothing that fetches.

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
- **A `vendor` for a script with pins.** A script that needs one becomes a project.
- **A limit on the size of a tree.** `git` has fetched it by the time `ant` could count, and its
  files go to the disk as they are read, so only the disk is at stake.
- **A sync to the disk before a tree enters the store.** Go's module cache makes none. After a loss
  of power a tree may be torn, and deleting its directory is the repair.
- **Refusing a tree that looks like a bare repository:** a `HEAD` file beside `objects` and `refs`.
  A clone of any repository can hold one, a package may hold one as a test fixture, and git has
  `safe.bareRepository` for it. A `.git` in a tree is refused already (`packages.md` section 7).

## Later

- **An override to another repository,** `"path": "github.com/me/yaml@1.2.1"`. It would be fetched
  and locked as any package. Until then a clone of the fork in a directory does it.
- **Overrides that are not committed,** in a file of their own beside `ant.json`, as Go's `go.work`.
- **`ant check` and `ant test` of `path@version`,** to look at a package before it is used.
- **A hash for each `ant.json` that selection reads.** The lock holds a hash for each selected
  version and for nothing else, but selection also reads the `ant.json` of versions that a higher
  one replaces. When the tag of such a version moves, `ant lock` on a machine whose store lacks it
  may select otherwise. Each change shows in the diff of the lock, and a run with a lock in date is
  not touched. Go closes this with a hash of each such `go.mod` in `go.sum`, and the format number
  of the lock leaves room for the same.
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

- **`vendor` named by path and version alone,** `vendor/github.com/ant-src/yaml@1.2.0`. Shorter
  names, and easier to read in a diff. But a tag that moved gives a tree under the same name with
  other bytes, and only hashing every tree at every load would find it. With the hash in the name a
  tree that is out of step is missing.
- **`vendor` hashed at every load.** An edit would be found at once. But a load would read every
  file of every package, where it reads only what is imported, and the store is trusted the same
  way.
- **The four commands write `vendor`** when the project has one. One step where there are two. But
  each would then change three things, a failure after the lock is written could not be undone, and
  `ant add` in a checkout would rewrite files that a reviewer has to read.
- **Another name for the directory,** such as `ant.vendor`, beside `ant.json` and `ant.lock`. No
  clash with Go's directory. But `vendor` is the name that people look for, and the clash needs a Go
  module and an Ant project that share a root and both vendor.
- **`vendor` as one file,** an archive beside the lock. One file to embed and to serve. But a diff
  shows nothing of it, an editor cannot open a dependency in it, and the loader would need a second
  reader.
- **A flag or a setting that turns `vendor` on.** Then a checkout would run from the store unless
  every command was told, and two people could run two trees.
- **An override by name,** in `dependencies`: `"yaml": "./patched/yaml"`. No new field. But a name
  is local to one `ant.json`, so it could not reach an indirect dependency, which is the case that
  has no other answer.
- **An override for every line of a path.** No error to explain. But two lines are two sets of
  types, and one directory cannot be both.
- **Overrides left out of the digest.** An override could be added with no change to the lock. But
  the lock would then keep what the replaced package had required, and a lock in date would no
  longer mean that it was selected for the project file as it is.
- **`ant run` of a name in the project file,** `ant run serve`, for a command of a dependency. It
  reads like a file name, and a project can write a two-line script that imports the package.
- **A directory of packages in each project,** as `node_modules` or Zig's `zig-pkg`. Easy to inspect
  and to patch. `ant vendor` gives it to those who need it without making it the default.
- **`cmd/` as the place for commands,** as Go. It needs no field, but telling a script from a
  library means parsing each file, and a command's name would be its file's.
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
  against the 0.8 to 2.3 s of Costs. Measured on the three: the archive gives the same hash as
  `git`. But it is a second way to fetch, with an address per forge that the forge can change, and a
  forge makes its archive with `git archive`, so it is not always the committed files. A proxy later
  does the same for every host.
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

## Open questions

Each has the answer that this text assumes.

1. **The name `vendor`.** It clashes with Go's own directory where a Go module and an Ant project
   share a root. Assumed: `vendor`.
2. **Who writes `vendor`.** Only `ant vendor`, or the four commands as well. Assumed: only
   `ant vendor`, and the four commands print one line.
3. **A package with no lock, under `ant run path@version`.** It selects as a script with no lock
   does, which phase 1 built for a file of the store as a root. The other answer is to refuse a
   package that has dependencies and no lock. Assumed: it selects.
4. **Several trees of the version that is run.** Fetch again, run what the server serves now and
   warn, as the four commands do, or refuse. Assumed: fetch again and warn.
5. **An override and the lock.** In the digest, so that every change of the field needs `ant lock`,
   or outside it. Assumed: in the digest.
6. **The limit of 1 MiB,** and the sweep of `tmp` after a day.
7. **Whether all of phase 2 is wanted now.** `ant run path@version` is small and stands alone.
   `vendor` is the larger part, and it is what an embedding host and the online editor wait for.
   Overrides can come last.

## Sources

Read on 2026-12-04, with the sentences in quotation marks taken from them:

- `go install` with a version, vendoring and `replace`: <https://go.dev/ref/mod>
- `cargo install` and the lock of a package:
  <https://doc.rust-lang.org/cargo/commands/cargo-install.html>
- `cargo vendor` and its checksum files:
  <https://doc.rust-lang.org/cargo/commands/cargo-vendor.html>,
  <https://doc.rust-lang.org/cargo/reference/source-replacement.html>
- Cargo's `[patch]`: <https://doc.rust-lang.org/cargo/reference/overriding-dependencies.html>
- npm's `overrides`: <https://docs.npmjs.com/cli/v11/configuring-npm/package-json>
- `go:embed`: <https://pkg.go.dev/embed>

From the review of phase 1 on 2026-12-04: the `ant.json` of 96 MiB and what it took to read, the
directories that a killed fetch leaves, and the sizes under Costs, taken with a plain `go build` of
`ant` before and after the packages work.

Carried over from the first proposal, where they were read or measured on 2026-12-02 to 2026-12-04:
the measurements under Built-in packages in Costs, Google's proxy and the forges in Alternatives,
and these pages.

- Go modules, the proxy protocol and the checksum database: <https://go.dev/ref/mod>
- Google's proxy, what it keeps and logs: <https://proxy.golang.org/>
- Capslock and capcheck: <https://github.com/google/capslock/blob/main/docs/capabilities.md>,
  <https://github.com/git-pkgs/capcheck>
- Ferreira et al., a permission system for npm packages: <https://arxiv.org/abs/2103.05769>
- Attacks with no new capability:
  <https://tag-security.cncf.io/community/catalog/compromises/2024/solana_web3js/>,
  <https://www.aikido.dev/blog/npm-debug-and-chalk-packages-compromised>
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
