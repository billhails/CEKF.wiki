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

Some effort has been made to allow all data to be sortable:

* When comparing user defined types they sort in the order they are declared in, for example
  after `typedef color { red | green | blue }`, `red < green` and `green < blue`.
* Functions sort (provided they have the same type signature) by their bytecode address.
* Complex numbers do not have a well defined sort order in certain edge cases so I've imposed a fairly arbitrary "tie breaking" mechanism, discussed below.

## "Spaceship" Operator

Other than the true boolean comparison operators, there's also a "spaceship" binary comparison
operator `<=>`, borrowed from Perl, which returns one of three values: `lt`, `eq` or `gt`.
This is obviously more efficient in certain circumstances, especially when comparing
deeply nested structures, and works well with a `switch` statement:

```
switch (a <=> b) {
  (lt) { do stuff if a < b }
  (eq) { do stuf if a == b }
  (gt) { do stuff if a > b }
}
```

The spaceship operator implementation as you might expect is actually used by all the other comparison operators. As mentioned
above this is fairly straightforward for most types, but complex numbers are points on a plane and have no well-defined linear sequence.
In order to allow them to sort the algorithm is as follows:

```
switch(real_part(a) <=> real_part(b), imag_part(a) <=> imag_part(b)) {
    (lt, lt) { lt }
    (lt, eq) { lt }
    (lt, gt) { compare_magnitudes(a, b) }
    (eq, lt) { lt }
    (eq, eq) { eq }
    (eq, gt) { gt }
    (gt, lt) { compare_magnitudes(a, b) }
    (gt, eq) { gt }
    (gt, gt) { gt }
}
```

where `compare_magnitudes` is

```
if (mag(a) < mag(b)) { lt } else { gt }
```

and `mag` is just the distance from the origin on the number plane.

> This might be crazy.

Next: [Conditionals](Conditionals)