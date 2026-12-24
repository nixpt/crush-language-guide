# Operators

Crush's operators are deliberately few.

> Verified against crush-ast `v0.15.5` (`53807f6f`, 2026-12-21).

## Arithmetic

| Operator | Meaning | Example |
|---|---|---|
| `+` | add / string concatenation | `5 + 3`, `"a" + "b"` |
| `-` | subtract / unary negate | `10 - 4`, `-x` |
| `*` | multiply | `6 * 7` |
| `/` | divide (`Int / Int` truncates toward zero) | `20 / 4`, `-7 / 2` |
| `%` | remainder | `17 % 5` |

```crush
print(5 + 3)
print(10 - 4)
print(6 * 7)
print(20 / 4)
print(17 % 5)
print(-7 / 2)
print(-(3 + 2))
```

<!-- check: output -->
```text
8
6
42
5
2
-3
-5
```

Mixing `Int` and `Float` promotes to `Float` (`1 + 2.5` is `3.5`). `+` between a
string and a number concatenates (`"n=" + 5` is `"n=5"`); `*` on a string does
**not** repeat it.

There is no exponent operator (`**`), floor-division (`//`), or compound
assignment (`+=`, `-=`, …) — use `math.pow(a, b)` (standard library) and
`x = x + 1`. See [Variables](variables.md).

`Int` overflow is a runtime error (`arithmetic overflow`), never a silent wrap,
and so is division by zero, for `Float` as well as `Int`.

## Comparison

`==`, `!=`, `<`, `>`, `<=`, `>=` return `Bool`. Operands must be of compatible
types; comparing a string with an int is a compile error. Strings compare
lexicographically; arrays compare element-wise with `==`.

```crush
let a = 10
let b = 20
print(a == b)
print(a != b)
print(a < b)
print(a >= b)
print("apple" < "banana")
print([1, 2] == [1, 2])
print(1 == 1.0)
```

<!-- check: output -->
```text
false
true
true
false
true
true
true
```

## Logical

Logic uses `&&`, `||`, `!`, or the keyword spellings `and`, `or`, `not` (they
are the same operators). `&&` and `||` short-circuit (crush-ast **CRUSH-125**):

```crush
fn noisy() {
    print("evaluated")
    return true
}

print(false && noisy())
print(true || noisy())
print(!(1 > 2))
```

<!-- check: output -->
```text
false
true
true
```

```crush
print(true and false)
print(not false or false)
```

<!-- check: output -->
```text
false
true
```

Conditions in `if`/`while` must be `Bool` — see [Types](types.md#conditions-must-be-bool).

## Range

`a..b` is a half-open range (`a` inclusive, `b` exclusive) and `a..=b` includes
`b`. Ranges are used by `for`, and also evaluate to an array of the integers in
the range:

```crush
for i in 2..5 {
    print(i)
}
let r = 1..5
print(r)
print(1..=3)
```

<!-- check: output -->
```text
2
3
4
[1, 2, 3, 4]
[1, 2, 3]
```

An empty or reversed range (`5..2`) produces no iterations. Both bounds may be
expressions: `for i in 0..len(items)`. There is no `range()` function.

## Pipeline

`x |> f` calls `f(x)`; `x |> f(y)` calls `f(x, y)`. Chains read left to right.
The right side must be a *name*: a user-defined function, or a variable holding a
function value such as a lambda (an inline `|x| ...` literal on the right is a
parse error; bind it with `let` first):

```crush
fn inc(x) {
    return x + 1
}
fn dbl(x) {
    return x * 2
}
fn add(a, b) {
    return a + b
}

let triple = |x| x * 3

print(3 |> inc |> dbl)
print(3 |> add(4))
print(3 |> triple)
```

<!-- check: output -->
```text
8
7
9
```

Piping into a **capability** such as `str.trim` or `conv.to_str` is rejected
(`Pipeline right side must be function`); wrap it in a function first:

<!-- check: error -->
```crush
print("  hi  " |> str.trim)
```

## Bitwise

`&`, `|`, `^`, `<<`, `>>` and unary `~` work on `Int` (since 0.14, CRUSH-378), with
Python's precedence: shifts bind looser than `+`/`-`, then `&`, then `^`, then `|`,
all tighter than comparisons. `>>` is an arithmetic shift (it keeps the sign).

```crush
print(6 & 3)
print(6 | 3)
print(6 ^ 3)
print(1 << 4)
print(-1 >> 1)
print(~5)
print(1 + 2 << 1)
print(12 & 10 | 1 ^ 3)
print(5 & 3 == 1)
```

<!-- check: output -->
```text
2
7
5
16
-1
-6
6
10
true
```

They take `Int` operands only: `true & false` or `1.5 & 1` is a compile error
(`bitwise operators take int operands`). A shift that leaves the 64-bit range, or
a negative shift count, is a run-time error (`arithmetic overflow`), like other
`Int` overflow:

<!-- check: runfail arithmetic overflow -->
```crush
print(1 << 63)
```

`|x| ...` still starts a lambda, and a `|` inside a lambda's body is a bitwise or:

```crush
let f = |x| x | 1
print(f(4))
```

<!-- check: output -->
```text
5
```

## Not available

There is no ternary `a ? b : c`, no null-coalescing `??`, and no `**`.

## Precedence (high → low)

| Level | Operators |
|---|---|
| 1 | `()`, `.`, `[]` — call, field access, indexing |
| 2 | unary `-`, `!`, `~` |
| 3 | `*` `/` `%` |
| 4 | `+` `-` |
| 5 | `<<` `>>` |
| 6 | `&` |
| 7 | `^` |
| 8 | `\|` (bitwise or) |
| 9 | `<` `>` `<=` `>=` |
| 10 | `==` `!=` |
| 11 | `&&` / `and` |
| 12 | `\|\|` / `or` |
| 13 | `\|>` |

```crush
print(2 + 3 * 4)
print((2 + 3) * 4)
print(1 + 1 == 2 && 2 * 2 == 4)
```

<!-- check: output -->
```text
14
20
true
```

## Next Steps

- **[Control Flow](control_flow.md)**
- **[Functions](functions.md)**
