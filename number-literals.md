# Proposal: number literals at a written type

2026-12-05 · draft

## Summary

A number literal that is the whole initializer of a declaration that writes a numeric type takes
that type. The declarations are an annotated `let` or `var`, a field default, and a parameter
default. The parser does it, by reading the literal as the conversion it means:

```ant
type Deploy = {
  replicas: uint16 = 1,         // today: cannot use int where uint16 is expected
  ratio: float32 = 0.5,         // today: cannot use float64 where float32 is expected
  timeoutSeconds: float64 = 30, // today: cannot use int where float64 is expected
}

let mask: byte = 0xFF           // read as byte(0xFF)
func wait(retries: uint8 = 3)   // read as uint8(3)
```

The interpreter still never sees an expected type. It sees `uint16(1)`, written by the parser,
because the written type and the literal are in the same declaration. A literal that does not fit
its type becomes a compile error, where today `byte(300)` passes `ant check` and panics at run time.

## Motivation

Section 4 states the rule and its reason: "Literals get no help from context: an integer literal is
always `int`, a float literal always `float64` ... because the interpreter never sees the expected
type." `ant run` does not check, and a value carries its numeric kind at run time, so
`let x: uint16 = 1` followed by `x + uint16(1)` panics under `ant run` with
`+ needs two numbers of one kind or two strings, got int and uint16`. A literal that took its type
from the checker alone would leave the two commands disagreeing.

The cost of the rule falls on declarations, where the type is written a few characters to the left:

```ant
type Small = { a: int8 = int8(0), b: float32 = float32(1.5), g: uint8 | null = null }
let quote = byte(34)
let limit: uint16 = uint16(500)
```

The TOML package and its tests needed `uint16(1)`, `float32(0.5)` and `int8(-128)` in record
defaults. Any decoder for binary data writes a `byte(…)` or a `uint32(…)` for every constant. The
type is said twice in one line, and the second spelling adds nothing a reader needs.

Most typed languages accept the literal there: Go (`var x uint16 = 1`, an untyped constant), Rust
(`let x: u16 = 1`), Swift (`let x: UInt16 = 1`), Kotlin (`val b: Byte = 1`, for a literal in range),
C# and Java (`byte b = 1;`, a constant in range). All of these also reject a constant that does not
fit at compile time.

## The design

**Where.** A literal takes a type only in these three places, each a declaration that writes the
type beside the literal:

| Declaration       | Example                         | Read as                        |
| ----------------- | ------------------------------- | ------------------------------ |
| `let` / `var`     | `let mask: byte = 0xFF`         | `let mask: byte = byte(0xFF)`  |
| Field default     | `replicas: uint16 = 1`          | `replicas: uint16 = uint16(1)` |
| Parameter default | `func wait(retries: uint8 = 3)` | `retries: uint8 = uint8(3)`    |

**Which types.** The written type is one of the numeric type names: `int8` to `int64`, `uint8` to
`uint64`, `int`, `byte`, `float32` and `float64`. Prelude names cannot be shadowed, and "the parser
enforces it, since the prelude is a fixed list" (section 10), so the parser knows what each name
means without the checker. A union, `uint8 | null`, a named type and an alias are not numeric type
names, and the rule does not apply to them.

**Which literals.** The initializer is a number literal, alone or after a unary `-`: `1`, `0xFF`,
`-128`, `0.5`, `1e9`. An integer literal takes an integer or a float type. A float literal takes a
float type only, so `let n: int8 = 1.5` is the error it is today. Nothing else changes: `1 + 2` and
`(1)` are expressions, not literals, and keep the type `int`.

**What it means.** The parser reads `T = lit` as `T = T(lit)`. So the meaning is the one conversions
already have, and `ant run` and `ant check` agree on it by construction.

**Range.** The checker reports a conversion of a literal that does not fit, whether written or read
in by this rule: `let b: byte = 300` and `byte(300)` are compile errors, with the code
`type-mismatch`. For an integer literal that a float type cannot hold exactly, such as
`let x: float64 = 9007199254740993`, the check is the same: a conversion the reader did not write
should not round. A written `float64(9007199254740993)` keeps rounding, as section 11 says it does.
Under `ant run` the conversion panics for an integer type, as `byte(300)` does today.

**Tools.** `ant fmt` prints the source as written. The language server shows the declared type on
hover, as it does today. `ant doc` shows a default as written: `replicas: uint16 = 1`.

## Not covered

These would need the type of a place the parser cannot see, so they keep the conversion:

- **Arguments,** `wait(3)` for a `uint8` parameter. The callee may be a function value, and the
  interpreter does not look up parameter types.
- **Fields in a literal,** `Deploy{ replicas: 3 }`. The field's type is on a declaration the parser
  has not resolved, possibly in another module.
- **Elements,** `let xs: Array[byte] = [1, 2]`. The element type is written in the declaration, so
  this could follow the same rule. It is left for later, so that the rule stays "a literal, alone".
- **Named primitives,** `port: Port = 8080` for `type Port = uint16`. The parser does not know what
  `Port` is. Section 4 keeps `Port(…)` as the spelling, and this proposal does not change that.
- **`==` and other operators,** `b[i] == 34`. The operator has no written type, and at run time
  `byte(34) == 34` is false (`equality.md`).

## Spec changes

- `ant-lang.md` section 2, number literals: "There are no numeric suffixes: an integer literal is
  always an `int`" gains "except as the initializer of a declaration that writes a numeric type
  (section 4)".
- Section 4, Inference: the paragraph "Literals get no help from context" gains the exception, the
  table of three places, and the range rule.
- Section 3, on parameter defaults, and section 4, Field defaults: a pointer to that paragraph.
- Section 12: the reading `T = T(lit)`, and that the checker rejects a literal conversion out of
  range.
- `check.md`: none new. Out of range is `type-mismatch`.

## Costs

- The parser rewrites one AST shape in three places, about 30 lines.
- The checker gains a constant-range check on a conversion whose argument is a literal, about 40
  lines.
- The language server's hover and the highlighting grammars need nothing.
- Corpus cases: each place with each kind, negative literals, a float literal for an integer type,
  out of range for both forms, a union type left alone, and `ant run` giving the converted kind.
- Docs: the numbers tour says "A literal is always an `int`, so write `byte(5)`". It changes to show
  the declaration form and keep `byte(5)` for an expression.

## Alternatives

- **The checker types the literal, and the interpreter converts at each typed place.** It covers
  arguments and fields too. But the interpreter would have to keep and resolve the written types of
  every slot, and a call through a function value has none to read. Section 4 chose not to do that,
  for good reasons.
- **Untyped constants as Go has them.** A constant would keep an exact value until a context gives
  it a type, in every expression. That is the full version of this proposal and needs the checker's
  types at run time.
- **Suffixes,** `1u16`, `0.5f32`. Explicit and local, but a second spelling of a conversion that Ant
  already has, and the type is still written twice.
- **Leave it.** The rule is simple and always the same. The cost is the doubled type in
  declarations, and a range error that waits for run time.

## Open questions

1. **Integer literals for float types.** `timeoutSeconds: float64 = 30` is common and exact. Should
   it be in, or should a float type take only a float literal? Leaning: in, with the exactness
   check.
2. **Elements of a written array type,** `let xs: Array[byte] = [1, 2]`. They are local to the
   declaration as the three places are. In now, or later? Leaning: later.
3. **The range check alone.** Rejecting `byte(300)` at compile time is useful without the rest.
   Should it go in first, on its own? Leaning: yes.
