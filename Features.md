### Special Symbols
* `#f` is **false**, everything else is true in an expression
* `#t` is true
* `nil` is nil, use the empty list **`'()`** in an expression.

### Native Functions
* `define` (define <variable> <expression>) binds one identifier to an expression. `(define (\<func\> \<params\>) \<body\>)` defines a function
* `set!`
* `let`
* `let*`
* `letrec`
* `letrec*`
* `lambda` Defines an anonymous function; first input is a list of formal parameters; second is the body to be evaluated

* `begin` Evaluates all arguments as expressions in turn; a nice way to string a lot of expressions together to be executed
* `read`
* `newline`
* `display`

* `quote` Returns the argument verbatim, without evaluating it

* `if` Evaluates the first argument. If true, the second argument is evaluated. If not, a third argument is evaluated, otherwise nil (false) is returned
* `cond`
* `and`
* `or`
* `not`
* `apply`
* `map` (WiP)
* `for-each` (WiP)

### List functions
* `cons` Constructs a new list, making the first element the head and the second input (usually a list) the tail (like prepending, almost). If the second input is not a list, a pair is returned
* `car` returns the first item in a list, or nil given an empty list (or nil)
* `cdr` returns the tail of a list, which will be a list, or nil, given an empty list (or nil)
* `list` makes a list out of all given arguments

* `append`  pure/functional append - Creates a new list by append the last element to the concatenation of all previous lists
* `append!` unsafe append, faster

* `length` length of given list
* `reverse` reverse list
* `make-list`
* `list-tail`
* `list-ref`

* `memq`
* `memv` 
* `member`

* `assq`
* `assv`
* `assoc`

### Vectors
* `make-vector`
* `vector`
* `vector-ref`
* `vector-set!`

### Predicates
* `null?` Tests if the input is nil or not 
* `nil?` same als `null?` (alias added for compatibility with Common Lisp)
* `eq?`
* `eqv?`
* `equal?` Tests if the given arguments are equal (either by symbol or number) or, in the case of a list, whether it is the same list.

### Type predicates
* `string?`
* `hash?`
* `number?`
* `integer?`
* `list?`
* `vector?`
* `pair?`
* `procedure?`
* `symbol?`

* `alist?` TO DO

### Comparison
* `>`
* `>=`
* `<`
* `<=`
* `=`

### Hash related
* `make-hash`
* `hash-get`
* `hash-insert`
* `hash-remove`
* `hash-keys`


### Strings
* `number->string`

### Math
* `+` add
* `-` subtract
* `*` multiply
* `/` divide

* `abs`
* `sin`
* `cos`
* `tan`
* `asin`
* `acos`
* `atan`
* `sinh`
* `cosh`
* `tanh`
* `asinh`
* `acosh`
* `atanh`
* `expt`
* `exp`
* `log`
* `sqrt`

* `floor`
* `ceiling`
* `truncate`
* `round`

* `remainder`
* `modulo`
* `quotient`
* `random`
* `max`
* `min`

### Math Predicates
* `zero?`
* `positive?`
* `negative?`
* `odd?`
* `even?`

### ABAP Integration
* `ab-data`
* `ab-function`
* `ab-table`
* `ab-append-row`
* `ab-delete-row`
* `ab-get-row`
* `ab-get-value`
* `ab-set-value`

* `ab-get`
* `ab-set`

* `ab-sy`


