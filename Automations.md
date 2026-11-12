# Automations

Two mechanisms run on top of a session (SSH or serial): **macros** (manual, on demand)
and **expect rules** (auto-fire on output). The same picker also **pastes saved
passwords** on demand.

Global automations live in `~/.config/gukab/automations.toml`; a host may also
carry its own under `[[hosts.macros]]` / `[[hosts.expects]]`.

> **In-app macro manager:** press **`Ctrl+G`** in the host list to list, add, edit,
> and delete the global macros (including each macro's nested expect rules) without
> hand-editing `automations.toml`. `send` is edited as a list of command lines; saves
> are validated and written back to `automations.toml`. Per-host macros are still edited
> in the TOML file.

## Macros

A macro has a `key` (typed in the picker) and a `send` payload. Mid-session,
**`Ctrl+G`** opens the fuzzy macro picker (`Ctrl+G Ctrl+G` sends a literal
`Ctrl+G`). Results are ranked by relevance, same as the host list. The key is
configurable — `escape_key` in [`settings.toml`](Configuration#settingstoml); before
v2.0.0 it was `Ctrl+A`.

```toml
[[macros]]
key = "en"
send = "enable"
```

A `send` may be **multi-line** (TOML triple-quoted) — each non-empty line is sent
as its own Enter-terminated command:

```toml
[[macros]]
key = "port-access"
send = """
configure terminal
interface range Gi1/0/1 - 24
switchport mode access
end
"""
```

## Expect rules

When `pattern` (a regex) appears in the session output, gukab auto-sends a
response: either `send` (literal) or the keychain password named by
`send_credential`.

**Every rule fires at most once per arming** (since v1.8.0): after firing it
disarms until the macro that owns it runs again — each run (`on_connect` or a
manual `Ctrl+G` run) re-arms it for exactly one more firing. So a wrong
auto-sent password is never retried into an account lockout, and a rule that
already fired never answers an unrelated later prompt (e.g. the `Password:`
asked while creating a user on the switch). The old `once` field is gone;
configs that still contain it load fine (it is ignored).

```toml
[[macros.expects]]
pattern = "[Pp]assword:"
send_credential = "enable"   # keychain entry; store with Ctrl+K
```

A rule must set exactly one of `send` / `send_credential`. Credentials are read
from the keychain at match time, never stored in config.

## on_connect & scoping

A host's `on_connect = ["en"]` auto-runs those macros right after connecting, and
**arms that macro's expect rules** (one firing each).

- **Macros** (global or per-host) are always available for manual `Ctrl+G` use;
  they never auto-fire.
- **A macro's `expects` arm each time that macro runs** (via `on_connect` or
  `Ctrl+G`), for at most one firing per rule per run.
- A host's own `[[hosts.expects]]` are armed at connect (also one firing each).

So the `en` macro can own the `[Pp]assword:` → enable-secret rule, and it only
applies to hosts that actually run `en`; a plain in-band-login switch (no
`on_connect`) gets no auto-answers.

## Pasting a password

When `sudo` (or anything else) asks for a password mid-session, open the picker
(`Ctrl+G`) and choose a `🔑` row:

- **The connected host's own login password** is pinned at the top (password hosts
  only — a key host's `credential_ref` is its key passphrase and is never offered).
- **Every credential saved with `Ctrl+K`** follows. Only their *names* are stored, in
  `automations.toml`:

```toml
[[credentials]]
ref = "ubuntu24-sudo"   # keychain entry; Ctrl+K adds these automatically
```

Picking a row reads the secret from the keychain at that moment, types it **without**
Enter, and wipes it from memory afterwards. If the current output line doesn't end in a
password prompt (`password:`, `passphrase:`, `passcode:`, `parola:`, `şifre:` …), gukab
asks `[y/N]` first — pasting into a shell would echo the secret onto the screen, the
session log and the remote history. Expect rules never use these rows; nothing is sent
unless you pick it.

