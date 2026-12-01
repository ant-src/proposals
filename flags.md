# Proposal: flags, a record type read from the command line

2026-12-01 · draft · needs `annotations.md`

## Summary

A script declares its flags as a named record type and reads the command line into it with
`Flag.parse`, as it reads JSON into one with `Json.decode`. A field is a flag: its name is the
flag's name, its type says how the value is read, and its default is the flag's default. A field
annotation, `@Flag{ alias, help }`, gives the flag a second name and a line of help, and
`@Flag.Args` marks the field that takes the arguments after the flags. The result is a value of the
script's own type, read as `opts.width`, so a misspelled flag or a wrong type does not compile, and
no new kind of value is added to the language.

The command-line rules and the usage text are those of Go's `flag` package, so the spec states them
by pointing at Go, and `parseOrExit` exits as Go's `ExitOnError` does. It leaves out shell
completion, environment variables on a flag, counters, and GNU syntax.

```ant
#!/usr/bin/env ant

type Options = {
  width: int = 800 @Flag{ alias: "w", help: "target width in `px`" },
  quality: int = 85 @Flag{ help: "JPEG quality, 1 to 100" },
  force: bool = false @Flag{ alias: "f", help: "overwrite existing files" },
  files: Array[string] @Flag.Args,
}

let opts = Flag.parseOrExit(type(Options), header: "usage: resize.ant [flags] file...\nResize images.\n")

for path in opts.files {
  resize(path, opts.width, quality: opts.quality, overwrite: opts.force)
}
```

```
$ ./resize.ant -h
usage: resize.ant [flags] file...
Resize images.

  -w, -width px
    	target width in px (default 800)
  -quality int
    	JPEG quality, 1 to 100 (default 85)
  -f, -force
    	overwrite existing files
$ ./resize.ant -widht 10 a.png
flag provided but not defined: -widht
usage: resize.ant [flags] file...
...
$ ./resize.ant -w 10
missing files
usage: resize.ant [flags] file...
...
$ echo $?
2
```

## Motivation

A script's arguments are `Os.args()`, an array of strings, and nothing in the library reads options
from it. So each script does it by hand:

1. **Every script has its own syntax.** The docs page of `Os.args` separates flags from files with
   `args.contains("-v")` and `args.filter({ !x.startsWith("-") })`. That has no place for a flag
   with a value and no `--`, and a misspelled `-verbos` is dropped in silence.
2. **Values are converted by hand.** Each number is a `String.toInt`, a test for `null`, a message
   and an `Os.exit`, worded differently in every script.
3. **Help is a string.** The usage text is kept in step with the code by hand, and `-h` works only
   where the script tests for it.

`Json.decode` already answers the same question for JSON: the record type is the schema. Its field
names, types and defaults say what is read, a field with no default must be there, and the result is
a value of the program's own type. The command line is the same problem with a flatter input, so it
takes the same answer. One type can then be read from a config file and from the command line, and
checked by a validation library over field annotations, without being declared three times.

## Prior art

- **Go `flag`.** `flag.Int("jobs", 4, "usage")` declares a flag and returns a `*int` that `Parse`
  fills. `-x` and `--x` are one flag, a value follows `=` or is the next argument, a boolean flag
  takes one only after `=`, and parsing stops at the first argument that is not a flag. `-h` is
  `ErrHelp`, `PrintDefaults` writes an entry per flag, sorted by name, and `ExitOnError` exits 2 on
  bad input and 0 on `-h`. The operands are `Args()`. This proposal takes the rules, the entry
  format, the messages and the exit statuses. It leaves the pointers and the sorted order.
- **Rust `clap` (derive) and Swift `ArgumentParser`.** The flags are the fields of a struct, with
  attributes or property wrappers for short names and help, and parsing returns the struct. This is
  the shape taken here, with field annotations in the place of attributes.
- **Python `argparse` and `pydantic-settings`.** `argparse` reads into a namespace looked up by name
  at run time. `pydantic-settings` reads a model's fields from the command line, the environment and
  files in layers, which the `defaults` parameter does here with ordinary code.
- **Node `util.parseArgs`.** One config object lists the options, each a `string` or a `boolean`,
  and numbers and help are the program's work. It shows the floor: with less than this proposal,
  scripts still convert and print usage by hand.

## Decisions

| Decision                                                  | Why                                                                                               |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| A named record type is the schema                         | `Json.decode` made it the way Ant reads outside data; a read is `opts.width`, checked             |
| No default means required                                 | The record literal's rule and `Json.decode`'s; a field with a default is optional                 |
| `@Flag{ name, alias, help }`, one annotation type         | A field has no place for help or a second name; annotations are that place                        |
| `@Flag.Args` on an `Array` field                          | Operands land in the record; no default means at least one, the check scripts write by hand       |
| `parse` returns `T \| Flag.Help`                          | The checker makes the caller handle `-h`; a `try` cannot turn it into an exit with status 1       |
| `defaults: T`                                             | A config file or the environment layers under the command line with no `isSet` and no `env:`      |
| A fixed set of field types                                | An annotation is a constant and cannot name a converter; anything else is a `string` read by code |
| Go's syntax, messages and usage format, declaration order | Stated by reference; the author's order is better than Go's sorted one                            |

## The types

```
type Flag = { name: string = "", alias: string = "", help: string = "" }   // a field annotation
type Flag.Args = {}                                                          // a field annotation
type Flag.Help = {}                                                          // a parse that asked for help

Flag.parse[T](t: Reflect.Type[T], args: Array[string] = Os.args(), defaults: T | null = null): Result[T | Flag.Help, Error]
Flag.parseOrExit[T](t: Reflect.Type[T], args: Array[string] = Os.args(), defaults: T | null = null, header: string = ""): T
Flag.usage[T](t: Reflect.Type[T], defaults: T | null = null, header: string = ""): string
```

All three types are ordinary named record types, so they need no row of their own in the language's
kinds, and `Flag` is a type with functions and types declared on it as `Panic` is. They are the
first annotation types the prelude declares.

`T` is a named record type. Each of its fields is one of:

- **A flag**, every field without `@Flag.Args`. Its name is the field's name, or the annotation's
  `name` when that is not `""`; `alias`, when not `""`, is a second name for the same flag; `help`
  is one line, and a word in backquotes names the flag's value in the usage text, as in Go.
- **The operands**, the one field with `@Flag.Args`, of type `Array[E]` for a value type `E` below.
  It takes every argument after the flags, each read as `E`.

A record type with no `@Flag.Args` field takes no operands, and one given is `Err`.

### Value types

| Field type                              | Read as                                                                   | Value name in usage |
| --------------------------------------- | ------------------------------------------------------------------------- | ------------------- |
| `bool`                                  | a switch: `-force` is `true`; a value only after `=`, by Go's `ParseBool` | none                |
| `int`, `int8` … `int64`                 | `String.toInt`: decimal digits after an optional sign; in range           | `int`               |
| `uint8` … `uint64`                      | decimal digits, no sign; in range                                         | `uint`              |
| `float32`, `float64`                    | `String.toFloat`; in range for `float32`                                  | `float`             |
| `string`                                | the text as given                                                         | `string`            |
| `Time.Duration`                         | `Time.parseDuration`, so `1h30m` as Go's `flag.Duration` reads it         | `duration`          |
| another time type                       | its parse function, as `Json.decode` reads it from a string               | `value`             |
| a named primitive over one of these     | as its base, given its tag                                                | as its base         |
| `V \| null`, `V` one of these           | as `V`; absent is the default, usually `null`                             | as `V`              |
| `Array[V]`, `V` one of these but `bool` | every value given, in order: `-I a -I b` is `["a", "b"]`                  | as `V`              |

A value that `V` does not read is `Err` with Go's message,
`invalid value "x" for flag -jobs: parse error`, or `value out of range` in place of `parse error`
for a number that does not fit. An `Array` flag given on the command line replaces its default
rather than adding to it, and values are not split on commas.

Any other field type, a record, a map, a set, `Bytes`, a union but `V | null`, is a bug in the
program, and so is an annotation that cannot apply. The three functions panic on them at the call,
naming the type and the field, as `Json.decode` panics on a type with no JSON form:

- `T` is not a named record type, or a field's type is not in the table;
- a name or alias is empty after `name`, starts with `-`, or contains `=` or white space;
- two flags share a name or alias;
- `@Flag.Args` on a field that is not an `Array`, on two fields, or with `@Flag` on the same field.

The analysis of `T` is done once per type and kept for the run, as `Json.decode` keeps its own, so
the checks cost one pass however often a type is parsed.

### Required and default

A field with a default is optional: absent from the command line, it takes its default, evaluated
afresh for each parse, as a record literal evaluates it. A field with no default is required, as in
a literal and in `Json.decode`: `missing flag -jobs` for a flag, and for the operands field
`missing files`, with the field's name, when no operand is given. So
`files: Array[string] @Flag.Args` takes at least one file, and
`files: Array[string] = [] @Flag.Args` any number.

`defaults`, when given, is a value of `T` that stands in for every field's default: a field the
command line does not give keeps the value it has in `defaults`, and no field is required. That is
the layering of a config file, or of the environment, under the command line:

```ant
type Server = {
  host: string = "localhost" @Flag{ help: "listen on `host`" },
  port: uint16 = 8080 @Flag{ alias: "p", help: "listen on `port`" },
  verbose: bool = false @Flag{ alias: "v", help: "log every request" },
}

let file = try Json.decode(try File.read("server.json"), type(Server), rejectUnknown: true)
let opts = Flag.parseOrExit(type(Server), defaults: file)
```

The usage text then shows the values from `defaults`, so `-h` tells the user what the file set.

## Parsing

`parse` prints nothing, exits nowhere, and reads no process state but its default argument. It
returns `Ok` of a `T`, `Ok` of `Flag.Help{}` when the arguments asked for help, or `Err` on input
`T` rejects. Values are read left to right and parsing stops at the first `Err`; a failed parse
gives no partial record. Each call builds a new record.

`parseOrExit` is Go's `ExitOnError` with one stream changed: on `Flag.Help` it prints the usage text
to standard output and exits 0, where Go writes it to standard error, because help that was asked
for is the program's output and `tool -h | less` should page it. On `Err` it prints the message and
the usage text to standard error and exits 2; otherwise it returns the record. It calls `Os.exit`,
which skips deferred blocks, so a script that must clean up calls `parse` and decides:

```ant
let out = try Flag.parse(type(Options))     // an Err ends the script with its message and status 1
if out is Flag.Help {
  print(Flag.usage(type(Options)))
  return
}
for path in out.files { ... }               // out is an Options from here
```

A test parses a literal array and compares records:
`Flag.parse(type(Options), ["-w", "10", "a.png"])` is `Ok` of
`Options{ width: 10, files: ["a.png"] }`.

### Command-line rules

Go's `flag.FlagSet.Parse`, with aliases and the operands field added:

- An argument that starts with `-` or `--` and has a name after it is a flag; `-width`, `--width`,
  and with `alias: "w"`, `-w` and `--w`, are one flag. Three dashes, or a dash and then `=`, is
  `Err` `bad flag syntax: ---width`. There are no clusters: `-fv` is the flag named `fv`.
- `-name=value` gives the text after the first `=`, and `-name=` gives `""`. A flag that is not a
  `bool` takes the next argument when it has no `=`, whatever that argument is, so `-o -x` gives
  `-x`. With no next argument it is `Err` `flag needs an argument: -o`.
- A `bool` flag is `true` as `-name` and takes a value only after `=`: `1`, `t`, `T`, `TRUE`,
  `true`, `True`, `0`, `f`, `F`, `FALSE`, `false`, `False`. Any other value is `Err`
  `invalid boolean value "x" for -force: parse error`. So `-force file` is the switch and then an
  operand, and `-force=false` turns off a switch that defaults to `true`.
- A flag that is not an `Array` given twice keeps the last value; both are read.
- An unknown name is `Err` `flag provided but not defined: -widht`.
- Parsing stops at the first argument that is not a flag, at `-` alone, or after `--`, which is
  dropped. That argument and every one after it are operands, as in Go, so `tool a.png -force` has
  two operands. They go to the operands field, each read as its element type with the message
  `invalid value "x" for argument files: parse error`; with no such field, the first is `Err`
  `unexpected argument "x"`.
- `-h`, `--h`, `-help` and `--help`, when no flag has that name or alias, end parsing with
  `Flag.Help`. The flags before it have been read by then, so `-jobs x -h` is the `Err` of `x`, and
  nothing after it is read and no required field is checked. A flag's value is not a request for
  help, and neither is an operand: in `-o -h`, `-h` is the value of `o`, and in `tool a.png -h` it
  is the second operand.
- After the arguments, each required field the command line did not give is `Err`, the first in
  declaration order reported.

The messages are Go's where Go has one, and all are lower case without closing punctuation
(`ant-lang.md` section 8, Wrapping errors). A message names a flag as the user wrote it, alias or
not, after one dash however many were written: `--widht=10` is reported as `-widht`; a missing flag
is named by its name.

Beside the additions, three things differ from Go: `parseOrExit` writes help that was asked for to
standard output, the usage text keeps declaration order, and an integer is read in decimal only
(Open questions).

## Usage text

`Flag.usage(t, defaults, header)` is what `parseOrExit` prints:

1. `header`, or when it is `""`, Go's `Usage of resize.ant:` with `Path.base(Os.program())`. A
   newline follows. The header is the script's to write, since only the script knows what its
   operands are and what it does.
2. Each flag in declaration order, in Go's `PrintDefaults` form: two spaces, the alias and the name
   each with one dash and joined by `, `, a space and the value's name, then the help on the next
   line after four spaces and a tab. The value's name is the word in backquotes, with the backquotes
   removed from the help, or the name from the table of value types. A `bool` has none. A flag with
   a one-letter name, no alias, and no value name has its help on the same line after a tab, as Go
   prints `-v`.
3. `(default …)` after the help, when the default is a number, a string, a `bool` or a
   `Time.Duration` and is not zero, `""`, `false` or a zero duration: a number as `String.from`
   writes it, a string in quotes, and a duration as its literal, `30s` or `1h30m`, when it has only
   hours and smaller fields and is not negative, else as `String.from` writes it. A default of
   another type, `null` among them, is not shown; the help says such a default in words.

Every line ends in `\n`. The help flag itself and the operands field are not listed, as Go lists
neither.

## Subcommands

Parsing stops at the first operand, so a subcommand is the first operand, and the rest is parsed
again into the subcommand's own type:

```ant
type Tool = {
  verbose: bool = false @Flag{ alias: "v", help: "say more" },
  command: Array[string] @Flag.Args,
}

type Build = {
  out: string = "a.out" @Flag{ alias: "o", help: "write to `file`" },
  files: Array[string] @Flag.Args,
}

let tool = Flag.parseOrExit(type(Tool), header: "usage: tool [flags] command [args]")
let rest = tool.command.slice(1, tool.command.length())

if tool.command[0] == "build" {
  let build = Flag.parseOrExit(type(Build), args: rest, header: "usage: tool build [flags] file...")
  for file in build.files { compile(file, build.out, verbose: tool.verbose) }
}
```

`tool -v build -o x a.ant` gives `-v` to `Tool` and `-o x a.ant` to `Build`, and `tool build -h`
prints the help of `Build`. Nothing is added for this: no tree of commands, and no mode that passes
unknown flags through.

## Checks across flags and custom values

A field annotation is a constant, so it cannot name a function, and a flag's value type is one of
the table. A value of another type, or a check that ties two flags together, is ordinary code after
the parse:

```ant
type Options = {
  quality: int = 85 @Flag{ help: "JPEG `quality`, 1 to 100" },
}

let opts = Flag.parseOrExit(type(Options))
if opts.quality < 1 || opts.quality > 100 {
  eprintln("-quality: must be 1 to 100")
  Os.exit(2)
}
```

A validation library over field annotations (`annotations.md`) reads the same type, so the check can
sit on the field beside the flag's own annotation:
`quality: int = 85 @Flag{ … } @V.Check{ min: 1, max: 100 }`, then
`try V.check(type(Options), opts)`.

## Spec changes

- `stdlib.md`: a `Flag` section after `Os`, with the types, functions, value types, rules and usage
  format above. The intro's list of names gains `Flag`.
- `ant-lang.md` section 11: `Flag` among the prelude names that are types with functions and types
  declared on them.
- `annotations.md`, Fit with JSON: "the prelude declares no annotation types" gains the exception.
- `prelude.d.ant`: the types and functions with doc comments.
- `ant/docs`: `lib/Flag` pages whose examples run under `ant test`. The pages that pick options out
  of `Os.args()` by hand, `lib/Os/args` among them, use `Flag` instead.

## Costs

- Three record types and three functions in the prelude; no new kind of value, no checker rule.
- An implementation in the library beside `Json.decode`, sharing its analysis of a record type, its
  reading of named primitives and time types, and its per-run cache.
- It cannot land before field annotations. Without `help`, the usage text is a list of names.

## Non-goals

- **Shell completion.** The flags are a type declaration with literal names, so a tool can read them
  from the syntax tree without running the script. That touches the `ant` command and the shells, so
  it is a proposal of its own.
- **`env:` on a flag.** `defaults` layers the environment under the command line with code the
  script writes, which can also say which variable it read.
- **GNU syntax.** No clusters, no `--no-x` negation, no options after operands, no `-vvv` counter;
  verbosity levels are `v: int = 0` given as `-v=2`.
- **`isSet`.** A `V | null` field tells absent from given, and `defaults` covers the config file.
- **Positional fields.** One operand per named field, `@Flag.Arg`, is more rules for what an index
  into the operands array already does.
- **`--version`.** A `bool` field named `version` and two lines of code.

## Alternatives considered

- **Typed keys,** `cli.option("width", Flags.int, 800)` returning a `Flags.Key[int]`, read with
  `values.get(width)` (the previous draft, proposals 9bc6e3a). It needs no annotations and takes a
  converter function per flag. But it adds three opaque kinds of value, about fifteen functions, and
  a second way to describe outside data beside `Json.decode`, and the record of flags would still
  come later as a third. It is the fallback if field annotations are declined.
- **Doc comments as help.** `// target width` above the field reads better than `help:`. But doc
  comments mean nothing to `ant run` (`ant-lang.md` section 2), and giving them a run-time meaning
  for one library is a larger change than an annotation.
- **A result beside the record,** `{ flags: T, args: Array[string] }`, as Go's `Args()`. No second
  annotation type, but every read is `cli.flags.width`, and the count of operands is checked by
  hand.
- **Help as an error kind,** Go's `ErrHelp` as `Error.Help`. One type fewer, but `try Flag.parse(…)`
  would end the script on `-h` with status 1, and nothing makes the caller test for it.
- **Kebab-case names,** `dryRun` as `-dry-run`. Common in tools, but a rule of its own where
  `Json.decode` matches names exactly; `name: "dry-run"` says it on the one field.
- **A converter in the annotation,** `@Flag{ parse: percent }`. An annotation is a constant and
  names no function. A named primitive with a parse hook would need a language rule; a `string`
  field and code after the parse does the same.

## Open questions

1. **Help for a declared `h`.** Should `-h` be answered even when a field is named `h`? Go says no;
   this follows Go.
2. **Integers.** Go's `flag.Int` parses with base 0, so it reads `0x10`, `0b101`, `0o17` and
   `1_000`. Follow it, or keep the one syntax `String.toInt` has for text? Leaning: decimal, as
   `Json.decode` reads only decimal.
3. **Time types but `Duration`.** `-since 2026-01-01` into a `Time.PlainDate` comes free with
   `Json.decode`'s readers. Keep them, or only `Duration`, as Go has? Leaning: keep.
4. **A required `bool`.** `force: bool` with no default must be given as `-force` or `-force=false`,
   which is almost always a forgotten `= false`. Keep the one rule, or panic on it as a bug?
   Leaning: keep the rule.
