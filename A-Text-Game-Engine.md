## From Land of Lisp
    (define (caddr x) (car (cddr x)))

    (define *nodes* '((living-room (you are in the living-room. a wizard is snoring loudly on the couch.))
                    (garden (you are in a beautiful garden. there is a well in front of you.))
                    (attic (you are in the attic. there is a giant welding torch in the corner.))))
    (assoc 'garden *nodes*)
    (define (describe-location location nodes)
    (cadr (assoc location nodes)))

    (describe-location 'living-room *nodes*)

    (define *edges* '((living-room (garden west door)
                                (attic upstairs ladder))
                    (garden (living-room east door))
                    (attic (living-room downstairs ladder))))

    (define (describe-path edge)
    `(there is a ,(caddr edge) going ,(cadr edge) from here.))
    ; try
    (describe-path '(garden west door))

    (define (describe-paths location edges)
    (apply append (map describe-path (cdr (assoc location edges)))))
    ; try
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