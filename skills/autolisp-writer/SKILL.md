---
name: autolisp-writer
description: Write new AutoLISP (.lsp) routines for CAD drafting work in construction and machine engineering - quantity takeoff (lengths, areas, counts), annotation and numbering, layer standards and cleanup, title block and attribute updates, batch plotting, and fabrication helpers such as bolt patterns and plate outlines. Use when the user asks for a LISP routine, a CAD command, or to automate a repetitive drafting task.
---

# AutoLISP writer

Write a complete, loadable `.lsp` file that the user loads with `APPLOAD` and runs by typing a command name.

## Before writing

Settle these from the request; ask only for what changes the code:

1. **What the user selects** (object types, picks, window) and **what comes out** (command-line report, text in the drawing, new objects, a CSV file).
2. **Units**: assume drawing units are millimetres unless told otherwise; show metres where a total is useful.
3. **Product**: full AutoCAD supports `vl-`, `vla-` and `vlax-` functions. AutoCAD LT 2024 and later runs AutoLISP but not ActiveX (`vla-`/`vlax-` object model). If the user says LT, avoid ActiveX and use `entget`/`entmod`/`entmake` instead.
4. **Command name**: short, uppercase, not clashing with a built-in command (check: not LINE, MOVE, AREA, etc.).

## File structure

Every file follows this layout:

```lisp
;;; ---------------------------------------------------------------
;;; NAME.lsp  -  one-line purpose
;;; Command : NAME
;;; Objects : what it works on
;;; Output  : what it produces
;;; Needs   : full AutoCAD / works in LT
;;; Load    : APPLOAD -> NAME.lsp, then type NAME
;;; ---------------------------------------------------------------

(defun c:NAME ( / *error* local-vars ...)
  (vl-load-com)                      ; only when vl-/vla-/vlax- is used
  (defun *error* (msg) ...)          ; restore sysvars, report real errors
  ;; 1. save system variables you change (CMDECHO, OSMODE, CLAYER ...)
  ;; 2. get input with ssget filters / getpoint / getkword
  ;; 3. do the work
  ;; 4. restore system variables
  (princ)                            ; quiet exit
)
(princ "\nNAME loaded. Type NAME to run.")
(princ)
```

## Rules

- **Declare every local variable** after the `/` in `defun` so nothing leaks into the global namespace.
- **Local `*error*`**: ignore `*CANCEL*`, `*QUIT*`, `*EXIT*`; restore any system variables you changed; wrap edits in `(command "_.UNDO" "_BE")` / `(command "_.UNDO" "_E")` so one UNDO reverses the routine.
- **Filter selections** with `ssget` DXF filters, e.g. `'((0 . "LINE,LWPOLYLINE,ARC"))`, and handle a `nil` selection.
- **Prefer `entmake`/`entmod`** over `(command ...)` for creating and editing objects: faster and independent of OSMODE. When `(command ...)` is needed, use underscore-dot names (`"_.LINE"`) so it works in every language version and is not affected by redefined commands, and set OSMODE to 0 during the call.
- **Coordinates**: user points are in the current UCS; convert with `(trans pt 1 0)` before writing WCS data to `entmake`.
- **Lengths**: use `vlax-curve-getDistAtParam` with `vlax-curve-getEndParam` for curves (full AutoCAD); wrap in `vl-catch-all-apply` and count objects that cannot be measured.
- **Numbers to text**: `rtos` with explicit mode and precision, e.g. `(rtos x 2 2)`.
- **No hard-coded paths** to the user's machine; use `(getvar "DWGPREFIX")` for files next to the drawing.
- Keep the code readable: comment each block, one routine per command, helper functions prefixed with the command name to avoid clashes.

## After writing

1. Save the file as `NAME.lsp` and give it to the user.
2. Tell them in one or two lines how to load and run it, and what it does not handle.
3. State plainly that it has not been run in CAD unless it actually was, and ask them to paste any command-line error back.

## Example

`examples/TLEN.lsp` totals the length of selected lines, arcs, circles, ellipses, splines and polylines, reports units and metres, and optionally places the total as text. Use it as the reference for style and structure.
