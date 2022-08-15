```
( 34 ) 12 + ;
( 34 ) 12 ++ ;
[ 1 2 3 4 ] ( abcd ) +* ;
( abcd ) [ 1 2 3 4] +*

RESULT:
46
"3412"
[ 1 2 3 4 "abcd" ]
"abcd1 2 3 4"
```

lin is weakly typed and doesn't enforce any type constraints; instead, many commands implicitly convert data as needed. This weak typing sacrifices the rigorousness of type safety for greater expressiveness and comfortable prototyping.