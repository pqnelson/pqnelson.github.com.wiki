# Overview

This is my running to do list...

## Automated Theorem Proving

### Negation Normal Form

[Negation Normal Form](http://en.wikipedia.org/wiki/Negation_normal_form) can be checked quickly.

```haskell
isNNF :: Formula -> Bool
isNNF fm = case fm of
  F            -> True
  T            -> True
  Atom x       -> True
  Not (Atom x) -> True
  And p q      -> (isNNF p) && (isNNF q)
  Or p q       -> (isNNF p) && (isNNF q)
  _            -> False
```

### Conjunctive Normal Form

CNF (see [slides](http://www.cse.unsw.edu.au/~meyden/teaching/cs2411/lectures/lecture7.pdf)) can be checked quickly too:

```haskell
isLiteral :: Formula -> Bool
isLiteral fm = case fm of
  F            -> True
  T            -> True
  Atom x       -> True
  Not (Atom x) -> True
  _            -> False

isClauseCNF :: Formula -> Bool
isClauseCNF fm = case fm of
  F            -> True
  T            -> True
  Atom x       -> True
  Not (Atom x) -> True
  Or p q       -> (isClauseCNF p) && (isClauseCNF q)
  _            -> False

--- etc
```