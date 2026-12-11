# CAD LISP Toolkit

CAD LISP Toolkit helps Claude write, review and debug AutoLISP routines for everyday CAD drafting in construction and machine engineering. Ask in plain words - for example "write a LISP that totals the length of selected polylines" or "this routine gives bad argument type, fix it" - and Claude returns a complete `.lsp` file that you load with `APPLOAD` and run as a command.

## Skills

- **autolisp-writer** - writes new routines following a consistent structure: local variables, a safe error handler that restores system variables, filtered selections, UCS-correct coordinates, and one-step UNDO. Covers quantity takeoff (lengths, areas, counts), annotation and auto-numbering, layer standards and cleanup, title block attribute updates, batch plotting, and fabrication helpers such as bolt hole patterns and plate outlines. Includes an example routine, `TLEN`, that totals the length of selected curves.
- **autolisp-debugger** - explains common command-line errors (bad argument type, no function definition, malformed list and others), finds the cause in your code, and returns a corrected file with the changes listed.

## Compatibility

Routines target full AutoCAD-compatible CAD programs that run AutoLISP. AutoCAD LT 2024 and later runs AutoLISP without the ActiveX (`vla-`/`vlax-`) functions; tell Claude if you use LT and it will avoid them.

## What this plugin runs, sends and fetches

This plugin contains only instructions (skills) and one example text file. It runs no scripts, starts no servers, installs no packages, and sends no data anywhere. The `.lsp` files Claude writes run only when you load them in your own CAD program. Always test a new routine on a copy of a drawing first.

## License

MIT - see `LICENSE`.
