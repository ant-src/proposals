# Proposal: an expected type for `==`

2026-12-05 · declined 2026-12-06

## Decision

Declined on 2026-12-06. Review found two flaws in the design:

1. **It breaks code that checks today.** A call through a receiver is a generic call, so rule 2
   checks it strictly against the other side. `m.get("a") == 1` checks today (`int | null` against
   `int`), but `let x: int = m.get("a")` does not, and rule 2 turns the first into the second. The
   same goes for `first`, `last`, `find` and `pop`. About 74 such comparisons were in `ant/tests`,
   `ant/docs` and `toml`.
2. **It misses its own motivating case.** `Toml.decode(text, type(Strict)) == Result.ok(…)` has a
   generic call on both sides, so rule 3 types each side alone, as today. Two of the three
   workarounds in `toml_test.ant` have this shape.

Fixing both needs three rules: literals are checked against the other side, calls take it only as a
hint, and the left side goes first when both need context. Then `decode(…) == Result.ok(…)` checks
while `Result.ok(…) == decode(…)` does not. An `==` that depends on operand order is too much spec
to save one `let want` line in a few tests.

A version for literals only would avoid both flaws, but it fixes one of the three TOML workarounds,
and `xs.isEmpty()` already covers `xs == []`. What remains is comparing a map or array literal with
a union-valued collection, such as `Map{ "a": 1 }` with a `Map[string, int | string]`, and an
annotated `let` handles that.

## Summary

An operand of `==` or `!=` that needs context to have a type is checked with the other operand's
type as its expected type. These are an array or map literal, a generic record literal, and a call
of a generic function. Today each operand is typed on its own, so a comparison with a literal fails
wherever the literal alone has another type than the value it is compared with.

```ant
let xs: Array[int] = load()
xs == []                    // today: cannot infer the element type of an empty array
let t: Map[string, int | string] = config()
t == Map{ "a": 1 }          // today: Map[string, int | string] and Map[string, int] cannot be compared
let r: Result[int, Error] = parse(text)
r == Result.ok(1)           // today: cannot infer the type parameter E of Result.ok
```

All three check under this proposal. Nothing changes at run time: equality already compares by value
and does not look at type arguments.

## Motivation

Tests compare with literals more than any other code does. The TOML package's tests had the three
errors above dozens of times, and each had to be written around:

```ant
let want: Toml.Table = Map{ "a": [1, Map{ "b": 2.5 }] }
assert(got == want)
let ok: Result[Strict, Error] = Result.ok(Strict{ a: 1 })
assert(Toml.decode(text, type(Strict)) == ok)
```

Section 4, Inference, says where expected types come from: annotations, parameter types, declared
return types, the field types of a record literal, the element types of an expected array or map,
the branches of an `if`, and the right side of `??`. The two sides of `==` are not on that list. The
equality row of the operator table asks only that "one operand's type must be assignable to the
other's". So `[]` beside `==` is typed alone and fixes nothing, and `Map{ "a": 1 }` is a
`Map[string, int]`. Type arguments are invariant, so that is not assignable to
`Map[string, int | string]` in either direction.

The values would compare fine. At run time `Map{ "a": 1 }` and a `Map[string, int | string]` holding
`"a": 1` are equal by section 12, which compares maps by their entries. The error comes only from
the checker typing the literal before it knows what it is compared with.

`??` already has the rule this proposal asks for. Its right side "takes the expected type of the
whole", and without one a right side that is a call takes the left side's type as a hint. So
`cached ?? Result.ok(0)` checks where `cached == Result.ok(0)` does not.

## Prior art

- **Swift** types the literal from the other side: `xs == []` checks for an `[Int]` through overload
  resolution of `==`.
- **Go** writes the type of every composite literal, so the question does not come up. It also
  cannot compare slices or maps with `==` at all.
- **Ant's own `??`** passes the left side's type to a right side that is a call, as Motivation
  shows. This proposal gives `==` the same kind of help, for literals as well as calls.

## The design

1. An operand **takes context** when it is an array or map literal, a record literal of a generic
   type, a call of a generic function, or a call whose arguments are only those (`Set.of([])`).
   These are the forms whose type section 4 already lets an expected type decide.
2. When exactly one operand takes context, the other is typed first, and the one that takes context
   is checked against its type, as the initializer of a variable annotated with that type would be.
3. When neither or both take context, each is typed alone, as today. So `[] == []` still asks for an
   annotation.
4. After that the assignability rule of the operator table applies unchanged.

What follows:

- **A misfit is a plain mismatch.** `xs == ["a"]` with `xs: Array[int]` reports
  `cannot use string where int is expected` at the `"a"`, where today it says the two types cannot
  be compared. The comparison could never be true, so it stays an error, now at the element.
- **Unions and null.** The expected type may be a union. `n == [1]` with `n: Array[int] | null`
  checks the literal against `Array[int] | null`, which picks the array member, as
  `let m: Array[int] | null = [1]` does.
- **Generic calls.** The expected type solves the call's type parameters first, and the skip rule of
  section 4 applies: `r == Result.ok(1)` sets `E` to `Error` from `r`, and `1` sets `T`.
- **Number and string literals do not change.** "Literals get no help from context" (section 4)
  stays true. `b[i] == 0` with `b: Bytes` is still an error, and must stay one: at run time
  `byte(0)` and `0` have different kinds, so `byte(0) == 0` is `false` (section 12, Equality). A
  checker that let it through would turn a type error into a comparison that is silently never true.
- **`ant run`** is unaffected. The interpreter never sees the expected type, and equality compares
  values by kind, tag and contents, not by type arguments: `Result.ok(1)` is `Ok{ value: 1 }`
  whatever `E` is.

## Spec changes

- `ant-lang.md` section 4, Inference: the list of where expected types come from gains "the other
  operand of `==` and `!=`, for an operand that takes context", with the three rules above.
- Section 5, the equality row of the operator table: a pointer to that rule.
- No new diagnostic code: a misfit is `type-mismatch`, and an operand that still fixes nothing is
  `needs-annotation`.

## Costs

- In the checker, the equality case of a binary expression picks which side to type first and calls
  `check` on the other with that type. The test of what takes context exists already, for empty
  literals and hints. About 30 lines.
- Corpus cases for each form, both orders (`[] == xs` too), a misfit inside a literal, a nullable
  side, and `b[i] == 0` still rejected.

## Alternatives

- **A hint, as `??` gives a call:** use the other side's type where it fits and ignore it otherwise.
  It is softer, but a literal that does not fit is a comparison that is never true. An error at the
  element that does not fit says more than falling back to "cannot be compared".
- **Typing `==` as Swift does,** an overload per type. Ant has no overloading, and the equality rule
  is structural already.
- **Accept any two types,** as TypeScript accepts overlapping ones. It loses the check that catches
  `id == user` where `id == user.id` was meant.
- **Leave it.** Tests annotate a `let want` for each comparison. It works, and costs a line and a
  name for every literal compared.

## Open questions

1. **Record literals of a named, non-generic type** need no context, since their type is their tag.
   They are left out of "takes context" so that rule 2 never changes what they mean. Is that worth
   the extra case, or should every record literal be checked against the other side? Leaning: leave
   them out. It changes nothing either way.
2. **Other operators.** `<` and `>` take numbers and strings only, so nothing else takes context
   there. `is` takes a type. Nothing further seems needed.
