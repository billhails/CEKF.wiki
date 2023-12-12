Variables are immutable. They can be created by assigning a value, but it is illegal to redefine a variable in the same scope:
```
x = 12; // ok
x = 14; // error
```
but
```
y = 12; // ok
{
    y = 14; // ok
}
y; // 12
```

The language does not permit variable assignment.

Next: [Lists](Lists)