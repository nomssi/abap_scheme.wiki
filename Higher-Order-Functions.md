## Fold
### Fold Right
    (define (fold-right f init seq)
        (if (null? seq)
            init
            (f (car seq)
             (fold-right f init (cdr seq)))))
### Filter
    (define (filter pred? lst)
        (fold-right (lambda (x y) (if (pred? x)
                                      (cons x y)
                                      y) )
                     '() lst))

    (filter (lambda (n) (> n 4))
         '(1 2 3 4 5 7) )
    => ( 5 7 )
### Fold Left
    (define (fold-left f init seq)
        (if (null? seq)
           init
           (fold-left f
                     (f init (car seq))
                     (cdr seq))))

    (fold-left + 0 (list 1 2 3))
    => 6 
## Map
    (define (map f lst)
      (if (null? lst)
        '()
        (cons (f (car lst)) (map f (cdr lst)))))

    (map (lambda (n) (+ n 3)) '(1 2 3 4 5) )
    => ( 4 5 6 7 8 )
## Apply (WIP)
    (apply + (list 3 4))
      ==> 7