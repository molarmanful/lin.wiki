lin doesn't have separate boolean types; instead, all values can be coerced into 1 for "truthy" and 0 for "falsy." To explicitly coerce values into their truthy equivalent, simply perform logical NOT twice (`! !`).

Falsy values:

```
0 () $U
```