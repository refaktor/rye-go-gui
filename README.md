# go-gui bindings

Generated with Ryegen for `github.com/go-gui-org/go-gui@v0.102.0` and Rye `v0.2.88`.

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
- `examples/example.rye` — comprehensive demo with clock, select, progress, list and button
- `examples/01-hello-world.rye` — minimal window with a label and button
- `examples/02-layouts.rye` — nested columns, rows, cards, padding, spacing
- `examples/03-button-spacer.rye` — button + flexible spacer (Fyne port)
- `examples/03-counter.rye` — mutable Rye state with increment/reset buttons
- `examples/04-form.rye` — inputs, checkbox, and submit message
- `examples/04-feedback-form.rye` — multiline input, select and dialog (Fyne port)
- `examples/05-live-clock.rye` — live clock via background goroutine (Fyne port)
- `examples/05-shopping-list.rye` — ListBox shopping list with add/remove-selected actions
- `examples/06-live-clock.rye` — background updates with `InvalidateLayout`
- `examples/06-my-home.rye` — image + live sensor temperature (Fyne port)
- `examples/07-progress.rye` — progress bar driven by Rye state
- `examples/07-signup-form.rye` — password field and enabling checkbox (Fyne port)
- `examples/08-million-item-list.rye` — virtualized 1,000,000-item list (Fyne port)
- `examples/08-scroll-list.rye` — scrollable list backed by ListBox
- `examples/09-multiplication-table.rye` — multiplication table rendered with Table
- `examples/09-players-list.rye` — players table (Fyne port)
- `examples/10-get-my-ip.rye` — fetch public IP with Go's net/http
- `examples/10-multiplication-table.rye` — multiplication table with Table (Fyne port)
- `examples/11-percentage-clock.rye` — live progress bars for year/day/time (Fyne port)
- `examples/11-transparent-selection.rye` — transparent fullscreen window with drag-to-select rectangle overlay
- `examples/12-shopping-list.rye` — ListBox shopping list (Fyne port)
- `examples/12-transparent-region.rye` — transparent resizable window that reports its screen coordinates and size
- `examples/13-tabbed-settings.rye` — tabs, slider, checkboxes and volume state (Fyne port)
- `examples/14-micro-book-reader.rye` — Markdown pages with Previous/Next (Fyne port)
- `examples/15-get-my-ip.rye` — HTTP fetch, background job and dialog (Fyne port)
- `examples/16-movie-database-crud.rye` — SQLite table with prev/next/new/save/delete (Fyne port)
- `examples/17-chat-app.rye` — mock chat Table with done/todo filters (Fyne port)
- `examples/17-TODO-DB-app.rye` — SQLite-backed ListBox todo list (Fyne port)
- `examples/19-doc-downloader.rye` — Cebelca document list and PDF action demo (Fyne port)
- `examples/20-gui-console.rye` — Rye console with persistent context and output pane
- `examples/20-gui-repl.rye` — small Rye REPL rendered with go-gui widgets (Fyne port)
- `examples/fantasy_books.rye` — ListBox checklist with add/toggle/delete (Fyne port)
- `examples/rye-table.rye` — static Rye table viewer (Fyne port)
- `examples/ai-chat/main.rye` — local Ollama AI chat with ListBox conversations, VirtualList messages and SQLite history
- `examples/imap-mail/main.rye` — full IMAP/SMTP mail client (copy `mail-config.example.rye` to `mail-config.rye`)
- `examples/invoicefox/invoices.rye` — InvoiceFox/Cebelca invoice browser with Table
- `examples/lightray/main.rye` — Cebelca invoice flow dashboard with Table and Rye console
- `examples/lightray-wizard/main.rye` — blocking step-by-step Cebelca GUI wizard with Table
- `examples/PointOfSames/main.rye` — minimal point-of-sale with ListBox panels and shared `pos.rye` core
- `examples/smdmail/smdmail.rye` — Simple MarkDown Mail client demo with ListBox mailbox
- `examples/frye-console/main.rye` — GUI context explorer for a loaded Rye context
- `examples/hello-world-build/main.rye` — minimal hello world build example
- `examples/flui/main.rye` — step-by-step ListBox checklist wizard

Fyne-specific experiments that depend on extra bindings or libraries are not
ported directly: `lightrye` (custom Go rowtable widget), `streamer` (mpv audio
library) and `imap-mail-go` (Go source); the `imap-mail` Rye example covers the
mail client use case.

Run one with:

```sh
./rye-go-gui examples/03-counter.rye
```

Run subfolder examples from either the repository root or their own folder,
for example:

```sh
./rye-go-gui examples/ai-chat/main.rye
cd examples/imap-mail && ../../rye-go-gui main.rye
```
