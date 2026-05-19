> Chronological Backtracking means exactly that: winding back the clock to a previous stage in the computation.
It has numerous applications, particularly in complex problem-solving where the problem space must
be searched.

The language supports chronological backtracking with three keywords: `then`, `back` and `cut`. `then` behaves
syntactically as a right associative binary operator. It evaluates and returns its lhs, but if backtracked to,
it evaluates and returns its rhs. The keyword `back` causes immediate backtracking. `cut` is an optimization
discussed later. For `then` and `back`, here's an example from the
tests:
```
let
    fn require(condition) {
        condition or back
    }

    fn one_of {
        ([]) { back }
        ( h @ t) { h then one_of(t) }
    }
in            
    x = one_of([1, 2, 3, 4, 5]);
    require(x == 4);
    assert(x == 4);
```
The function
`one_of` is defined to first return the head of its argument list, then if backtracked to it recurses on
the tail of the list.

The `let` body then defines `x` to be `one_of` the numbers 1, 2, 3, 4 or 5, then `require`s that
x be 4 (which repeatedly backtracks into `one_of` until `one_of` returns 4) then the `require`
succeeds and the expression prints `x` which is now 4.

Here's a more interesting example, generating Pythagorean triples where x squared plus y squared equals z squared.

```
fn integers_from(n) {
   n then integers_from(n + 1)
}

fn integers_between(lower, upper) {
    require(lower <= upper);
    lower then integers_between(lower + 1, upper);
}

fn pythagorean_triples() {
    z = integers_from(1);
    x = integers_between(1, z);
    y = integers_between(x, z);
    require(x ** 2 + y ** 2 == z ** 2);
    [x, y, z];
}
```

The first call to `pythagorean_triples` returns the list `[3, 4, 5]`, but if repeatedly backtracked through
will continue to produce all pythagorean triples. Note that `then` does not evaluate its rhs until it is
backtracked through, so `integers_from` is not a runaway recursion.

It should be pointed out that chronological backtracking is far more than some kind of `try/throw/catch`.
In some sense it is like `try/throw/catch` but unlike `try/catch` the `then` can be done at any chronologically
previous point in the process, not just below some stack-based scope. A `back` will backtrack to the most
recently executed `then` anywhere in the code.

`require`, `one_of` and others are pre-defined in the `ambutils.fn` namespace.

## Cut

`cut` is an optimization that allows you to "commit" to a particular choice. Example:

```bash
$  ./bin/fn --exec='print (1 then 2) then 3; back'
1
2
3

$  ./bin/fn --exec='print ((cut 1) then 2) then 3; back'
1
3
```

### without cut

```text
            +-----------+
  +--------+|+------+   |
  v        |vv      |   |
then +--- then +--- 1   |
     |         |        |
     |         +--- 2 --+
     |
     +--- 3
```

### with cut

```text
  +---------------------+
  v                     |  
then +--- then +--- cut 1
     |         |
     |         +--- 2
     |
     +--- 3
```

Note `cut 1` produces `1` but discards the inner `then` (which is not yet exhausted) instead backtracking immediately to the outer `then` which having already produced its lhs, produces `3`.

Another example:

```shell
$ ./bin/fn --exec='print (cut 1 then 2) then 3; back'
1
2
```

This time the `cut` encloses the inner `then` which is unaffected and produces both values, while the outer `then` is bypassed.

```text
then +--- cut +--- then +--- 1
     |                  |
     |                  +--- 2
     +--- 3                  |
                             |
<----------------------------+
```

After the inner `then` is exhausted having produced both `1` and `2`, control backtracks through the cut which skips over the outer `then`.

> Under the hood `then` and `back` are an implementation of the construct `amb` from the classic
> [SICP (Ch 4, S 3)](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/full-text/book/book-Z-H-28.html#%_sec_4.3), while `cut` is based on the `!` operator from [Prolog](https://en.wikipedia.org/wiki/Cut_(logic_programming)).

How it works, if you're interested. Apart from the normal continuation common in many functional languages, F♮ carries a second `back` continuation. That gets passed around as a hidden argument through both calls to functions and calls to the normal continuation.
The only constructs that interact with it are `then`, `back` and `cut`. `then` evaluates its lhs and passes its result to its
normal continuation, along with a new `back` continuation that will evaluate its rhs and pass the result to the forward continuation
along with the original `back` continuation. True to its namesake `back` invokes this `back` continuation.

On the CEKF path of the compiler, all that needs to happen is that `cut` pops that `back` continuation register.

On the CPS compiler path it's just a bit more complicated:

* The CPS `back` continuation takes a boolean `skip` argument that the continuation installed by `then` inspects.
* If `skip` is `true` then instead of its normal call-forward, it immediately invokes its `back continuation, passing it `false`.
* `cut` forwards a new `back continuation that will invoke the previous `back` continuation passing it a `true` value.
* `back` calls the `back` continuation passing it `false`.

Next: [Namespaces](Namespaces)