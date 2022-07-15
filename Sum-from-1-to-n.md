# Problem

Given a number *n*, get the sum of numbers from 1 to *n*.

# Approaches

## Gauss

```
1000 ; outln
dup 1+ * 2/
```

## Range

```
1000 ; outln
orang \+ fold
```

## Recursion

```
1000 ; outln
dup 1- dup \@ e& +
```

## Recursion with Scoped Variables

```
1000 ; outln
${.#n .n 1- dup \@ e& .n + }$
```

## `e*`

```
1000 ; outln
dup ( 1- tuck + swap ) over e* pop
```

## `e*` without Stack Manipulation Commands

```
1000 ; outln
.\n0.\s (.n1-.\n.s.n +.\s ).n e*.s
```

## `ew`

```
1000 ; outln
dup \dup ( 1- tuck + swap ) ew pop
```