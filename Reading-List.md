**Contents**

- [Mathematics](#math)
- [Logic](#logic)
  - [Automated Theorem Proving](#automated-thm-proving)
- [Operating Systems](#os)
- [Programming](#programming)
  - [Algorithms](#algorithms)
  - [C](#cee)
  - [C++](#cpp)
  - [Clojure](#clojure)
  - [D](#d-lang)
  - [Haskell](#haskell)
  - [Java Virtual Machine](#jvm)
  - [Lisp](#lisp)
- [Hardware](#hardware)
- [Literature](#literature)

<a name="math" />

# Mathematics

- [Kan Extension Seminar](http://www.math.harvard.edu/~eriehl/kan/) reading group about category theory papers.

## Youtube Lecture Series

- [Functional Analysis](https://www.youtube.com/playlist?list=PLBh2i93oe2qsGKDOsuVVw-OCAfprrnGfr)

<a name="logic" />

# Logic

- [QA9](http://queuea9.wordpress.com/) is a fascinating "computational logic" blog.

<a name="automated-thm-proving" />

## Automated Theorem Proving

Despite its name, it's really "Treat math like a programming language, and if the 'program' 'compiles' then the proofs are true." But the field sounds like "ZOMG! Skynet!"

- Wiedijk's preprint on the [Mathematical Vernacular](http://www.cs.ru.nl/~freek/notes/mv.pdf) [pdf]
- Carnegie Mellon's Course "15-815 Automated Theorem Provers" [Lecture Notes](http://www.cs.cmu.edu/~fp/courses/atp/handouts.html)
- [Introduction to Automated Theorem Proving with Logtk](http://cedeela.fr/introduction-to-automated-theorem-proving-with-logtk.html)
- Jean Gallier's book [Logic for Computer Science: Foundations of Automatic Theorem Proving](http://www.cis.upenn.edu/~jean/gbooks/logic.html)
- [Metatheorem Blog](http://blog.metatheorem.org/)

<a name="os" />

# Operating Systems

Operating systems have two major components at its heart, plus a bunch of really "nice to haves" (like networking): process management, file systems. The former (process management) is really the soul of operating systems (without it, you have no operating system). File systems are a nice-to-have component (you can have an operating system without one).

- [A Constructive Look At TempleOS](http://www.codersnotes.com/notes/a-constructive-look-at-templeos/)
- [xv6](https://pdos.csail.mit.edu/6.828/2017/xv6.html)
- [raspberry-pi-os](https://github.com/s-matyukevich/raspberry-pi-os)

See also my [Hard Disk Geometry Notes](../Hard-Disk-Geometry-Notes).

<a name="programming" />

# Programming

- [Bartosz Milewski's Blog](http://bartoszmilewski.com/)
- [Let's Build a Simple Database: Writing a sqlite clone from scratch in C](https://cstack.github.io/db_tutorial/)

- Barbara Liskov's "Seven Papers every programmer should read" include:
  1. Dijkstra, E. W. (1968). Letters to the editor: go to statement considered harmful. _Communications of the ACM_, **11**(3), 147-148.
  2. Wirth, N. (1971). Program development by stepwise refinement. _Communications of the ACM_, **14**(4), 221-227. [Preprint](https://www.research-collection.ethz.ch/bitstream/handle/20.500.11850/80846/eth-3026-01.pdf?sequence=1)
  3. Parnas, D. L. (1971). Information distribution aspects of design methodology.
  4. Dahl, O. J., & Hoare, C. A. R. (1972). Chapter III: _Hierarchical program structures_ (pp. 175-220). Academic Press Ltd.
  5. Morris Jr, J. H. (1973). Protection in programming languages. _Communications of the ACM_, **16**(1), 15-21.
  6. Liskov, B., & Zilles, S. (1974, March). Programming with abstract data types. In _ACM Sigplan Notices_ (Vol. 9, No. 4, pp. 50-59). ACM.
  7. Liskov, B. H. (1972, December). A design methodology for reliable software systems. In _Proceedings of the December 5-7, 1972, fall joint computer conference, part I_ (pp. 191-199). ACM.

<a name="algorithms" />

## Algorithms

- [Algorithmist Wiki](http://www.algorithmist.com/index.php/Main_Page) a collection of algorithms, and basic analyses thereof...

<a name="cee" />

## C

- [Inside the C Standard Library](https://begriffs.com/posts/2019-01-19-inside-c-standard-lib.html)
- [C Portability Lessons from Weird Machines](https://begriffs.com/posts/2018-11-15-c-portability.html)
- [Into the Depths of C: Elaborating the De Facto Standards](https://www.cl.cam.ac.uk/~km569/into_the_depths_of_C.pdf) (pdf)

<a name="cpp" />

## C++

- [C++ Annotations](https://fbb-git.github.io/cppannotations/)
- [C++ Internals](http://www.avabodh.com/cxxin/cxx.html)

<a name="clojure" />

## Clojure

- [Clojure STM - What? Why? How?](http://sw1nn.com/blog/2012/04/11/clojure-stm-what-why-how/)
- [The Life of a Clojure Expression](http://www.duelinmarkers.com/2016/01/24/the-life-of-a-clojure-expression.html)
- [Clojure Compilation: Parenthetical Prose to Bewildering Bytecode](http://blog.ndk.io/clojure-compilation.html)

Also see [Make a Lisp](https://github.com/kanaka/mal) for the nuts and bolts of making a lisp.

<a name="d-lang" />

## D

- [BIOS Boot to D](https://theartofmachinery.com/2017/01/24/boot_to_d.html), which contains a fascinating discussion of BIOS and assembly (refers to [The Art of Assembly Language](https://courses.engr.illinois.edu/ece390/books/artofasm/artofasm.html) for details on the latter)

<a name="haskell" />

## Haskell

- [Code & Co.](http://jozefg.bitbucket.org/) discusses quite a few fascinating topics (e.g., [Types and Kinds and Sorts, Oh My!](http://jozefg.bitbucket.org/posts/2014-02-10-types-kinds-and-sorts.html))
- [What I Wish I Knew When Learning Haskell 2.1](http://dev.stephendiehl.com/hask/)
- [Learning Haskell](http://www.haskell.org/haskellwiki/Learning_Haskell), a great annotated bibliography of tutorials on Haskell
- Stephen Diehl's [Blog](http://www.stephendiehl.com/) has nifty stuff
- [Semantic Domain](http://semantic-domain.blogspot.com/)
- [Comonad.Reader](http://comonad.com/reader/)
- [Haskell for All](http://www.haskellforall.com/)

### Articles

- [How Lazy Evaluation Works in Haskell](https://hackhands.com/lazy-evaluation-works-haskell/)
- [An `Eq` instance for non de Bruijn terms](http://blog.ezyang.com/2015/01/an-eq-instance-for-non-de-bruijn-terms/)

### Dependent Types in Haskell

- [Dependently typed programming and theorem proving in Haskell](https://jeltsch.wordpress.com/2012/04/30/dependently-typed-programming-and-theorem-proving-in-haskell/)

### Ebooks on Haskell

- [Real World Haskell](http://book.realworldhaskell.org/read/index.html)
- [Learn You a Haskell](http://learnyouahaskell.com/chapters)

<a name="jvm" />

## Java Virtual Machine

- [Java Virtual Machine: the Essential Guide](https://anturis.com/blog/java-virtual-machine-the-essential-guide/)
- My assorted [collection of links](https://github.com/pqnelson/pqnelson.github.com/wiki/Lambdas-in-Java---JVM-fun) on the JVM's Lambda implementation
- [Brian Goetz - "Lambdas in Java: A peek under the hood" ](http://youtu.be/MLksirK9nnE), a talk at GOTO Aarhus 2013.
- [JVM Internals](http://blog.jamesdbloom.com/JVMInternals.html)
- [JVM Anatomy Park](https://shipilev.net/jvm-anatomy-park/)
- [Understanding JVM Internals](https://www.cubrid.org/blog/understanding-jvm-internals)

- JVM 8
  + [`klass.h`](https://github.com/openjdk/jdk/blob/jdk8-b119/hotspot/src/share/vm/oops/klass.hpp)
  + [`markOop.h`](https://github.com/openjdk/jdk/blob/jdk8-b119/hotspot/src/share/vm/oops/markOop.hpp) which became [`markWord.h`](https://github.com/openjdk/jdk/blob/jdk-17%2B2/src/hotspot/share/oops/markWord.hpp) at some point...

### Garbage Collection

- [Java Memory Management Pragmatics](http://shipilev.net/blog/2014/jmm-pragmatics/)
- [Java Garbage Collection Distilled](http://mechanical-sympathy.blogspot.no/2013/07/java-garbage-collection-distilled.html)
- [Understanding Java Garbage Collection](http://www.cubrid.org/blog/dev-platform/understanding-java-garbage-collection/)
- [Tuning JVM GC for a Big, Mathy, STMful Clojure App](http://nyeggen.com/blog/2012/04/16/tuning-jvm-gc-for-a-big/)

### Formalization of the Java Virtual Machine

- J Strother Moore's [Formal Model of the JVM](https://www.cs.utexas.edu/users/moore/classes/cs378-jvm/index.html) Course CS378 at the University of Texas at Austin
- Hanbing Liu, "Formal Specification and Verification of a JVM and its Bytecode Verifier" Doctoral Thesis (2006) [Eprint](http://www.lib.utexas.edu/etd/d/2006/liuh22941/liuh22941.pdf), 332 pages, pdf.
- J. Strother Moore and George Porter, "An Executable Formal Java Virtual Machine Thread Model". In *Java Virtual Machine Research and Technology Symposium (JVM '01)*, USENIX, April, 2001. [Eprint](http://www.cs.utexas.edu/users/moore/publications/m4/model.ps.gz)
- J. Strother Moore, Robert Krug, Hanbing Liu, George Porter, "Formal Models of Java at the JVM Level: A Survey from the ACL2 Perspective". In *Workshop on Formal Techniques for Java Programs*, 2001. [Eprint](http://cseweb.ucsd.edu/~gmporter/papers/formaljvm-ecoop01.pdf), 10 pages.

<a name="lisp" />

## Lisp


- Paul Graham's [On Lisp](https://sep.yimg.com/ty/cdn/paulgraham/onlisp.pdf?t=1564708198&) is a good first book
- [Practical Common Lisp](http://www.gigamonkeys.com/book/)
- Peter Norvig's [Paradigms of AI](https://github.com/norvig/paip-lisp) is now free online (put online by author)
- [Building Problem Solvers](https://www.qrg.northwestern.edu/bps/BPS-Searchable.pdf) is now free online (put online by the authors)
- [Style Guide](https://lisp-lang.org/style-guide/)
  + I dislike the predicate convention (suffix `-p` for compound names, and suffix `p` for simple names). I'm more tempted to stick to Clojure's convention (suffix `?` for predicates)
- Google's [Common Lisp Style Guide](https://google.github.io/styleguide/lispguide.xml)

Some random blog posts giving opinions and history to Lisp.

- [A Road to Common Lisp](https://stevelosh.com/blog/2018/08/a-road-to-common-lisp/)
  + I disagree with the author's contention that a package could be split across multiple files; it _could_, but it's bad style (locating an identifier's definition becomes quite a bit harder).
- [Some Observations About LISP](https://dirkmittler.homeip.net/blog/archives/1368)
- [Common Lisp in Practice](http://atomized.org/blog/2020/07/06/common-lisp-in-practice/)
- [How Lisp Became God's Own Programming Language](https://twobithistory.org/2018/10/14/lisp.html)
- [Starting with Common Lisp in 2020](http://dnaeon.github.io/starting-with-common-lisp-in-2020/)

Lisp isn't just a language: it's a cult. Err, I mean, way of life.

- StumpWM is a window manager written in Common Lisp
  + [Raspberry Pi for Common Lisp Development](http://frodation.org/urlaub.html)
  + [In the Mood for Lisp](https://danielsz.github.io/blog/blog_on_lisp.html), written in 2013, though SBCL now supports ARM
  + [Example config](http://www.xsteve.at/prg/stumpwm/)
  + [Hacking StumpWM with Common Lisp](https://kaashif.co.uk/2015/06/28/hacking-stumpwm-with-common-lisp/)
- [Lisp: Good News, Bad News, How to Win Big](https://www.dreamsongs.com/WIB.html)
- [LaTTe](https://github.com/latte-central/) is a declarative-style theorem prover (CoC foundations) written in Clojure
  + Challenge: translate the MML to Lispy syntax. (Not necessarily checkable by LaTTe, just change the syntax to use S-expressions)
  + Reference for [Mizar Syntax](http://mizar.uwb.edu.pl/version/current/doc/syntax.txt)
  + Also the [Journal of Formalized Mathematics](http://mizar.org/JFM/)
- [The weaknesses of SBCL's type propagation](https://pvk.ca/Blog/2013/11/22/the-weaknesses-of-sbcls-type-propagation/)
- [Immutable Persistent Data Structures in Common Lisp](http://blog.thezerobit.com/2012/07/21/immutable-persistent-data-structures-in-common-lisp.html)
- [Symbols and Namespaces in Clojure and Common Lisp](http://blogish.nomistech.com/clojure/clojure-symbols-vs-lisp-symbols/)

As far as doing mathy stuff with Common Lisp, Richard Fateman discusses in a number of papers overloading Lisp to get a CAS. I'm personally more interested in writing a "problem solving environment" (PSE) using Common Lisp for mathematics and physics (and the other hard sciences).

- R. Fateman [Building Algebra Systems by Overloading Lisp: Automatic Differentiation](https://people.eecs.berkeley.edu/~fateman/generic/overload-AD.pdf), pdf.
- [cl-autodiff](https://github.com/masonium/cl-autodiff)
- [Problem Solving Environments and Symbolic Computation](https://people.eecs.berkeley.edu/~fateman/papers/pse.pdf)
- Novak's [Exercise on Symbolic algebra](https://www.cs.utexas.edu/users/novak/asg-symdif.html) and [ISAAC](https://www.cs.utexas.edu/users/novak/physics.html) in particular

Idioms.

- [Why I Like CALL-WITH-* Style In Macros](http://random-state.net/log/3390120648.html)

<a name="hardware" />

# Hardware

- [Trinity Project](http://hackaday.io/project/3628-trinity) apparently trying to build a ternary LISP machine

<a name="literature" />

# Literature 

Teddy Roosevelt had over 8000 books at Sagamore hill (everything he
owned there was [indexed](http://www.theodorerooseveltcenter.org/~/media/Files/Articles/ReadingWriting/1919%20Inventory%20-%20Books%20only.ashx)).
It might make a nice reading list.

## Pigskin Library

Here's the contents of Roosevelt's "Pigskin Library". I had trouble
finding the exact list, so I'm making note for my future reading.

- Bible.
- Apocrypha.
- George Borrow: 
  - [*Bible in Spain*](http://www.gutenberg.org/ebooks/415). 
  - [*Zingali*](http://www.gutenberg.org/ebooks/565).
  - [*Lavengro*](http://www.gutenberg.org/ebooks/452).
  - [*Wild Wales*](http://www.gutenberg.org/ebooks/648).
  - [*The Romany Rye*](http://www.gutenberg.org/ebooks/422).
- [Shakespeare](http://www.gutenberg.org/ebooks/author/65): [Comedies. Histories and Poems. Tragedies.]
- Edmund Spenser: [*Faerie Queene*](http://www.gutenberg.org/ebooks/15272).
- [Christopher Marlowe](http://www.gutenberg.org/ebooks/author/410).
- Alfred T. Mahan [*Sea Power*](http://www.gutenberg.org/ebooks/13529).
- Thomas Babbington Macaulay: 
  - [*History of England*](http://www.gutenberg.org/ebooks/25902). Take
    with a pillar of salt, Babbington was called one of the greatest
    systematic falsifier of facts mankind has ever known.
  - Essays.
  - Poems.
- Homer: *Iliad* and *Odyssey*.
- [*Chanson de Roland*](http://www.gutenberg.org/ebooks/391).
- [*Nibelungenlied*](http://www.gutenberg.org/ebooks/1151).
- Thomas Carlyle:
  - [*Frederick the Great*](http://www.gutenberg.org/ebooks/25808).
- Shelley: Poems.
- Francis Bacon: Essays.
- James Russell Lowell: 
  - Literary Essays. [Latest Literary Essays.] 
  - [Biglow Papers](http://www.gutenberg.org/ebooks/22680).
- Emerson: [Poems](http://www.gutenberg.org/ebooks/12843).
- [Longfellow](http://www.gutenberg.org/ebooks/author/16).
- [Tennyson](http://www.gutenberg.org/ebooks/author/2987).
- Poe:
  - Tales.
  - Poems.
- [Keats](http://www.gutenberg.org/ebooks/author/935).
- Milton: [*Paradise Lost*](http://www.gutenberg.org/ebooks/20) (Books I and II)
- Dante: Inferno (Carlyle's translation)
- Oliver Wendell Holmes, Sr.: 
  - [*Autocrat of the Breakfast Table*](http://www.gutenberg.org/ebooks/751) 
  - [*Over the Teacups*](http://www.gutenberg.org/ebooks/2689).
- Bret Harte: 
  - Poems.
  - [*Tales of the Argonauts*](http://www.gutenberg.org/ebooks/2886).
  - [*Luck of Roaring Camp*](http://www.gutenberg.org/ebooks/6373).
- Robert Browning: [Selections](http://www.gutenberg.org/ebooks/28041).
- Samuel McChord Crothers:
  - [Gentle Reader](http://www.gutenberg.org/ebooks/38873).
  - Pardoner's Wallet.
- Mark Twain:
  - [Huckleberry Finn](http://www.gutenberg.org/ebooks/76).
  - [Tom Sawyer](http://www.gutenberg.org/ebooks/74).
- John Bunyan [*Pilgrim's Progress*](http://www.gutenberg.org/ebooks/131).
- Euripides (Murray's translation):
  - [*Hippolytus*](http://www.gutenberg.org/ebooks/8418).
  - [*Bacchae*](http://www.gutenberg.org/ebooks/35173).
- [The Federalist Papers](http://www.gutenberg.org/ebooks/1404).
- Gregorovius: *History of Rome during the Middle Ages*.
- Sir Walter Scott: 
  - [Legend of Montrose](http://www.gutenberg.org/ebooks/1461).
  - [Guy Mannering](http://www.gutenberg.org/ebooks/5999).
  - [Waverley](http://www.gutenberg.org/ebooks/5998).
  - [Rob Roy](http://www.gutenberg.org/ebooks/7025).
  - Antiquary.
- James Fenimore Cooper:
  - [The Pilot](http://www.gutenberg.org/ebooks/7974).
  - [Two Admirals](http://www.gutenberg.org/ebooks/20475).
- Froissart's *Chronicles*.
- Thomas Percy: *The Reliques of Ancient English Poetry*.
- Thackeray:
  - [Vanity Fair](http://www.gutenberg.org/ebooks/599).
  - [History of Pendennis](http://www.gutenberg.org/ebooks/7265).
- Dickens:
  - [Our Mutual Friend](http://www.gutenberg.org/ebooks/883).
  - [Pickwick](http://www.gutenberg.org/ebooks/580).
- Goethe: *Faust*.
- Cervantes: [*Don Quixote*](http://www.gutenberg.org/ebooks/996) (Ormsby's translation)
- [Molière](http://www.gutenberg.org/ebooks/author/791).
- Pascal et al.: [*Pensées*](http://www.gutenberg.org/ebooks/18269).
