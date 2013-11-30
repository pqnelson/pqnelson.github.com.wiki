# Introduction

These are some dirty tricks for some interactive Scheme calculations.

**Conventions:** We indicate a mathematical constant by prepending a colon to the identifier. So, for example, `:pi` refers to the mathematical constant approximately 3.141, `:e` refers to Euler's constant, `:golden-ratio` refers to...well, you get the idea.

## Continued Fractions

I took a more general approach than SICP, using Generalized continued fractions explicitly (SICP uses them implicitly and it is mildly confusing).

```scheme
(define (inc x)
  (+ 1 x))

;; wikipedia's notation for a generalized continued fraction
(define (generalized-cont-frac a b k)
  (define (recur i) 
    (if (> i k) 
      0 
      (/ (a i) 
         (+ (b i) (recur (inc i)))))) 
  (recur 1)) 

;; a continued fraction is a generalized continued fraction with a=1
(define (cont-frac b k)
  (generalized-cont-frac (lambda (i) 1) b k))
```

Great, so lets have some fun with this. There's a quick way to compute _e_ (Euler's constant):

```scheme
(define (euler-cont-frac-term k)
  (if (= k 1)
    1
    (* 2 (- (* 2 k) 1))))

(define (euler-e k)
  (+ 1.0 (* 2.0 (cont-frac euler-cont-frac-term k))))

;; (euler-e 7) => 2.7182818284590455

(define :e (euler-e 10))
```

### Golden Ratio
The famous continued fraction for the Golden ratio is quite simple [1; 1, 1, 1, ...]. 
```scheme
(define (phi k)
  (+ 1 (* 1.0 (cont-frac (lambda (i) 1) k))))

;; (phi 36) =>  1.618033988749894
(define :golden-ratio (phi 36))
```

### Tangent and other Trigonometric Functions
We can compute special functions as continued fractions, for example:

```scheme
(define (tan-cf x k)
  (generalized-cont-frac
    (lambda (i) (if (= 1 i) x (- (square x))))
    (lambda (i) (- (* 2 i) 1))
    k))
```
We can consider sine as a continued fraction, then use the identity `(= (cos x) (sin (- (/ :pi 2) x)))` to compute cosine:
```scheme
(define (sin-cf-a x k)
  (cond
    ((= k 1) x)
    ((= k 2) (square x))
    (else (* (* 2 (- k 2)) (+ (* 2 (- k 2)) 1) (square x)))))

(define (sin-cf-b x k)
  (if (= k 1)
    1
    (- (* (* 2 (- k 1)) (+ (* 2 (- k 1)) 1))
       (square x))))

(define :2pi (* 2 :pi))

(define (sin-cf x k)
  (generalized-cont-frac
    (lambda (j) (sin-cf-a x j))
    (lambda (j) (sin-cf-b x j))
    k))

(define (sin x)
  (sin-cf 
    (- x (quotient x :2pi)) 
    (min 10 (* 10 (inc (ceiling (abs x)))))))

(define :pi/2 (/ :pi 2))

(define (cos x)
  (sin (- :pi/2 x)))
```
We do a crude form of range reduction when computing sine, it could (and should) be improved in the future.

### ArcTangent Function and other Inverse Trigonometric Functions
The inverse tangent function ("arc-tangent" function) can be computed using continued fractions as well. There are two different ways to do it. Euler gives us one approach:
```scheme
(define (euler-arctan z k)
  (generalized-cont-frac
    (lambda (j)
      (if (= j 1)
        z
        (square (* z 
                   (- (* 2 j) 3)))))
    (lambda (j)
      (if (= j 1)
        1
        (- (- (* 2 j) 1)
           (* (- (* 2 j) 3) (square z)))))
    k))
```
We use various identities with the arctangent function to "reduce the range".
```scheme
(define (arctan x)
  (if (> (abs x) 10) 
    (- :pi/2 (arctan (/ 1 x)))
    (if (> (abs x) 0.9)
      (* 2 (euler-arctan
             (/ x (+ 1 (sqrt (inc (square x)))))
             25))
      (euler-arctan x 25))))
```
Now, we can use the arctangent to compute the arc-sine and arc-cosine functions.
```scheme
(define (arcsin x)
  (* 2 
     (arctan (/ x (+ 1 (sqrt (- 1 (square x))))))))

(define (arccos x)
  (- :pi/2
     (arcsin x)))

;; see, e.g., http://en.wikipedia.org/wiki/Computing_%CF%80#Other_classical_formulae
(define :pi (+ (* 20.0 (arctan (/ 1 7)))
               (* 8.0 (arctan (/ 3 79)))))
```

# Exponentiation

Exponentiation occurs quite frequently in mathematics, so we should probably implement it. We note the identity `b^(-n)=(1/b)^n` is implemented, but the following implementation works if and only if `n` is an integer.
```scheme
(define (even? n) 
  (= (remainder n 2) 0))

(define (fast-expt b n)
  (cond
    ((= n 0) 1)
    ((< n 0) (fast-expt (/ 1 b) (- n))))
    (else (* (if (even? n) 1 b) 
             (fast-expt (* b b) (quotient n 2))))))
```
What do we do for fractional `n`?

## Exponential Function

We use Euler's constant as the base, then use the natural logarithm to modify the exponent. We introduce the exponential function as a continued fraction (see, e.g., [wikipedia](https://en.wikipedia.org/wiki/Exponential_function#Continued_fractions_for_ex)):
```scheme
(define (euler-exp-a z k)
  (if (= 1 k)
    (* 2 z)
    (square z)))

(define (euler-exp-b z k)
  (+ 2
    (if (= 1 k)
      (- z)
      (* (- k 1) 4))))

(define (exp-cf z k)
  (+ 1.0
    (generalized-cont-frac
      (lambda (j) (euler-exp-a z j))
      (lambda (j) (euler-exp-b z j))
      k)))
```
We can combine the continued fraction and the "old-fashioned power" function to get a better exponential function:
```scheme
(define (exp z)
  (* (fast-expt :e (truncate z))
     (exp-cf (- z (truncate z)) 8)))

(assert (= (exp-cf 1 8) :e))
(assert (= (exp 1) :e))
```
Well, really, this is partially true. It's true for *real* `z`. To implement the exponential function for *complex* `z`, we would have
```scheme
(define (real-exp z)
  (* (fast-expt :e (truncate z))
     (exp-cf (- z (truncate z)) 8)))

(define (exp z)
  (if (and (number? z)
           (not (real? z)))
    (* (real-exp (real-part z))
       (+ (cos (imag-part z))
          (* +i (sin (imag-part z)))))
    (real-exp z)))
```
## Hyperbolic Trigonometric Functions
We can easily implement hyperbolic trigonometric functions now that we have the exponential:
```scheme
(define (sinh x)
  (/ (- (exp x)
        (exp (- x)))
     2))

(define (cosh x)
  (/ (+ (exp x)
        (exp (- x)))
     2))

(define (tanh x)
  (/ (sinh x)
     (cosh x)))
```
## Logarithms

We use Newton's method for calculating the natural logarithm, but with some precautions: namely, we have a "counter limit" (we iterate at most 20 times):
```scheme
(define (newtons-method f deriv guess n)
  ((lambda (iterate)
     (if (or (> n 20) (< iterate 1e-16))
       guess
       (newtons-method f deriv (- guess iterate) (inc n))))
   (/ (f guess) (deriv guess))))
```
Then we just use this to figure out the natural logarithm, since `(exp (ln x))` is identical with `x`. So given `c`, we compute its natural logarithm by finding the root to the function `(lambda (x) (- (exp x) c))`.

We do some simplifications, namely, we precompute `ln 1` is zero, and we recursively factor out multiples of 10 until we get a "small enough number".
```scheme
(define (ln-iterate c)
  (newtons-method 
    (lambda (x) (- (exp x) c)) 
    exp
    (/ c 2) 
    0))

(define :ln-10 (ln-iterate 10))

(define (ln c)
  (cond 
    ((= c 1) 0)
    ((> c 10) (+ (ln (/ c 10)) :ln-10))
    (else (ln-iterate c))))
```
We can use the law of logarithms to implement logarithms in other bases, e.g.,
```scheme
(define :ln-2 (ln 2)

;; base-2 logarithm
(define (lg x)
  (/ (ln x) :ln-2))

;; base-10 logarithm
(define (log x)
  (/ (ln x) :ln-10))
```
# Factorials and Friends

We have the run-of-the-mill factorial function:

```scheme
(define (factorial n)
  (fact-iter 1 1 n))

(define (fact-iter product counter max-count)
  (if (> counter max-count) 
    product 
    (fact-iter (* counter product) (inc counter) max-count)))
```

This allows us to write the binomial coefficient:
```scheme
(define (choose n k)
  (if (> k n)
    0
    (/ (factorial n) 
       (* (factorial k) 
          (factorial (- n k))))))
```