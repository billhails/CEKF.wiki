Namespaces are separate files that can be included by using the `import` statement in the `let` part of a file. For example

```
let
    import "maybe.fn" as maybe;
in
    maybe.some("fun")
```

The `as` part is *not* optional, in this example it defines the symbol `maybe` to be the namespace populated with the
contents of the nominated file. The functions, types and type constructors defined in that file become available
by prepending them with the namespace and a dot.

Files to be imported as namespaces must consist only of typedefs, functions and declarations at the top-level.
No nests or `let`/`in` constructs are valid at the top-level. user-defined print functions (see [Printing](Printing))
are also valid in namespaces.