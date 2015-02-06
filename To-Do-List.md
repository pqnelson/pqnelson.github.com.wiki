# Overview

This is my running to do list...

## Automated Theorem Proving

Perhaps it is good to consult Lawrence Paulson's [Lecture notes on Logic and Proof](http://www.cl.cam.ac.uk/teaching/1415/LogicProof/logic-notes.pdf), because he wrote a fairly nifty and concise introduction to normal forms.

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

This is nifty because any proposition of the form `And p (And q (And ... (And r s)))` is a tautology if and only if `p`, `q`, ..., `r`, and `s` are all tautologies (and in CNF, that means for each atom in `p`, its negation **must** be in `p`). This can be checked quickly (linearthmically?).

The problem, as we must have a conservation of misery, is to convert any proposition to CNF takes exponential time.

- Jon Freeman [On Conjunctive Normal Form Satisfiability](http://repository.upenn.edu/cgi/viewcontent.cgi?article=1354&context=cis_reports)
- Rainer Schuler, "An algorithm for the satisfiability problem of formulas in conjunctive normal form" [paywalled](http://www.sciencedirect.com/science/article/pii/S0196677404000768)

### Davis-Putnam Algorithm

Write up an outline of this method...

- Davis, Martin; Putnam, Hilary (1960). "A Computing Procedure for Quantification Theory". *Journal of the ACM* **7** (3): 201–215.