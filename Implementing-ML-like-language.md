Simon Peyton Jones's book [The Implementation of Functional Programming Languages](https://www.microsoft.com/en-us/research/publication/the-implementation-of-functional-programming-languages/) is worth reading, it discusses implementing an ML-like programming language, compiling it to lambda calculus, then discusses optimizations. [CAML Light](https://caml.inria.fr/caml-light/index.en.html) realizes aspects of the book, compiling to the Categorical Abstract Machine (CAM). It might be worth while to look at this in greater detail.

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

# Abstract Machines

Apparently, the approach many languages take is to implement an "abstract machine" like an extension of the [SECD](https://en.wikipedia.org/wiki/SECD_machine), and compile down to that. GHC's abstract machine is the STG — spineless Tagless G-Machine.

- [Implementing Lazy Functional Languages on Stock Hardware: The Spineless Tagless G-machine](https://www.microsoft.com/en-us/research/publication/implementing-lazy-functional-languages-on-stock-hardware-the-spineless-tagless-g-machine/)
- [The Glasgow Haskell Compiler: a technical overview](https://www.microsoft.com/en-us/research/publication/the-glasgow-haskell-compiler-a-technical-overview/)
- [Understanding STG](https://stackoverflow.com/q/11921683/1296973), Stack Overflow thread