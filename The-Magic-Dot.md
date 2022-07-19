```
5 .\a .a .a +

RESULT: 10
```
```
{ 1 .#a 2 .#b }

RESULT: { "a": 1 "b": 2 }
```

The command `.` is odd. It refuses to group into other keys, so `abc.def` is parsed as `abc . def`.

- `..` is equivalent to `lns`.
- If placed around numbers, `.` acts as a decimal point.
- If placed in front of a string literal, `.` is equivalent to `esc_` and unescapes the string.
- If placed in front of a `#` key, `.` is equivalent to `sl` and sets a variable to the top item on the stack.
- If placed in front of a `\` key, `.` is equivalent to `sL` and sets a variable to the top item on the stack (without overriding existing scoping rules).
- `.` in front of a non-`\` key is equivalent to `gl` and pushes the variable's value onto the stack.
- Inside `{` and `}`, `.#` is equivalent to `:` and creates key-value pairs.

The difference between `sl` and `sL` is further explained in [Scope](./Scope).