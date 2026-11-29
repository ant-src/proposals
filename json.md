# Proposal: typed JSON

2026-11-28 · draft

## Summary

Two functions in `Json` read and write JSON by a type the program names, and one type keeps a part
of the text for later. `Json.parse` stays, as the short spelling of `Json.decode` at `Json.Value`.

```
type Raw = string   // a JSON value kept as its text

Json.decode[T](text: string, t: Reflect.Type[T], rejectUnknown: bool = false): Result[T, Error]
Json.encode[T](t: Reflect.Type[T], value: T, indent: string = ""): string
```

`Json.decode` reads text straight into records, arrays, maps, sets, named primitives, time values
and unions: it builds each record as a literal would, with its tag and its defaults, and says where
the text does not fit. `Json.encode` writes a value as its type describes it, so that `Json.decode`
reads it back. `Json.stringify` stays, for a value whose type the program does not name.

```ant
type Debug = {}
type Info = {}
type Level = Debug | Info

type Server = { host: string, port: int = 8080, tags: Array[string] = [] }
type Config = { name: string, level: Level = Info{}, servers: Array[Server] }

let text = `{
  "name": "prod",
  "level": "Debug",
  "servers": [{"host": "a.example"}, {"host": "b.example", "port": 9000}]
}`

let config = try Json.decode(text, type(Config), rejectUnknown: true)
println(config.servers[0])        // Server{ host: "a.example", port: 8080, tags: [] }
println(config.level is Debug)    // true

Json.decode(`{"name": "prod", "servers": [{"host": "a", "port": "9000"}]}`, type(Config))
// Err: $.servers[0].port: want int, got "9000" at line 1, column 52
Json.decode(`{"name": "prod", "servers": [{"host": "a", "prot": 9}]}`, type(Config), rejectUnknown: true)
// Err: $.servers[0].prot: unknown field of Server at line 1, column 44
```

Nothing in the language changes: no syntax and no checker rule. The library gains `Json.Raw`, a
named primitive over `string`.

## Motivation

`stdlib.md` says what a program does today: "A decoder into records is a function per type", or a
walk of the type with `Reflect`. Both work, and both stop short.

- **A function per type** is ten lines for a record of two fields, `decodeServer` in
  `docs/guide/runtime-types.md`, and it changes with every field.
- **A walk over `Reflect`** is about forty lines that each program copies from that guide, and then
  owns: its union rule, its error wording, its missing cases. Two Ant programs that exchange JSON
  agree on the form of a union only if they copied the same decoder.
- **It is slow in Ant.** On a 1 MB config and 10 MB of records (measured 2026-11-04), the walk over
  `Reflect` took 114 ms and 1171 ms, where hand-written decoders took 29 ms and 320 ms and
  `Json.parse` itself 9 ms and 98 ms. Encoding was 92 ms and 999 ms against 5 ms and 75 ms for
  `Json.stringify`. The cost is one `Reflect.Value` box per node, a shape per type reached and the
  `Json.Value` tree in between, and a decoder inside the runtime needs none of them.
- **Integers above 2^53 are lost before a library sees them.** `Json.parse` reads every number as a
  `float64`, so `9007199254740993` arrives as `9007199254740992.0`, and no code over the tree can
  recover the digit. A 64-bit id needs a decoder that reads the text knowing the field is an `int`.
- **`Json.stringify` loses which record a value is.** It writes a record without its tag, so both
  members of `Level` above come out as `{}`: `Json.stringify(config)` has `"level":{}`, and
  `Error{ message: "x", kind: Error.NotExist{} }` has `"kind":{}`. No decoder can read that back. An
  enumeration is how Ant writes a field such as `level` (section 4, Tagged unions), so an ordinary
  config type runs into it.

The first four call for a decoder in the library. The last calls for an encoder that knows the type
of each slot, which a function of the value alone cannot know.

## Prior art

- **Go `encoding/json`.** `json.Unmarshal` walks the Go type by reflection, and it is the only
  reader: a tree is what it gives at the type `any`. A member that names no field is ignored unless
  the decoder is told to refuse it (`DisallowUnknownFields`, or `RejectUnknownMembers` in v2, where
  the parameter's name comes from). An integer field refuses `1.0`. A missing member leaves the zero
  value. `json.Marshal` writes from the value, as `Json.stringify` does. Go has no sum types, so a
  part whose type depends on another member is kept as a `json.RawMessage` and decoded in a second
  step. A type takes over its own form with the methods `MarshalJSON` and `UnmarshalJSON`, which is
  how `RawMessage` itself is written. One operation reads a tree and a type alike; the tokens are
  read apart from it, by `Decoder.Token`, and in v2 by the package `jsontext`. This proposal takes
  the reflective walk, one operation for trees and types, the default for unknown members, the
  integer rule and the raw member. It leaves out the two methods (Alternatives).
- **Rust serde.** An enum is externally tagged by default: `{"Circle":{"radius":2.0}}`, and a
  variant with no data is `"Empty"`. Internal, adjacent and untagged forms are attributes, and
  untagged takes the first variant that deserializes. Swift's synthesized `Codable` writes a case
  with associated values in the same shape, and a case without them as `{"empty":{}}`. This proposal
  takes serde's default form, the string for a variant with no data included.
- **kotlinx.serialization.** A discriminator member inside the object, `"type"`, whose value is the
  class's serial name: the fully qualified class name, unless `@SerialName("owned")` gives another.
  A sealed class knows its subclasses. For an open one, each subclass is registered in a
  `SerializersModule`, and a library exposes its module for a program to merge with its own. Two
  classes with one name in a hierarchy throw when a value is written or read. Ant needs no registry,
  since a union lists its members, and has no qualified name to fall back on (Tagged unions).
- **System.Text.Json.** The same shape, with `"$type"`. See Alternatives.
- **pydantic.** The type is the schema, as here. A field `x: int | None` with no default is
  required, as here. Its lax mode converts `"80"` to `80`; this proposal converts nothing.
- **Zod.** The schema is a value, which Ant cannot take a type from. `z.union` tries the members in
  order, `z.discriminatedUnion` reads a named member first, and unknown keys are dropped unless the
  schema is `.strict()`.
- **TypeScript.** `JSON.parse(text) as Config` checks nothing, and every number is a double.

## The design

### The functions

`Json.decode(text, t)` reads one JSON text. What `stdlib.md` says of `Json.parse` today it says of
`Json.decode`: RFC 8259 with white space around the value and nothing else, the nesting limit, an
object that repeats a name refused, an unpaired surrogate refused, and each message for malformed
text as it is worded now. Two things change, for both: a repeated name is reported before its value
is read (Errors), and a number too large for its type is a fault of the type, with a path (Numbers).
It returns `Ok` of a new value of type `T`, or `Err` at the first fault it meets (Errors).

`Json.parse(text)` stays, and is `Json.decode(text, type(Json.Value))`: `Json.Value` is a union like
any other and is read by the rules for one (Unions). Go has it the same way, `Unmarshal` into `any`.
One reader serves both, and `Json.parse` is the short spelling for a REPL, or for a document whose
shape the program does not know yet.

`Json.encode(t, value)` returns the text of `value` as `t` describes it. The type comes first, since
a call solves its type parameters left to right (section 4, Types as values), so
`Json.encode(type(Array[Shape]), [])` checks. `indent` is `Json.stringify`'s.

Both take the type as a value, so a generic function passes its own along:

```ant
type Page[T] = { items: Array[T], next: string | null = null }
type User = { id: int, login: string }

func items[T](body: string, t: Reflect.Type[T]): Result[Array[T], Error] {
  Json.decode(body, Reflect.arrayOf(t))
}

let page = try Json.decode(body, type(Page[User]))
```

### What has a JSON form

| Type                                                            | JSON                                                   |
| --------------------------------------------------------------- | ------------------------------------------------------ |
| `null`                                                          | `null`                                                 |
| `bool`                                                          | `true`, `false`                                        |
| a number type                                                   | a number (Numbers)                                     |
| `string`                                                        | a string                                               |
| a named primitive type                                          | as its base, without the tag                           |
| `Array[T]`, `Set[T]`                                            | an array                                               |
| `Map[K, V]`, where `K` is `string` or a named primitive over it | an object, its entries in order                        |
| a named record type                                             | an object of its fields in declaration order (Records) |
| a time type                                                     | the string `stdlib.md` gives it (Time, Text)           |
| `Regex.Pattern`                                                 | its rendering as a string, `"/a+/i"`                   |
| `Json.Raw`                                                      | the value its text holds (Two steps)                   |
| a union                                                         | the form of the member (Unions)                        |

Every row but the last two is what `Json.stringify` writes today, and `Json.decode` is its inverse:

- A named primitive is read as its base and given its tag: `"u-1"` at a `UserId` is `UserId("u-1")`.
- A set collapses members that repeat, as `Set.of` does.
- A time type is read by its `parse` function (`Time.parseInstant`, `Time.parsePlainDate`, and so
  on, and `Time.zone` for a `Zone`), so a `Duration` takes `"PT30S"` and `"30s"` both.
- A `Regex.Pattern` is read from its rendering, which is a literal that reads back to it (section
  11, Regex).
- Nothing is converted on the way: `"80"` is not an `int`, `80` is not a `string`, and `null` fits
  only a type that has `null` as a member.

No other type has a JSON form: `Bytes`, `Html`, `void`, a function type, an anonymous record type,
the sync, random and resource types, the four types of `Reflect`, and an opaque type of a host. A
type expression already cannot reach an interface (section 4, Types as values). An anonymous record
type is out because no value is ever made at one (section 11, Reflect, Builders), and `Bytes`
because `Json.stringify` refuses it (open question 3).

### Records

An object is read into a record type as a record literal with the same entries would be checked.

- A member that names a field is read at the field's type. Names match exactly, case included.
- A field the object leaves out takes its default, evaluated as a literal evaluates it: afresh for
  each record, in the scope of its declaration (section 4, Field defaults). A field with no default
  must be there, and its absence is `Err`: `$.servers[0]: missing field host`.
- When the object ends, the decoder first checks that every field with no default is there, and only
  then evaluates the defaults of the fields left out, in declaration order, as `Reflect.makeRecord`
  does. A record with a field missing is `Err` before any of its defaults runs, and the field
  reported is the first missing one in declaration order.
- A default is code of the program. It may give a value the program shares, as
  `tags: Array[string] = shared` does in a literal. One that panics leaves the call as a panic. And
  one that has run is not undone when a later part of the text fails, so an `Err` does not mean that
  no default ran.
- A missing member and `null` are different things, as a missing entry and `null` are in a literal.
  `nick: string | null` must be given, as `null` or a string. `nick: string | null = null` may be
  left out. `port: int = 8080` may be left out, and `"port": null` is `Err`, since `null` is not an
  `int`.
- A member that names no field is skipped, so a server may add a field without breaking its clients.
  Its value is still read as JSON: malformed text, a repeated name, an unpaired surrogate or nesting
  too deep inside it is `Err` all the same, so which texts are JSON never depends on the type. A
  number there is checked for its form only, since no type gives it a range:
  `{"method": "x", "unused": 1e400}` reads at `type Head = { method: string }`, as it does in Go.
  With `rejectUnknown: true` the member is `Err`, in every record the call reads:
  `$.servres: unknown field of Config`. That is the literal's own rule, and the one for a file a
  person edits, where `"prot": 9000` would otherwise leave `port` at its default and say nothing.

A record is written as `Json.stringify` writes it: every field, in declaration order. No field is
left out for being `null` or equal to its default.

A field has the name the JSON has. `created_at` is an identifier, and so is a keyword such as
`type`, so `type Event = { type: string, created_at: Time.Instant }` reads
`{"type": "push", "created_at": "2026-11-28T09:00:00Z"}`. An object whose names are data, or are not
identifiers (`content-type`, `$ref`), is a `Map`.

### Numbers

A JSON number is read into a number type as Go's `encoding/json` reads it.

- A float type takes any number, rounded to the nearest value the type has. One that rounds past the
  type's largest value is `Err`: `1e400` at a `float64`, `1e39` at a `float32`. The rounding comes
  first, so `1.7976931348623158e308` is the largest `float64` and `1.7976931348623159e308` is `Err`.
  A number too small for the type is `0.0` or the nearest value it has. A `float32` is rounded once,
  from the decimal text, as Go's `ParseFloat(s, 32)` rounds it. Read through a `float64` it is
  rounded twice, and `1.0000000596046447753906250000000000000000001` comes out as `1.0` where the
  nearest `float32` is `1.0000001`.
- An integer type takes a number written as an integer, with no fraction and no exponent, in the
  type's range. The digits are the value, so every `int64` and `uint64` reads back exactly:
  `Json.decode("9007199254740993", type(int))` is `Ok` of `9007199254740993`. A number written any
  other way is `Err` at an integer type, whatever its value: `1.0`, `1e3` and `80.5` alike, as
  `$.port: want int, got 1.0`. An unsigned type takes no sign, so `-0` is `Err` at a `uint`, as in
  Go; at an `int` it is `0`.

JSON has one kind of number, and `5.0` is as much an integer there as `5`: JSON Schema takes both as
one. Refusing it is Ant's policy, not JSON's. Go's decoder draws the same line, and so does Ant's
own writer, which writes an `int` as `1` and a float as `1.0`. The rule follows the spelling of the
token in one direction only: `1` reads at an `int` and at a `float64`, and `1.0` only at the
`float64`. Ant source draws a stricter line, where `1` is never a float (section 2, Literals). The
cost falls on a writer that spells an integer `5.0` or `5e0`, as Python does for a float: its text
is refused at an `int` field, and the program declares the field a float.

Numbers are written as `Json.stringify` writes them: an `int` in full, a float with `.0` when
integral. A reader in JavaScript rounds an integer above 2^53, so a program that writes for one
keeps a 64-bit id in a `string` field.

### Unions

A union is read by what the JSON value is. Each member reads one of the six kinds of JSON value:

| Kind    | Members that read it                                              |
| ------- | ----------------------------------------------------------------- |
| `null`  | `null`                                                            |
| boolean | `bool`, a named primitive over it                                 |
| number  | a number type, a named primitive over one                         |
| string  | `string`, a named primitive over it, a time type, `Regex.Pattern` |
| array   | `Array`, `Set`                                                    |
| object  | `Map`, a record type                                              |

`Json.Raw` reads every kind, `null` too, so it shares a union with no other member:
`Json.Raw | null` has no JSON form, since a kept `null` and the member `null` are the same text. A
raw member that may be left out takes a default instead, `data: Json.Raw = Json.Raw("null")`.

A union with at most one member for each kind needs nothing more. `string | null`, `int | string`,
`Array[string] | string` and `Config | null` are read by kind and written with no mark. `Json.Value`
is such a union, one member per kind, so a slot of that type takes any JSON as the tree.

Two members that read one kind cannot be told apart, since both are written alike:
`UserId | string`, `int | float64`, `Time.Instant | Time.PlainDate`, `Array[int] | Set[int]`,
`Config | Map[string, int]`. Such a union has no JSON form (see No JSON form). The rule cannot be
"the first member that fits": a union's members are a set, and `int | null` and `null | int` are one
type (section 4, Types as values). Two record types are the one exception, and together they read
two kinds, objects and strings (Tagged unions).

### Tagged unions

Records are the exception. A named primitive has a name too, but it is written as its base
everywhere, as a map key included, and a reader in another language sees a plain number or string; a
tag around it only in some unions would be a third form for one value, and `Meters | Feet` over
`float64` has no JSON form instead. A record already stands for an object, and an enumeration has no
form but its names. In a union with two or more record members the tag alone tells them apart
(section 4, Tagged unions), so the JSON form of each carries it:

- a member with fields is an object of one member, whose name is the record's and whose value is the
  record as an object: `{"Circle":{"radius":2.0}}`;
- a member with no fields is its name as a string: `"Empty"`.

```ant
type Circle = { radius: float64 }
type Rect = { width: float64, height: float64 }
type Empty = {}
type Shape = Circle | Rect | Empty

Json.encode(type(Array[Shape]), [Circle{ radius: 2.0 }, Empty{}])
// [{"Circle":{"radius":2.0}},"Empty"]
Json.encode(type(Circle), Circle{ radius: 2.0 })      // {"radius":2.0}
Json.stringify(Circle{ radius: 2.0 })                 // {"radius":2.0}

Json.decode(`{"Rect": {"width": 1, "height": 2}}`, type(Shape))
// Ok{ value: Rect{ width: 1.0, height: 2.0 } }
Json.decode(`{"Square": {"side": 1}}`, type(Shape))
// Err: $: Shape has no member named "Square" at line 1, column 2
```

The form mirrors the literal: `Circle{ radius: 2.0 }` is the name and then the fields. It follows
from the slot's type and not from the value, so the same `Circle` is `{"radius":2.0}` in a field of
type `Circle` or `Circle | null`, and `{"Circle":{"radius":2.0}}` in a field of type `Shape`.

- **The name** is the declaration's, as `String.from` of its `Reflect.Decl` gives it (section 11,
  Reflect, Names): the name written after `type`, with its owner for a prelude type. `Ok[int]` is
  `"Ok"` and `Error.NotExist` is `"Error.NotExist"`. Type arguments are not in the name and need not
  be, since two instances of one record never share a union: `Box[int] | Box[string]` is a compile
  error (section 4, Unions).
- **Imported members** are written the same. A union lists its members, so they may come from any
  module, and nothing is registered. A `Circle` imported as `Shapes.Circle`, or under another name
  with `{ Circle: Round }`, is still `"Circle"`. The module is not in the name, since a module is
  known only by its file path (section 10), so moving a type to another file changes no text.
- **One name twice.** Two members with one name, `A.Circle | B.Circle` from two modules, have no
  JSON form. The clash is within one union only: `type Scene = { left: A.Circle, right: B.Circle }`
  is fine, since each field's type says which record to build, and two unions may each have a
  `"Circle"`. A program that can rename neither wraps one in a record of its own,
  `type OtherCircle = { circle: B.Circle }`, and `A.Circle | OtherCircle` writes it one level
  deeper, as `{"OtherCircle":{"circle":{"radius":2.0}}}`. That serves a format the program chooses.
  It cannot give a format that is already fixed, such as `{"OtherCircle":{"radius":2.0}}` (open
  question 5).
- **Enumerations** fall out: `Level` is `"Debug"` or `"Info"`. The name is matched exactly. A
  document that spells it `"debug"` is read into a `string` or a named primitive over one.
- **Reading** takes one more spelling than writing gives, as it does for a `Duration`. The name
  alone is the member with nothing given, so it reads any member that a literal could build with no
  entries, one whose fields all have defaults: with `type Retry = { times: int = 3 }`, `"Retry"` is
  `Retry{}`. And the object form reads a member with no fields, `{"Empty":{}}`. The object has
  exactly one member, and `rejectUnknown` does not bear on that: two members, none, or a name the
  union does not have are `Err`.
- **Beside them.** A union of two or more records reads objects and strings, whichever of its
  members have fields. So it holds no `Map` and no other member that reads a string, and a member
  that gains or loses a field never takes the union's JSON form away. `Shape | null` and
  `Shape | Array[Shape]` are fine.
- **Unions flatten**, so with `type Label = { text: string }`, `Shape | Label` is one union of four
  records, and `Shape | null` is tagged as `Shape` is.

`Result` and `Error` need nothing of their own, where both type arguments have a JSON form.
`Result[void, Error]` has none, since `Ok[void]` reaches `void`, and that holds for an `Err` value
too, since the type alone decides (No JSON form).

```ant
let error = Error{ message: "no such file", kind: Error.NotExist{} }
Json.encode(type(Result[int, Error]), Result.err(error))
// {"Err":{"error":{"message":"no such file","kind":"Error.NotExist"}}}
```

### Changing a type

The tag makes the shape of a union part of the format, in three ways.

- **Renaming a member type** changes the text, as renaming a field does.
- **A second record** changes the form of the first: `Circle | null` is written bare and
  `Circle | Rect | null` tagged. Text written before the change does not read after it. A slot that
  may grow a second record is better declared with both from the start.
- **A second record can take the form away.** `Circle | string` reads objects and strings, one
  member each. `Circle | Rect | string` has no JSON form, since two records read strings too (Beside
  them), and every call at that type panics, for values that were fine before as well.
- **A first field** on a member that had none changes what is written, from `"Start"` to
  `{"Start":{"urgent":false}}`. When the field has a default, both sides still read each other. The
  new program reads the old text, since the name alone is the member with nothing given. The old
  program reads the new text unless it rejects unknown members, since the object form reads its
  empty `Start` and the member `urgent` is skipped. That is what adding a field with a default does
  to any record.

### Two steps

JSON from elsewhere marks its variants its own way, often with a member such as `"type": "push"`
beside the fields it selects. `Json.decode` does not guess at that. The program reads the part that
decides first, and the rest once it knows the type.

**Read the text twice**: once into a record of the members that decide, the others skipped, and once
into the full type. Both readings are of the text, so nothing is lost.

```ant
type Head = { method: string }
type Call[P] = { id: int | null = null, method: string, params: P }
type Rename = { path: string, to: string }

func handle(line: string): Result[void, Error] {
  let head = try Json.decode(line, type(Head))
  if head.method == "rename" {
    let call = try Json.decode(line, type(Call[Rename]))
    try File.rename(call.params.path, call.params.to)
  }
  Result.ok(void)
}
```

**One record for every variant.** When each element of an array has a type of its own, no one type
serves a second reading of the whole. A record with the fields of all the variants, each with a
default, reads every element, and the member that decides says which fields count:

```ant
type Event = { type: string, branch: string | null = null, forkee: string | null = null }

let events = try Json.decode(body, type(Array[Event]))
```

The same goes one level down. An object `data` whose fields depend on `type` is a record of the
fields of every variant, and each is read at its own type, so a 64-bit `id` is exact:

```ant
type Data = {
  branch: string | null = null,
  commits: int | null = null,
  forkee: string | null = null,
  id: int | null = null,
}
type Event = { type: string, data: Data }
```

The type then no longer says that a push has a `branch`, so the program checks that itself as it
builds its own `Push` from the record. And every field is read in every element: a `forkee` of the
wrong type is `Err` in a push too.

That stops where two variants give one name two types that read one kind of JSON, and no one type
holds both:

```json
[
  { "type": "counter", "data": { "value": 9007199254740993 } },
  { "type": "ratio", "data": { "value": 0.5 } }
]
```

`value: int` refuses the ratio, `value: float64` rounds the counter, `int | float64` has no JSON
form, and a `Json.Value` rounds the counter before the program sees it. Writing a tree back to text
and reading that at a type is no way around it, though it is in Go: the tree holds `1.0` for `1`,
`Json.stringify` writes it so, and an integer field refuses it.

**Keep the part as text.** A slot of type `Json.Raw` is not read into a value. The decoder checks
that it is JSON, as it checks a member it skips, and keeps its text from its first character to its
last, white space and number spellings as written. The program reads it at its own type once another
member has said which:

```ant
type Event = { type: string, data: Json.Raw }
type Counter = { value: int }
type Ratio = { value: float64 }

func show(body: string): Result[void, Error] {
  for event in try Json.decode(body, type(Array[Event])) {
    if event.type == "counter" {
      let counter = try Json.decode(string(event.data), type(Counter))
      println(counter.value)               // 9007199254740993
    } else if event.type == "ratio" {
      let ratio = try Json.decode(string(event.data), type(Ratio))
      println(ratio.value)                 // 0.5
    }
  }
  Result.ok(void)
}
```

`Array[Json.Raw]` keeps every element of an array for the same purpose. A fault in the kept text is
reported by the second call, with a path that starts again at `$`.

`Json.Raw` is a named primitive over `string`, as Go's `RawMessage` is a named `[]byte`:
`Json.Raw("[1, 2]")` makes one and `string(raw)` gives the text back. `Json.encode` and
`Json.stringify` both write it as its tokens, as spelled, with only the white space between them
following `indent`, as Go compacts and indents a `RawMessage`. Both panic on a `Json.Raw` whose text
is not one JSON value by the rules `Json.decode` reads, as on a `NaN`: the fault is in the program,
which made the value.

### Errors

Where the text is malformed, the `Err` has the message `Json.parse` has for it today. Where it does
not fit the type, the `Err` has the path of the value, what the type wants, what the text has, and
the line and column where it was found, as a malformed text has them. For a file a person edits, the
line is what the reader looks for. The position is where the value starts, the name for an unknown
field or a repeated name, and the object for a missing field. The list below leaves the position
out:

```
$.servers[1].port: want int, got "9000"
$.servers[1].port: want int, got 80.5
$.ratio: want float64, got 1e400
$.servers[1]: missing field host
$.servers[1].tags: want Array[string], got an object
$.level: Level has no member named "debug"
$.created: want Time.Instant, got "yesterday"
$.limits["max-size"]: want int, got null
$.shape: want Shape, got an empty object
$.shape: want Shape, got an object of more than one member
$.shape: missing field radius
```

The last three are a tagged union's: an object with no member, one with two, and the name `"Circle"`
alone where `Circle` has a field with no default.

The path starts at `$`, a field or a key that is an identifier follows a `.`, any other key is in
brackets as a JSON string, and an array index is in brackets. The name of a tagged member is a
member of the text like any other, so it is in the path: `$.shape.Circle.radius`. The type renders
as `String.from` renders it, an alias by its name. A scalar is shown as its JSON text, and an array
or an object by the word. `kind` is `null`.

The decoder reads the text once and stops at the first fault it meets, in the order of the text,
whether the text is malformed there or does not fit the type. A field left out is reported when its
object ends. So `{"port": "x", "other": }` at a record with `port: int` is `Err` for `$.port`, and
the malformed member after it is never reached.

A repeated name is a fault at the name, and so is an unknown field under `rejectUnknown`: each is
reported before the member's value is read. `Json.parse` today reports a repeated name after the
value, so for `{"a": 1, "a": x}` it reports the malformed `x`. Under this proposal it reports the
repeated name, as `Json.decode` does at every type.

### No JSON form

Whether a type has a JSON form depends on the type alone: every type it reaches has a row in the
table, and every union follows the two sections above. `Json.decode` and `Json.encode` panic on a
type that has none, before reading anything, with a message that names the type and the reason:

```
Json.decode: Upload.data: Bytes has no JSON form
Json.decode: UserId | string: UserId and string are both read from a JSON string
Json.encode: Shape | Map[string, int]: Circle and Map[string, int] are both read from a JSON object
Json.decode: Map[int, string] has no JSON form: a JSON name is a string, and int is not
Json.decode: { x: int } has no JSON form: an anonymous record type has none
Json.decode: Scene.shape: two members are named Circle, declared at a.ant:3 and b.ant:7
Json.decode: Json.Raw | null: Json.Raw reads every kind of JSON value, null included
```

The fifth is `A.Circle | B.Circle`. That union renders as `Circle | Circle`, which tells the reader
nothing, so the message names the field that holds it and the file and line of each declaration: two
blocks of one file may each declare a `Circle` (section 4, Type declarations).

A panic and not an `Err`, because the fault is in the program and no input changes it: the call
panics every time it is reached with that type, so any test that reaches it finds it. `ant check`
does not report it, since the type may arrive through a `Reflect.Type[T]` parameter. An
implementation works a type out once and keeps the result. A type that names itself is worked out
like any other: `type Node = { value: string, next: Node | null = null }` has a JSON form.

A value can be at fault too. `Json.encode` panics where `Json.stringify` does: on `NaN` or an
infinity, and on a value that contains itself. Under `ant run`, it trusts that `value` belongs to
`t`, as `Reflect.valueOf` does (section 11, Reflect, Unchecked runs).

### The round trip

For a type `t` with a JSON form and a value `v` that `Json.encode` writes,
`Json.decode(Json.encode(t, v), t)` is `Ok` of a value `==` to `v`, with three exceptions.

- **Depth.** `Json.encode` has no nesting limit, as `Json.stringify` has none, and `Json.decode`
  reads 10000 levels, or 1000 on WebAssembly. A list of 20000 linked records is written and then
  refused. A tagged member counts two levels, its own object and the one that names it.
- **A `Duration`** reads back with its fraction spread, equal under `Time.compareDuration` and not
  under `==`, as `stdlib.md` already says of its text. That holds wherever a duration is, and it can
  merge the members of a set: `Time.duration(milliseconds: 1500)` and
  `Time.duration(seconds: 1, milliseconds: 500)` are two members of a `Set[Time.Duration]`, both are
  written `"PT1.5S"`, and the set reads back with one.
- **A `Json.Raw`** reads back with the white space the writer gave its tokens, so one whose text had
  white space inside is not `==` to what was written.

Identity is not kept either, though `==` does not see it: two fields that held one array read back
as two equal arrays.

### `Json.stringify` stays

For a `t` with a JSON form, `Json.encode(t, v)` and `Json.stringify(v)` give the same text unless
`t` reaches a union of two or more records. `Json.stringify` stays all the same, because it is not
`Json.encode` at some type, as `Json.parse` is `Json.decode` at one. It writes a value with no type
named, and `Json.encode` cannot:

- a value built on the spot: `Json.stringify(Map{ "count": 3 })`. That map is no `Json.Value`
  either, whose numbers are `float64`;
- a value in a generic function, `func dump[T](value: T)`, which has no `type(T)` to write (section
  4, Types as values);
- a value held at an anonymous record type, which has no JSON form here;
- any value in a script that declares no types.

It is Go's `json.Marshal`, which works from the value too. `Json.encode` is the one to use when
`Json.decode` will read the text. `Json.stringify` is shorter and works without a type, so a program
will reach for it, and its text stops reading back the first time a union of records appears. The
`lib/Json` pages say so at the top, not in a footnote.

## Fit with other proposals

- **Field annotations** (`annotations.md`). Renaming one field, leaving one out, and a constraint
  such as "at least 13" belong to a field, and this proposal has no place to write them. A
  validation library there still walks `Reflect` itself; whether `Json.decode` should one day read a
  `Json.Key` annotation is a question for that proposal.
- **Private fields** (`private-fields.md`) recommends that a type-directed codec leave private
  fields out when writing and to their defaults when reading. `Json.encode` and `Json.decode` are
  such a codec and would follow that rule when it lands; until then every field is read and written.
  Three things here would then need a decision there. The round trip holds only up to private
  fields, which `==` still compares. "A member with no fields" has to mean no fields that are
  written, or a private field would turn `"Start"` into `{"Start":{}}`. And a field left out is left
  out of the check for a JSON form too, or a private field of a function type would take the form
  away from the whole type.

## Alternatives

- **Leave it to libraries over `Reflect`.** The status quo. Motivation has what it costs: a copy per
  program, a walk nearly four times as slow as a hand-written decoder, and no exact integers.
- **Removing `Json.parse`**, since `Json.decode(text, type(Json.Value))` does its job. The draft
  before this one. One function for one job, and the short one is the one that gives up the types.
  But a REPL, or a look at a response whose shape the program does not know yet, has no record to
  name, and the removal would change 41 pages of `docs`, the home page of the site and the spec's
  examples for no gain in what a program can do.
- **A tree decoder**, `Json.decodeValue(tree, t)`, from a `Json.Value` to a type. In the first
  drafts, for a part kept as a tree until another part says what it is. It needs rules nothing else
  here needs. A tree holds `5.0` for `5`, so an integer type would take a number by its value there
  and by its spelling in text. An integer above 2^53 is rounded before the function sees it. A tree
  built in code can contain itself. Go has no such function. Two steps and `Json.Raw` cover what it
  would, with the text in place of the tree, so nothing is rounded, and it can be added later
  without breaking a program.
- **Dropping `Json.stringify` too.** It does a job `Json.encode` cannot (`Json.stringify` stays).
- **No tags: pick the record by its fields.** An object is the one member whose required fields it
  has. `Json.stringify` would stay the only encoder. But every member of an enumeration is `{}`, two
  members with the same fields cannot be told apart, and giving a field a default or adding one
  changes which objects fit which member.
- **The first member that decodes wins**, as serde's untagged form and `z.union` have it. A union
  has no order in Ant, the error for a value that fits nothing cannot say which member was meant,
  and every failed member is work thrown away.
- **A tag inside the object**, `{"$type":"Circle","radius":2.0}`, as System.Text.Json and
  kotlinx.serialization write it, and as TypeScript code narrows it. It needs a reserved name;
  `$type` cannot be a field, since it is not an identifier. And the tag may come after the fields,
  so the decoder reads ahead before it knows the type. The outer form needs neither. Open
  question 2.
- **Tags in `Json.stringify`.** It has only the value and cannot know that a slot is a union.
  Writing every record under its name would change the text of every program.
- **An integer by its value**, where `1.0` and `1e3` fit an `int`. Kinder to a writer that holds a
  float. Read through a `float64`, as the first draft had it, it takes `1.0000000000000001` for 1
  and moves `9007199254740993.0` by one, without a word. Read exactly from the digits and the
  exponent it is correct, but the decoder then carries a second reading of numbers, and a float
  written where an integer was meant passes unnoticed. Go refuses, and so does Ant's own source.
- **A missing member as `null`** wherever the field's type allows it, as serde's `Option` and a Go
  pointer have it. Ant has no zero values (section 4, Field defaults), and `= null` in the
  declaration says the same thing in one place, for literals too.
- **Refusing unknown members by default**, as kotlinx.serialization and Jackson do. Open question 1.
- **Converting on the way in**: `"80"` to `80`, `1` to `true`, a name matched whatever its case.
  Each makes two texts mean one value, and section 1 has it that a value never changes type without
  a visible conversion.
- **Hooks before a raw member.** Hooks, below, would make `Json.Raw` a record and two functions over
  it, as `RawMessage` is in Go. But a raw member has one narrow job, to keep a valid JSON value
  until its type is known, and needs no lookup of functions, no check of their signatures and no
  rule for how a hook meets the dispatch of a union.
- **Hooks**, Go's `Marshaler` and `Unmarshaler`: a type gives its own form with two functions,
  `func Money.toJson(m: Money): string` and
  `func Money.fromJson(text: string): Result[Money, Error]`, which give and take JSON text as Go's
  give and take bytes. The codec finds them among the functions of the type, which are fields of its
  tag at run time (section 6, Functions on types). One mechanism then does several jobs this
  proposal leaves to the program: a form of the type's choosing such as `"12.50 EUR"`, a check as
  the value is read, and a variant marked by a member. It does not settle a name other than the
  declared one (open question 5): the decoder has to pick the member of a union before it knows
  which hook to call. What it costs:
  - Only the writing half is an interface in Ant, `toJson(v: Self): string`. Go's `UnmarshalJSON`
    fills in a zero value through a pointer, and Ant has neither, so reading has no value to call a
    function on: `fromJson` is a function the library finds by its name.
  - `String.from` and `Json.stringify` call no function of the value's type today, and the prelude
    declares no interface. A name the library looks for would be new.
  - `ant check` cannot follow a `Reflect.Type[T]` to the functions of the types it reaches, so a
    wrong signature shows only when the call runs. Go has a `vet` check for the same mistake.
  - A function belongs to the module that declares its type (section 6), so a hook serves a
    program's own types and not the ones it imports.
  - `Json.stringify` would call `toJson` too, as `json.Marshal` does, or the two writers part
    further.
  - The round trip becomes the program's promise, and a type with a hook reads every kind, as
    `Json.Raw` does.
  - Hooks found by name cannot come later without breaking programs. A program that has a
    `Money.toJson` of its own for another format would see `Json.encode` change its text, one with
    another signature would see a new panic, and `Money | string`, which has a JSON form today,
    would lose it once `Money` reads every kind. If custom forms come, they come through a mechanism
    the caller opts into, as Go v2 has the caller pass `WithMarshalers` and `WithUnmarshalers`.
- **One spelling per member on the way in**: `"Start"` only for a member with no fields, the object
  only for one with fields. The first draft. It made a first field with a default a change neither
  side could read, where the same change to a plain record is harmless.

## Costs

- A type and two signatures added to `prelude.d.ant`. The checker types the new functions as it
  types `Reflect.to` and `Reflect.valueOf` today.
- In the runtime, beside `Json.stringify`: the analysis of a type, kept per type; a decoder over the
  existing scanner that builds a record as `Reflect.makeRecord` does, and that at `Json.Value` is
  today's parser; and an encoder that is `Json.stringify`'s writer with the tag added. The scanner
  learns to read a number's digits as an integer and to keep the text of a `Json.Raw`, and the
  writer to write one. None of it is written yet, so its size is not known.
- `Json.parse` keeps its signature and its result, so no program changes. Its message for a number
  too large for a `float64` gains a path, and a text that repeats a name and is malformed after it
  reports the name first.
- Documentation: pages for `Json.decode`, `Json.encode` and `Json.Raw` under `lib/Json`, with the
  advice to write with `Json.encode` what `Json.decode` will read at the top of each; the
  `Json.parse` page as the short spelling of `Json.decode` at `Json.Value`; and the "Typed decoding"
  section of `guide/runtime-types.md`, whose decoder stays as the example of a walk over `Reflect`
  for a format the library does not have. Pages that pick a tree apart by hand to build a record,
  and the home page of the site, may move to a typed decode where that reads better.
- No change to `ant fmt`, the LSP or the editor grammars.

## Spec changes

- `stdlib.md`, Json: `Json.Raw` and the two signatures in, and `Json.parse` described as
  `Json.decode` at `Json.Value`. The paragraphs on the text (repeated names, nesting, surrogates)
  describe both. The sentence on a number too large for a `float64` moves to the rule for float
  types, since a skipped number has no range, and its message becomes a path and
  `want float64, got 1e400`, with the line and column. This design replaces the sentences that send
  a program to a function per type or to `Reflect`. `Json.stringify` writes a `Json.Raw` as
  `Json.encode` does.
- `stdlib.md`, the opening paragraph: `Json.decode` and `Json.encode` join `Json.stringify` among
  the exceptions, since they panic on a type with no JSON form.
- `ant-lang.md`, section 1, Principles: "No evaluation rule consults a written type, except a type
  expression and the reflection functions" adds the library functions that take a type value, such
  as `Json.decode` and `Json.encode`.
- `ant-lang.md`, section 8: `loadConfig` in `try` and Wrapping errors ends in
  `Json.decode(text, type(Config), rejectUnknown: true)` in place of `Config.fromJson(json)`.
- `ant-lang.md`, section 11, Reflect: the opening names `Json.decode` as the library's own policy
  for JSON. The rest stands: another format, or another policy for JSON, is still library code.

## Non-goals

- Renaming or leaving out single fields, and validation of ranges and patterns. See Fit with other
  proposals.
- Other conventions for a variant, such as `"type": "circle"`. Two steps.
- Reading a stream, or a file of one JSON text per line, without holding the text. A program splits
  the lines and decodes each.
- Comments, trailing commas and the other extensions of JSON5.
- A JSON Schema for a type. It is a walk over `Reflect.shape`.
- Other formats, and a function from a `Json.Value` tree to a type (Alternatives).

## Open questions

1. **Unknown members.** Skipped unless `rejectUnknown: true`, as written, so that a client survives
   a server that adds a field. The other default catches a misspelled key in a config file without
   the author asking for it, and matches the record literal. Neither failure is loud: a client that
   breaks on a new field breaks in production, and `"prot": 9000` beside a default says nothing at
   all. Leaning: as written, with `rejectUnknown: true` in every example that reads a file a person
   edits.
2. **The tag's form.** `{"Circle":{"radius":2.0}}` as written, or `{"$type":"Circle","radius":2.0}`.
   The second is closer to what TypeScript and OpenAPI clients expect; the first needs no reserved
   name and no reading ahead. Leaning: as written.
3. **`Bytes`.** Go writes `[]byte` as base64. `Json.stringify` refuses `Bytes` because the reader
   must know the encoding, and with a type on both sides the reader does. Leaning: leave it out
   until a program needs it, then standard base64 with padding in `Json.encode` and `Json.decode`
   only.
4. **`int | float64`.** Refused as written. Ant's own text tells the two apart, `1` and `1.0`, but
   JavaScript writes both as `1`. Leaning: refused; a field that takes both is a `float64`.
5. **Names of the program's choosing.** The tag is the declared name, and the declaring module owns
   it: its author can rename it, two modules can pick the same one, and a document that spells it
   `"circle"` or `"debug"` does not match. Two mechanisms would answer, for two different people. An
   annotation on a declaration, which `annotations.md` leaves out, lets the author of a type fix its
   name, as `@SerialName` does in kotlinx.serialization. It does nothing for a program that imports
   two types it cannot edit; Kotlin keeps those apart by the package in the default name. A table
   from a type to its name, given to both functions, lets the importing program choose, and every
   call that reads or writes the format then has to be given the same table. Leaning: neither yet.
   Refuse the clash, wrap, and see what programs run into.
6. **Measure before accepting.** The prototype in Ant (`private/json`) checks the rules, not the
   speed: reading text a code point at a time in interpreted Ant makes it about 9 times slower than
   `Json.parse` and a walk over `Reflect`. The speed bullet of Motivation is a prediction until a
   prototype in the runtime runs the same benchmark. The expectation to test is that it runs at or
   under the hand-written decoders, since the work per node is the scanner's plus one builder call.
   A script reads one small config once, so the measurement takes a first call at a type apart from
   later ones, where the type is already worked out. A recursive type with a field that has no JSON
   form must not be kept as having one after its first call panics.
