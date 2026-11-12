# Serial / Console connections

gukab can connect to a device's **serial console** (a USB-to-serial adapter into the
console port) — for initial setup, recovery, or gear with no reachable management IP.

Serial connections are **ephemeral**: nothing is saved to config. You open a form,
enter the details, and connect.

## Opening the form

From the host list, press **`Ctrl+L`**, or select the always-present **`＋ Console
connection…`** row at the top and press `Enter`.

## The form

| Field | Notes |
|-------|-------|
| **Device** | Auto-detected ports are cycled with `↑↓` (USB adapters listed first), `Ctrl+R` rescans, or type a path. Defaults to the first detected port, or `/dev/ttyUSB0` on Linux / `COM1` on Windows. Examples: `/dev/ttyUSB0` (Linux), `COM3` (Windows), `/dev/cu.usbserial-XXXX` (macOS). |
| **Baud** | `↑↓` cycles presets (9600 / 19200 / 38400 / 57600 / 115200), or type a custom rate. Default 9600. |
| **Advanced** | Collapsed by default (`Enter` toggles). Exposes **data bits / parity / stop bits / flow control** — defaults are **8-N-1, no flow**, which fits virtually every network console cable, so you can just connect. |

`Tab` moves between fields; `↑↓` / `←→` change the focused field's value; `Enter`
connects; `Esc` cancels.

## In the session

A console session has the **same features as SSH** — the `Ctrl+G` macro picker, expect
rules, password paste, session logging, and colorized output. Only global macros apply
(there is no host). The `Ctrl+G` picker also pins a **baud rate** entry: select it to open the baud
chooser and change speed live (pick a preset with `↑↓` or type a custom rate) — handy
because consoles are a baud-guessing game.

Logs are written under `~/.config/gukab/log/<device>/`
(Windows: `%APPDATA%\gukab\log\<device>\`).

## Permissions

### Linux

Serial devices are group-owned, so a normal user may get **permission denied**. gukab
shows the exact one-time fix in a popup over the host list, naming the device's real
owning group (e.g. `uucp` on Arch, `dialout` on Debian/Ubuntu):

```sh
sudo usermod -aG uucp $USER    # then log out and back in
newgrp uucp                    # or apply it to the current shell only
```

gukab itself never runs as root — your config stays under your user.

### Windows

"Access denied" on a `COMx` port usually means the port is already open in another
program (another terminal, PuTTY) — close it and reconnect. The port number is shown in
Device Manager → *Ports (COM & LPT)*; some adapters (CH340, PL2303, CP210x) need the
vendor driver before a port appears.

### macOS

No group membership is needed — use the `/dev/cu.*` device (not `/dev/tty.*`, which
waits for a carrier signal). A "busy" error means another program (`screen`, another
terminal) holds the port. Like on Windows, CH340 / PL2303 / CP210x adapters may need the
vendor driver before a `/dev/cu.*` device appears.
