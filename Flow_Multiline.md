Normally, lin only executes the first (or "0th") line of the program and doesn't touch the other lines.

```
1 1+
This line won't be executed at all
Neither will this one...

RESULT: 2
```

However, it's possible to access and execute other lines with the help of commands.

# Executing Lines

```
1 ; 2
2e@
1+
5 ;;

RESULT: 1 6 2
```

`e@` executes (current line + *n*) line. `;` executes the next line. `;;` executes the previous line. `@` executes the current line.

`;` in particular is quite useful for splitting code into multiple, more readable lines. See [Loops](./Flow_Loops) to see how these commands can be used to create loops.

# Getting Lines

```
0 2g@ ;
1 g; g;;
2

RESULT:
0
"2"
1
"2"
"0 2g@ ;"
```

`g@`, `g;`, and `g;;` push string representations of lines to the stack instead of executing them.

# String Tagging

```
"asdf" ;
"jkl" .a

#a1234

RESULT: "asdf"_0 "jkl"_1 "1234"_3
```

To keep track of multiline executions, lin internally tags strings based on the line they were created on. These tags are viewable during debug modes (`-v`, `-s`, `-i`) as `"[string]"_[tag]`. These tags allow lin to determine which line the function/string should be as treated as when executed. However, this tagging mechanism can be fooled, as shown below when trying to execute a multiline string.

```
\@.. es 7 8
0 2 ; 5 6
3 4
@ 1 0:

RESULT: 1 2 5 6 7 8
```

Here, `5 6` is never executed; upon creation, the string is tagged `_1`, but `1 0:` changes the tag to `_3` while changing the string. As such, `es` treats `0 2 ; 3 4` as being `_3` instead of `_1`.

Fortunately, manual tagging exists to handle these situations:

```
\@.. 1L tag es 7 8
0 2 ; 5 6
3 4
@ 1 0:

RESULT: 1 2 3 4 5 6 7 8
```

Here, `1L tag` means "tag the string with (current line number)+1". Note that manual tagging is only necessary if:

1. The string is manipulated after creation.
2. The manipulations don't exist on the same line as the string's creation.