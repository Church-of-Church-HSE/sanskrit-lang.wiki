Welcome to the scicomp-lang wiki!

# Syntax sketches

## To be implemented now

```
# This is a comment

# This is a function
id (x : Int) : Int := x  # Int is a built-in integral type of arbitrary precision
# This function does the same
id' (x : Int) := x
# And this, too
id'' x : Int := x

# A -> B is a type of functions from A to B
dup (x : Int) (f : Int -> Int) := f (f x)
# Lambdas are written as `| arg => expr` (subject to discussion)
dup' (f : Int -> Int) : Int -> Int := | x => f (f x)

main : Int = dup -1 | x => x * 2
```

## In the future

- [ ] Import syntax (and import architecture)
- [ ] Custom binary operators
- [ ] Macros / tactics

# IR sketches

## To be implemented now

[A-normal form](https://en.wikipedia.org/wiki/A-normal_form) with the following extensions:

```
EXP ::= VAL | let VAR : TYPE = RHS in EXP
RHS ::= VAL | VAL VAL | VAL + VAL | VAL * VAL
VAL ::= VAR | lam VAR. EXP
TYPE ::= Int | TYPE -> TYPE
```

## In the future