# Str

Welcome on the nixt standard library "str" wiki page

## str:substr

- @n: str:substr
- @d: Gets a substring from str
- @p: str -> the string to process
- @p: s -> the starting index
- @p: e -> the ending index
- @r: string

### Example:

```lisp
(let foo "Hello, World !")
(print (str:substr foo 7 31415)) # World !
```

## str:split

- @n: str:split
- @d: Splits a string on a delimiter
- @p: str -> The string to process
- @p: d -> The delimiter to split the string on
- @r: list

### Example:

```lisp
(let bar "foo bar moo")
(print (str:split bar " ")) # [foo, bar, moo]
```

## str:cat

- @n: str:cat
- @d: Concatenates elements into a string
- @p: *args -> the elements to concatenate
- @r: string

## Example:

```lisp
(let foo (str:cat "Hello, " "World !" 5 nil true false))
(print foo) # Hello, World !5niltruefalse
```