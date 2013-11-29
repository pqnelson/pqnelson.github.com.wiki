# Introduction

These are some dirty tricks for some interactive Scheme calculations.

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

### Tangent Function
We can compute special functions as continued fractions, for example:

```scheme
(define (tan-cf x k)
  (generalized-cont-frac
    (lambda (i) (if (= 1 i) x (- (square x))))
    (lambda (i) (- (* 2 i) 1))
    k))
```

### ArcTangent Function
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

;; see, e.g., http://en.wikipedia.org/wiki/Computing_%CF%80#Other_classical_formulae
(define :pi (+ (* 20.0 (euler-arctan (/ 1 7) 20))
               (* 8.0 (euler-arctan (/ 3 79) 20))))
```
