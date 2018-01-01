# Welcome to the abap_scheme wiki!

### Introduction to Scheme 
* Style: http://community.schemewiki.org/?scheme-style
* Tutorials: [SICP](https://mitpress.mit.edu/sicp/) / [HtDP](http://www.htdp.org/2003-09-26/Book/curriculum.html) / [UCSC](https://classes.soe.ucsc.edu/cmps112/Spring03/languages/scheme/SchemeTutorialA.html)
* Specification R6RS: http://www.r6rs.org/
* How to make your own: https://github.com/kanaka/mal/blob/master/process/guide.md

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
