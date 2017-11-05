# Welcome to the abap_scheme wiki!

## Some sample Scheme code
This code works directly with the interpreter:
### Evaluation

### Static Scoping
`(define x 1)`<br>
`(define (f x) (g 2))`<br>
`(define (g y) (+ x y))`<br>
`(f 5)`<br>
Result 3 ; not 7
