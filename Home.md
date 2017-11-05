# Welcome to the abap_scheme wiki!

## Sample Scheme code
This code works directly with the interpreter:
### Evaluation
`(+ 1 2)`<br>
=> 3<br>
`(+ 1 'foo)`<br>
=> Eval: foo is not a number [+]
### lambda / function definition
`;; abs`<br>
`(define (abs x)`<br>
`        ( (if (< x 0)`<br>
`              -`<br>
`              + ) x ))`<br>
### Square
`;; Square`<br>
`(define (square x) (* x x)) `<br>
`(square 11)`<br>
=> 121<br>
### Average
`;; Average`<br>
`(define (average x y)`<br>
`  (/ (+ x y) 2))`<br>
`(average 23 35)`<br>
=> 29<br>
### Reverse List
`;; reverse list`<br>
`(define reverse`<br>
`  (lambda (ls)`<br>
`    (let rev ((ls ls) (new '()))`<br>
`      (if (null? ls)`<br>
`          new`<br>
`          (rev (cdr ls) (cons (car ls) new)))))) `<br>
### Constants
`(define pi 3.1415926535897932384626433832795)`<br>
`;; alternative definition of pi`<br>
`(define pi (* 4 (atan 1.0)))`<br>

### Static Scoping
`(define x 1)`<br>
`(define (f x) (g 2))`<br>
`(define (g y) (+ x y))`<br>
`(f 5)`<br>
=> 3 ; not 7
### Primes
`;`<br>
`; primes`<br>
`; By Ozan Yigit`<br>
`;`<br>
`(define  (interval-list m n)`<br>
`  (if (> m n)`<br>
`      '()`<br>
`      (cons m (interval-list (+ 1 m) n))))`<br>
<br>
`(define (sieve l)`<br>
`  (define (remove-multiples n l)`<br>
`    (if (null? l)`<br>
`	'()`<br>
`	(if  (= (modulo (car l) n) 0)      ; division test`<br>
`	     (remove-multiples n (cdr l))`<br>
`	     (cons (car l)`<br>
`		   (remove-multiples n (cdr l))))))`<br>
<br>
`  (if (null? l)`<br>
`      '()`<br>
`      (cons (car l)`<br>
`	    (sieve (remove-multiples (car l) (cdr l))))))`<br>
<br>
`(define (primes<= n)`<br>
`  (sieve (interval-list 2 n)))`<br>
<br>
Now execute `(primes<= 300)`<br>
### Numerical Approximation
`;; Square Root `<br>
`;; https://mitpress.mit.edu/sicp/chapter1/node9.html`<br>
`(define (sqrt x)`<br>
  `(sqrt-iter 1.0 x))`<br>
`(define (sqrt-iter guess x)`<br>
  `(if (good-enough? guess x)`<br>
      `guess`<br>
      `(sqrt-iter (improve guess x) x)))`<br>
`(define (good-enough? guess x)`<br>
  `(< (abs (- (square guess) x)) 0.001))`<br>
`(define (improve guess x)`<br>
  `(average guess (/ x guess)))`<br>

## ABAP Integration 

### Function Module Call
`(let (( profiles`<br>
  `(let ( (f3 (ab-function "BAPI_USER_GET_DETAIL"))  )`<br>
    `( begin (ab-set f3 "USERNAME" (ab-get ab-sy "UNAME") )`<br>
              `(f3) (ab-get f3 "PROFILES")  ) )`<br>
    `) )`<br>
 `(let ((profile (ab-get profiles 1)) )`<br>
           `(ab-get profile "BAPIPROF" )  )`<br>