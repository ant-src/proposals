# Later: packages

2026-12-10 · a list, not a proposal. The package manager and built-in packages are in the spec
(`packages.md`); what is left is here. An item becomes a proposal of its own when it is taken up.
Their design, the alternatives it declined and the sizes it measured are in `packages.md` and
`packages-2.md` in git history.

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
  its API, its Go library and what it adds to the binary, as `ant/sqlite` had. Sizes of candidate
  libraries, measured on 2026-12-03, are in `packages-2.md` in git history.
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

## Sources

Read on 2026-12-02 to 2026-12-04, for the first proposal on packages.

- Go modules, the proxy protocol and the checksum database: <https://go.dev/ref/mod>
- Capslock and capcheck: <https://github.com/google/capslock/blob/main/docs/capabilities.md>,
  <https://github.com/git-pkgs/capcheck>
- Ferreira et al., a permission system for npm packages: <https://arxiv.org/abs/2103.05769>
- Attacks with no new capability:
  <https://tag-security.cncf.io/community/catalog/compromises/2024/solana_web3js/>,
  <https://www.aikido.dev/blog/npm-debug-and-chalk-packages-compromised>
