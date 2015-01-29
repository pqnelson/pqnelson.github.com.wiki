# Overview

This is my running to do list...

## Automated Theorem Proving

### Fix Typos

Turns out the link to the thesis on my [post](http://pqnelson.github.io/2015/01/15/automated-thm.html) is broken. Fix it.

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