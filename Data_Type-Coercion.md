```
( 34 ) 12 +                -> 46
( 34 ) 12 ++               -> "3412"
[ 1 2 3 4 ] ( abcd ) ++    -> [ 1 2 3 4 "abcd" ]
( abcd ) [ 1 2 3 4] ++     -> "abcd1 2 3 4"
```

lin is weakly typed. lin doesn't enforce any type constraints; instead, many commands implicitly convert data to fit the command. This weak typing sacrifices the rigorousness of type safety for greater expressiveness and comfortable prototyping.