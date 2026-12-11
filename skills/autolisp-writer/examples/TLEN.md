# TLEN example routine

Reference example for the autolisp-writer skill. It totals the length of selected lines, arcs, circles, ellipses, splines and polylines, reports the total in drawing units and metres, and can place the total as text. To use it in CAD, save the code below as `TLEN.lsp`, load it with `APPLOAD`, and type `TLEN`.

```lisp
;;; ---------------------------------------------------------------
;;; TLEN.lsp  -  Total Length of selected objects
;;; Command : TLEN
;;; Objects : LINE, ARC, CIRCLE, ELLIPSE, SPLINE, LWPOLYLINE, POLYLINE (2D/3D)
;;; Output  : count + total length on command line (units and metres if
;;;           drawing units are mm), optional text placed in the drawing.
;;; Needs   : full AutoCAD (uses vlax-curve functions).
;;; Load    : APPLOAD -> TLEN.lsp, then type TLEN
;;; ---------------------------------------------------------------

(defun c:TLEN ( / *error* ss i e len tot cnt bad pt ht txt)
  (vl-load-com)

  (defun *error* (msg)
    (if (not (wcmatch (strcase msg) "*CANCEL*,*QUIT*,*EXIT*"))
      (princ (strcat "\nError: " msg))
    )
    (princ)
  )

  (prompt "\nSelect lines, polylines, arcs, circles, splines, ellipses: ")
  (if (setq ss (ssget '((0 . "LINE,ARC,CIRCLE,ELLIPSE,SPLINE,LWPOLYLINE,POLYLINE"))))
    (progn
      (setq tot 0.0  cnt 0  bad 0  i 0)
      (repeat (sslength ss)
        (setq e (ssname ss i)
              i (1+ i)
              len (vl-catch-all-apply
                    'vlax-curve-getDistAtParam
                    (list e (vlax-curve-getEndParam e))
                  )
        )
        (if (or (vl-catch-all-error-p len) (null len))
          (setq bad (1+ bad))          ; e.g. polyface / mesh polylines
          (setq tot (+ tot len)
                cnt (1+ cnt))
        )
      )

      (princ (strcat "\nObjects measured : " (itoa cnt)))
      (if (> bad 0)
        (princ (strcat "\nSkipped (not measurable) : " (itoa bad)))
      )
      (princ (strcat "\nTOTAL LENGTH     : " (rtos tot 2 2) " units"
                     "  (= " (rtos (/ tot 1000.0) 2 3) " m if units are mm)"))

      (initget "Yes No")
      (if (= "Yes" (getkword "\nPlace total as text in drawing? [Yes/No] <No>: "))
        (if (setq pt (getpoint "\nPick text location: "))
          (progn
            (setq ht  (getvar "TEXTSIZE")
                  txt (strcat "TOTAL L = " (rtos tot 2 2)))
            (entmake
              (list '(0 . "TEXT")
                    (cons 10 (trans pt 1 0))
                    (cons 40 ht)
                    (cons 1 txt)
                    (cons 7 (getvar "TEXTSTYLE"))
              )
            )
            (princ (strcat "\nText placed: " txt))
          )
        )
      )
    )
    (princ "\nNothing selected.")
  )
  (princ)
)

(princ "\nTLEN loaded. Type TLEN to run.")
(princ)
```
`examples/TLEN.md` holds the routine `TLEN.lsp`, which totals the length of selected lines, arcs, circles, ellipses, splines and polylines, reports units and metres, and optionally places the total as text. Use it as the reference for style and structure.
