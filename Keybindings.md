# Keybindings

## Host list

| Key | Action |
|-----|--------|
| type | Fuzzy-filter the list (live) |
| `↑` / `↓` | Move selection |
| `Enter` | Connect to host / collapse-expand a group |
| `Ctrl+↑` / `Ctrl+↓` (or `Shift+↑` / `Shift+↓`) | Move the selected host up/down within its group (saved) |
| `Ctrl+N` | Add host |
| `Ctrl+E` | Edit selected host |
| `Ctrl+D` | Delete selected host (with confirmation) |
| `Ctrl+K` | Add a keychain credential (ref + password) |
| `Ctrl+G` | Macro manager (add / edit / delete global macros) |
| `Ctrl+L` | Console (serial) connection form — also the **＋ Console connection…** row |
| `Ctrl+O` | Focus the notes panel (un-hides it if hidden — see [Notes](Notes)) |
| `Esc` | Quit |

> If a connection can't be established (wrong password, changed host key, a serial port
> you lack permission on), gukab shows the reason in a popup over the list — `Esc` closes
> it and you keep your selection and search filter. A session that ran and then ended
> exits gukab, leaving its scrollback in your shell.
>
> Reordering is disabled while a search filter is active, since the list is then
> ranked by relevance rather than stored order.
>
> `Shift+↑/↓` is the macOS-friendly alternative — there `Ctrl+↑/↓` is captured by
> Mission Control / App Exposé before it reaches the terminal.

## Notes panel (after `Ctrl+O`)

| Key | Action |
|-----|--------|
| `↑` / `↓` | Select a note |
| `Enter` | Quick preview (scroll with `↑↓`/`PgUp`/`PgDn`, `Esc` closes) |
| `a` | Add a note (opens your editor) |
| `e` | Edit the selected note in your editor |
| `r` | Rename the selected note |
| `d` | Delete the selected note (with confirmation) |
| `l` | Change the section label |
| `h` | Hide the section |
| `Esc` | Back to the host list |

## In a session

| Key | Action |
|-----|--------|
| `Ctrl+A` | Open the fuzzy macro picker |
| `Ctrl+A` `Ctrl+A` | Send a literal `Ctrl+A` to the remote |
| `Ctrl+D` | (in the picker) disconnect the session |

Inside the macro picker: type to filter, `↑↓` select, `Enter` run, `Esc` cancel.
On a **serial console** the picker also pins a **baud rate** entry — select it to open
the baud chooser (`↑↓` for a preset or type a custom rate, `Enter` applies live).

## CLI

| Command | Action |
|---------|--------|
| `gukab` | Launch the host list |
| `gukab -V` / `--version` | Print version |
| `gukab -h` / `--help` | Print help |
| `gukab --trust-keychain` | (macOS) sign the binary so the keychain stops re-prompting after updates |
