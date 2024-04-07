The special construct `here` takes a function of one argument and passes it the current continuation as a function
of one argument, so that calling that argument function is equivalent to returning through `here`.
An example may make this clearer (or might not, continuations are notoriously tricky to get your head around at first :grin:)

```
let
    fn funky(k) { k(3) }
in
    3 + here fn(k) {
        if (funky(k)) {
            4
        } else {
            5
        }
    }
```
returns `6` (`3 + 3`).

A continuation is first class like any other function and can be passed to other functions,
stored in variables, called later etc. Simply put, continuations are first-class return statements.

The type of `here` is `((#a -> #_) -> #a) -> #a` (see [Type Notation](Type-Notation) for a discussion of `->`).

> `here` is called `call-with-current-continuation`, or [`call/cc`](https://en.wikipedia.org/wiki/Call-with-current-continuation) in other languages.

Next: [Then and Back](Then-and-Back)