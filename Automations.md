# Automations

Two mechanisms run on top of an SSH session: **macros** (manual, on demand) and
**expect rules** (auto-fire on output).

Global automations live in `~/.config/gukab/automations.toml`; a host may also
carry its own under `[[hosts.macros]]` / `[[hosts.expects]]`.

> **In-app macro manager:** press **`Ctrl+G`** in the host list to list, add, edit,
> and delete the global macros (including each macro's nested expect rules) without
> hand-editing `automations.toml`. `send` is edited as a list of command lines; saves
> are validated and written back to `automations.toml`. Per-host macros are still edited
> in the TOML file.

## Macros

A macro has a `key` (typed in the picker) and a `send` payload. Mid-session,
**`Ctrl+A`** opens the fuzzy macro picker (`Ctrl+A Ctrl+A` sends a literal
`Ctrl+A`). Results are ranked by relevance, same as the host list.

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
manual `Ctrl+A` run) re-arms it for exactly one more firing. So a wrong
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

- **Macros** (global or per-host) are always available for manual `Ctrl+A` use;
  they never auto-fire.
- **A macro's `expects` arm each time that macro runs** (via `on_connect` or
  `Ctrl+A`), for at most one firing per rule per run.
- A host's own `[[hosts.expects]]` are armed at connect (also one firing each).

So the `en` macro can own the `[Pp]assword:` → enable-secret rule, and it only
applies to hosts that actually run `en`; a plain in-band-login switch (no
`on_connect`) gets no auto-answers.
