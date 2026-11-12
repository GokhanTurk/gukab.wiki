# gukab

A terminal-only (TUI) SSH **and serial/console** connection manager for network
devices, built in Rust with `ratatui` + `russh` (pure-Rust SSH, no OpenSSL).
Targets Arch Linux x86_64, Windows 10/11 (Windows Terminal), and macOS
(Apple Silicon + Intel).

## Contents

- **[Installation](Installation)** — one-liner, manual download, from source, updating
- **[Configuration](Configuration)** — `hosts.toml`, groups, credentials, `settings.toml`, session logs
- **[Automations](Automations)** — macros, expect rules, on-connect, password paste, in-app macro manager
- **[Serial / Console](Serial-Console)** — connect to a device console over USB-serial
- **[Notes](Notes)** — quick `.md` notes in the right-hand panel
- **[Keybindings](Keybindings)** — host list & in-session keys
- **[Security](Security)** — credentials, host-key verification, file permissions

## What it does

- **Fuzzy host search** with relevance ranking — the closest match floats to the top.
- **Host groups** — collapsible, per-group icons, indented members.
- **Session automation** — keyboard macros (`Ctrl+G` fuzzy picker, key configurable)
  and regex `expect` rules that auto-answer prompts (e.g. enable passwords). Each rule
  fires at most once per macro run, so a wrong password is never retried into a
  lockout. Add/edit macros in-app with the **macro manager** (`Ctrl+G` in the host list).
- **Paste a password on demand** — when `sudo` (or anything else) asks for a password,
  pick it by name from the `Ctrl+G` menu: the connected host's own login password first,
  plus every credential saved with `Ctrl+K`. Read from the keychain at that moment,
  typed without Enter; gukab asks before sending if no password prompt is on screen.
- **Serial / console connections** — connect to a device console over a USB-serial
  adapter (`Ctrl+L`): pick the device and baud, change baud live, with the same macros /
  expects / logging as SSH. Nothing is saved.
- **Password or SSH-key auth** — point a host at a private key (`identity_file`);
  only the path is stored, never the key. gukab uses only the auth methods a device
  advertises and offers a credential once, so a wrong password can't walk a switch's
  login-attempt counter into a lockout.
- **Talks to old and new gear** — offers everything from post-quantum key exchange down
  to the SHA-1/CBC fallbacks legacy switch stacks need (including the ECDH NIST curves
  Aruba's Mocana stack requires).
- **Notes panel** — quick notes under the switch art (`Ctrl+O`): add, preview,
  rename, delete; edited in your own editor. Plain `.md` files in
  `~/.config/gukab/notes/`, so they're yours to grep and sync.
- **Credentials in the OS keychain** — Linux Secret Service, Windows Credential
  Manager, macOS Keychain; never written to config files.
- **Window resizes reach the remote** — in SSH sessions, full-screen programs on the
  device follow your terminal size.
- **Per-session logging** — every session transcript saved per host/device as clean,
  readable text: line edits resolved to the command actually run, no control codes,
  per-command time / directory / exit headers on systemd 258+ servers. Older logs
  convert with `gukab --clean-log` (see [Configuration](Configuration#session-logs)).

Repository: <https://github.com/GokhanTurk/gukab>
