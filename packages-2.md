# Proposal: packages, part two

2026-12-04 · draft · follows the first proposal on packages, now in the spec; phase 2 and built-in
packages built 2026-12-09

## Summary

Phase 2 of packages is built: `ant run path@version`, `ant vendor` and the `ant.vendor` it writes,
the limit of 1 MiB on `ant.json` and the lock, and the sweep of the store's `tmp`. They are in the
spec (`packages.md` sections 10 and 11) and in `ant`.

Built-in packages are built too, with the first of them, `ant/image`: Go code compiled into `ant`,
imported by name at a version, as `import "ant/image" { Image }` with `"ant/image": "ant/image@1"`
in `ant.json`. They are in the spec (`packages.md` section 12, and `image.md` for the package) and
in `ant`.

This proposal holds what is left: what a database package would cost (Costs), what comes later, and
why the design is what it is (Alternatives considered). Overrides are a proposal of their own
(`overrides.md`).

## Phases

1. **Core** is built: the spec has it, and `ant` 0.6.0 ships it.
2. **Reach** is built: `ant run path@version`, `ant vendor`, `ant.vendor` through an `fs.FS`, and
   the two rules from building phase 1.
3. **After.** A proxy of Ant's own, `ant install`, a waiting period for new releases, retractions
   (Later).

Built-in packages were in no phase. Their mechanism was built with the first of them, `ant/image`,
and needed nothing that fetches: only the import by name, `ant.json`, selection and the lock, which
phase 1 brought.

## Costs

**Built-in packages.** The mechanism is small: a host namespace that is bound by an import. As
built, it adds 0.05 MiB to `ant`, and `ant/image` 0.49 MiB more (2026-12-09, darwin/arm64, built as
a release is). The database packages that started this design are larger, and none is built.
Measured on 2026-12-03 with ant master `ec9547ab` and Go 1.27.1, built as a release is (no cgo,
`-trimpath`, `-s -w`), for darwin/arm64, with the driver registered in `database/sql` and called
through it:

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
- `ant` linked one module outside Go's standard library when this was measured, `golang.org/x/text`,
  and links three today, with `golang.org/x/mod` and, for `ant/image`, `golang.org/x/image`. Three
  drivers add 11 to 17. Each is code in every user's `ant`, to be watched for vulnerabilities and
  updated by an Ant release.
- A version that is superseded stays in the binary. When it is a layer over the new one, it costs
  its layer.

## Non-goals

- **A registry.** No accounts, no upload, no names to squat or moderate. Publishing is a tag.
- **Version ranges.** A requirement is a minimum in a line.
- **Code at fetch time.** No install scripts, no build step, no native code. Go code comes inside
  the binary or not at all (`packages.md` section 12).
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
- **Database packages,** `ant/postgres` and `ant/mysql`, each with a proposal of its own that states
  its API, its Go library and what it adds to the binary (Costs), as `ant/sqlite` had.
- **`ant/sqlite`, after its first version** (`sqlite.md` in the spec):
  - **A generic `transaction`,** which returns the value of its function and takes an error type of
    its own, once a lambda's `return` can be checked against a result that is only partly known. A
    generic version checked wherever the call had an expected type, and failed on the usual
    `try db.transaction({ ...; Result.ok(void) })`, which has none.
  - **SQLite's result codes,** so that a program can tell a broken constraint from a locked database
    without reading the message, which changes with SQLite. `Error.Kind` is a closed union of the
    prelude, so this needs a design of its own.
  - **Functions in SQL written in Ant,** `db.function("slug", { ... })`.
  - **FTS5 and R\*Tree.** The library keeps them out of its core, as Go packages of their own. What
    they add to the binary is not measured.
  - **Columns of JSON:** a field that is a record or an array, stored as JSON text.
  - **Names of columns** through annotations (`annotations.md`), for a column that the snake_case
    rule does not reach. The exact name wins over the rule, so an annotation can only add.
  - **The limit of a connection's memory** as an option of `open`, 256 MiB now. With the library's
    largest, 4 GiB, a database in memory held 2.5 GiB, and a connection cost the same to open.
  - **A warning from `ant check`** when the SQL of a call is a string with `${}` in it. Names of
    tables and pragma values need `${}`, so the warning needs a way to say that one is meant.
  - **Type values in the Go API,** so that a host's own package can read rows at a type as
    `ant/sqlite` does through the internals of its Go module.
- **A built-in package in the wasm build.** It has none: a browser gives no sockets and no files,
  and size counts most there. `ant/image` needs neither, and would add 0.23 MiB compressed, so the
  online editor and the playground could have it. The library of `ant/sqlite` builds for the browser
  too, where a database in memory works and a file has no locks.
- **The version of `ant` in a message.** A program that uses a function added to a built-in package
  later fails on an older `ant` as any use of an unknown member does. The message could say which
  `ant` runs it.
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
