# Later: ant/sqlite

2026-12-10 · a list, not a proposal. `ant/sqlite@1` is in the spec (`sqlite.md`); these follow it.
An item becomes a proposal of its own when it is taken up. The proposal it came from, with the trial
and its measurements, is `sqlite.md` in git history.

- **A generic `transaction`,** which returns the value of its function and takes an error type of
  its own, once a lambda's `return` can be checked against a result that is only partly known. A
  generic version checked wherever the call had an expected type, and failed on the usual
  `try db.transaction({ ...; Result.ok(void) })`, which has none.
- **More kinds of SQLite's errors.** A duplicate key is `Error.Exist`; every other error has no
  kind. A locked database (`Error.Busy`) or a foreign key that a delete breaks ("the category is in
  use") could get one when a program needs it. Adding a kind breaks only a chain over every kind.
  The draft `database-errors.md` in git history has the prior art and the alternatives.
- **Functions in SQL written in Ant,** `db.function("slug", { ... })`.
- **FTS5 and R\*Tree.** The library keeps them out of its core, as Go packages of their own. What
  they add to the binary is not measured.
- **Columns of JSON:** a field that is a record or an array, stored as JSON text.
- **Names of columns** through annotations (`annotations.md`), for a column that the snake_case rule
  does not reach. The exact name wins over the rule, so an annotation can only add.
- **The limit of a connection's memory** as an option of `open`, 256 MiB now. With the library's
  largest, 4 GiB, a database in memory held 2.5 GiB, and a connection cost the same to open.
- **A warning from `ant check`** when the SQL of a call is a string with `${}` in it. Names of
  tables and pragma values need `${}`, so the warning needs a way to say that one is meant.
- **Type values in the Go API,** so that a host's own package can read rows at a type as
  `ant/sqlite` does through the internals of its Go module.
