# Welcome to the abap_scheme wiki!

## Some sample Scheme code
This code works directly with the interpreter:
### Evaluation
`(+ 1 2)`<br>
=> 3
`(+ 1 'foo)`<br>
=> Eval: foo is not a number [+]
### Static Scoping
`(define x 1)`<br>
`(define (f x) (g 2))`<br>
`(define (g y) (+ x y))`<br>
`(f 5)`<br>
=> 3 ; not 7
