```
true and false;
```
is `false`. You receive similarly sensible results for `or`, `not` and `xor`, and comparison operators return boolean values:
```
10 < 12 and 12 < 14; // true
```

Evaluation of boolean operators is short circuited appropriately so `true or something` will not
evaluate `something`.
