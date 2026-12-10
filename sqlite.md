# Proposal: SQLite

2026-12-09 · draft · the first database package; follows `packages-2.md`

## Summary

A built-in package `ant/sqlite` opens a SQLite database, in a file or in memory, runs SQL, and reads
rows as records. It is SQLite 3.54.1 through `github.com/ncruces/go-sqlite3`, compiled into `ant`
with no cgo and imported by name.

```sh
ant add ant/sqlite
```

```ant
import "ant/sqlite" { Db }

type Task = { id: int, title: string, done: bool = false }

let db = try Db.open("tasks.db")
defer { db.close() }

try db.exec("
  create table if not exists tasks (
    id integer primary key,
    title text not null,
    done integer not null default 0
  )
")
try db.exec("insert into tasks (title) values (?)", ["Write the proposal"])

for task in try db.query(type(Task), "select * from tasks where done = ?", [false]) {
  println("${task.id} ${task.title}")
}
```

- **Seven functions on one type.** A `Db` is one connection, with `open`, `close`, `exec`, `query`,
  `get`, `rows` and `transaction`.
- **Rows are read at a type,** as `Json.decode` reads text. A record type reads a row by the names
  of its columns, `Map[string, Value]` reads any row, and `int` or `string` reads one column. A row
  that does not fit is an `Err` that names the row and the column.
- **Values go in as parameters:** an array for `?`, a map or a record for `:name`. A parameter with
  no value is an `Err`, not a NULL.
- **Safe to share.** One goroutine uses a connection at a time and the others wait, so a transaction
  is never interleaved with another goroutine's statements.
- **Every wait ends.** Each call that runs SQL takes a `Context`, and a lock that another connection
  holds is waited for 5 s by default.
- **The mechanism gets one addition.** A built-in package may declare an opaque type, as a host's
  declaration file may. `Db` is the first.
- **Costs 4.6 MiB** in `ant`, measured: 12.5 MiB becomes 17.1 MiB for darwin/arm64, where
  `ant/image` cost 0.49 MiB. The wasm build does not have it.

## Motivation

Programs keep data. A script remembers what it has already processed, a server stores its users, a
tool indexes a directory, a job queue survives a restart. Ant has three ways today, and each fails a
common case:

1. **A JSON file,** read whole and written whole. Every change rewrites everything, two processes
   overwrite each other, and a search is a loop over all of it.
2. **The `sqlite3` command through `Cmd`.** It has to be installed on every machine, values go into
   the SQL as text, which is how SQL injection happens, and rows come back as text to parse.
3. **Embedding Ant in a Go program** with a host namespace. That works for the host's own users
   only.

SQLite is what other runtimes ship for this, and its authors describe the case: "SQLite does not
compete with client/server databases. SQLite competes with fopen()." A database is one file,
transactions make a crash leave it whole, and many processes can share it. It is also the format
other programs already write, so a script that reads a browser's history or an application's data
needs it.

It cannot be written in Ant. SQLite is C, and the Go library used here is that C translated to
170,697 lines of Go. Built-in packages exist for this case: Go code that many programs want, too
large or too slow to write in Ant, and not wanted by every program. Python has shipped SQLite in its
standard library since 2.5, PHP enables it by default, Tcl 8.6 bundles it, Node added `node:sqlite`
in 22.5, Bun has `bun:sqlite`, and Deno has had `node:sqlite` since 2.2.

`packages-2.md` asks that each database package gets "a proposal of its own that states its API, its
Go library and what it adds to the binary". This is the one for SQLite.

## Prior art

- **Go's `database/sql`** is a pool: "DB is a database handle representing a pool of zero or more
  underlying connections." It has `Exec`, `Query` and `QueryRow`, a cursor read with `Rows.Scan`
  into pointers, `sql.Null[T]` for NULL, and `Result.LastInsertId` and `RowsAffected`. With SQLite
  the pool is where the known problems come from. The `mattn/go-sqlite3` FAQ: "Each connection to
  `":memory:"` opens a brand new in-memory sql database, so if the stdlib's sql engine happens to
  open another connection and you've only specified `":memory:"`, that connection will see a brand
  new database." A PRAGMA set with `Exec` holds for one connection of the pool, and the fix for
  `database is locked` is `db.SetMaxOpenConns(1)`. Taken: the split of `exec` and `query`, the two
  numbers of a result, a context on every call. Not taken: the pool, and scanning into pointers,
  which Ant does not have.
- **The Go libraries without `database/sql`.** `zombiezen.com/go/sqlite` "deliberately does not
  provide a database/sql driver". Its unit is the connection, "A Conn can only be used by one
  goroutine at a time", and "Persistent prepared statements are cached by the query string in a
  Conn." The library proposed here has the same shape: `Conn`, `Stmt`, `SetInterrupt(ctx)`. Taken:
  the connection as the unit, the cache of statements by their SQL, and the interrupt from a
  context.
- **Python's `sqlite3`** waits 5 s for a lock (`timeout=5.0`). `execute` runs one statement and
  `executescript` many, without parameters. A sequence gives `?` its values and must have the right
  length, and a dict gives `:name` its values and "must contain keys for all named parameters; any
  extra items are ignored". `with con:` commits or rolls back. Its conversions of dates are on the
  way out: "The default adapters and converters are deprecated as of Python 3.12." Taken: the 5 s,
  the rules for parameters, and many statements only without parameters. Not taken: transactions
  that open by themselves.
- **Node's `node:sqlite`** is synchronous, with `prepare` and then `run`, `get`, `all` and
  `iterate`. `run` returns `changes` and `lastInsertRowid`. Its defaults are
  `enableForeignKeyConstraints: true`, `enableDoubleQuotedStringLiterals: false` and `timeout: 0`.
  JavaScript's one number type shows: "A `<number>` is always written as REAL, even when it has no
  fractional part", and an INTEGER outside the safe range throws unless `readBigInts` is set. A
  parameter that is not bound is NULL. Taken: the synchronous calls, `get` for one row, foreign keys
  on and double-quoted strings off. Not taken: NULL for a parameter with no value. The number
  problem does not exist in Ant, whose `int` is SQLite's INTEGER.
- **Bun's `bun:sqlite` and `better-sqlite3`.** "The API is synchronous and fast. Credit to
  better-sqlite3 and its contributors for inspiring the API of `bun:sqlite`." Statements are cached
  by `db.query(sql)`. `.as(Class)` returns rows as instances of a class. `db.transaction(fn)` runs a
  function in a transaction, and nested, "the inner transaction becomes a savepoint". Both begin
  with a plain `BEGIN`. `better-sqlite3` waits 5000 ms for a lock. Taken: a transaction as a
  function, savepoints when nested, and rows as values of the program's own type.
- **Rust's `rusqlite`** has `execute(sql, params)`, which "returns the number of rows that were
  changed or inserted or deleted", `execute_batch` for "multiple SQL statements (that cannot take
  any parameters)", and `query_row`. Its conversions are strict: "INTEGER to integer: returns an
  Error::IntegralValueOutOfRange error if the value does not fit in the Rust type", "REAL to
  integer: always returns an Error::InvalidColumnType error", and NULL is `Option<T>`. Time types
  come only with optional features. It waits 5000 ms for a lock. Taken: the strict conversions, and
  `T | null` where Rust has `Option<T>`.
- **Tcl** is the binding SQLite's authors wrote. A statement names the program's variables, as
  `:name`, and takes their values. The page says why that form: ":-variables adds an extra measure
  of defense against SQL injection". `db transaction {script}` commits "when the script completes,
  or it rolls back if the script fails". Taken: parameters by name from a value of the program, here
  a record, and a transaction that ends by how its function ends.
- **Racket's `db`** names its functions by the shape of the result: `query-exec` for effect,
  `query-rows`, `query-maybe-row`, `query-value`. `call-with-transaction` commits when the function
  returns and rolls back when it raises, and nested calls use savepoints. Taken: `exec`, `query` and
  `get` by what they return.
- **SQLite itself.** A value has one of five storage classes, NULL, INTEGER, REAL, TEXT and BLOB,
  and "Any column in an SQLite version 3 database, except an INTEGER PRIMARY KEY column, may be used
  to store a value of any storage class." There is no boolean, "Boolean values are stored as
  integers 0 (false) and 1 (true)", and no date type. "Foreign key constraints are disabled by
  default (for backwards compatibility)". On a transaction that reads and then writes: "To avoid
  encountering SQLITE_BUSY errors in the middle of a transaction, the application can use BEGIN
  IMMEDIATE instead of just BEGIN to start a transaction." Taken: the five classes as the type
  `Value`, 0 and 1 for `bool`, and the immediate transaction.

## Decisions

| Decision                                       | Why                                                                                       |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------- |
| A `Db` is one connection, not a pool           | SQLite has one writer, and `:memory:`, PRAGMAs and transactions belong to a connection    |
| `Db` is an opaque type                         | A connection is a resource, as `File.Handle` is: no fields to forge, compared by identity |
| A lock inside each `Db`                        | The library's connection is not safe for two goroutines, and Ant stays memory-safe        |
| Rows are read at a type, given first           | The checker knows what `query` returns, and the SQL and its parameters stay together      |
| `exec`, `query`, `get`, `rows`                 | Four results: what changed, all rows, the first row, one row at a time                    |
| No statement type, a cache by SQL text         | Nothing to close, and measured 2.4 times faster on lookups than preparing each time       |
| A parameter with no value is `Err`             | A misspelled name must not store NULL                                                     |
| `transaction` begins immediate                 | A transaction that reads and then writes cannot fail half way with `database is locked`   |
| `transaction` returns `Result[void, Error]`    | A generic result cannot be inferred when the function returns an `Err` early (tried)      |
| `busyTimeout` is 5 s                           | Python, `better-sqlite3` and `rusqlite` chose it. With 0 the first contention is an error |
| Time values are text, in their own string form | As in JSON. SQLite's date functions read it                                               |
| Foreign keys on, double-quoted strings off     | The library builds SQLite so, and Node has the same two defaults                          |
| The journal mode is left alone                 | WAL changes the file for every program that opens it later. One statement turns it on     |
| `ant/sqlite@1`                                 | Built-in packages of `ant` start at 1 (`packages.md` section 12), and 1 never breaks      |

## The package

The path is `ant/sqlite`. A project adds it with `ant add ant/sqlite`, which writes

```json
{ "dependencies": { "ant/sqlite": "ant/sqlite@1" } }
```

and the lock gets the line

```
ant/sqlite 1 builtin
```

The code imports it by that name, `import "ant/sqlite" { Db }`, and a script with no project pins
it, `import "ant/sqlite@1" { Db }`.

### The declaration

```
//! SQLite databases: a file or a database in memory, SQL with parameters, and rows read as records.

// Db is an open connection to one database.
//
// One goroutine uses a connection at a time. A call from another goroutine waits until the call,
// the transaction, or the Db.rows loop that holds the connection ends.
type Db

// Value is what a column holds: SQLite's NULL, INTEGER, REAL, TEXT, and BLOB.
type Value = null | int | float64 | string | Bytes

// Params gives the parameters of a statement their values.
//
// An array gives them in order, for ? and ?2. A map gives them by name, for :name, @name, and
// $name, and so does a record, by its fields. A bool is written as 0 or 1.
type Params = Array[Value | bool] | Map[string, Value | bool] | {}

// Changes is what a call of Db.exec changed: the rows it inserted, updated, or deleted, and the
// rowid of the last row it inserted, 0 when it inserted none.
type Changes = { rows: int, lastId: int }

// Db.open opens the database in the file at path, or a new database in memory when path is
// ":memory:".
//
// A file that does not exist is created, unless create is false or readOnly is true.
//
// busyTimeout is how long a call waits for a lock that another connection holds.
func Db.open(path: string, readOnly: bool = false, create: bool = true, busyTimeout: Time.Duration = 5s): Result[Db, Error]

// Db.close closes the connection. Closing a closed Db is Ok, and every other call on it is an Err.
func Db.close(db: Db): Result[void, Error]

// Db.exec runs the statements of sql, in order, and discards the rows they return.
//
// With params, sql holds one statement.
func Db.exec(db: Db, sql: string, params: Params = [], ctx: Context | null = null): Result[Changes, Error]

// Db.query runs one statement and returns its rows, each read at t.
//
// A record type reads a row by the names of its columns, a Map[string, V] every column by name,
// and an Array[V] every column in order. Any other type reads a row of one column.
//
// It panics on a type with no SQLite form.
func Db.query[T](db: Db, t: Reflect.Type[T], sql: string, params: Params = [], ctx: Context | null = null): Result[Array[T], Error]

// Db.get is Db.query for the first row only: null when the statement returns no row.
func Db.get[T](db: Db, t: Reflect.Type[T], sql: string, params: Params = [], ctx: Context | null = null): Result[T | null, Error]

// Db.rows is Db.query one row at a time: the statement runs as the loop turns, so the rows are
// never all in memory.
//
// A failure is the last element of the sequence.
func Db.rows[T](db: Db, t: Reflect.Type[T], sql: string, params: Params = [], ctx: Context | null = null): Seq[Result[T, Error]]

// Db.transaction calls f inside a transaction, which is committed when f returns Ok and rolled
// back when f returns Err or panics.
//
// Inside f, a transaction on the same Db is a savepoint: its Err undoes only what it did.
func Db.transaction(db: Db, f: func(): Result[void, Error], ctx: Context | null = null): Result[void, Error]
```

### Semantics

**Opening and closing**

- **A path is a file's path,** relative to the working directory as `File`'s paths are. `":memory:"`
  is SQLite's own name for a new database in memory, which belongs to its connection and is gone
  when that closes. An empty path is `Err`, as in `File`. A path is never read as a URI:
  `file:app.db?mode=ro` names a file of that name.
- **`open` fails as `File.open` does.** With `create: false` or `readOnly: true`, a file that is not
  there is `Err` with `open missing.db: no such file or directory` and the kind `Error.NotExist`.
  The kind is `Error.Permission` where the system refuses the file. A file that is not a database
  opens, and the first statement fails with SQLite's `file is not a database`, since SQLite reads
  the file only then.
- **`close` ends the connection** and returns the error of SQLite's close, if any. Closing again is
  `Ok`. Any other call on a closed `Db` is `Err` with `database is closed`. `close` inside a
  transaction or a `rows` loop of the same `Db` is `Err`.
- **A `Db` that is never closed** stays open until the program ends. The file is safe then, as it is
  after a crash. In WAL mode the `-wal` and `-shm` files stay beside the database until a later
  connection closes.
- **What a connection starts with** is what the library builds SQLite with: foreign keys are
  enforced, a double-quoted string is an identifier and never a string literal, and `trusted_schema`
  is off. The journal mode is the file's own, `delete` for a new file. A program that wants WAL runs
  `pragma journal_mode = wal` once, and the file keeps it.

**Statements**

- **`exec` runs every statement of `sql`,** in order, and stops at the first that fails. What ran
  before the failure stays unless a transaction rolls it back: several statements are not a
  transaction. SQL with no statement in it is `Ok` with no changes.
- **`Changes.rows`** counts the rows each statement inserted, updated or deleted, as SQLite's
  `sqlite3_changes` counts them: without what triggers and foreign key actions changed.
  **`Changes.lastId`** is the rowid of the last row the call inserted, and 0 when it inserted none
  or the table has no rowid.
- **`query`, `get` and `rows` take one statement.** More is `Err`:
  `Db.query takes one statement, and the SQL has more`. Any statement that returns rows works, so
  `insert ... returning id` gives the new id through `get`.
- **`get` reads the first row** and runs the statement no further. It cannot tell no row from a NULL
  read at a type that has `null`, as `Map.get` cannot.
- **`rows` runs the statement as the loop turns.** Nothing runs before the loop starts, and each
  turn reads one row. A failure of the SQL, of a parameter or of a row is an `Err` element, and the
  sequence ends after it. A loop that ends early, by `break`, `return` or a panic, ends the
  statement. The loop holds the connection until it ends (Goroutines). Whether it sees a row that
  its own body changes is SQLite's to decide.
- **`"..."` interpolates.** A value written into the SQL with `${}` becomes SQL. Values go in
  through parameters.

**Parameters**

- **An array gives values by number,** in the order SQLite numbers the parameters: each `?` and each
  new name in order of appearance, and `?3` the third. The array has exactly as many values as the
  statement has parameters, or the call is `Err`:
  `the statement has 1 parameter, and the array has 0`. That holds for the default `[]` too, so a
  statement with parameters and none given never runs.
- **A map or a record gives values by name:** `:name`, `@name` and `$name` take the key or the field
  `name`. Every parameter of the statement needs a name and a value, or the call is `Err`:
  `no value for the parameter :name`. Entries the statement does not name are ignored, so a record
  with more fields than the statement uses is fine.
- **Parameters go with one statement.** `exec` with parameters and more than one statement is `Err`.
- **Static and dynamic.** The elements of an array and the values of a map have the type
  `Value | bool`. A record is any record, and each field the statement names is written by the value
  it holds, by the table below, so a field may also be another integer type, a named primitive or a
  time value. In an array such a value is converted first, `int(id)` or `"${at}"`.

**Rows at a type**

A type has a SQLite form or it has none, as it has a JSON form or none. The form of a row:

| The type `T`        | A row is read as                                    |
| ------------------- | --------------------------------------------------- |
| a named record type | a record, each field from the column of its name    |
| `Map[string, V]`    | a map of every column by its name, each read at `V` |
| `Array[V]`          | an array of every column in order, each read at `V` |
| any other type      | its one column, read at `T`                         |

- **A record's fields are matched to the columns before the statement runs.** A field with a default
  may have no column and then takes the default. A field with none needs its column:
  `no column for the field name of User`. A column that no field names is skipped. Names match
  exactly, so a column `created_at` is read by a field `created_at`, or renamed in the SQL with
  `as`.
- **Two columns of one name** are `Err` when a field reads them or the row is a map:
  `two columns are named name`. A join with `select *` gives such columns, and `as` renames them.
- **One column** means exactly one: `want one column for int, got 2`.

The form of a column, and of a value written as a parameter:

| Type                              | Reads                                          | Is written as                               |
| --------------------------------- | ---------------------------------------------- | ------------------------------------------- |
| `null`                            | NULL                                           | NULL                                        |
| `bool`                            | INTEGER 0 and 1                                | INTEGER 0 or 1                              |
| `int` and the other integer types | an INTEGER in the type's range                 | INTEGER. A `uint64` above 2^63 − 1 is `Err` |
| `float64`, `float32`              | REAL, and INTEGER                              | REAL. NaN is NULL, as SQLite stores it      |
| `string`                          | TEXT                                           | TEXT                                        |
| `Bytes`                           | BLOB                                           | BLOB                                        |
| a named primitive type            | what its base reads                            | as its base                                 |
| a time type                       | TEXT in the type's string form                 | TEXT, that string                           |
| a union                           | by the storage class, the member that reads it | as the value it holds                       |

- **Nothing is converted between classes.** TEXT `"42"` read at `int` is `Err`, and so is a REAL at
  an integer type, 2 at `bool`, and 300 at `int8`. The message names the place:
  `row 3, column age: want int, got NULL`. A float type reads an INTEGER because SQLite stores `1.0`
  as 1 in an integer column and `count` and `sum` return integers.
- **A column that may be NULL needs `null` in its type:** `email: string | null`.
- **A union** reads a column by its storage class. `Value` has one member for each class, so it
  reads anything. `float64 | int` reads an INTEGER as `int` and a REAL as `float64`. Two members
  that read one class, as in `int | bool`, give the type no SQLite form.
- **TEXT that is not UTF-8** is read with U+FFFD in place of each bad sequence, as all text from
  outside is (`ant-lang.md` section 11, String).
- **A time value is its string,** as in JSON: `2026-12-09T10:00:00Z` for a `Time.Instant`,
  `2026-12-09` for a `Time.PlainDate`. SQLite's date functions read these. What they write reads
  back at the plain types: `date(at)` at `Time.PlainDate`, and `datetime(at)` or
  `current_timestamp`, which is `2026-12-09 10:00:00` with no zone, at `Time.PlainDateTime` and not
  at `Time.Instant`. An instant's string has as many digits of a second's fraction as it needs, so
  two instants within one second can sort out of order as text.
- **A type with no SQLite form panics,** as a type with no JSON form does:
  `Db.query: User.tags: Array[string] has no SQLite form`. So does a record parameter whose named
  field holds such a value. Records, arrays, maps and functions inside a row have none.
- **A row that does not fit** ends the call with `Err`. What the statement changed before that
  stays, unless a transaction rolls it back.

**Transactions**

- **`transaction(f)`** begins a transaction, calls `f`, and commits when `f` returns `Ok`. When `f`
  returns `Err` it rolls back and returns that `Err`. When `f` panics it rolls back and the panic
  goes on. When the commit fails it rolls back and returns the failure.
- **It begins with `BEGIN IMMEDIATE`** on a connection that can write, which takes the write lock at
  once, waiting up to `busyTimeout`. A connection opened with `readOnly: true` begins with a plain
  `BEGIN`.
- **Nested, it is a savepoint.** `transaction` inside the function of another on the same `Db`
  undoes only its own changes when it fails, and the outer one decides the rest.
- **The function uses the same `db`.** There is no second handle for the transaction. A function
  that ends the transaction itself, with `commit` or `rollback` through `exec`, gets `Err`:
  `the transaction ended inside its function`.

**Goroutines**

- **One at a time.** A `Db` is held by the goroutine that is inside a call, a transaction or a
  `rows` loop on it. Another goroutine's call waits. The goroutine that holds it is not kept out, so
  a statement inside its own transaction or `rows` loop runs at once.
- **So a transaction is whole:** no statement of another goroutine runs between its statements.
- **Waiting can deadlock.** A goroutine that holds a `Db` and waits for another goroutine that needs
  the same `Db` waits until a context ends one of them. Nothing detects it, as with a `Mutex`.
- **Readers side by side** need a connection each, on a database in WAL mode. A connection is cheap
  to open (Costs).
- **Two connections to one file** in one program lock each other as two processes do.

**Waiting and limits**

- **`ctx` ends a call.** A call waits for the connection, then for locks of other connections, then
  runs. A context that is done ends any of the three, and the call returns `Err` with the context's
  reason, `timeout` or `cancelled`. With no `ctx` the run's context holds, so an interrupt ends a
  long query. The context of `transaction` covers the wait to begin, and each call inside takes its
  own.
- **`busyTimeout`** is how long a call waits for a lock that another connection holds, in this
  process or another, before it is `Err` with `database is locked`.
- **Errors of SQLite** are `Err` with the library's message, such as
  `constraint failed: UNIQUE constraint failed: users.id` and
  `SQL logic error: no such table: user`. The messages are SQLite's and change with it. The kind is
  `null`: SQLite's result codes are not in this version (Later).
- **A connection has 256 MiB of memory,** the library's default. A database in memory lives in it:
  in a trial it held 152 MiB of blobs. A database in a file is not bounded by it, since its pages
  are read as needed.
- **When the library panics,** which it does when a connection runs out of memory and when SQLite
  fails inside its sandbox, the call returns `Err` and the `Db` is closed, since its state is not
  known. Version 0.38.2 fails that way on SQL nested about 500 levels deep.

### Examples

Each was run, with the output in the comments.

Parameters three ways, and what `exec` returns:

```ant
import "ant/sqlite" { Db, Value }

type User = { id: int, name: string, email: string | null = null }

func seed(db: Db): Result[void, Error] {
  try db.exec("create table users (id integer primary key, name text not null, email text)")

  // ? takes its values from an array, in order
  let added = try db.exec("insert into users (name, email) values (?, ?)", ["Ada", "ada@example.com"])
  println(added)                                   // Changes{ rows: 1, lastId: 1 }

  // :name takes its value from a map, by key
  try db.exec("insert into users (name) values (:name)", Map{ name: "Linus" })

  // or from a record, by field
  let grace = User{ id: 7, name: "Grace" }
  try db.exec("insert into users (id, name, email) values (:id, :name, :email)", grace)
  Result.ok(void)
}
```

Rows at a type:

```ant
let users = try db.query(type(User), "select * from users order by id")
// [User{ id: 1, name: "Ada", email: "ada@example.com" }, User{ id: 2, name: "Linus", email: null },
//  User{ id: 7, name: "Grace", email: null }]

let names = try db.query(type(string), "select name from users order by name")
// ["Ada", "Grace", "Linus"]

let count = try db.get(type(int), "select count(*) from users")                  // 3
let ada = try db.get(type(User), "select * from users where name = ?", ["Ada"])  // a User, or null

let table = try db.query(type(Map[string, Value]), "select id, name from users where id < 7")
// [Map{ "id": 1, "name": "Ada" }, Map{ "id": 2, "name": "Linus" }]

let pairs = try db.query(type(Array[Value]), "select id, name from users")
// [[1, "Ada"], [2, "Linus"], [7, "Grace"]]

let id = try db.get(type(int), "insert into users (name) values (?) returning id", ["Alan"])   // 8
```

A table too large for memory, one row at a time:

```ant
var total = 0
for row in db.rows(type(User), "select * from users") {
  let user = try row
  total += len(user.name)
}
```

A transaction. Either both updates happen or neither:

```ant
type Account = { id: int, owner: string, balance: int }

func transfer(db: Db, from: int, to: int, amount: int): Result[void, Error] {
  db.transaction({
    let source = try db.get(type(Account), "select * from accounts where id = ?", [from])
    if source == null || source.balance < amount {
      return Result.err(Error{ message: "insufficient funds" })
    }
    try db.exec("update accounts set balance = balance - ? where id = ?", [amount, from])
    try db.exec("update accounts set balance = balance + ? where id = ?", [amount, to])
    Result.ok(void)
  })
}
```

A value leaves a transaction through a variable:

```ant
func add(db: Db, owner: string): Result[int, Error] {
  var id = 0
  try db.transaction({
    let done = try db.exec("insert into accounts (owner, balance) values (?, 100)", [owner])
    id = done.lastId
    Result.ok(void)
  })
  Result.ok(id)
}
```

Time values:

```ant
type Event = { at: Time.Instant, note: string }
type Total = { day: Time.PlainDate, hits: int }

try db.exec("create table events (at text not null, note text not null)")
try db.exec("insert into events values (:at, :note)", Event{ at: Time.now(), note: "deployed" })
try db.exec("insert into events values (?, ?)", ["2026-12-08T09:30:00Z", "tagged"])

let since = try Time.parseInstant("2026-12-09T00:00:00Z")
let recent = try db.query(type(Event), "select * from events where at >= ?", ["${since}"])
// the first of the two, when run on 2026-12-09

let days = try db.query(type(Total), "
  select date(at) as day, count(*) as hits
  from events group by day order by day
")
// [Total{ day: 2026-12-08, hits: 1 }, Total{ day: 2026-12-09, hits: 1 }]
```

A query that may take too long, and readers side by side, each with its own connection:

```ant
let slow = db.get(type(int), slowQuery, ctx: Context.new(timeout: 100ms))
// Err{ error: Error{ message: "timeout", kind: null } }

try db.exec("pragma journal_mode = wal")
let counts = Parallel.map(paths, func(path: string, ctx: Context): Result[int | null, Error] {
  let own = try Db.open("app.db", readOnly: true)
  defer { own.close() }
  own.get(type(int), "select n from hits where path = ?", [path], ctx: ctx)
}, limit: 3)
// [Ok{ value: 1 }, Ok{ value: 2 }, Ok{ value: 3 }]
```

What mistakes look like:

```ant
db.query(type(User), "select id from users")
// Err: no column for the field name of User
db.get(type(int), "select name from users")
// Err: row 1, column name: want int, got TEXT "Ada"
db.exec("insert into users (name) values (:name)", Map{ nmae: "x" })
// Err: no value for the parameter :name
db.exec("insert into users (id, name) values (1, 'again')")
// Err: constraint failed: UNIQUE constraint failed: users.id
Db.open("missing.db", create: false)
// Err: open missing.db: no such file or directory, with the kind Error.NotExist
```

## The mechanism

`packages-2.md` designed built-in packages and `ant/image` built them. One rule has to change. The
declaration file of a built-in package "declares no constant and no opaque type. So everything it
declares is something a module written in Ant could export, and an importer cannot tell which it
is." A connection cannot be a record: it is a Go value that the program must not copy, compare by
content or make up.

- **A built-in package may declare an opaque type,** `type Db`, as a host's declaration file may
  already (`ant-lang.md` section 10). Its values come only from the package's functions. They are
  compared by identity, print as the type's name, `Db`, and `is` cannot test them. A union holds at
  most one type of that row of Kinds, and they have no JSON form. They are a resource, as
  `File.Handle` is.
- **A value carries its type.** A host's opaque value finds its functions by a prelude name. A
  package's type is in no prelude, so the value holds the tag of its type, and `db.exec(...)`
  resolves through it.
- **The Go API** gets a value type for it, `value.Opaque{ Tag, Data }` in the trial, and
  `Runtime.Tag` returns the tag of an opaque type of the package as it returns a record's.
- **The rule that goes** is the promise that a built-in package could be rewritten in Ant. It holds
  for `ant/image` and cannot hold for a database.

In a trial on ant `44b8ccbd` the change was about 15 lines in four files: one check removed from the
loader, the value type, and two places in the interpreter. Every test passes with it except the one
that asserts the removed error.

## Spec changes

- `ant-lang.md` section 10, Declaration files: the declaration file of a built-in package declares
  no constant, and a `type` with no body in it is opaque, as in a host's file. The sentence on what
  a module written in Ant could export goes. Section 4, Kinds: an opaque type of a built-in package
  joins the row of resources. Section 11, Reflect: it has the opaque shape, as a host's has.
- `packages.md` section 12: `ant/sqlite` beside `ant/image` among the packages of `ant`.
- `sqlite.md`, new: the package. The declaration as above, then the semantics, with the two tables
  of forms, as `stdlib.md` describes `Json`. The README lists it.
- The Go API: the opaque value, and `Runtime.Tag` for an opaque type.
- `ant/docs`: a page for the package, every example tested, and a guide page on keeping data in
  SQLite. The notes for agents name the package.

## Implementation

In an order that keeps each step testable:

1. **The spec,** as above.
2. **Opaque types in a built-in package.** The loader accepts them, a value carries its tag, and
   `ant doc`, `ant code` and the language server show `type Db`. Tested with the small package that
   exists only in the tests.
3. **The package,** as the Go package `ant-lang.org/builtin/sqlite`, which exports `Package`.
   `cmd/ant` adds it. It uses the library's own API, `sqlite3.Conn` and `sqlite3.Stmt`, and not its
   `database/sql` driver.
   - **Open** with flags for read-only and create. The library reads a name that starts with `file:`
     as a URI, so such a path gets `./` in front. `Conn.BusyTimeout` sets the wait.
   - **The lock** is a channel of one token, so that a wait can end with a context, and it is
     re-entrant for the goroutine that holds it.
   - **Each call** sets `Conn.SetInterrupt(ctx)` and recovers a panic of the library around the
     library's calls only, never around the program's function.
   - **Statements** are kept by their SQL, 64 of them, and one that is still running in a `rows`
     loop is prepared again. `Conn.Close` needs them closed first.
   - **Forms** of rows are built once for a type and a run, as the forms of `Json` are, through
     `ant-lang.org/internal/types`, which a package in the same Go module may import.
   - **A `Db` that the program drops** is closed by `runtime.AddCleanup`, as Go closes a dropped
     `os.File`: the library frees a connection's memory only in `Close`.
   - **Tests:** every row of the two tables, each message, two connections for the locks, the
     goroutines under the race detector, the contexts, and the three operating systems in CI.
4. **The docs page** and the guide.

Two tests of `cmd/ant` use `ant/sqlite` as the name of a package that `ant` does not have, and take
another name.

## Costs

Measured on 2026-12-09 with ant `44b8ccbd`, Go 1.27.1 and a trial of this package over `go-sqlite3`
v0.38.2, built as a release is (no cgo, `-trimpath`, `-s -w`):

| Target        | `ant` today | With `ant/sqlite` | Added     |
| ------------- | ----------- | ----------------- | --------- |
| darwin/arm64  | 12.5 MiB    | 17.1 MiB          | +4.58 MiB |
| darwin/amd64  | 13.6 MiB    | 18.3 MiB          | +4.75 MiB |
| linux/amd64   | 13.3 MiB    | 18.1 MiB          | +4.75 MiB |
| linux/arm64   | 12.2 MiB    | 16.7 MiB          | +4.50 MiB |
| windows/amd64 | 13.6 MiB    | 18.5 MiB          | +4.82 MiB |
| windows/arm64 | 12.3 MiB    | 16.9 MiB          | +4.58 MiB |

All six targets build. Compressed with gzip, darwin/arm64 goes from 5.0 MiB to 7.1 MiB. `ant/image`
added 0.49 MiB. A Go program that embeds Ant links none of it unless it adds the package.

- **Starting** is unchanged: `ant version` takes 3.5 ms with it and without. A program that does not
  import it peaks at 15.0 MiB of memory, against 14.8 MiB.
- **Building `ant`** from nothing takes 6.6 s against 3.5 s, and the compiler's largest process
  takes 1.55 GiB against 0.28 GiB, for the 170,697 lines of translated SQLite. After the first build
  they are in Go's build cache.
- **Four Go modules** join the three that `ant` links outside Go's standard library:
  `github.com/ncruces/go-sqlite3` (MIT), `github.com/ncruces/go-sqlite3-wasm/v6` (MIT-0, around
  SQLite, which is in the public domain), `github.com/ncruces/julianday` (MIT) and
  `golang.org/x/sys` (BSD-3-Clause).
- **The code:** the trial is 1,060 lines of Go without tests, and the mechanism about 15.
- **A connection** opens in 0.05 ms and takes 0.22 MiB while it is open, measured with 1,000 of
  them, each with one small table. Each reserves 256 MiB of address space, which costs nothing until
  it is used.

The speed, on an Apple M4 Pro, with a database in memory and a table of five columns:

| Step                                   | Ant    | Go, the library's own API | Python 3.11 `sqlite3` |
| -------------------------------------- | ------ | ------------------------- | --------------------- |
| Insert 200,000 rows in one transaction | 230 ms | 100 ms                    | 126 ms                |
| Read them as records, structs, `Row`   | 83 ms  | 37 ms                     | 76 ms                 |
| 200,000 lookups by primary key         | 265 ms | 75 ms                     | 196 ms                |

- With the database in a file, a lookup outside a transaction takes and drops the file's lock each
  time, and 200,000 of them take 885 ms in Ant and 581 ms in Go. A change that is its own
  transaction takes 0.2 to 0.3 ms in both.
- Without the cache of statements the inserts take 433 ms and the lookups 648 ms.
- `rows` reads at the speed of `query`.
- Python's SQLite is the C library, 3.54.0 there. The column for Go is what this library takes by
  itself, and the rest is Ant: its values, and one call into the package for each statement.

What the library is:

- **SQLite as Go.** The library compiles SQLite's C to WebAssembly and translates that to Go with
  `wasm2go`, since v0.33.0 of March 2026. Before that it ran the WebAssembly in `wazero`, with a
  first query that took "about 400ms". Every connection has a sandbox of its own, so "memory usage
  will be higher than alternatives". The file system layer is Go code, "compatible with the standard
  Unix and Windows SQLite VFSes", and by its own words "not as battle tested as the original".
- **Platforms.** The six targets of `ant` are tested in the library's CI with full file locks and
  shared-memory WAL. WAL shared between processes needs Windows 10 1803 or later, and Linux 3.15 for
  the locks.
- **One maintainer, and version 0.** The author has 1,115 of the commits, and the next person five.
  There were 24 releases in the last year, several with breaking changes, and a new SQLite arrives
  within days. `wasm2go` is ten months old. `ant` pins a version and its API names nothing of the
  library, so the library can change behind it (Alternatives).
- **Speed among the Go libraries.** In the benchmarks that the author of `modernc.org/sqlite`
  published on 2026-12-02, on darwin/arm64, a simple insert and query take 1360 and 390 ms with this
  library, 1537 and 275 ms with `modernc`, and 1076 and 486 ms with `mattn`, which is C through cgo.

## Non-goals

- **A query builder, an ORM, migrations.** Ant packages can build them on these seven functions.
- **One interface over several databases,** as `database/sql` is. Each database package has its own
  API, and a common one is a proposal for when there are two.
- **SQLite's C API:** functions written by the program, virtual tables, hooks, incremental blob I/O,
  the backup API, a file system layer of the program's own. A file is copied today with
  `vacuum into` through `exec`.
- **Loadable extensions.** The library's build leaves them out.
- **Encryption** of the file.
- **A pool** of connections. A program that wants readers side by side opens them.

## Later

- **A generic `transaction`,** which returns the value of its function, once a lambda's `return` can
  be checked against a result that is only partly known.
- **SQLite's result codes,** so that a program can tell a broken constraint from a locked database
  without reading the message. `Error.Kind` is a closed union of the prelude, so this needs a design
  of its own.
- **Functions in SQL written in Ant,** `db.function("slug", { ... })`.
- **FTS5 and R\*Tree.** The library keeps them out of its core since v0.35.0, as Go packages of
  their own. What they add is not measured.
- **Columns of JSON:** a field that is a record or an array, stored as JSON text.
- **Names of columns** through annotations (`annotations.md`), for `created_at` and `createdAt`.
- **The limit of a connection's memory** as an option of `open`. In a trial with the library's
  largest limit, 4 GiB, a database in memory held 2.5 GiB, and a connection cost the same to open.
- **A warning from `ant check`** when the SQL of a call is a string with `${}` in it.
- **The wasm build.** The library builds for the browser, where a database in memory works and a
  file has no locks.
- **Type values in the Go API,** so that a host's own package can read rows at a type. This package
  uses the internals of its own Go module.
- **`ant/postgres` and `ant/mysql`,** each with a proposal of its own.

## Alternatives considered

- **`modernc.org/sqlite`,** SQLite's C translated to Go by `ccgo`. On 2026-12-03 it added 3.7 MiB
  where this library added 4.8 MiB, both through `database/sql` (`packages-2.md`). It has more
  users, 10,072 importing modules against 345, and faster scans in its author's benchmarks. But it
  is a `database/sql` driver: under it is only the generated code in the shape of C. Its two modules
  are 24 and 19 MB to download against 0.4 and 1.3 MB, generated for each platform, with a version
  of `libc` to pin. The API of this proposal can move to it without a change for programs.
- **`mattn/go-sqlite3`,** SQLite's C through cgo, and the fastest at inserts in the same benchmarks.
  But `ant` is built with no cgo for six targets, and cgo needs a C toolchain for each.
- **In the prelude,** as a `Db` namespace. No `ant add`. But the prelude has no versions, so the API
  could never be replaced, and every program would see the names.
- **The shape of `database/sql`:** a pool, `Rows` to scan and close, `Tx`. Familiar from Go. But the
  pool is the source of its problems with SQLite (Prior art), and Ant has no pointers to scan into.
- **A record as the handle,** `Db = { id: int }`, with the connections in a table of the runtime. No
  change to the mechanism. But a program can write `Db{ id: 3 }`, two handles with one number are
  equal, and nothing frees a connection whose handle is dropped. A private field would close the
  first gap, and `private-fields.md` is a draft.
- **A statement type,** `db.prepare(sql)` with `run`, `get` and `all`, as Node, Bun and
  `better-sqlite3` have. It is a second type that the program must close. The cache gives the speed
  without it.
- **Rows as maps only,** `Map[string, Value]`. No forms and no type argument. But every program then
  narrows each value by hand, and the checker knows nothing about a row.
- **A generic `transaction`,** `func(): Result[T, Error]`. The value comes back without a variable.
  Tried: a function that returns `Result.err(...)` early does not check, since `T` is still open
  there, and that is the usual shape of a transaction.
- **A `Tx` value** given to the function, as Go has. The program cannot use the wrong handle. But
  every function would exist on two types, and the lock already keeps other goroutines out.
- **A plain `BEGIN`,** SQLite's default and that of most bindings. Readers do not take the write
  lock. But a transaction that reads and then writes can fail with `database is locked` at the
  write, where SQLite may give up at once and not wait at all, and the library's own driver moved to
  immediate in v0.37.0.
- **NULL for a parameter with no value,** as SQLite, Node and Bun do. Shorter calls. But a
  misspelled name stores NULL without a word.
- **`Err` from `get` when there is no row,** as Go's `ErrNoRows`. Then no row and NULL differ. But
  no row is not a failure, and Ant has `T | null` for it.
- **A callback or a cursor for `rows`.** A callback puts the function before the parameters or the
  parameters after the function. A cursor is a second type to close. A `Seq` is read by `for`.
- **WAL for every new file.** Readers and one writer then never wait for each other. But the mode
  stays in the file, adds two files beside it, and does not work on a network file system.

## Open questions

Each has the answer that this text assumes.

1. **The size.** 4.6 MiB is 37% on `ant`, for a package that not every program uses, and
   `packages-2.md` has no way to leave a built-in package out of the binary. Assumed: it is worth
   it, as it was for Python, Node and Bun.
2. **`rows` in the first version.** It is the one function a program can do without, by paging with
   `limit`. It is also the only way to read a table that does not fit in memory. Assumed: in.
3. **The names of columns.** SQL names are `created_at` and Ant's fields are `createdAt`. Matching
   them by rule is a promise that `@1` then keeps. Assumed: exact names and `as`, until annotations.
4. **`current_timestamp` at `Time.Instant`.** SQLite writes `2026-12-09 10:00:00`, which is UTC and
   says no zone, so it reads at `Time.PlainDateTime` only. Many schemas have such a column. Assumed:
   no special case, and the docs show a default that writes an instant.
5. **The limit of memory.** 256 MiB for a connection is the library's default and bounds a database
   in memory. 4 GiB costs nothing more to open on macOS, and is not measured on Linux and Windows.
   Assumed: the default, with the option later.
6. **The name.** `Db` is short and reads well in `db.query`. `Database` is what Node and Bun call
   it. Assumed: `Db`.
7. **The wasm build.** `packages.md` gives it no built-in package. The online editor and the
   playground could run a database in memory. Assumed: none.

## Sources

Read on 2026-12-09, with the sentences in quotation marks taken from them:

- The library, at v0.38.2: <https://github.com/ncruces/go-sqlite3>,
  <https://github.com/ncruces/go-sqlite3/wiki/Support-matrix>,
  <https://github.com/ncruces/go-sqlite3/blob/v0.38.2/vfs/README.md>,
  <https://github.com/ncruces/go-sqlite3/discussions/361>,
  <https://github.com/ncruces/go-sqlite3/discussions/32>,
  <https://github.com/ncruces/go-sqlite3/issues/456>, <https://github.com/ncruces/go-sqlite3-wasm>,
  <https://github.com/ncruces/wasm2go>
- Benchmarks of the Go libraries: <https://gitlab.com/cznic/sqlite-bench>,
  <https://github.com/cvilsmeier/go-sqlite-bench>
- Go: <https://pkg.go.dev/database/sql>, <https://github.com/mattn/go-sqlite3>,
  <https://pkg.go.dev/zombiezen.com/go/sqlite>,
  <https://pkg.go.dev/zombiezen.com/go/sqlite/sqlitex>,
  <https://gitlab.com/cznic/sqlite/-/blob/v1.64.0/doc.go>
- Python: <https://docs.python.org/3/library/sqlite3.html>,
  <https://docs.python.org/3/whatsnew/2.5.html>
- Node, Bun, Deno and `better-sqlite3`: <https://nodejs.org/api/sqlite.html>,
  <https://bun.com/docs/runtime/sqlite>, <https://docs.deno.com/api/node/sqlite/>,
  <https://github.com/WiseLibs/better-sqlite3/blob/master/docs/api.md>
- Rust's `rusqlite` 0.43.0: <https://docs.rs/rusqlite/latest/rusqlite/>
- Tcl, PHP and Racket: <https://sqlite.org/tclsqlite.html>,
  <https://www.tcl-lang.org/software/tcltk/8.6.html>,
  <https://www.php.net/manual/en/book.sqlite3.php>, <https://docs.racket-lang.org/db/>
- SQLite: <https://sqlite.org/whentouse.html>, <https://sqlite.org/datatype3.html>,
  <https://sqlite.org/foreignkeys.html>, <https://sqlite.org/lang_transaction.html>,
  <https://sqlite.org/rescode.html#busy>, <https://sqlite.org/c3ref/busy_handler.html>,
  <https://sqlite.org/c3ref/changes.html>, <https://sqlite.org/wal.html>,
  <https://sqlite.org/inmemorydb.html>

Measured for this proposal, with a trial of the package on ant `44b8ccbd`: the sizes and times under
Costs, every example and every message in this text, the 152 MiB and the 2.5 GiB that a database in
memory held, and the failure on deeply nested SQL. The counts of commits, releases and importing
modules, and the 170,697 lines, are from the pages above.
