---
name: autolisp-debugger
description: Review, debug and fix existing AutoLISP (.lsp) code for CAD - explain command-line errors such as "bad argument type", "too few arguments", "no function definition" or "malformed list", find the cause in the code, and return a corrected file. Use when the user pastes LISP code, a LISP error message, or says a routine does not load or gives wrong results.
---

# AutoLISP debugger

Find why a routine fails, fix it, and return the corrected file with the change explained.

## Steps

1. **Collect**: the full code, the exact command-line error text, what the user selected or typed, and the CAD product and version (full AutoCAD or LT).
2. **Match the error** to its usual cause using the table below, then confirm it in the code: never guess a fix without pointing at the line.
3. **Check the whole file** for the common defects listed under "Review checklist", not only the line that failed.
4. **Fix** with the smallest change that solves the problem. Keep the user's command name, prompts and style.
5. **Return** the corrected `.lsp` file, a short list of what changed and why, and how to reload it (`APPLOAD` again, or `(load "NAME")`).

## Error messages

| Message | Usual cause |
| --- | --- |
| `; error: no function definition: VLAX-...` | `(vl-load-com)` missing, or running in AutoCAD LT where ActiveX is not available |
| `; error: no function definition: NAME` | Typo, function defined after it is called, or a helper not loaded |
| `; error: bad argument type: numberp: nil` | A variable is `nil` - usually a cancelled `getpoint`/`getreal` or an empty selection not checked |
| `; error: bad argument type: lselsetp nil` | `ssget` returned nil and the code used it anyway |
| `; error: bad argument type: stringp ...` | Passing a number where text is needed - use `rtos`/`itoa` |
| `; error: too few arguments` / `too many arguments` | Wrong argument count for a function or a misplaced parenthesis |
| `; error: malformed list on input` | Unbalanced parentheses or an unclosed string quote |
| `; error: extra right paren on input` | One closing parenthesis too many |
| `Unknown command` during the routine | `(command ...)` sequence out of step with the prompts; add `_` and `.` prefixes and check each prompt |
| Routine loads but does nothing | `c:` prefix missing from the command name, or `(princ)` swallowing output where a message was expected |

## Review checklist

- Every variable declared local after `/`.
- `*error*` defined locally and restores changed system variables.
- `nil` checks after every user input and `ssget`.
- `(trans pt 1 0)` used before `entmake` when the UCS may not be World.
- OSMODE handled around `(command ...)` calls.
- `vl-load-com` present when any `vl-`/`vla-`/`vlax-` function is used; ActiveX avoided for AutoCAD LT.
- Ends with `(princ)` for a clean exit.

## Limits

State that the fix has not been run in CAD unless it was, and ask the user to test and paste any new error.
