# Printing

The `print` function will print a value.

Typedefs will print showing their constructors, so `true` and `false` will display as `true` and `false` etc.
*provided* that the `print` function is in the scope of the `typedef`. Outside of that scope it will print a
generic vector representation of the structure without type information (there is no run-time type information).

## Implementation

Although out of scope for a description of the language, I think the implementation is pretty cool, so I'll
talk about it a bit here.

Consider a fairly complex typedef like a tree:

```
typedef tree(#k, #v) { leaf | node(tree(#k, #v), #k, #v, tree(#k #v)) }
```

in order to print this, we need to generate a function that knows its structure, and call that.

However this function can't know the types of `#k` and `#v` at compile time, so will need to be
passed those at run-time. This is a great candidate for [currying](currying). If we arrange that all such
print functions take the think to be printed last, for example:

```
fn print$tree(printK, printV, tree) {
    ....
}
```

Then at the point the print function is being type-checked, it can be invoked with all but the
last argument, specialising it for the particular types in that use case and returning a function
of one argument that will print it.

```
printer = print$tree(print$string, print$int)
```
The advantage of doing it this way is that those argument functions have exactly the same
behaviour, so when printing a tree of strings to lists of `foo` it's just

```
printer = print$tree(print$string, print$list(print$foo))
```

And the type checker helpfully does all of this for you at the point of the print call,
while the types are known.

Next: [Here](Here)