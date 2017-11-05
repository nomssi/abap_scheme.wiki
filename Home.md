# Welcome to the abap_scheme wiki!

## Some sample Scheme code
This code works directly with the interpreter:
### Static Scoping
`(define x 1)`
`(define (f x) (g 2))`
`(define (g y) (+ x y))`
`(f 5)                                       =>  3 ; not 7`
