It would be nice to write a book on automated theorem provers. There are two aspects to this I need to think about:
1. What topics would be discussed?
2. What tools would I use to write this book?

# Topics

I like how John Harrison implements algorithms in OCaml, but (a) I prefer Haskell, and (b) people in automated theorem proving are mistrustful of their tools. It seems I would need to specify the language used, and either leave axiomatic semantics (and hope Haskell has no bugs) or roll my own functional language. This snowballed into, at best, five volumes forming a circle of dependencies...well, two circles (`0 -> 1 -> 2 -> 3 -> 1` and `0 -> 1 -> 2 -> 4 -> 0`):

0. Foundations of Mathematics (Depends on 4)
   - Mathematical Preliminaries
   - Formal Systems
     - Syntax, Grammar
       - Chomsky Hierarchy
       - Presentation of syntax (BNF, etc.)
     - Semantics
     - Evaluation
     - References
       + Ray Toal's [Notes on Formal Systems](http://cs.lmu.edu/~ray/notes/formalsystems/)
       + Peter Suber's [Course on Logical Systems](http://legacy.earlham.edu/~peters/courses/logsys/lshome.htm)
   - Logic
     - Propositional Logic
     - First-Order Logic
     - Higher Order Logic
   - Type Theory
     - Pure Lambda Calculus
     - Simply-Typed Lambda Calculus
     - Godel's System T 
       + Benedict Eastaugh, [Developing arithmetic in Gödel's system T](http://extralogical.net/articles/arithmetic-godel-system-t.html)
       + Gilles Dowek, [Godel's System T as a precursor of modern type theory](http://www.lsv.fr/~dowek/Philo/godel.pdf)
       + [Godel’s System T Revisited](https://nms.kcl.ac.uk/maribel.fernandez/papers/TCS10.pdf)
     - Lambda Cube
       - λ2 = System F (needed for 1)
         - Pierce, _TAPL_ ch. 23-25
       - λΠ/λP (or whatever it is called elsewhere --- needed for automated theorem proving)
         - Martin Hofmann, [Syntax and Semantics of Dependent Types](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.36.8985)
         - Frank Pfenning (2002). ["Logical frameworks – a brief introduction"](http://www.cs.cmu.edu/~fp/papers/mdorf01.pdf)
       - Calculus of Constructions = System F + λP + λ<u>ω</u>
         - Thierry Coquand, Gérard Huet, [Calculus of Constructions](https://hal.inria.fr/inria-00076024/en/)
         - [How do you get the Calculus of Constructions from the other points in the Lambda Cube?
](https://cstheory.stackexchange.com/q/36054/12086)
     - Lambda-typed lambda calculus
       - ΛΔ (de Bruijn, "Generalizing Automath by means of a lambda-typed lambda calculus") which generalizes Nederpelt's Λ system
       - λ<sup>λ</sup> (de Groote's [Defining λ-Typed λ-Calculi by Axiomatizing the Typing Relation](https://members.loria.fr/PdeGroote/papers/stacs93.pdf))
       - Matthias Weber, [An extended type system with lambda-typed lambda-expressions (extended version)](https://arxiv.org/abs/1803.06488), 150 pages
     - Homotopy Type Theory
       - Basically, if we replace what de Bruijn calls "Book Equality" `Is(Type, Term, Term)` with homotopy equivalence, we get HoTT
1. Implementing a Functional Language (depends on 0, 3)
   - Implement a checker for lambda calculus (viz. System F)
   - Abstract Machines
     - SECD
       + [A Rational Deconstruction of Landin's SECD Machine](http://www.brics.dk/RS/03/33/)
       + Mads Sig Ager, Olivier Danvy, Jan Midtgaard, "A functional correspondence between call-by-need evaluators and lazy abstract machines". _Information Processing Letters_ **90** (2004) 223–232
     - STG
   - Core Functional Language
     - GHC Core (Haskell's pipeline is basically: `Haskell Code -> Core -> STG -> C-- or LLVM IR -> Machine code`) 
       + [Dive into GHC: Targeting Core](http://www.stephendiehl.com/posts/ghc_03.html)
       + [Reading GHC Core](https://stackoverflow.com/q/6121146/1296973)
       + [A formalization of GHC’s core language](https://typesandkinds.wordpress.com/2012/12/03/a-formalization-of-ghcs-core-language/)
       + [An External Representation for the GHC Core Language](https://downloads.haskell.org/~ghc/7.8.1/docs/html/users_guide/an-external-representation-for-the-ghc-core-language-for-ghc-6.10.html)
       + Stanford page on [A Haskell Compiler](http://www.scs.stanford.edu/11au-cs240h/notes/ghc.html)
     - Generic Functional Language Core
       + [Verified Low-Level Programming Embedded in F*](https://arxiv.org/abs/1703.00053)
       + [Compiling Purely Functional Structured Programs](https://arxiv.org/abs/1703.05227v2)
       + [Space Improvements and Equivalences in a Functional Core Language](https://arxiv.org/abs/1802.06498), 15 pages
   - Syntactic Sugar
2. Automated Theorem Provers (depends on 0, 1)
   - Logic-based algorithms
     - Propositional logic, boolean satisfiability
     - First-order logic
       - Syntax & Semantics
       - Satisfiability algorithms
         - Herbrand based ones (resolution, tableaux)
         - Davis-Putnam family
         - Model Resolution
   - Type theoretic algorithms
     - Type checking
   - Interactive Theorem Provers
3. Certified Programming Using Automated Theorem Provers (depends on 2)
4. Verifying Mathematics (depends 0, 2)

# Tools

As far as the actual writing, should one use Markdown or LaTeX? Ideally the book would be in "some format" which can be presented in static HTML and pdf. Pandoc might be the right tool for the job...

- How to handle inference rules in html?