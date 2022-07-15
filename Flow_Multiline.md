Normally, lin only executes the first (or more programmatically, "0th") line of the program and doesn't touch the other lines.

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