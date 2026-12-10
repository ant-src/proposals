# Proposal: database errors

2026-12-10 · draft · follows `ant/sqlite@1` (`sqlite.md` in the spec)

## Summary

A broken constraint in `ant/sqlite` gets a kind, so a program tells "that email is taken" from any
other failure without reading SQLite's message. A duplicate key is `Error.Exist`, the kind that
already means "something is there already". Every other broken constraint is a new kind,
`Error.Constraint`. Nothing else changes: every call still returns `Result[T, Error]`, and `try`
works as before.

```ant
type Error.Kind = Error.NotExist | Error.Exist | Error.Permission | Error.Constraint
```

```ant
func signUp(db: Db, email: string): Result[int, Error] {
  let r = db.exec("insert into users (email) values (?)", [email])
  if r is Err && r.error.kind is Error.Exist {
    return Result.fail("${email} is taken")
  }
  Result.ok((try r).lastId)
}
```

## Motivation

`ant/sqlite` returns SQLite's message with no kind (`sqlite.md`, Errors of SQLite):

```
Error{ message: "constraint failed: UNIQUE constraint failed: users.email", kind: null }
Error{ message: "constraint failed: NOT NULL constraint failed: users.email", kind: null }
Error{ message: "constraint failed: CHECK constraint failed: age > 0", kind: null }
Error{ message: "constraint failed: FOREIGN KEY constraint failed", kind: null }
```

The spec says the messages are SQLite's and change with it, yet the message is the only thing a
program can test. Two of the three programs written in the trial of `ant/sqlite` (2026-12-09) told a
broken constraint from other failures by the text of the message. The case comes up in almost every
program that writes rows: a sign-up whose email is taken, a slug that is in use, a second import of
the same record. The answer the program gives is for its user, so it needs a test, not a message to
pass on.

The case is the one `Error.Exist` names for files: `File.write(path, text, replace: false)` onto a
file that is there. "Insert unless a row with this key is there" is the same request to a database.

## Prior art

- **Rust's sqlx.** `DatabaseError::kind()` is an enum: `UniqueViolation`, `ForeignKeyViolation`,
  `NotNullViolation`, `CheckViolation` and `Other`, the same for SQLite, Postgres and MySQL. The
  driver's own code is there too, for the rest.
- **JDBC.** `SQLIntegrityConstraintViolationException` for every broken constraint, from the
  SQLSTATE class `23`. Finer cases are in the vendor's code.
- **Python's DB-API.** `IntegrityError` for every broken constraint, caught by class. Python 3.11
  added `sqlite_errorcode` and `sqlite_errorname` to `sqlite3`'s errors for the finer case.
- **Go.** `database/sql` has no kinds. A program tests the driver's type: `sqlite3.Error` and its
  extended code, `pgconn.PgError` and its `Code`, `"23505"`, or MySQL's number, 1062.
- **Bun and Node.** Bun's `SQLiteError` has a string `code`, `"SQLITE_CONSTRAINT_UNIQUE"`. Node's
  `node:sqlite` gives SQLite's code as a number on the error.
- **The databases.** SQLite has one result code, `CONSTRAINT`, with an extended code for each kind:
  `UNIQUE`, `PRIMARYKEY`, `NOTNULL`, `CHECK`, `FOREIGNKEY`, `TRIGGER`, `DATATYPE` and a few more.
  Postgres has the SQLSTATE class `23`: `23505` unique, `23503` foreign key, `23502` not null,
  `23514` check. MySQL has numbers: 1062 for a duplicate key, 1048, 1451, 1452 and 3819 for the
  others.

Every one of them separates the duplicate key from the rest, or lets a program do so. Only sqlx
makes that a kind shared by every database.

## Proposal

### The kinds

`Error.Kind` gains one member:

```ant
type Error.Kind = Error.NotExist | Error.Exist | Error.Permission | Error.Constraint

type Error.Exist = {}        // something is there already: at the path, or a row with the same key
type Error.Constraint = {}   // a write broke a constraint of the database, other than a key
```

`ant/sqlite` sets them from SQLite's extended code:

| `kind`             | SQLite's extended code                       | Typical statement                                                                                                                         |
| ------------------ | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `Error.Exist`      | `CONSTRAINT_UNIQUE`, `CONSTRAINT_PRIMARYKEY` | an insert or update with a key that is taken                                                                                              |
| `Error.Constraint` | every other `CONSTRAINT_*`                   | a `null` in a `not null` column, a `check`, a foreign key, a trigger's `raise(abort, ...)`, a value of the wrong type in a `strict` table |

The message is unchanged, so a program that tests the text keeps working. Every other error of
SQLite keeps kind `null`, as do the errors that already have a kind, such as
`open missing.db: no such file or directory`, which is `Error.NotExist`.

### Why two

- **A duplicate key is the case programs branch on.** Its answer goes to the user ("that email is
  taken"), and it is the only one with a common recovery: an insert that becomes an update, or a
  slug with a number added.
- **The rest are mostly bugs, or checks the program also makes.** A program that relies on a `check`
  or a foreign key for its answer knows which statement it ran, and `Error.Constraint` says the
  database refused it. Telling a foreign key from a `check` is the open question below.
- **`Error.Exist` is reused, not paired with `Error.Unique`.** A kind says what is wrong, not where:
  "something is there already" holds for a file and for a row. Two names would make a program that
  writes once, to a file or a table, test two kinds for one meaning.

### Postgres and MySQL

A later `ant/postgres` or `ant/mysql` uses the same two kinds, so code above the database does not
change with it: `23505` and MySQL's 1062 are `Error.Exist`, the rest of class `23` and MySQL's other
constraint numbers are `Error.Constraint`. This is the reason the kinds are in the prelude and not
in `ant/sqlite`.

## Compatibility

- **Printed errors change.** A broken constraint prints `kind: Error.Exist{}` or
  `kind: Error.Constraint{}` where it printed `kind: null`.
- **A chain over every kind** stops checking until it has an arm for `Error.Constraint`, which is
  the rule for adding a kind (ant-lang.md section 8, and the error kinds proposal in git history).
- **Equality** between a broken constraint's `Error` and a hand-written one with the same message is
  false.

Nothing is released yet, so none of this reaches a user.

## Spec changes

- **ant-lang.md, section 8, Error kinds,** and **section 11:** `Error.Kind` has four members, and
  the comment of `Error.Exist` says "or a row with the same key".
- **stdlib.md, introduction.** The rule that sets a kind from Go's sentinels gains a sentence: a
  built-in package may set a kind by a rule of its own, which its page states.
- **sqlite.md, Errors of SQLite.** The table, and the sentence that the kind is `null` becomes one
  that says which errors have one.

## Implementation

- **The prelude.** `Error.Constraint` with a doc comment, its tag registered on `ErrorTag` beside
  the other three, and `value.ConstraintTag`.
- **`ant/sqlite`.** `failed` and `errValue` read the extended code with `errors.As` into
  `*sqlite3.Error` before `value.ErrorOf`. About 15 lines.
- **Tests.** Each row of the table, a constraint inside a `transaction`, and a kind that survives
  `Result.wrapErr`.
- **Docs.** A page for `Error.Constraint` under `docs/lib/Error/types/`, the `Error.Exist` and
  `Error.Kind` pages, and the printed errors on the two `ant/sqlite` pages.

## Alternatives considered

- **An error type of `ant/sqlite`,** such as `Sqlite.Error = { message: string, code: int }` in
  `Result[T, Sqlite.Error]`. Exact, and SQLite's whole set of codes. But the error type is part of
  every signature it passes through. A function that returns `Result[void, Error]` cannot `try` a
  call of the package; checked on 2026-12-10 with an error type of `SqlError | Error`:
  `try would return Err[SqlError | Error], but the function returns Result[void, Error] [try]`.
  Every function between the database and the place that answers would change its signature or
  convert with `Result.mapErr`, and `Error.wrap` and `Result.wrapErr` take only `Error`. The error
  kinds proposal declined distinct error types in the library's signatures for this reason.
- **A union, `Error | Sqlite.Error`,** with `Error` for what is not SQLite's. It spreads through
  signatures in the same way.
- **A field for SQLite's code,** `code: string | null` on `Error`, `"SQLITE_CONSTRAINT_UNIQUE"` as
  Bun has it. Every code, with no design of kinds. But every `Error` of every call would carry a
  field that means something only for one package, a string is not checked (the error kinds proposal
  declined a string kind), and Postgres would fill it with other names.
- **One kind per constraint,** `Error.Unique`, `Error.ForeignKey`, `Error.NotNull` and
  `Error.Check`, as sqlx has them. The most a program can test. But four names in every module's
  prelude for one package, three of them for cases that are usually bugs.
- **One kind for every broken constraint,** `Error.Constraint` alone, as JDBC and DB-API have it.
  Fewest names. But the duplicate key, the case programs test, would need the message again to be
  told from a `not null`.

## Non-goals

- **Kinds for other results of SQLite.** `no such table` and a syntax error are bugs in the program.
  A write to a database opened with `readOnly` is too.
- **SQLite's codes themselves,** numbers or names.
- **The name of the constraint, table or column** as fields. They are in the message.

## Open questions

1. **A locked database.** A call that waits `busyTimeout` for another connection's lock ends with
   `database is locked`. A kind, perhaps `Error.Busy`, would let a program retry without the
   message. Assumed: not now. `busyTimeout` is already the wait, a transaction begins immediate so
   it does not fail half way, and the error kinds proposal held back each kind until a program
   needed it. Adding it later breaks only a chain over every kind.
2. **A foreign key apart from the rest.** A delete of a row that others refer to ("the category is
   in use") is a case a program answers, as a duplicate key is. A third kind, `Error.Reference`,
   would cover it. Assumed: no, as the program knows it ran a delete.
