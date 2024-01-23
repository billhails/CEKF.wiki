# Printing

The `print` function will print a value.

Typedefs will print showing their constructors, so `true` and `false` will display as `true` and `false` etc.
*provided* that the `print` function is in the scope of the `typedef`. Outside of that scope it will print a
generic vector representation of the structure without type information (there is no run-time type information).

Next: [Here](Here)