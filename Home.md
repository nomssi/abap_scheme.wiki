# Welcome to the abap_scheme wiki!

## Sample Scheme code
This code works directly with the interpreter:
### Evaluation
    (+ 1 2)
    => 3
    (+ 1 'foo)
    => Eval: foo is not a number [+]
### Locals
    (let (declarations)
     ... body.. )
You must surroud the entire list of declarations with parentheses
####  Variables
    (let ((a 5)
          (b 6))
      (+ a b))
    => 11
#### Functions
    (let ((f (n)
          (+ n 10))
      (f 5))
    => 15

### lambda / function definition
    ;; abs
    (define (abs x)
            ( (if (< x 0)
                  -
                  + ) x ))

### Factorial
    (define (factorial n)
      (if (= n 0)
        1
        (* n (factorial (- n 1)))))

or

    (define factorial
      (lambda (n)
        (if (= n 0)
            1
            (* n (factorial (- n 1))))))

### Square
    ;; Square
    (define (square x) (* x x)) 
    (square 11)
    => 121
### Average
    ;; Average
    (define (average x y)
      (/ (+ x y) 2))
    (average 23 35)
    => 29
### Reverse List
    ;; reverse list
    (define reverse
      (lambda (ls)
        (let rev ((ls ls) (new '()))
          (if (null? ls)
              new
              (rev (cdr ls) (cons (car ls) new))))))
### Constants
    (define pi 3.1415926535897932384626433832795)
    ;; alternative definition of pi
    (define pi (* 4 (atan 1.0)))

### Static Scoping
    (define x 1)
    (define (f x) (g 2))
    (define (g y) (+ x y))
    (f 5)
    => 3 ; not 7
### Primes
    ;
    ; primes
    ; By Ozan Yigit
    ;
    (define  (interval-list m n)
      (if (> m n)
          '()
          (cons m (interval-list (+ 1 m) n))))
    
    (define (sieve l)
      (define (remove-multiples n l)
       (if (null? l)
          '()
         (if  (= (modulo (car l) n) 0)      ; division test
             (remove-multiples n (cdr l))
             (cons (car l)
                (remove-multiples n (cdr l))))))
    
       (if (null? l)
          '()
          (cons (car l)
        (sieve (remove-multiples (car l) (cdr l))))))
    
    (define (primes<= n)
      (sieve (interval-list 2 n)))
    
Now execute 
    (primes<= 300)
### Numerical Approximation
    ;; Square Root
    ;; https://mitpress.mit.edu/sicp/chapter1/node9.html
    (define (sqrt x)
      (sqrt-iter 1.0 x))
    (define (sqrt-iter guess x)
      (if (good-enough? guess x)
          guess
          (sqrt-iter (improve guess x) x)))
    (define (good-enough? guess x)
      (< (abs (- (square guess) x)) 0.001))
    (define (improve guess x)
      (average guess (/ x guess)))

### Guess my Number
    ;----------------------------------------------------------
    ;; guess my number between 1 and 100
     
    (define *big* 100)
    (define *small* 1)
     
    (define (guess) (round (/ (+ *big* *small*) 2)) )
    (define (larger) (set! *small* (+ 1 (guess))) (guess))
    (define (smaller) (set! *big* (- (guess) 1)) (guess))
     
    (define (restart) (set! *big* 100) (set! *small* 1) (guess))
 
    ; my number is 16 - the logic needs 7 steps
    (restart)   ; 51
    (smaller) ; 26
    (smaller) ; 13
    (larger)  ; 20
    (smaller) ; 17
    (smaller) ; 15
    (larger)  ; 16
 
    ;--------- now your number
    (restart) ; 51

## ABAP Integration 

### Function Module Call
    (let (( profiles
      (let ( (f3 (ab-function "BAPI_USER_GET_DETAIL"))  )
        ( begin (ab-set f3 "USERNAME" (ab-get ab-sy "UNAME") )
                  (f3) (ab-get f3 "PROFILES")  ) )
        ) )
     (let ((profile (ab-get profiles 1)) )
               `(ab-get profile "BAPIPROF" )  )

## More Sample Code

### Scheme Sorting Examples
https://cs.gmu.edu/~white/CS363/Scheme/SchemeSamples.html
### Tutorial
https://classes.soe.ucsc.edu/cmps112/Spring03/languages/scheme/SchemeTutorialA.html