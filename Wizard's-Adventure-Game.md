## Text Game Engine
Adapted from _Land of Lisp_ by Conrad Barski
    ;; missing CxR library function used
    (define (caddr x) (car (cddr x)))
    
    ;; Game World 
    ; use an Association list for the Scenery
    (define *nodes* '((living-room (you are in the living-room. a wizard is snoring loudly on the couch.))
                    (garden (you are in a beautiful garden. there is a well in front of you.))
                    (attic (you are in the attic. there is a giant welding torch in the corner.))))
    
    ; test: Describe the location
    (assoc 'garden *nodes*)
    
    ;; new function 
    (define (describe-location location nodes)
      (cadr (assoc location nodes)))

    ; test
    (describe-location 'living-room *nodes*)

    ;; Describe the Paths
    (define *edges* '((living-room (garden west door)
                                (attic upstairs ladder))
                    (garden (living-room east door))
                    (attic (living-room downstairs ladder))))

    ;; new function using quasiquoting
    (define (describe-path edge)
      `(there is a ,(caddr edge) going ,(cadr edge) from here.))
    
    ; try it
    (describe-path '(garden west door))

    ;; describe multiple paths at once
    (define (describe-paths location edges)
      (apply append (map describe-path                 ; convert edges to descriptions
                    (cdr (assoc location edges)))))    ; find relevant edges
    
    ; try it
    (describe-paths 'living-room *edges*)

    (define *objects* '(whiskey bucket frog chain))

    (define *object-locations* '((whiskey living-room)
                                (bucket living-room)
                                (chain garden)
                                (frog garden)))
    ;; filter - memory efficient
    (define (filter pred lst)
    (reverse (filter-help pred lst '())))

    (define (filter-help pred lst res)
    (cond ((null? lst) res)
            ((pred (car lst)) 
            (filter-help pred (cdr lst)  (cons (car lst) res)))
            (else 
            (filter-help pred (cdr lst)  res))))

    (define (objects-at loc objs obj-locs)
        (define (at-loc? obj)
            (eq? (cadr (assoc obj obj-locs)) loc))
        (filter at-loc? objs))

    ; try
    (objects-at 'living-room *objects* *object-locations*)

    (define (describe-objects loc objs obj-loc)
    (define (describe-obj obj)
            `(you see a ,obj on the floor.))
    (apply append (map describe-obj (objects-at loc objs obj-loc))))

    ; try
    (describe-objects 'living-room *objects* *object-locations*)

    (define *location* 'living-room)

    (define (look)
    (append (describe-location *location* *nodes*)
            (describe-paths *location* *edges*)
            (describe-objects *location* *objects* *object-locations*)))