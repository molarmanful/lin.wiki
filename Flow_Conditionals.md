```
1 dup ( 5+ ) e&

RESULT 6
```
```
0 dup ( 5+ ) e|

RESULT 5
```
```
\x :: ;
1 dup x ;
0 dup x
#x ( 1+ ) ( 1- ) e?

RESULT 2 1_
```

`e&` performs `es` if the popped item is truthy. `e|` performs `es` if the popped item is truthy. `e?` follows the form `[truthy func] [falsy func] e?`, executing one of the functions depending on the truthiness of the popped item.