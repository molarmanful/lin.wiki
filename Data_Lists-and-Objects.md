# Lists

```
[ 1 2 3 4 ]
[ 1 [ 2 [ 3 ] ] 4 ]
```

Lists can be constructed using the commands `[` and `]`. Lists can be treated as stacks, which explains this behavior:

```
[ 1 2 + 3 4 - ]

RESULT: [ 3 1_ ]
```

To execute stack commands on a list that is at the top of the stack, use the command `'`.

```
[ 1 2 3 4 ] ( swap 9 ) '

RESULT: [ 1 2 4 3 9 ]
```

## Iterators

Iterators are a special form of list that are equivalent to lazy lists in other languages. Unlike lists, iterators cannot be treated as stacks, and computation of each iterator item is delayed until needed (hence the term "lazy list"). Thanks to their lazy nature, however, iterators can be used to represent infinite lists; in addition, iterators can increase efficiency by only performing necessary computations.

```
$` ( 3* ) `' ( 2% ) `# 10`t `_

RESULT: [ 3 9 15 21 27 33 39 45 51 57 ]
```

Commands that start with <code>`</code> are generally meant for manipulating iterators.

# Objects

```
{ 1 \a : 2 \b : }
```

Much like objects or dicts in other languages, lin's objects are collections of key-value pairs. During construction, key-value pairs are created using the command `:`.