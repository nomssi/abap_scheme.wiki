# Welcome to the abap_scheme wiki!

### Scheme 
* Style: http://community.schemewiki.org/?scheme-style
* Tutorial: https://classes.soe.ucsc.edu/cmps112/Spring03/languages/scheme/SchemeTutorialA.html
* Make your own LISP: https://github.com/kanaka/mal/blob/master/process/guide.md
* Example: 
* Specification R6RS: http://www.r6rs.org/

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
                (ab-get profile "BAPIPROF" )  )
