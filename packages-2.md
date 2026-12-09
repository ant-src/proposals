# Proposal: packages, part two

2026-12-04 · draft · follows the first proposal on packages, now in the spec; phase 2 built
2026-12-09

## Summary

Phase 2 of packages is built: `ant run path@version`, `ant vendor` and the `ant.vendor` it writes,
the limit of 1 MiB on `ant.json` and the lock, and the sweep of the store's `tmp`. They are in the
spec (`packages.md` sections 10 and 11) and in `ant`. This proposal holds what is left: built-in
packages, designed here and built with the first of them (`image.md`), and what comes later.
Overrides are a proposal of their own (`overrides.md`).

- **Built-in packages** are Go code compiled into `ant`, imported by name at a major version, as
  `import "ant/sqlite" Sqlite` with `"ant/sqlite": "ant/sqlite@1"` in `ant.json`.
- **Later** lists what phase 3 and after may bring: a proxy of Ant's own, `ant install`, a waiting
  period for new releases, retractions.

## Built-in packages

Some packages are not written in Ant: an SQLite engine, a Postgres client, a MySQL client. They
exist in Go. A **built-in package** is a package written in Go and compiled into the `ant` command,
as the standard library is. Unlike the standard library it is not in the prelude: a program imports
it, under a name, at a major version.

```sh
ant add ant/sqlite
```

```json
{ "dependencies": { "ant/sqlite": "ant/sqlite@1" } }
```

```ant
import "ant/sqlite" Sqlite
```

- **Path.** `ant/` and one word: `ant/sqlite`, `ant/postgres`, `ant/mysql`. The first segment says
  where the package comes from, the `ant` binary, as `example.com/` says where a fetched one does,
  so `ant.json` does not read like a registry name. `ant` has no dot, so the path is never a
  repository. Every other path whose first segment has no dot is reserved and refused.
- **Imported by name in a project,** as any package, and the name is the path. `ant add ant/sqlite`
  names the entry `ant/sqlite`, where a fetched package is named by its last segment, and the code
  says `import "ant/sqlite" Sqlite`. So the import shows where it is used that the package is built
  in, `ant add` and `ant remove` take the same word, and a project and a script write the same
  import but for the script's version.
- **Names.** A name in `ant.json` is a name as `packages.md` section 1 has it, or `ant/` and one
  word, which names only the built-in package of that path: `"ant/sqlite": "ant/postgres@1"` and
  `"ant/sqlite": "example.com/sqlite@1.0.0"` are refused. `ant` alone names no dependency, so
  `import "ant/sqlite"` never reads as the file `sqlite` of a dependency named `ant`, and no file
  follows a name of `ant/` and one word. A built-in package may also take a plain name, as
  `"sqlite1": "ant/sqlite@1"`, so two majors can stand side by side (Compatibility).
- **One module.** The package is a declaration file (`ant-lang.md` section 10) and a Go function for
  each `func` in it. The file's unqualified names are the module's exports. `ant check` and the
  editors read it from the binary, as they read `prelude.d.ant`. There is no other file to import,
  and a member cannot be assigned.
- **Not fetched.** It is not in the store and has no hash. A program whose packages are all built in
  needs no network, also on its first run.
- **A script** pins it as any package: `import "ant/sqlite@1" Sqlite`. Nothing is fetched, but the
  version says which API the script was written for. A bare `import "ant/sqlite"` in a script is an
  error whose message offers `ant/sqlite@1`.
- **Scope.** This proposal says how such a package is named, versioned and locked, and builds in
  none. The packages come later, each with a proposal of its own that states its API, its Go library
  and what it adds to the binary (Costs). No limit on size is set here.
- **Vendoring and running.** `ant vendor` copies nothing for a built-in package, whose lock line has
  no tree. `ant run` takes none: it has no `bin`, and `ant run ant/image@0` is an error that says
  so.

**Versions.** The version of a built-in package is one number, `ant/sqlite@1`. It is the package's
own, apart from the version of `ant`, and it changes only when the API changes in a way that breaks
a program. There is no minor or patch number: a binary holds one copy of each version, so a finer
number could select nothing.

- What a version holds grows with releases of Ant, as the prelude does. A function added to
  `ant/sqlite@1` changes no number.
- `ant add ant/sqlite` writes the highest version the binary has. `ant update` has nothing to do for
  a built-in package, and its lock line changes only when a project moves to another version.
- A binary that lacks the version is a load error with status 2: `this ant has no ant/sqlite@2`.
- Nothing records which release of Ant a program needs, for a built-in package as for the prelude. A
  program that uses a function added later fails on an older `ant` as any use of an unknown member
  does: in `ant check`, and under `ant run` when the line runs. The message names the version of
  `ant`.

**Compatibility.** From `ant/sqlite@1` on, a version never breaks: a release of Ant only adds to it.
A changed API is the next version, `ant/sqlite@2`, and the binary carries both, as Go carries
`math/rand` beside `math/rand/v2` and `encoding/json` beside `encoding/json/v2`. A project moves
when it chooses, and until then can hold both, each under its own name:

```json
{ "dependencies": { "ant/sqlite": "ant/sqlite@2", "sqlite1": "ant/sqlite@1" } }
```

- A version from 1 on leaves the binary only with a major release of Ant.
- Two versions need not be two implementations. In Go 1.27 `encoding/json` is built on
  `encoding/json/v2`. Here an old version can be a layer over the new one, with one engine in the
  binary.
- `ant/sqlite@0` makes no promise. A package may start there, and its API may then change with any
  release of Ant. It is one version, where another package has a line for each minor version below
  1.0.

**In the lock.** A built-in package has a line as any package, so the lock lists everything the
program requires, with the word `builtin` in place of the hash:

```
github.com/someone/orm 0.2.0 h1:Zk3qM…=
ant/sqlite 1 builtin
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
2. **Reach** is built: `ant run path@version`, `ant vendor`, `ant.vendor` through an `fs.FS`, and
   the two rules from building phase 1.
3. **After.** A proxy of Ant's own, `ant install`, a waiting period for new releases, retractions
   (Later).

Built-in packages are in no phase. Their mechanism is built with the first of them, `image`
(`image.md`), when its proposal is accepted. It needs nothing that fetches: only the import by name,
`ant.json`, selection and the lock, which phase 1 brought. Until then a path whose first segment has
no dot is not a package path: `ant add` and `ant.json` refuse `ant/sqlite` with a message that says
so, and `import "ant/sqlite@1"` is in none of the four forms.

## Spec changes

With the first built-in package:

- `packages.md`: built-in packages under `ant/`, the other paths with no dot reserved, a lock line
  that `ant vendor` copies nothing for, and `ant run ant/…` as an error that says a built-in package
  has no command.
- `packages.md` section 1, names: a name of `ant/` and one word, for that built-in package only, and
  `ant` reserved. A project with a dependency named `ant` today is refused after this change; one is
  unlikely, and the message says to rename it. Section 9, `ant add`: a built-in package is named by
  its path.
- `ant-lang.md`, the forms of an import path: a name of `ant/` and one word, with no file after it.
- `ant-lang.md` section 10, Declaration files: a declaration file as the source of a built-in
  package, whose unqualified names are the module's exports and not names of the prelude.
- The Go API: `ant.Package` and `ant.WithPackage`, beside `ant.Namespace` and `ant.WithNamespace`.

## Costs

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
  against the 0.8 to 2.3 s that `git` took. Measured on the three: the archive gives the same hash
  as `git`. But it is a second way to fetch, with an address per forge that the forge can change,
  and a forge makes its archive with `git archive`, so it is not always the committed files. A proxy
  later does the same for every host.
- **Go packages as namespaces of the prelude,** `Sqlite` beside `Http`. No import, no `ant.json`, no
  version. But a prelude name is in every module, every host and the wasm build, and it is
  permanent: a redesign would have nowhere to go but a second name.
- **A bare name,** `sqlite@1` in `ant.json` and a script's pin (an earlier draft), as Go names its
  standard library. Shorter. But with no registry, a bare name in `ant.json` reads as one, and says
  nothing of where the package comes from. Node added `node:` to its own modules for the same
  reason: `fs` and `sqlite` were taken for npm packages. `ant:sqlite` was the other form, but a
  colon would be the only one in any import, where `/` keeps one grammar for paths.
- **The last segment as the name,** `"sqlite": "ant/sqlite@1"` and `import "sqlite"` (an earlier
  draft), as `ant add` names a fetched package. One rule for every name, and no name holds a `/`.
  But the import would not say where it is used that the package is built in, `ant add ant/sqlite`
  would be undone by `ant remove sqlite`, and a project and a script would write the import in two
  ways, which every page of the documentation would have to show.
- **Importing by path in a project,** `import "ant/sqlite"` with no entry in `ant.json`, as Go
  imports its standard library. No `ant add`. But the project would not say which version it was
  written for, and two majors would need the version in the import, which a project leaves to
  `ant.json`. The name `ant/sqlite` gives the same import with an entry.
- **A built-in package with no version,** a plain `import "sqlite"`, as `node:sqlite` and
  `bun:sqlite` are. Simplest. But a project could not say which API it was written for, and a
  changed API would change under every program at once, as Bun's SQL client did in 1.3.
- **A full version for a built-in package,** `ant/sqlite@1.2.0`, as a floor that the binary is
  checked against (an earlier draft). An older `ant` would then refuse with a message that names the
  version it lacks. But the number could never select, every release of Ant would have to raise it
  for each added function, and `ant add` would write the newest, which refuses a teammate on an
  older `ant` whose program uses nothing new. The prelude has the same exposure and is not pinned.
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
