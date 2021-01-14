# Math

Welcome on the nixt standard library "math" wiki page

## math:abs

- @n: math:abs
- @d: Returns the absolute value of a number
- @p: n -> the number to process
- @r: number | nil

### Example:

```lisp
(let n -56)
(print (math:abs n)) # 56
```

## math:inv

- @n: math:inv
- @d: Returns 1/n
- @p: n -> the number to process
- @r: number | nil

### Example:

```lisp
(let n 5)
(print (math:inv n)) # 0.2
```

## math:pow

- @n: math:pow
- @d: Returns the absolute value of a number
- @p: x -> the number to process
- @p: y -> the power
- @r: number

### Example:

```lisp
(print (math:pow 2 8)) # 256
```

## math:sqrt

- @n: math:sqrt
- @d: Returns sqrt(n)
- @p: n -> the number to process
- @r: number

### Example:

```lisp
(print (math:sqrt 64)) # 8
```

## math:max

- @n: math:max
- @d: Returns the maximum value between two values
- @p: x -> the first value
- @p: y -> the second value
- @r: number

### Example:

```lisp
(print (math:max 18 17)) # 18
```

## math:min

- @n: math:min
- @d: Returns the minimum value between two values
- @p: x -> the first value
- @p: y -> the second value
- @r: number

### Example:

```lisp
(print (math:min 18 17)) # 17
```

## trigonometry

- Some trigonometry functions are available (cos, sin, tan, asin, acos, atan)

# Constants

### math:EULER -> the euler constant (~ 2.178)
### math:PI -> Pi (~ 3.1415926535897932)