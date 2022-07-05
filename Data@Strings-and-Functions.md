In lin, functions are strings. This means that:

- To make a function, simply make a string.
- Functions can be manipulated in the same way that strings can.

This is possible because of lin's use of the stack and RPN, which make function parameters generally unnecessary. As such, every function more or less boils down to a series of numbers and keys waiting to be executed.

# `\` keys

```
\abc \def

RESULT: "abc" "def"
```

# Lambdas

```
( a asdf 5 9 )

RESULT: "a asdf 5 9"
```

Surrounding an expression with commands `(` and `)` will push that expression as a space-separated string. This string can then be used in the same way that lambdas or anonymous functions might be used in other programming languages.

# IDs

```
\a :: 5 a
#a 2^ 1+

RESULT: 26
```

Using `#` keys alongside ID retrieval functions like `::` allows for named strings/functions.