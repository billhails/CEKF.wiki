Namespaces are separate files that can be accessed by using the `link` statement in the `let` part of a file. For example

```
let
    link "maybe.fn" as maybe;
in
    print(maybe.some("fun"))
```

prints `some("fun")`

The `as` part is *not* optional, in this example it defines the symbol `maybe` to be the namespace populated with the
contents of the nominated file. The functions, types and type constructors defined in that file become available
by prepending them with the namespace and a dot.

Files to be imported as namespaces must begin with the keyword `namespace` and consist only of `typedef`s, functions
and declarations at the top-level.
No nests or `let`/`in` constructs are valid at the top-level of a namespace file. User-defined print functions
(see [Print](Print)) are valid in namespaces.

The path to the file to be linked is initially taken as relative to the parent file, but additional directories to be
searched can be supplied on the command line with the `--include=dir` option.

Next: [Built-Ins](Builtins)