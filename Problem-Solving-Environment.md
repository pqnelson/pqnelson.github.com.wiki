**Goal:** _have an extendible library with a REPL interface to help answer scientific questions._

This is intentionally vague since I don't really know what to include under the rubric "scientific questions" (I'm thinking of physics, chemistry, biology, climate science, etc.).

"Answering questions" is also vague. How much AI is involved? Is this a full-blown Jaynesian robot, or just something along the lines of Mathematica?

# Language Used

Since the scope of such a project remains vague, a Lisp seems well suited to the task. After much deliberation, I've boiled it down to Common Lisp, or possibly a Scheme suited to extensible software (e.g., Guile).

I'm starting with Common Lisp (since its macros are more powerful).

# Similar Work

I was impressed with Gordon Novak's [ISAAC](ftp://ftp.cs.utexas.edu/pub/novak/cs343/isaac/) and his [online physics solver](https://www.cs.utexas.edu/users/novak/physics.html) (c.f., [source code](ftp://ftp.cs.utexas.edu/pub/novak/glarch/)). Something along these lines would be ideal.

Gerald Jay Sussman and Jack Wisdom's _Structure and Interpretation of Classical Mechanics_ is another inspiration. The `scmutils` library synthesizes elements of symbolic computation with numerical analysis, something I would like to emulate (if possible).

# Refining the Problem Statement

We need to introduce some technical terms, whose meaning are mildly vague:
- A **Problem Solving Environment** (or _PSE_) is an interactive computer system (or software) which helps the user answer a specific class of problems (e.g., problems related to PDEs; Matlab has been thought of as a problem solving environment for linear algebra, though I would argue it wasn't quite there yet)
- A **PSE Framework** (or _Problem Solving Environment Framework_) is the means to create a problem solving environment.

I suppose I am thinking about a problem solving environment framework as an extensible programming language.

Ideally, I would like to do things like ask my system to model the temperature of the Earth due to the Sun _symbolically_, and provide _formal proofs_ the symbolic reasoning is correct. That is to say, there is a way to verify the CAS module using a formal theorem prover (of some kind), there is a knowledge-base of physics sufficient to construct the equations relating the Sun's radiance to the temperature of the Earth, and some experimental data to plug in values for the distance of the Earth to the Sun, etc.

It would be nice to ask our assistant if a given differential equation was [stiff](https://en.wikipedia.org/wiki/Stiff_equation) or not.

## Example Problems

- Solve equations algebraically
- ([Novak](http://www.cs.utexas.edu/users/novak/cs378.html)) Write a function `(solveqns eqns vals v)` that attempts to solve the list of equations `eqns` for variable `v` given an association list of values `vals`.
   1. If the desired variable `v` has a value defined in `vals`, the problem is solved, and the value can be returned.
   2. Otherwise, look through the list of equations to see if there is an equation that has _exactly one_ unknown. If so, the equation can be solved for that variable using `solve`, and the value of the variable can be found using `myevalb` with `vals`. Add the new variable and value to `vals` and call `solveqns` recursively to try again.
   3. If all the equations have been examined and none of them can be solved, return `nil`. 
- Give me the trajectory of the Earth around the Sun
  + Give me the trajectory of the Moon around the Earth, in the Sun's frame


## "Correct" Answers

**Goal:** I really want to get "the right answer", even if using Eulerian means (e.g., `(sum n (n 1 infinity)) == -1/12` is permissible).

Unit testing is a great way to make sure I don't break anything. Similarly, pre-conditions and post-conditions are useful to make sure I'm documenting my assumptions.

### Theorem Proving Capabilities

I'm on the fence about this, since it seems like a bit of a stretch. Or, more precisely, it's short term pain for long-term gain.

ACL2 formalizes a [subset of Common Lisp](http://www.cs.utexas.edu/users/moore/acl2/v8-3/combined-manual/index.html?topic=ACL2____PROGRAMMING). This does not include higher-order functions or CLOS, so we may be in a bit of a tight spot here.

### Toy LCF

A simple LCF style prover seems feasible.
My intuition would be to use a CLOS class for theorems.
Formulas would be represented by CLOS classes? Something like

```lisp
(defclass formula ()
  )
(defclass conjunction (formula)
  (clauses :init nil))
...
```

Goals are list of formulas left to be proven.
Tactics transform goals.

**Problem:** I would then need to formalize floating point arithmetic in this newfangled LCF prover.

It would be nice to have something like [Snark](https://github.com/theoremprover-museum/SNARK), with `defclass` hooked into registering a new Snark sort...

- Frederic Peschansk, [A Lisp Way to Type Theory and Formal Proofs](https://hal.archives-ouvertes.fr/hal-01563373/document) introduces [LaTTe](https://github.com/latte-central/LaTTe/), a little proof assistant based on the Calculus of Constructions, its [core.clj](https://github.com/latte-central/LaTTe/blob/master/src/latte/core.clj.md) and [example](https://nextjournal.com/zampino/latte-cantor) seems well documented
  + Its [kernel](https://github.com/latte-central/latte-kernel/) is in a separate repo, which seems odd.

## Math Subtlety

Physics works within the complex numbers implicitly. Branch cuts need to be handled properly.

- John D Cook, [Branch cuts and Common Lisp](https://www.johndcook.com/blog/2016/12/17/branch-cuts-and-common-lisp/) discusses subtleties around, e.g., logarithms with complex numbers

# References
- Sanjiva Weerawarana, [Problem Solving Environments for Partial Differential Equation Based Applications](https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=2157&context=cstech) thesis, Purdue 1994
- Elias N. Houstis, John R. Rice, [On the future of problem solving environments](https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=2486&context=cstech), 2000
- Richard J Fateman, [Problem solving environments and symbolic computation](https://people.eecs.berkeley.edu/~fateman/papers/pse.pdf)
- Richard Fateman's [Building Algebra Systems by Overloading Lisp](https://people.eecs.berkeley.edu/~fateman/generic/overload-small.pdf) (and [code](https://people.eecs.berkeley.edu/~fateman/generic/)), extended version [Building Algebra Systems by Overloading Lisp: Automatic Differentiation](https://people.eecs.berkeley.edu/~fateman/generic/overload-AD.pdf)

## Common Lisp

- [Getting started](https://lispcookbook.github.io/cl-cookbook/getting-started.html)
- [Style Guide](https://lisp-lang.org/style-guide/)
- [Style Guide 2](http://labs.ariel-networks.com/cl-style-guide.html)
- Packages
  + [doctest](https://github.com/johanlindberg/doctest)

## AI

#### Random stuff

- Tailin Wu (MIT), Max Tegmark (MIT), "Toward an AI Physicist for Unsupervised Learning". [arXiv:1810.10525](https://arxiv.org/abs/1810.10525)
- Jeff Clune, "AI-GAs: AI-generating algorithms, an alternate paradigm for producing general artificial intelligence". [arXiv:1905.10985](https://arxiv.org/abs/1905.10985)