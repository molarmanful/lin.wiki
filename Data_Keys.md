Technically when parsing code, lin only distinguishes between 3 constructs: numbers, string literals, and keys. Any string of characters that is not a digit, or whitespace will be parsed as a key.

Examples of keys:

```
asdf
+-*/
~
asdljfasdkfjklsadf
```

Examples of non-keys:

```
1234
log2
a e s t h e t i c
._.
```

Keys form all of the building blocks used to create lin programs.

# Syntax Keys

Although still keys, these contain special features that cause them to be evaluated differently.

## `\` Keys

Multi-character keys with a leading backslash `\` will push the rest of the key (without the leading backslash) as a string to the stack rather than evaluating it as a command. For example, `\asdf` will push `"asdf"` to the stack.

## `#` Keys

Multi-character keys with a leading pound symbol `#` signify an ID. Normally, these kinds of keys are ignored; see [Strings and Functions](./Data_Strings-and-Functions) for a use case.

## `.`

See [Magic Dot](https://github.com/molarmanful/lin/wiki/The-Magic-Dot).

# Command Keys

Anything that isn't a syntax key is considered a command key. A full list of such commands can be found [here](https://github.com/molarmanful/lin/blob/master/docs/commands.md); particularly important commands will be discussed in subsequent sections.