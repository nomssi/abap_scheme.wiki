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
`;`<br>
`; primes`<br>
`; By Ozan Yigit`<br>
`;`<br>
`(define  (interval-list m n)`<br>
  `(if (> m n)`<br>
      `'()`<br>
      `(cons m (interval-list (+ 1 m) n))))`<br>
<br>
`(define (sieve l)`<br>
  `(define (remove-multiples n l)`<br>
    `(if (null? l)`<br>
	`'()`<br>
	`(if  (= (modulo (car l) n) 0)      ; division test`<br>
	     `(remove-multiples n (cdr l))`<br>
	     `(cons (car l)`<br>
		   `(remove-multiples n (cdr l))))))`<br>
<br>
  `(if (null? l)`<br>
      `'()`<br>
      `(cons (car l)`<br>
	    `(sieve (remove-multiples (car l) (cdr l))))))`<br>
<br>
`(define (primes<= n)`<br>
  `(sieve (interval-list 2 n)))`<br>
<br>
Now execute `(primes<= 300)`<br>
