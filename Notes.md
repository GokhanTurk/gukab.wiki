# Notes

gukab keeps quick notes in the right-hand panel, under the switch art
(added in **v1.8.0**). Press **`Ctrl+O`** to focus the section.

## Storage

Each note is a plain **`.md` file** in `~/.config/gukab/notes/`
(Windows: `%APPDATA%\gukab\notes\`):

- The **title is the file name** (without the `.md` extension). Unicode titles
  work; characters that are invalid in file names (`/ \ : * ? " < > |`) are
  replaced with `_`.
- The list is sorted **most recently modified first** and re-read every time you
  press `Ctrl+O` — so notes you create or edit **outside gukab** (any editor,
  synced folders, `grep`-able) show up too.
- On Linux and macOS the directory is `0700` and files are `0600`, like the rest of
  the config directory; on Windows they inherit the per-user `%APPDATA%` permissions.

## Keys (while the panel is focused)

| Key | Action |
|-----|--------|
| `↑` / `↓` | Select a note |
| `Enter` | Quick preview (scrollable popup — `↑↓`/`PgUp`/`PgDn`, `Esc` closes) |
| `a` | Add a note (type the title; the file opens in your editor) |
| `e` | Edit the selected note in your editor |
| `r` | Rename the selected note (renames the file) |
| `d` | Delete the selected note (with confirmation) |
| `l` | Change the section label (see below) |
| `h` | Hide the section (`Ctrl+O` brings it back) |
| `Esc` | Back to the host list |

The shortcut hints are always shown right under the section.

## Editing

Editing opens an **external editor** and returns to gukab when it closes:

- **Linux:** `$VISUAL`, then `$EDITOR`, then the first of `nano` / `vim` / `vi`
  found on `PATH`.
- **Windows:** Notepad (always present).
- **macOS:** same as Linux — `$VISUAL`, `$EDITOR`, then `nano` / `vim` / `vi`.

## Section label & hiding

The section header says **Notes** by default. Press `l` to rename it (e.g.
"Notlar") — the label is display-only; the on-disk folder is always `notes/`.
Press `h` to hide the section entirely. Both preferences persist in
`~/.config/gukab/settings.toml`:

```toml
[notes]
label = "Notes"
hidden = false
```

> The panel needs a reasonably sized terminal (≥ 90 columns and enough rows under
> the banner). On a smaller window the section is not drawn and `Ctrl+O` explains
> why.
