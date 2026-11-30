# Proposal: flags, typed keys over Go's rules

2026-11-11, revised 2026-11-30 · draft

## Summary

A `Flags` namespace in the standard library that reads a script's command line. Each declaration
returns a `Flags.Key[T]`, and reading a value with it is checked by the compiler, so a misspelled
flag or a wrong type does not compile. A value is read by a converter, which is an ordinary
function, so any type and any validation is a function too, and positional arguments are declared
beside the flags. The command-line rules and the usage text are those of Go's `flag` package, so the
spec states them by pointing at Go, and `parseOrExit` exits as Go's `ExitOnError` does. It leaves
out shell completion, environment fallbacks, value sources, counters, and GNU syntax. Each of those
can come later without changing what is here.

```ant
#!/usr/bin/env ant

let cli = Flags.new(description: "Resize images.")
let width = cli.option("width", Flags.int, 800, alias: "w", help: "target width in `px`")
let quality = cli.option("quality", Flags.int, 85, help: "JPEG quality, 1 to 100")
let force = cli.flag("force", alias: "f", help: "overwrite existing files")
let files = cli.arguments("file", Flags.string, min: 1)

var args = cli.parseOrExit()

for path in args.get(files) {           // Array[string]
  resize(path, args.get(width), overwrite: args.get(force))   // int, bool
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
3. **Help is a string.** The usage line is text the script keeps in step with its code, and `-h`
   works only where the script tests for it.
4. **A name is text.** A script that collects its options into a map reads them back by string, so a
   typo in a name is found at run time, on the path that reads it.

## Prior art

- **Go `flag`.** `flag.Int("jobs", 4, "usage")` declares a flag and returns a `*int` that `Parse`
  fills. `-x` and `--x` are one flag, a value follows `=` or is the next argument, a boolean flag
  takes one only after `=`, and parsing stops at the first argument that is not a flag, so there are
  no clusters and no options after operands. `PrintDefaults` writes an entry per flag, sorted by
  name, and `ExitOnError` exits 2 on bad input and 0 on `-h`. The operands are `Args()`, an array
  the program checks itself. This proposal takes the rules, the entry format, the messages and the
  exit statuses. It leaves the pointer (Alternatives) and the sorted order.
- **Python `argparse`.** `add_argument("--jobs", type=int, default=4)` declares, and the result is a
  namespace read as `args.jobs`, a name looked up at run time. `type` is any function from the
  string, positional arguments are declared as options are, with `nargs` for how many, and the
  syntax is GNU's: clusters, options after operands, abbreviations. This proposal takes the
  converter as a function and the declared positional arguments, and leaves the syntax and the
  lookup by name.
- **Rust `clap` and Swift `ArgumentParser`.** The flags are the fields of a struct, with attributes
  or property wrappers for the names and the help, and parsing returns the struct, so a read is a
  field read. It needs annotations on fields, which Ant does not have (Alternatives).
- **Node `util.parseArgs`.** One config object lists the options, each a `string` or a `boolean`,
  and the result is `values` and `positionals`. Numbers and help are the program's work. It shows
  the floor: with less than this proposal, scripts still convert and print usage by hand.

## Decisions

| Decision                                                     | Why                                                                                                         |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `Flags.Key[T]`, `values.get(key)`                            | The compiler checks a flag's name and type, where a getter by name, `args.int("port")`, checks at run time  |
| Converters `func(string): Result[T, Error]`                  | Any type, and validation is an ordinary function; library functions of that type are converters as they are |
| Declared positional arguments, `min`                         | "At least one file" is the check every script writes by hand                                                |
| `parseOrExit`, exit 2                                        | The common path is one line, with the status a shell expects for bad usage                                  |
| Go's syntax: `-x` is `--x`, stop at first operand            | Fewer rules, stated by reference; subcommands need nothing more                                             |
| Go's usage format, in declaration order                      | No new format to specify; the author's order is better than Go's sorted one                                 |
| `alias` instead of short names                               | Under Go's rules `-j` and `--j` are one flag, so a second name is all a short name is                       |
| No completion, `env`, `source`, `count`, `required`, `isSet` | Each is its own design; see Non-goals                                                                       |

## Declarations

```
type Flags                                    // a parser: its declarations, in order
type Flags.Key[T]                             // one declaration's handle; get returns its T
type Flags.Values                             // the result of one successful parse
type Flags.Help = { text: string }            // a parse that asked for help, with the text to print
type Flags.Outcome = Flags.Values | Flags.Help

Flags.new(name: string = Path.base(Os.program()), description: string = ""): Flags

Flags.flag(f: Flags, name: string, default: bool = false, alias: string = "", help: string = ""): Flags.Key[bool]
Flags.option[T](f: Flags, name: string, convert: func(string): Result[T, Error], default: T, alias: string = "", help: string = ""): Flags.Key[T]
Flags.optional[T](f: Flags, name: string, convert: func(string): Result[T, Error], alias: string = "", help: string = ""): Flags.Key[T | null]
Flags.repeated[T](f: Flags, name: string, convert: func(string): Result[T, Error], alias: string = "", help: string = ""): Flags.Key[Array[T]]
Flags.argument[T](f: Flags, name: string, convert: func(string): Result[T, Error]): Flags.Key[T]
Flags.arguments[T](f: Flags, name: string, convert: func(string): Result[T, Error], min: int = 0, max: int | null = null): Flags.Key[Array[T]]

Flags.string(s: string): Result[string, Error]   // always Ok
Flags.int(s: string): Result[int, Error]         // String.toInt; Err "parse error"
Flags.float(s: string): Result[float64, Error]   // String.toFloat; Err "parse error"
Flags.bool(s: string): Result[bool, Error]       // Go's strconv.ParseBool; Err "parse error"
```

`Flags`, `Flags.Key[T]` and `Flags.Values` are opaque references, as a `Mutex` or a `Random` is:
they have no fields, `is` does not accept them, `==` compares identity, and `Json.stringify` panics
on them. `Flags.Help` is a named record, which is what tells the two members of a `Flags.Outcome`
apart (Parsing and values). A declaration is a call on the parser, `cli.option(...)` for
`Flags.option(cli, ...)`, which adds the flag and returns its key. `T` is solved from the converter,
so `cli.option("jobs", Flags.int, 4)` is a `Flags.Key[int]`, and a default of another type is a
compile error.

- **`flag`** is a switch: `false` unless given, or `default`. It is a `bool` flag in Go's sense, so
  `-force=false` turns off one that defaults to `true`.
- **`option`** takes a value and has a default, the `T` that `get` returns when the command line
  does not give it. The default is a value, not text: it is not converted, and the programmer makes
  it valid.
- **`optional`** takes a value and has none when absent: `get` returns `null`. A required flag is an
  `optional` and an `if`, which names the flag in its own words.
- **`repeated`** keeps every value given, in order: `-I a -I b` is `["a", "b"]`, and absent is `[]`.
  Values are not split on commas.
- **`argument`** is a required positional argument. **`arguments`** takes the rest, at least `min`
  and at most `max` of them; `min: 0, max: 1` is an optional one. Positional declarations are taken
  in order, and `arguments`, if present, is the last.

`name` and `alias` are a flag's names without dashes: `alias: "j"` makes `-j` the same flag as
`-jobs`. `help` is one line; a word in backquotes names the flag's value in the usage text, as in
Go. A positional `name` is the word the usage line and its errors show.

`Flags.int` reads what `String.toInt` reads, decimal digits after an optional sign. Go's `flag.Int`
also takes `0x10`, `0b101` and `1_000` (Open questions).

Declaration errors are bugs in the program, so they panic at the declaration, naming it: an empty
name, a name or alias that starts with `-` or contains `=` or white space, a name or alias used
twice in one parser, an `argument` after an `arguments`, a second `arguments`, `min < 0`, or
`max < min`. A declaration on a parser that has already parsed panics too: the values of that parse
hold nothing for its key, so `get` would have no answer. A parser parses as many times as it is
called.

## Parsing and values

```
Flags.parse(f: Flags, args: Array[string] = Os.args()): Result[Flags.Outcome, Error]
Flags.parseOrExit(f: Flags, args: Array[string] = Os.args()): Flags.Values
Flags.usage(f: Flags): string                      // the usage text, below

Flags.get[T](v: Flags.Values, key: Flags.Key[T]): T
```

`parse` prints nothing, exits nowhere, and reads no process state but its default argument. It
returns `Ok` of `Flags.Values`, `Ok` of `Flags.Help` when the arguments asked for help, or `Err` on
input the declarations reject. Each converter runs once per value given, left to right, and parsing
stops at the first `Err`; a failed parse gives no partial values.

`parseOrExit` is Go's `ExitOnError` but for one stream: on `Help` it prints the text to standard
output and exits 0, where Go writes it to standard error, because help that was asked for is the
program's output and `tool -h | less` should page it. On `Err` it prints the message and the usage
text to standard error and exits 2; otherwise it returns the values. It calls `Os.exit`, which skips
deferred blocks, so a script that must clean up calls `parse` and decides:

```ant
let out = try cli.parse()                 // an Err ends the script with its message and status 1
if out is Flags.Help {
  print(out.text)
  return
}
for path in out.get(files) { ... }        // out is a Flags.Values from here
```

`Flags.Values` has no discriminator, so a `Flags.Outcome` is narrowed by testing the other member,
as a `Mutex | null` is (`ant-lang.md` section 4, Unions).

`get` panics when the key belongs to another parser, which is the one misuse the types allow. Keys
and values are not shared between parses: each call returns fresh values, and a `repeated` or
`arguments` array is the caller's to change.

## Command-line rules

Go's `flag.FlagSet.Parse`, with two additions, aliases and positional declarations:

- An argument that starts with `-` or `--` and has a name after it is a flag; `-jobs`, `--jobs`, and
  with `alias: "j"`, `-j` and `--j`, are one flag. Three dashes, or a dash and then `=`, is `Err`
  `bad flag syntax: ---jobs`. There are no clusters: `-fv` is the flag named `fv`.
- `-name=value` gives the text after the first `=`, and `-name=` gives `""`. A flag that is not a
  `flag` takes the next argument when it has no `=`, whatever that argument is, so `-o -x` gives
  `-x` and `-o --help` gives `--help`. With no next argument it is `Err`
  `flag needs an argument: -o`.
- A `flag` is `true` as `-name` and takes a value only after `=`, read by `Flags.bool`: `1`, `t`,
  `T`, `TRUE`, `true`, `True`, `0`, `f`, `F`, `FALSE`, `false`, `False`. Any other value is `Err`
  `invalid boolean value "x" for -force: parse error`. So `-force file` is the switch and then an
  operand.
- A scalar flag given twice keeps the last value; both are converted.
- A converter's `Err` becomes `invalid value "x" for flag -jobs: ` and its message.
- An unknown name is `Err` `flag provided but not defined: -widht`.
- Parsing stops at the first argument that is not a flag, at `-` alone, or after `--`, which is
  dropped. That argument and every one after it are operands, as in Go, so `tool a.png -force` has
  two operands. The operands fill the positional declarations in order: each `argument` takes one,
  converted, and `arguments` takes the rest. Too few is `Err` `missing argument file`; more than the
  declarations take is `Err` `unexpected argument "x"`; a converter's `Err` is
  `invalid value "x" for argument file: ` and its message.
- `-h`, `--h`, `-help` and `--help`, when no flag of the parser has that name or alias, end parsing
  with `Flags.Help`. The flags before it have been converted by then, so `-jobs x -h` is the `Err`
  of `x`, and nothing after it is read: no later flag, and no count of operands. A flag's value is
  not a request for help, and neither is an operand: in `-o -h`, `-h` is the value of `o`, and in
  `tool a.png -h` it is the second operand.

The messages are Go's where Go has one, and all are lower case without closing punctuation
(`ant-lang.md` section 8, Wrapping errors). A message names a flag as Go does, by the name the user
wrote, alias or not, after one dash however many were written: `--widht=10` is reported as `-widht`.

Beside the two additions, three things differ from Go: `parseOrExit` writes help that was asked for
to standard output (above), the usage text opens with a usage line and keeps declaration order
(below), and `Flags.int` reads decimal digits only (Declarations).

## Usage text

`Flags.usage(f)` and `Flags.Help.text` are the same string:

1. `usage: `, the parser's name, ` [flags]` when it declares any, and each positional name in order:
   `file`, `[file]` for one that may be absent, `file...` for `arguments` with `min: 1` or more,
   `[file...]` for `min: 0`.
2. The description, when there is one.
3. An empty line, and then each flag in declaration order, in Go's `PrintDefaults` form: two spaces,
   the alias and the name each with one dash and joined by `, `, a space and the value's name, then
   the help on the next line after four spaces and a tab. The value's name is the word in
   backquotes, with the backquotes removed from the help; or `int`, `float` or `string` when the
   converter is `Flags.int`, `Flags.float` or `Flags.string` itself; or `value`. A `flag` has none.
   For a `flag` with a one-letter name and no alias, the help follows on the same line after a tab,
   as Go prints `-v`.
4. `(default …)` after the help, when the default is a number, a string or a `bool` and is not zero,
   `""` or `false`: the value as `String.from` writes it, a string in quotes. A default of another
   type is not shown, because `String.from` writes it as Ant does and not as the command line takes
   it: a `Time.Duration` of `30s` would read `PT30S`. The help says such a default in words.

Every line ends in `\n`. The help flag itself is not listed, as Go does not list it.

## Subcommands

Since parsing stops at the first operand, a subcommand is an `argument` and an `arguments` that keep
the rest as text, and a second parser:

```ant
let cli = Flags.new()
let verbose = cli.flag("verbose", alias: "v", help: "say more")
let command = cli.argument("command", Flags.string)
let rest = cli.arguments("arg", Flags.string)
var top = cli.parseOrExit()

if top.get(command) == "build" {
  let build = Flags.new(name: "tool build")
  let out = build.option("out", Flags.string, "a.out", alias: "o", help: "write to `file`")
  let files = build.arguments("file", Flags.string, min: 1)
  var args = build.parseOrExit(top.get(rest))
  for file in args.get(files) { compile(file, args.get(out), verbose: top.get(verbose)) }
}
```

`tool -v build -o x a.ant` gives `-v` to the first parser and `-o x a.ant` to the second, and
`tool build -h` prints the second parser's help. Nothing is added for this: no tree of commands, and
no mode that passes unknown flags through.

## Custom values

A converter is any function from the text to a `Result`, so validation lives in it:

```ant
func percent(s: string): Result[int, Error] {
  var n = try Flags.int(s)
  if n < 1 || n > 100 { return Result.fail("must be 1 to 100") }
  Result.ok(n)
}

let quality = cli.option("quality", percent, 85, help: "JPEG `quality`")
```

`-quality 0` then reports `invalid value "0" for flag -quality: must be 1 to 100`. A check that ties
two flags together is ordinary code after the parse.

A library function of that type is a converter as it is. `Time.parseDuration` reads `1h30m` as Go's
`flag.Duration` does, and `Time.parsePlainDate`, `Url.parse` and `Path.abs` fit the same way:

```ant
let timeout = cli.option("timeout", Time.parseDuration, 30s,
  help: "give up after `duration` (default 30s)")
let since = cli.optional("since", Time.parsePlainDate, help: "skip entries before `date`")
```

An environment fallback is a default computed before declaring, so the precedence of command line,
then environment, then a fixed value falls out of evaluation order:

```ant
let jobs = cli.option("jobs", Flags.int, String.toInt(Os.env("JOBS") ?? "") ?? 4, alias: "j")
```

## Spec changes

- `stdlib.md`: a `Flags` section after `Os`, with the declarations, functions, rules and usage
  format above. The intro's list of namespaces gains `Flags`.
- `ant-lang.md` section 4: Kinds gains a row for `Flags`, `Flags.Key[T]` and `Flags.Values`, like
  `Random`'s: `is` accepts none of them, `==` compares identity, `String.from` gives the type's
  name, and a union holds at most one type of these rows. Unions names the three among the types
  with no discriminator. Section 11 lists `Flags` among the prelude names that are types with
  functions declared on them, and among the namespaces in `stdlib.md`.
- `prelude.d.ant`: the types and functions with doc comments.
- `ant/docs`: `lib/Flags` pages whose examples run under `ant test`. The pages that pick options out
  of `Os.args()` by hand, `lib/Os/args` among them, declare them instead.

## Non-goals

- **Shell completion.** Declarations are calls with literal names, so a tool can read them from the
  script's syntax tree without running it. That touches the `ant` command and the shells, not the
  library, so it is a proposal of its own.
- **`env:` on a flag, and `source(key)`.** A default expression covers the common fallback (above).
  Telling the user which variable a value came from is help text the script can write.
- **GNU syntax.** No clusters, no `--no-x` negation, no options after operands, no `-vvv` counter;
  verbosity levels are an `option("v", Flags.int, 0)` given as `-v=2`.
- **`required`.** `optional` and a check in the script, which can say what the flag is for.
- **`isSet`.** Whether the command line gave a flag. An `optional` already tells absent from given,
  as in `args.get(jobs) ?? config.jobs`, so it would serve only a `flag`, or an `option` whose
  default must lose to a config file. It can be added without changing what is here.
- **`--version`.** A `flag` named `version` and two lines of code.
- **A record of flags.** A library over `Reflect` can fill a record type from the command line
  later, on top of these functions (Alternatives).

## Alternatives considered

- **Getters by name.** `args.int("port")` on the result, as `argparse`'s namespace is read. There is
  no `Key` type, but a misspelled name or the wrong getter is a run-time panic, on the path that
  reads it.
- **Values held by the key.** Go's `flag.Int` returns a `*int` that `Parse` fills; here that is
  `width.get()` after the parse, with no `Flags.Values`. It is one type fewer and a shorter read.
  But a parse would then write into the parser: a read before the parse is a misuse the types allow,
  a second parse overwrites the first, and a test cannot hold two results side by side. With
  `Flags.Values`, `parse` is a function of its arguments.
- **A record of flags, filled through `Reflect`.** `type Options = { width: int = 800, ... }` and
  one call that returns an `Options`, as `clap` and `ArgumentParser` do: a read is `options.width`,
  with no keys and no `get`. A field has a name, a type and a default, but no place for an alias, a
  help line or a converter. Field annotations would give it one, and they are not in the language.
  It can be built over the functions here once they are, as a second way to declare flags, which is
  the cost of not waiting for them.
- **GNU syntax.** Clusters, `--no-x`, options after operands, abbreviations and counters are about
  twenty cases that the spec would state one by one, where Go's rules are stated by reference.
- **A record per flag, in one array.** `Flags.new([...])` reads as data, but `Flags.Key[T]` needs
  `T` solved from something, and an array of records of different `T` has one element type. One call
  per declaration is what gives each key its own `T`.

## Open questions

1. **Help for an absent declaration.** Should `-h` be answered even when a parser declares a flag
   named `h`? Go says no; this follows Go.
2. **Freezing.** A declaration after a parse panics here. The other choice lets a later declaration
   affect later parses, with `get` panicking on values older than its key; no use for that is known.
3. **Integers.** Go's `flag.Int` parses with base 0, so it reads `0x10`, `0b101`, `0o17` and
   `1_000`. Follow it in `Flags.int`, or keep the one integer syntax `String.toInt` has for text?
