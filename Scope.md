By default, lin doesn't automatically create new variable scopes - e.g. within functions. However, it is possible to manually define scopes using `${ ... }$` or `$( ... )`.

Scopes are relatively straightforward: more local variables override less local variables.

```
1 \a si ;
${ 3 \a sL 2 \a sl \a gi \a gl }$

RESULT: 3 2
```

## `sl` vs. `sL`

`sl` sets the variable within the current scope, while `sL` first tries to override the closest-scoped existing variable of the same name.

## Emulating Arguments

```
5 $(.#a .a 3 ^ ) es

RESULT: 125
```

We can use `$( ... )` in conjunction with `.#` (equivalent to `sl`) to create named lambda "arguments" with proper scoping.