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

    (filter odd? (list 1 2 3 4 5))
    => ( 1 3 5 ) 

### Fold Left
    (define (fold-left f init seq)
        (if (null? seq)
           init
           (fold-left f
                     (f init (car seq))
                     (cdr seq))))

### Fold Left with accumulator
    (define (fold-left op initial sequence)
      (define (iter result rest)
        (if (null? rest)
            result
            (iter (op result (car rest))
                  (cdr rest))))
      (iter initial sequence))
### Tests
    (fold-left + 0 (list 1 2 3))
    => 6 
    (fold-right / 1 (list 1 2 3))
    => 1.5
    (fold-left / 1 (list 1 2 3))
    => 0.1666
    (fold-right list nil (list 1 2 3))
    => ?
    (fold-left list nil (list 1 2 3))
    => ?
## Map
    (define (my-map f lst)
      (if (null? lst)
        '()
        (cons (f (car lst)) (my-map f (cdr lst)))))

    (my-map (lambda (n) (+ n 3)) '(1 2 3 4 5) )
    => ( 4 5 6 7 8 )
## Apply
    (apply + (list 3 4))
      ==> 7

## Fib

    (define (fib n)
      (if (< n 2.)
        n
        (+ (fib (- n 1.))
           (fib (- n 2.)))))

    (fib 3) = (fib 2) + (fib 1) = (fib 1) + (fib 0) + 1 = 1 + 0 + 1 => 2

    (fib 35) time out

## Y Combinator
http://www.ece.uc.edu/~franco/C511/html/Scheme/ycomb.html
