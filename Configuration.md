# Configuration

Config lives in `~/.config/gukab/` (Windows: `%APPDATA%\gukab\`):

| File | Purpose |
|------|---------|
| `hosts.toml` | Hosts and groups |
| `automations.toml` | Reusable macros, expect rules and the names of pasteable credentials (see [Automations](Automations)) |
| `settings.toml` | App preferences — notes label / visibility, in-session picker key (see [`settings.toml`](#settingstoml)) |
| `known_hosts` | Trusted SSH host-key fingerprints (see [Security](Security)) |
| `log/<host>/<timestamp>.log` | Per-session transcripts, clean plain text (see [Session logs](#session-logs)) |
| `notes/` | Panel notes, one `.md` file per note (see [Notes](Notes)) |

Copy-paste starting points:
[`examples/hosts.toml`](https://github.com/GokhanTurk/gukab/blob/main/examples/hosts.toml)
and [`examples/automations.toml`](https://github.com/GokhanTurk/gukab/blob/main/examples/automations.toml).

> Global macros in `automations.toml` can also be managed in-app with the macro
> manager (`Ctrl+G`). [Serial / console](Serial-Console) connections are ephemeral —
> they are never written to config.

## `hosts.toml`

### Groups (optional)

Each group is a collapsible header in the list. `icon` is any glyph you paste —
a Nerd Font symbol, an emoji, or `""` for none.

```toml
[[groups]]
name = "Core"
icon = ""      # paste a glyph here, or leave empty
```

### Hosts

```toml
[[hosts]]
name = "core-sw-01"        # label shown in the list
hostname = "10.0.0.1"      # IP or DNS name
port = 22                  # optional, defaults to 22
username = "admin"
credential_ref = "core"    # keychain entry holding the password (see below)
group = "Core"             # optional; omit for an ungrouped host
on_connect = ["en"]        # optional; macro keys to run right after connecting
```

| Field | Required | Notes |
|-------|----------|-------|
| `name` | yes | Display label |
| `hostname` | yes | IP or DNS |
| `port` | no | Default `22` |
| `username` | yes | SSH user |
| `credential_ref` | no | Keychain entry name for the password — or the passphrase of `identity_file`. Omit for a key-only host with an unencrypted key |
| `identity_file` | no | Path to a private key for SSH-key auth (see below) |
| `group` | no | Group membership |
| `on_connect` | no | Macro keys auto-run on connect |
| `macros` / `expects` | no | Per-host automation (see [Automations](Automations)) |

## Credentials

Passwords are **never** stored in `hosts.toml` — they live in the OS keychain.
Add one in the TUI with **`Ctrl+K`** (reference + password; this also lists it for
[pasting from the picker](Automations#pasting-a-password)), or from a shell. Every
entry uses service `gukab` and the `credential_ref` as the account:

**Linux** (Secret Service; `secret-tool` comes with `libsecret` on Arch, `libsecret-tools`
on Debian/Ubuntu — it prompts for the password):

```sh
secret-tool store --label='keyring:<credential_ref>@gukab' service gukab username <credential_ref>
```

**Windows** (Credential Manager; the target name is `<credential_ref>.gukab`):

```powershell
cmdkey /generic:<credential_ref>.gukab /user:<credential_ref> /pass:<password>
```

**macOS** (Keychain):

```sh
security add-generic-password -s gukab -a <credential_ref> -w '<password>' -U
```

`credential_ref` in a host ties it to the keychain entry of the same name. Passwords
typed on a command line can end up in your shell history — `Ctrl+K` avoids that, as
does `secret-tool`'s prompt; with `cmdkey` / `security` you can clear the history
entry afterwards.

## SSH key authentication

Set `identity_file` (in the host form's **SSH key file** field, or directly in
`hosts.toml`) to authenticate with a private key instead of a password:

```toml
[[hosts]]
name = "edge-rtr-01"
hostname = "10.0.3.1"
username = "netops"
identity_file = "~/.ssh/id_ed25519"   # `~` / `$HOME` expanded
group = "Core"
# credential_ref omitted — the key has no passphrase
```

- **Only the path is stored.** The key material is never copied into `hosts.toml`
  or the keychain; the file stays on disk where you keep it.
- **Passphrase-protected keys:** store the passphrase in the keychain with `Ctrl+K`
  and name it in `credential_ref`. The same field thus holds a password for password
  hosts or a passphrase for key hosts.
- **Auth order:** gukab authenticates the way the OpenSSH client does — it probes with
  `none` first (this carries no credential, and is also the login for switches that
  authenticate in-band over the shell), then tries **only the methods the device
  advertises**, offering a credential exactly once: public key if `identity_file` is set
  and the device offers `publickey`, otherwise a single password attempt via `password`,
  or via `keyboard-interactive` for devices that advertise only that. The same password
  is never re-sent by a second method, so a wrong credential costs the device's
  login-attempt counter one failure rather than several. On a key host the keychain
  secret is used **only** to unlock the key — it is never sent to the device as a login
  password. When auth fails, gukab names the methods the device offered and the one it
  tried.
- **Formats:** OpenSSH, legacy PEM (PKCS#1 `BEGIN RSA PRIVATE KEY`), PKCS#8, and
  PuTTY `.ppk`. A key file readable by group/other triggers a non-blocking warning
  (`chmod 600` recommended).

## `settings.toml`

App preferences; every key is optional. `[notes]` is written by gukab when you rename or
hide the notes section, `[session]` is edited by hand:

```toml
[notes]
label = "Notes"        # section header in the right-hand panel (see Notes)
hidden = false         # `h` hides it, Ctrl+O brings it back

[session]
escape_key = "ctrl-g"  # in-session picker key; default "ctrl-g"
```

`escape_key` takes `ctrl-` plus any letter or `]` `\` `^` `_`. Ctrl+C / D / H / I / J /
M are refused with a clear message (they are interrupt, EOF, Backspace, Tab, line feed
and Enter).
Use `escape_key = "ctrl-a"` to keep the pre-2.0 key — but `Ctrl+A` is also
beginning-of-line in bash/zsh and on switch CLIs. See [Keybindings](Keybindings#in-a-session).

## Session logs

Every session (SSH and serial) is logged to `log/<host>/<YYYY-MM-DD_HH-MM-SS>.log`
(Windows: `%APPDATA%\gukab\log\<host>\`). Since **v2.1.0** the log is clean, readable
plain text — what you saw on screen, without the terminal's control codes:

- **No escape codes** — colors, window titles, bracketed-paste toggles and similar
  terminal sequences are dropped.
- **Commands as actually run** — line editing is resolved: a typo fixed with Backspace,
  a command recalled with ↑ and changed, `sudo ` added in front with Home, or a path
  finished with Tab is logged in its final form.
- **Full-screen programs** (nano, vim, less, htop …) become one line:
  `[full-screen program 14:32:05 – 14:35:40]`. The command that opened them is on the
  line above; what was done inside them is not logged.
- **Pager prompts** such as Cisco's `--More--` are removed.
- **Per-command headers** — on servers whose shell emits systemd's `OSC 3008` context
  markers (systemd 258+, e.g. Ubuntu 26.04), each command gets a time + working-directory
  header, and a failed command an exit line:

  ```
  ── 14:51:10  /opt/docker ──
  user@server:/opt/docker$ rm forgejo -r
  rm: cannot remove 'forgejo': Permission denied
  [exit 1]
  ```

  On other systems (older distros, network devices) the log is the same, just without
  these headers.

gukab logs what the remote echoes back, not your keystrokes — Tab completion and
history happen on the server, so the echo is the command as really executed. One
known limit: editing a command longer than the terminal width may log that line
incompletely.

### Converting older logs

Logs written before v2.1.0 are raw terminal streams. Convert them with:

```bash
gukab --clean-log ~/.config/gukab/log            # every .log under the folder
gukab --clean-log ~/.config/gukab/log/<host>/<file>.log
```

Each log gets a readable `<name>.clean.log` copy next to it; the originals are not
changed, and logs that are already clean are skipped. Converted logs have no real
times, so their headers show only the directory.
