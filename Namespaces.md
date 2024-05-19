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