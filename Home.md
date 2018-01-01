# Welcome to the abap_scheme wiki!

### Introduction to Scheme 
* Style: http://community.schemewiki.org/?scheme-style
* Tutorials: 
1. [SICP](https://mitpress.mit.edu/sicp/)
2. [HtDP](http://www.htdp.org/2003-09-26/Book/curriculum.html)
3. [Class](https://classes.soe.ucsc.edu/cmps112/Spring03/languages/scheme/SchemeTutorialA.html)
* Make your own LISP: https://github.com/kanaka/mal/blob/master/process/guide.md
* Specification R6RS: http://www.r6rs.org/

### ABAP Scheme 
* [Features](https://github.com/nomssi/abap_scheme/wiki/Features)
* [Sample Code](https://github.com/nomssi/abap_scheme/wiki/Sample-code)

### for ABAP Developer
#### Function Module Call
    (let (( profiles
      (let ( (f3 (ab-function "BAPI_USER_GET_DETAIL"))  )
        ( begin (ab-set f3 "USERNAME" (ab-get ab-sy "UNAME") )
                  (f3) (ab-get f3 "PROFILES")  ) )
        ) )
     (let ((profile (ab-get profiles 1)) )
                (ab-get profile "BAPIPROF" )  )
