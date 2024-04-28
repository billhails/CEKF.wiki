Standard operators are
* `+` addition
* `-` subtraction and unary negation
* `*` multiplication
* `/` division
* `%` modulus
* `**` exponentiation

F♮ supports the following numeric types:

* arbitrary sized integers - ints are promoted individually to bigints if an arithmetic operation overflows.
* rationals - precision-preserving rational numbers - division of integers where the result is not an integer produces a rational.
* irrationals - floating point numbers.
* complex numbers - `-1 ** (1/2)` results in `1i`, complex numbers can be input as i.e. `(1 + 2i)`.

Plans are afoot to support trig and log functions over the above.

Next: [Booleans](Booleans)