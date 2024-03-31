Functions can be [curried](https://en.wikipedia.org/wiki/Currying), For example:
```
let
    fn map(f, l) {
        if (l == []) {
            []
        } else {
            f(<l) @ map(f, >l)
        }
    }

    fn mul(x, y) {
        x * y
    }
in
    map(mul(2), [1, 2, 3, 4]); // [2, 4, 6, 8]
```

Note that `mul` is defined with two arguments but called with only one, resulting
an a closure that accepts the second argument and performs the computation.

> There are better ways to write `map`, see later.

Next: [Pattern Matching](Pattern-Matching)