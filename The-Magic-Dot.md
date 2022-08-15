```
5 .\a .a .a +

RESULT: 10
```
```
{ 1 .:a 2 .:b }

RESULT: { "a": 1 "b": 2 }
```

The command `.` is odd. It refuses to group into other keys, so `abc.def` is parsed as `abc . def`.

- See [DOTS](https://github.com/molarmanful/lin/blob/master/docs/commands.md#dot) for a list of magic dot aliases.
- `..` is equivalent to `lns`.
- If placed around numbers, `.` acts as a decimal point.
- If placed in front of a string literal, `.` is equivalent to `esc_` and unescapes the string.
- If placed in front of a `?` key, `.` is equivalent to `?`.
- If placed in front of a `??` key, `.` is equivalent to `??`.
- If placed in front of a `?!` key, `.` is equivalent to `?!`.
- If placed in front of a `:` key, `.` is equivalent to `:`.
- If placed in front of a `#` key, `.` is equivalent to `sl`.
- If placed in front of a `\` key, `.` is equivalent to `sL`.
- `.` in front of any other key is equivalent to `gl`.

The difference between `sl` and `sL` is further explained in [Scope](./Scope).