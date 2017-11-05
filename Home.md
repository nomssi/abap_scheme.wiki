# Welcome to the abap_scheme wiki!

## Some sample Scheme code
This code works directly with the interpreter:
### Evaluation
`(+ 1 2)`<br>
=> 3<br>
`(+ 1 'foo)`<br>
=> Eval: foo is not a number [+]
### Static Scoping
`(define x 1)`<br>
`(define (f x) (g 2))`<br>
`(define (g y) (+ x y))`<br>
`(f 5)`<br>
=> 3 ; not 7
### Primes
`;`
`; primes`
`; By Ozan Yigit`
`;`
`(define  (interval-list m n)`
  `(if (> m n)`
      `'()`
      `(cons m (interval-list (+ 1 m) n))))`

`(define (sieve l)`
  `(define (remove-multiples n l)`
    `(if (null? l)`
	`'()`
	`(if  (= (modulo (car l) n) 0)      ; division test`
	     `(remove-multiples n (cdr l))`
	     `(cons (car l)`
		   `(remove-multiples n (cdr l))))))`

  `(if (null? l)`
      `'()`
      `(cons (car l)`
	    `(sieve (remove-multiples (car l) (cdr l))))))`

`(define (primes<= n)`
  `(sieve (interval-list 2 n)))`

`; (primes<= 300)`
