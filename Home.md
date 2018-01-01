# Welcome to the abap_scheme wiki!

### Introduction to Scheme 
* Style: http://community.schemewiki.org/?scheme-style
* Tutorials: [SICP](https://mitpress.mit.edu/sicp/) / [HtDP](http://www.htdp.org/2003-09-26/Book/curriculum.html) / [UCSC](https://classes.soe.ucsc.edu/cmps112/Spring03/languages/scheme/SchemeTutorialA.html)
* Specification R6RS: http://www.r6rs.org/
* How to make your own: https://github.com/kanaka/mal/blob/master/process/guide.md

### ABAP Scheme 
* IDE: run report ZZ_LISP_IDE
* [Features](https://github.com/nomssi/abap_scheme/wiki/Features)
* [Sample Code](https://github.com/nomssi/abap_scheme/wiki/Sample-code)

### ABAP Integration
#### Interpreter
Class `lcl_lisp_interpreter`

* method `eval_repl( code )` throws an exception on errors
* method `eval_source( code )` catches exception

#### Optional: Console Interface
Interface `lif_port`

      INTERFACE lif_port.
        METHODS write IMPORTING element TYPE REF TO lcl_lisp.
        METHODS read IMPORTING iv_input        TYPE string OPTIONAL
                     RETURNING VALUE(rv_input) TYPE string.
      ENDINTERFACE.

#### Function Module Call
    (let (( profiles
      (let ( (f3 (ab-function "BAPI_USER_GET_DETAIL"))  )
        ( begin (ab-set f3 "USERNAME" (ab-get ab-sy "UNAME") )
                  (f3) (ab-get f3 "PROFILES")  ) )
        ) )
     (let ((profile (ab-get profiles 1)) )
                (ab-get profile "BAPIPROF" )  )
