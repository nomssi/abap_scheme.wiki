Code from various sources that works directly with the interpreter:
### Evaluation
    (+ 1 2)
    => 3
    (+ 1 'foo)
    => Eval: foo is not a number [+]

### Symbols / List
    (define a 1)
    (define b 2)
    a
    => 1

    (list a b)
    => ( a b )

### Comparison
    (define x 3)
    => x
    ;; x greater or equal to 5?
    (<= 5 x )
    => false
    ;; x less or equal to 16?
    (<= x 16 )
    => true
    ;; x between 2 and 16 ?
    (<= 2 x 16 )
    => true
    ;; alternative
    (and (<= 2 x ) (<= x 16))

### Locals
    (let (declarations)
     ... body.. )
You must surroud the entire list of declarations with parentheses
####  Variables
    (let ((a 5)
          (b 6))
      (+ a b))
    => 11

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

### Internal definitions

    (let ((x 5)) 
      (define foo (lambda (y) (bar x y)))
      (define bar (lambda (a b) (+ (* a b) a)))
       (foo (+ x 3)))
    => 45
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

### Sample IO

    (define checkbook (lambda ()
    
    ; This check book balancing program was written to illustrate
    ; i/o in Scheme. It uses the purely functional part of Scheme.
    
            ; These definitions are local to checkbook
            (letrec
    
                ; These strings are used as prompts
    
              ((IB "Enter initial balance: ")
                (AT "Enter transaction (- for withdrawal): ")
                (FB "Your final balance is: ")
    
                ; This function displays a prompt then returns a value read.
    
                (prompt-read (lambda (Prompt)
    
                      (display Prompt)
                      (read)))
    
    
                ; This function recursively computes the new balance given 
                ; an initial balance init and a new value t. 
                ; Termination occurs when the new value is 0.
    
                (newbal (lambda (Init t)
                      (if (= t 0)
                          (list FB Init)
                          (transaction (+ Init t)))))
    
                ; This function prompts for and reads the next
                ; transaction and passes the information to newbal
     
                (transaction (lambda (Init)
                          (newbal Init (prompt-read AT)))))
    
    ; This is the body of checkbook;  it prompts for the starting balance
    
      (transaction (prompt-read IB)))))

Now call `(checkbook)`
## More Sample Code

### Scheme Sorting Examples
https://cs.gmu.edu/~white/CS363/Scheme/SchemeSamples.html

### Scheme Test Suite
https://github.com/hmgle/yascm/blob/master/tests/tests.scm