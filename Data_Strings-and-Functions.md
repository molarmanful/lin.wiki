In lin, functions are strings. This means that:

- To make a function, simply make a string.
- Functions can be manipulated in the same way that strings can.

This is possible because of lin's use of the stack and RPN, which make function parameters generally unnecessary. As such, every function more or less boils down to a series of numbers and keys waiting to be executed.

# Constructing Strings

## Literals

```
"abc def 1+\"5\""
```

Literals are always single-line. Double quotes within strings must be escaped.

## `\` keys

```
\abc \def

RESULT: "abc" "def"
```

## Lambdas

```
( a asdf 5 9 )

RESULT: "a asdf 5 9"
```

Surrounding an expression with commands `(` and `)` will push that expression as a space-separated string. This string can then be used in the same way that lambdas or anonymous functions might be used in other programming languages.

Compared to literals, lambdas are more whitespace-restricted and are parsed prior to being pushed to the stack. However, they tend to be more readable/intuitive and are easier to nest than literals.

## IDs

```
\a :: 5 a
#a 2^ 1+

RESULT: 26
```

Using `#` keys alongside ID retrieval functions like `::` allows for named strings/functions.

## `lns`

```
\@ lns
asdf
efg
hig
@

RESULT:
"asdf
efg
hig"
```

`lns` allows for the creation of multiline strings by joining subsequent lines until the end string (in the above example, `@`) is found. Once the string is constructed, any code after the end string will be executed before regular program flow resumes.

```
1 \@ lns 3 "finally"
first
@ 2 "then"

RESULT: 1 "first" 2 "then" 3 "finally"
```

# Executing strings

```
( 1 1+ ) es

RESULT: 2
```

The command `es` executes the string at the top of the stack.