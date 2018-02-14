; Code from Chapter 2 OF STRUCTURE AND INTERPRETATION OF COMPUTER PROGRAMS (SICP)

;; Rational functions

    (define (gcd a b)
        (if (= b 0)
            a
            (gcd b (remainder a b))))

    (define (make-rat n d)
        (let ((g (gcd n d)))
            (cons (/ n g) (/ d g))))

    (define (numer x)
      (let ((g (gcd (car x) (cdr x))))
        (/ (car x) g)))

    (define (denom x)
      (let ((g (gcd (car x) (cdr x))))
        (/ (cdr x) g))) 

    (define (print-rat x)
      (newline)
      (display (numer x))
      (display "/")
      (display (denom x)))

;;;SECTION 2.1.1

    (define (add-rat x y)
        (make-rat (+ (* (numer x) (denom y))
                    (* (numer y) (denom x)))
                    (* (denom x) (denom y))))

    (define (sub-rat x y)
        (make-rat (- (* (numer x) (denom y))
                    (* (numer y) (denom x)))
                    (* (denom x) (denom y))))

    (define (mul-rat x y)
        (make-rat (* (numer x) (numer y))
                    (* (denom x) (denom y))))

    (define (div-rat x y)
        (make-rat (* (numer x) (denom y))
                    (* (denom x) (numer y))))

    (define (equal-rat? x y)
        (= (* (numer x) (denom y))
            (* (numer y) (denom x))))

;: Test

    (define one-half (make-rat 1 2))
        (print-rat one-half)

    (define one-third (make-rat 1 3))
        (print-rat (add-rat one-half one-third))
        (print-rat (mul-rat one-half one-third))
        (print-rat (add-rat one-third one-third))