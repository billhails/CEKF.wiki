You can define your own prefix, infix and postfix operators.
Here's an example I've already added to the preamble:

```
fn factorial (n) {
    let
        fn h {
            (0, a) { a }
            (n, a) { h(n - 1, n * a) }
        }
    in
        h(n, 1)
}

operator "_!" 13 factorial;
```

and an example:

```
$ ./cekf --exec='print 100!'
93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000
```

because every language should have a postfix factorial operator!

I've also removed special treatment for `@`, `@@`, prefix `<` and prefix `>` from the parser and put them
in the preamble as

```
operator "_@_" right 10 cons;
operator "_@@_" right 9 append;
operator "_<=>_" none 5 COMPARISON;
operator "<_" 6 car;
operator ">_" 6 cdr;
```

General form is `[export] operator "<pattern>" [<associativity> default none] <precedence> <implementation>`

The syntax is pretty self explanatory I think, the string in quotes is a pattern, where underscores are
placeholders for arguments, so `"~_"` is prefix `~`, `"_+_"` is infix `+`, `"_!"` is postfix `!` etc.
You can also embed more complex syntax, for example `operator "_[_]" left 5 lst.nth;` should allow list indexing like `lst[3]`.
Associativity is `left`, `right` or `none` and defaults to `none`.
the number is precedence and I'll need to document
the precedence of the core operators when they settle down but for now you can look in
[`src/pratt_parser.c`](https://github.com/billhails/CEKF/blob/main/src/pratt_parser.c).
The quoted operator can be anything that doesn't include whitespace and doesn't start with a digit or an
open or close parenthesis (Unicode general category "Ps" or "Pe").

The semantics are also pretty self-evident, for example `a @ b` gets transformed to `cons(a, b)` so the
`cons` in the infix declaration is just an expression that gets applied to its (two) arguments. Anything
that works in the place of a function can be used, specifically type constructors, macros and anonymous functions.

## Exporting and importing operators

Operators live in lexical scope like other definitions. You can export operators from a namespace and import them elsewhere.

Export all operators defined in a namespace:

```
namespace

fn negate(x) { 0 - x }
operator "-_" 13 negate;

fn plus(a, b) { a + b }
operator "_plus_" left 100 plus;

fn squared(x) { x * x }
operator "_squared" 120 squared;

export operators;
```

Selective export during definition:

```
export operator "-_" 13 negate;
export operator "_plus_" left 100 plus;
```

Import in another file:

```
let
    link "lib.fn" as ops;
    import ops operators;             // or import ops operator "~_"; etc.
in
    assert(~5 == -5);
    assert(2 plus 3 == 5);
```

Conflicts are reported clearly (with file/line):

- `import redefines infix operator plus`
- `import defines infix operator plus over existing postfix operator`
- `namespace ops did not export postfix 'squared'`

## Scoping and shadowing

Imported operators are visible in their scope. Inner scopes can shadow them with local definitions; when the inner scope ends, the original import is visible again.

```
let
    link "lib.fn" as ops;
    import ops operator "_plus_";
in
    assert(2 plus 3 == 5);
    {
        let
            fn times(a, b) { a * b };
            operator "_plus_" left 100 times;   // shadow
        in
            assert(2 plus 3 == 6);
    }
    assert(2 plus 3 == 5);
```

## Hygiene

At the point an operator is defined (or imported), the compiler generates a hygienic wrapper and binds the operator to it. Calls to the operator go through this wrapper, capturing the implementation at the definition site and preventing accidental capture by local bindings in importing scopes.

```
let
    link "lib.fn" as ops;
    import ops operator "~_";
    import ops operator "_plus_";

    // Local function with same name as library's prefix callee (negate)
    fn negate(x) { 999 };
in
    assert(2 plus 3 == 5);   // imported infix plus
    assert(~5 == -5);        // calls library negate, not the local one
```

Note: once an operator symbol like `plus` is imported as an operator, it lexes as an operator token in that scope; you cannot (and need not) also define a function named `plus` there.

A few caveats:
1. You can't redefine an existing operator with the same fixity.
2. Because of the way parsing works you can't declare the same operator as both infix and
   postfix (the other two combinations, prefix-infix and prefix-postfix are fine).
3. If you define an operator with the same name as an existing function it will mask the
   function (but can still be used as an operator).

Next: [Macros](macros)