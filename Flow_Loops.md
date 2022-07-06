# Recursion

```
\a :: 1 a

\a 1+ a
```
```
\a :: \b :: 1 a

\a 1+ b
\b 2+ a
```

Perhaps the simplest way to create loop constructs is to use recursion. This can be done with named functions or multiline commands. The above snippets could be reimplemented with multiline commands as such:

```
1 ;
1+ @
```
```
1 ;
1+ ;
2+ ;;
```

Thanks to tail-call optimization, it is possible to create infinite recursion without stack overflow. See [this writeup](https://github.com/molarmanful/lin/blob/master/docs/programflow.md) to see how the call stack works with TCO.

# Commands

```
1 ( dup 1+ ) 9e*

RESULT: 1 2 3 4 5 6 7 8 9 10
```
```
1 ( dup 10 < ) ( dup 1+ ) ew

RESULT: 1 2 3 4 5 6 7 8 9 10
```

Alongside recursion, lin provides built-in commands to emulate loop structures found in other languages. `e*` repeats a function *n* times. `ew` is similar to while loops in other languages, following the structure `[cond func] [body func] ew` - while the popped item is truthy after executing the condition function on the stack, execute the body function.