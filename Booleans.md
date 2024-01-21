```
true and false;
```
is `false`. You receive similarly sensible results for `or`, `not` and `xor`, and comparison operators return boolean values:
```
10 < 12 and 12 < 14; // true
```

Evaluation of boolean operators is short circuited appropriately so `true or something` will not
evaluate `something`.

## Comparison Operators

The standard comparison operators are available. They require that the types of their arguments agree,
and all types can be compared (sometimes somewhat arbitrarily, for example `false < true`.) The operators are:

| op   | name                     |
|------|--------------------------|
| `==` | equal to                 |
| `!=` | not equal to             |
| `<`  | less than                |
| `>`  | greater than             |
| `<=` | less than or equal to    |
| `>=` | greater than or equal to |

When comparing user defined types they sort in the order they are declared in.

## "Spaceship" Operator

Other than the true boolean comparison operators, there's also a "spaceship" binary comparison operator `<=>` which returns
one of three values: `lt`, `eq` or `gt`. This is obviously more efficient in certain circumstances, especially when comparing
deeply nested structures, and works well with a `switch` statement:

```
switch (a <=> b) {
  (lt) { do stuff if a < b }
  (eq) { do stuf if a == b }
  (gt) { do stuff if a > b }
}
```

> The previous prototype had three-valued logic with a third "unknown" value, I decided that is a bit too awkward for the base language, and anyway given that the booleans are not actually primitives (they are defined in a standard prelude) it shouldn't be too hard to implement a three valued logic in a library later on.

Next: [Conditionals](Conditionals)