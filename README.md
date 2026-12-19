# go-gui bindings

Generated with Ryegen for `github.com/go-gui-org/go-gui@v0.101.0`.

```sh
GOWORK=off go generate .
GOWORK=off go build -o rye-go-gui .
./rye-go-gui ./example.rye
```

The bindings cover the `gui` package (imported as `gogui`) and
`gui/backend` (imported as `gogui/backend`). go-gui is CGo-free on desktop.

Generic helpers such as `gui.State[T]` and `gui.Some[T]` are not bound by
Ryegen because they require type arguments not expressible from Rye; use
Rye variables and the non-generic view/window API from `example.rye`.

## Examples

- `example.rye` — minimal go-gui window with a label and button
- `repl.rye` — small interactive Rye REPL rendered with go-gui widgets
- `examples/01-hello-world.rye` — minimal window with a label and button
- `examples/02-layouts.rye` — nested columns, rows, cards, padding, spacing
- `examples/03-counter.rye` — mutable Rye state with increment/reset buttons
- `examples/04-form.rye` — inputs, checkbox, and submit message
- `examples/05-shopping-list.rye` — add/remove tasks from a list
- `examples/06-live-clock.rye` — background updates with `InvalidateLayout`
- `examples/07-progress.rye` — progress bar driven by Rye state
- `examples/08-scroll-list.rye` — scrollable list built with `for range`
- `examples/09-multiplication-table.rye` — multiplication table in a scrollable list
- `examples/10-get-my-ip.rye` — fetch public IP with Go's net/http
- `examples/11-transparent-selection.rye` — transparent fullscreen window with drag-to-select rectangle overlay
- `examples/12-transparent-region.rye` — transparent resizable window that reports its screen coordinates and size
- `examples/imap-mail/main.rye` — full IMAP/SMTP mail client (copy `mail-config.example.rye` to `mail-config.rye`)

Run one with:

```sh
./rye-go-gui examples/03-counter.rye
```
