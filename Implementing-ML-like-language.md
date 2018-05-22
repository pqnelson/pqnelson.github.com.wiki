Simon Peyton Jones's book [The Implementation of Functional Programming Languages](https://www.microsoft.com/en-us/research/publication/the-implementation-of-functional-programming-languages/) is worth reading, it discusses implementing an ML-like programming language, compiling it to lambda calculus, then discusses optimizations. [CAML Light](https://caml.inria.fr/caml-light/index.en.html) realizes aspects of the book, compiling to the Categorical Abstract Machine (CAM). It might be worth while to look at this in greater detail.

- [Algebraic Data Types](#adt)
- [Abstract Machines](#abstract-machines)
  - [Stack Machine](#stack-machine)
  - [Categorical Abstract Machine](#cam)
  - [Three Instruction Machine](#tim)
  - [G-Machine](#g-machine)
  - [STG](#stg)
    - [STG Expressions](#stg-expressions)
  - [Gofer's Machine](#gofer-machine)
- [Reading List](#reading-list)
- [C is the _Lingua Franca_](#cee)

<a name="adt" />

# Algebraic Data Types

- [What is the preferable memory layout of Algebraic Data Types?](https://stackoverflow.com/q/37417782/1296973) SO thread
- [Memory footprint of Haskell data types](https://stackoverflow.com/q/3254758/1296973)

How it seems to work under the hood is:

```haskell
data Tree = Empty
          | Leaf Int
          | Node Tree Tree

depth :: Tree -> Int
depth Empty = 0
depth (Leaf n) = 1
depth (Node l r) = 1 + max (depth l) (depth r)
```

Loosely speaking, this is "the same" as the following code:

```c
typedef struct tree tree;

enum {Tree_Empty, Tree_Leaf, Tree_Node} Tree_constructor;

typedef struct {} Empty;
typedef struct { int leaf; } Leaf;
typedef struct { tree *t1; tree *t2; } Node;

struct Tree {
    enum Tree_constructor constructor;
    union {
        Empty *empty;
        Leaf *leaf;
        Node *node;
    }
};

int depth(struct Tree *tree) {
    switch(tree->constructor) {
        case Tree_Empty: return 0;
        case Tree_Leaf:  return 1;
        case Tree_Node:  return 1 + max(depth(tree->t1), depth(tree->t2));
    }
}
```

Or something like that. Also see:

- Diehl's [Write you a Haskell, part 10: Custom Datatypes](http://dev.stephendiehl.com/fun/009_datatypes.html)

<a name="abstract-machines" />

# Abstract Machines

Apparently, the approach many languages take is to implement an "abstract machine" like an extension of the [SECD](https://en.wikipedia.org/wiki/SECD_machine), and compile down to that. GHC's abstract machine is the STG — spineless Tagless G-Machine.

Most (at least, all I have seen) are stack machines. At least, the SECD, the Categorical Abstract Machine, the Three Instruction Machine, and (I think) the G-Machine are all stack machines.

<a name="stack-machine" />

## Stack Machine

- [Creating a Stack Machine with Haskell](https://www.andrevdm.com/posts/2016-05-28-haskellStackVm.html)
- [How to build a simple stack machine](https://unnikked.ga/how-to-build-a-simple-stack-machine-74339969db32)
- [Abstract Stack Machines](http://www.csd.uwo.ca/~moreno//CS447/Lectures/IntermediateCode.html/node2.html), lecture notes from  University of Western Ontario 
- [Stack Based Virtual Machines - 1](http://andreabergia.com/stack-based-virtual-machines/) (an 8 part series)
- Adam Chlipala, [Certified Stack Machine in Coq](http://adam.chlipala.net/cpdt/html/StackMachine.html)

<a name="cam" />

## Categorical Abstract Machine

The Categorical abstract machine is a generic stack machine, with a register storing the most recently popped value. It is well suited for strict/eager languages.

- Ralf Hinze's [Categorical Abstract Machine](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.71.3358&rep=rep1&type=pdf)
- G. Cousineau, P.-L. Curien, M. Mauny,
  [The categorical abstract machine](https://doi.org/10.1016/0167-6423(87)90020-7).
  _Science of Computer Programming_ **8** no.2 (1987) pp.173-202

<a name="tim" />

## Three Instruction Machine (TIM)

- Jon Fairbairn, Stuart Wray, 
  "Tim: A Simple, Lazy Abstract Machine to Execute Supercombinators".
  [Eprint](https://pdfs.semanticscholar.org/a19d/894a2290e2eddca59dd0598c00c5c7dd6793.pdf)

<a name="g-machine" />

## G-Machine

The Chalmers group implemented a lazy ML compiler using a G-Machine as the target abstract machine.

- L. Augustsson and T. Johnsson,
  "The Chalmers lazy ML-compiler".
  _The Computer Journal_ **32** no.2 (1989) 127-141, [eprint](https://doi.org/10.1093/comjnl/32.2.127)
- SL Peyton Jones and DR Lester,
  [Implementing functional languages: a tutorial](https://www.microsoft.com/en-us/research/publication/implementing-functional-languages-a-tutorial/)
- Zhi An NG, [G-machine](https://blog.ngzhian.com/g-machine.html) blog post

<a name="stg" />

## Haskell's Virtual Machine: The STG

- [Implementing Lazy Functional Languages on Stock Hardware: The Spineless Tagless G-machine](https://www.microsoft.com/en-us/research/publication/implementing-lazy-functional-languages-on-stock-hardware-the-spineless-tagless-g-machine/)
- [The Glasgow Haskell Compiler: a technical overview](https://www.microsoft.com/en-us/research/publication/the-glasgow-haskell-compiler-a-technical-overview/)
- [Understanding STG](https://stackoverflow.com/q/11921683/1296973), Stack Overflow thread
- [I know kung fu: learning STG by example](https://ghc.haskell.org/trac/ghc/wiki/Commentary/Compiler/GeneratedCode) which states:

> In its bare essentials, the STG machine consists of three parts:
>
> 1. The STG registers:
>    - There are rather a lot of registers here: more than can be practicably stored in actual available processor registers on most architectures.
>    - To deal with the lack of processor registers, most of the STG registers are actually kept on the stack in a block of memory pointed to by a special STG register called the "base register" (or `BaseReg`). To get or set values of registers which are not kept in processor registers, the STG machine generates an instruction to load or store from an address relative to the `BaseReg`.
>    -  The most important four registers are the `BaseReg`, the stack pointer (`Sp`), the heap pointer (`Hp`), and the general purpose register `R1` which is used for intermediate values, as well as for returning evaluated values when unwinding the stack. These are the four registers which are assigned actual processor registers when implementing the STG machine on x86. 
> 2. The STG stack:
>    -  Stores function arguments and continuations (i.e. the stack frames which are executed when a function returns)
>    -  Grows downwards in memory
>    -  The top of the stack is pointed to by the STG register `Sp`, and the maximum available stack pointer is stored in `SpLim`. There is no frame pointer. 
> 3. The heap:
>    - Used to store many different sorts of heap object: notably functions, thunks and data constructors
>    - Grows upwards in memory, towards the stack
>    - All allocation occurs using a bump-allocator: the heap pointer is simply incremented by the number of bytes desired (subject to to a check that this does not exhaust available memory). The garbage collector is responsible for moving objects out of the area of the heap managed by the bump allocator and into the care of its generational collector.
>    -  The last address in the bump-allocated part of the heap that has been used is pointed to by the STG register `Hp`, with `HpLim` holding the maximum address available for bump-allocation. 

This actually poses a challenge when using the LLVM as a backend for the GHC (from [blogpost](http://blog.llvm.org/2010/05/glasgow-haskell-compiler-and-llvm.html)):

> GHC defines an abstract machine that implements the execution model for Haskell code. This is called the 'STG Machine' (or Spineless Tagless G-Machine) and its job is to evaluate the final, functional IR used by GHC, STG. The STG machine consists of three main parts, registers, a stack and a heap. For this stack, GHC doesn't use the standard C stack but implements its own. What we are concerned with though is just how the registers are implemented. The easiest method is to just store them all in memory as a structure and indeed GHC supports this method (its refereed to as 'unregistered mode' and is used for easier porting of GHC). However because of how often they are accessed a far more efficient way to implement them is to map them onto real hardware registers, which roughly halves the runtime of a typical Haskell program. So this is what GHC does, although as there are far too many STG machine registers to map onto real registers, it has to still store some of them in memory.
> 
> This is a problem for the LLVM backend though as it has no control over the register allocation. We can still create a working backend by only supporting 'unregistered mode' but this isn't very useful due to the poor performance. Also we aren't just focused on performance, compatibility with the other backends is a major concern. We need to support the same register mapping as they use so that Haskell code compiled by LLVM will be able to link with code compiled by the other backends. Lets look quickly at how the other backends achieve this register mapping.
> 
> With the native code generator its very straight forward since it has full control over the register allocation. How about the C backend though? Typically this would be a problem for C as well since it offers no control over register allocation. Thankfully GCC offers an extension, 'Global Register Variables', which allows you to assign a global variable to always reside in a specific hardware register. GCC implements this feature basically by removing the register specified from the list of known registers that its register allocator uses.
> 
> So the solution for LLVM is a new calling convention but how does this work? Well the calling convention passes arguments in the hardware registers that GHC expects to find the STG machine registers in. So on entry to any function they're in the correct place. Unlike with the NCG or C backend this doesn't exclusively reserve the registers, so in the middle of a function we can't guarantee that the STG machine registers will still be in the hardware registers, they may have been spilled to the stack. This is fine, in fact its an improvement. It allows LLVM to generate the most efficient register allocation, having more registers and flexibility than the other backends, while still maintaining compatibility with them since on any function entry the STG machine registers are guaranteed to be in the correct hardware registers.

<a name="reading-list" />

# Reading List

Some random links on stuff related to Haskell GHC-implementation-details.

- [The GHC Reading List](https://ghc.haskell.org/trac/ghc/wiki/ReadingList)
- [Verification of System FC in Coq](https://pdfs.semanticscholar.org/45a1/094a4ad5d7efd3467f150c9437a5887d94a2.pdf), pdf, 9 pages
- Antal Spector-Zabusky, Joachim Breitner, Christine Rizkallah, Stephanie Weirich
  "Total Haskell is Reasonable Coq".
  In _Proceedings of 7th ACM SIGPLAN International Conference on Certified Programs and Proofs (CPP'18)_;
  Eprint [arXiv:1711.09286](https://arxiv.org/abs/1711.09286), 14 pages
- [The GHC and LLVM](http://blog.llvm.org/2010/05/glasgow-haskell-compiler-and-llvm.html) blogpost
- David Anthony Terei,
  [Low Level Virtual Machine for Glasgow Haskell Compiler](http://www.cse.unsw.edu.au/~pls/thesis/davidt-thesis.pdf).
  Bachelor's thesis, 73 pages.

Apparently there is a `core` component to GHC, which is some flavor of typed lambda calculus ([System FC](https://ghc.haskell.org/trac/ghc/wiki/Commentary/Compiler/FC), a proper superset of system F). See:

- Martin Sulzmann, Manuel Chakravarty, Simon Peyton Jones, Kevin Donnelly, [System F with type equality coercions](https://www.microsoft.com/en-us/research/publication/system-f-with-type-equality-coercions/), especially the appendix which gives the rules for System FC.
- Tiernan Garsys, Tayler Mandel, Lucas Peña, Noam Zilberstein, [Verification of System FC in Coq](https://www.seas.upenn.edu/~cse400/CSE400_2014_2015/reports/11_report.pdf), 9 pgs.
- [The Core Language](https://ghc.haskell.org/trac/ghc/wiki/Commentary/Compiler/CoreSynType)
- [System FC, as implemented in GHC](http://git.haskell.org/ghc.git/blob/refs/heads/master:/docs/core-spec/core-spec.pdf)

A random interesting read to think about is the [LLVM Language Reference](https://llvm.org/docs/LangRef.html).

For some toy models:

- Mark Jones, [The implementation of the Gofer functional programming system](http://web.cecs.pdx.edu/~mpj/pubs/goferimp.html)
- SL Peyton Jones, DR Lester, [Implementing functional languages: a tutorial](https://www.microsoft.com/en-us/research/publication/implementing-functional-languages-a-tutorial/)
- Alberto de la Encina, Ricardo Pena, [Formally Deriving an STG Machine](https://www.researchgate.net/profile/Ricardo_Pena5/publication/221336407_Formally_deriving_an_STG_machine/links/58a2e34445851598bac00ee7/Formally-deriving-an-STG-machine.pdf)
- Rémi Douence and Pascal Fradet, [A Systematic Study of Functional Language Implementations](https://www.cs.purdue.edu/homes/suresh/590s-Fall2002/papers/SystematicFLImpl98.pdf)
  - [A Taxonomy of Functional Language Implementations: Part I: Call by Value](https://hal.inria.fr/inria-00073908)
  - [A Taxonomy of Functional Language Implementations Part II: Call-by-Name, Call-by-Need and Graph Reduction](https://hal.inria.fr/inria-00073642)

Eval/apply vs push/enter has been the dichotomy for semantics of eager and lazy languages (respectively), with graph reduction models as an optimized lazy approach to evaluation.

- Simon Marlow and Simon Peyton Jones,
  [Making a Fast Curry: Push/Enter vs. Eval/Apply for Higher-order Languages](https://www.microsoft.com/en-us/research/publication/make-fast-curry-pushenter-vs-evalapply/), 35 pages; paper that started it all...
- Maciej Piróg, Jeremy Gibbons,
  "From Push/Enter to Eval/Apply by Program Transformation".
  [arXiv:1606.06380](https://arxiv.org/abs/1606.06380), 10 pages

<a name="stg-expressions" />

### STG Expressions

An `GenStgExpr` is defined in [StgSyn.hs](https://github.com/ghc/ghc/blob/master/compiler/stgSyn/StgSyn.hs)

```haskell
{-
************************************************************************
*                                                                      *
\subsection{STG expressions}
*                                                                      *
************************************************************************

The @GenStgExpr@ data type is parameterised on binder and occurrence
info, as before.

************************************************************************
*                                                                      *
\subsubsection{@GenStgExpr@ application}
*                                                                      *
************************************************************************

An application is of a function to a list of atoms [not expressions].
Operationally, we want to push the arguments on the stack and call the
function. (If the arguments were expressions, we would have to build
their closures first.)

There is no constructor for a lone variable; it would appear as
@StgApp var []@.
-}

data GenStgExpr bndr occ
  = StgApp
        occ             -- function
        [GenStgArg occ] -- arguments; may be empty

{-
************************************************************************
*                                                                      *
\subsubsection{@StgConApp@ and @StgPrimApp@---saturated applications}
*                                                                      *
************************************************************************

There are specialised forms of application, for constructors,
primitives, and literals.
-}

  | StgLit      Literal

        -- StgConApp is vital for returning unboxed tuples or sums
        -- which can't be let-bound first
  | StgConApp   DataCon
                [GenStgArg occ] -- Saturated
                [Type]          -- See Note [Types in StgConApp] in UnariseStg

  | StgOpApp    StgOp           -- Primitive op or foreign call
                [GenStgArg occ] -- Saturated.
                Type            -- Result type
                                -- We need to know this so that we can
                                -- assign result registers

{-
************************************************************************
*                                                                      *
\subsubsection{@StgLam@}
*                                                                      *
************************************************************************

StgLam is used *only* during CoreToStg's work. Before CoreToStg has
finished it encodes (\x -> e) as (let f = \x -> e in f)
-}

  | StgLam
        (NonEmpty bndr)
        StgExpr    -- Body of lambda

{-
************************************************************************
*                                                                      *
\subsubsection{@GenStgExpr@: case-expressions}
*                                                                      *
************************************************************************

This has the same boxed/unboxed business as Core case expressions.
-}

  | StgCase
        (GenStgExpr bndr occ)
                    -- the thing to examine

        bndr        -- binds the result of evaluating the scrutinee

        AltType

        [GenStgAlt bndr occ]
                    -- The DEFAULT case is always *first*
                    -- if it is there at all

{-
************************************************************************
*                                                                      *
\subsubsection{@GenStgExpr@: @let(rec)@-expressions}
*                                                                      *
************************************************************************

The various forms of let(rec)-expression encode most of the
interesting things we want to do.
\begin{enumerate}
\item
\begin{verbatim}
let-closure x = [free-vars] [args] expr
in e
\end{verbatim}
is equivalent to
\begin{verbatim}
let x = (\free-vars -> \args -> expr) free-vars
\end{verbatim}
\tr{args} may be empty (and is for most closures).  It isn't under
circumstances like this:
\begin{verbatim}
let x = (\y -> y+z)
\end{verbatim}
This gets mangled to
\begin{verbatim}
let-closure x = [z] [y] (y+z)
\end{verbatim}
The idea is that we compile code for @(y+z)@ in an environment in which
@z@ is bound to an offset from \tr{Node}, and @y@ is bound to an
offset from the stack pointer.

(A let-closure is an @StgLet@ with a @StgRhsClosure@ RHS.)

\item
\begin{verbatim}
let-constructor x = Constructor [args]
in e
\end{verbatim}

(A let-constructor is an @StgLet@ with a @StgRhsCon@ RHS.)

\item
Letrec-expressions are essentially the same deal as
let-closure/let-constructor, so we use a common structure and
distinguish between them with an @is_recursive@ boolean flag.

\item
\begin{verbatim}
let-unboxed u = an arbitrary arithmetic expression in unboxed values
in e
\end{verbatim}
All the stuff on the RHS must be fully evaluated.
No function calls either!

(We've backed away from this toward case-expressions with
suitably-magical alts ...)

\item
~[Advanced stuff here! Not to start with, but makes pattern matching
generate more efficient code.]

\begin{verbatim}
let-escapes-not fail = expr
in e'
\end{verbatim}
Here the idea is that @e'@ guarantees not to put @fail@ in a data structure,
or pass it to another function. All @e'@ will ever do is tail-call @fail@.
Rather than build a closure for @fail@, all we need do is to record the stack
level at the moment of the @let-escapes-not@; then entering @fail@ is just
a matter of adjusting the stack pointer back down to that point and entering
the code for it.

Another example:
\begin{verbatim}
f x y = let z = huge-expression in
        if y==1 then z else
        if y==2 then z else
        1
\end{verbatim}

(A let-escapes-not is an @StgLetNoEscape@.)

\item
We may eventually want:
\begin{verbatim}
let-literal x = Literal
in e
\end{verbatim}
\end{enumerate}

And so the code for let(rec)-things:
-}

  | StgLet
        (GenStgBinding bndr occ)    -- right hand sides (see below)
        (GenStgExpr bndr occ)       -- body

  | StgLetNoEscape
        (GenStgBinding bndr occ)    -- right hand sides (see below)
        (GenStgExpr bndr occ)       -- body

{-
%************************************************************************
%*                                                                      *
\subsubsection{@GenStgExpr@: @hpc@, @scc@ and other debug annotations}
%*                                                                      *
%************************************************************************

Finally for @hpc@ expressions we introduce a new STG construct.
-}

  | StgTick
    (Tickish bndr)
    (GenStgExpr bndr occ)       -- sub expression

-- END of GenStgExpr
```

<a name="gofer-machine" />

## Gofer's Machine

[Gofer](https://github.com/alekar/gofer) has a rather curious abstract machine worth studying. See section 9 of [Jones's writeup](http://web.cecs.pdx.edu/~mpj/pubs/RR-1030.pdf). It is more pantheistic than the GHC, borrowing from the three instruction machine, the G-machine, among others.

<a name="cee" />

# C is the _Lingua Franca_

OCaml is implemented in C, SML/NJ and (I think) Moscow Standard ML uses C, Haskell (GHC, Gofer/HUGS) uses C. The only language which doesn't use C is F#, and that's because C# is Microsoft's cash cow...or so I can infer/guess, the early history of F# is shrouded in mystery to me because it's not freely available nor is it openly discussed, and now F# is self-bootstrapped. Mark Jones justifies using C for implementing Gofer ([section 3.1](http://web.cecs.pdx.edu/~mpj/pubs/RR-1030.pdf)):

> One of the first decisions to be made was the choice
> of implementation language. Given that Gofer was
> intended to run on a wide variety of machines, including
> small PCs with limited memory, the C language
> was an obvious candidate. Even so, the decision
> to use C was not easy; we believe that the development
> of Gofer would have been both easier, and
> less error-prone, had it been written in a strongly
> typed functional language which it accepts. This approach
> is often used by designers as a means of testing,
> and of demonstrating confidence, in the use of
> a new language for program development. For example,
> Chalmers LML [4], Standard ML of New Jersey
> [3] and Glasgow Haskell [12] are all able to compile
> their own source code. However, each of these
> systems requires substantial machine resources. In
> addition, we were also concerned about bootstrapping;
> each of the systems above relies on a compiler
> to achieve reasonable performance, while Gofer was
> originally conceived as an interpreter. Nevertheless,
> even though Gofer was written in an imperative language,
> it also shows strong influences from functional
> programming.

For what it's worth, Gofer implements a fairly decent Haskell environment in under [20k lines of C](http://line-count.herokuapp.com/alekar/gofer).

Good C style, well, we can examine [xv6](https://github.com/mit-pdos/xv6-public) which has the following characteristics:

- `struct` is usually defined in headers, sometimes (when used "locally") in `.c` files
- the [only `typedefs` used](https://github.com/mit-pdos/xv6-public/search?utf8=%E2%9C%93&q=typedef&type=) are aliasing basic types (and 2 isolated `typedef` in umalloc.c, and 1 in mmu.h), all `struct` and `enum` types are still used as `struct mytype x` (as opposed to defining `typedef struct mytype mytype`)
- [K&R indentation](https://en.wikipedia.org/wiki/Indentation_style#K&R) is used, and two spaces are the indentation length
- enum values are uppercased, macro constants are uppercased, everything else is lowercased
- there's an [average](http://line-count.herokuapp.com/mit-pdos/xv6-public) of 132 lines in any given `.c` file
- seldom are functions longer than 40 lines

(Curiously, if we were to print out xv6 source code --- which, including whitespace, is 8273 lines of code --- the `xv6.pdf` is 91 pages; [Hugs](https://github.com/pqnelson/Hugs) has 52674 lines of code in 61 `.c` files, including whitespace, which would produce something like 546 pages, assuming the number of pages is linear in the number of lines of code. [Gofer](https://github.com/pqnelson/gofer), in contrast, has 25 `.c` files consisting of a total of 25147 lines of code, including whitespace. This isn't far off, Hugs is 429 pages, when put on letter paper landscaped.)