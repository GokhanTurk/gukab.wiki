# Installation

Prebuilt binaries are published for Linux x86_64, Windows x86_64 and macOS (Apple
Silicon + Intel). No Rust toolchain is needed unless you build from source.

## Linux — one-liner (recommended)

```sh
curl --proto '=https' --tlsv1.2 -LsSf \
  https://github.com/GokhanTurk/gukab/releases/latest/download/gukab-installer.sh | sh
```

Installs `gukab` and the `gukab-update` self-updater to `~/.local/bin` and adds that
folder to your shell's `PATH` (open a new terminal afterwards). If `gukab` is still not
found — or you installed with `GUKAB_NO_MODIFY_PATH=1` — add it yourself:

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc   # bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc     # zsh
fish_add_path ~/.local/bin                                                     # fish
```

Requirements:

- **A Secret Service keychain** for stored passwords — GNOME Keyring, KWallet or
  KeePassXC (with Secret Service enabled). Desktop sessions normally have one running.
- **libudev** (serial-port detection) — part of systemd, present on Arch, Debian/Ubuntu,
  Fedora and most other distros.

## Windows — one-liner (PowerShell)

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/GokhanTurk/gukab/releases/latest/download/gukab-installer.ps1 | iex"
```

Installs `gukab.exe` and `gukab-update.exe` to `%USERPROFILE%\.local\bin` and adds it to
your user `PATH` (open a new terminal afterwards). Requires Windows 10 1809+;
[Windows Terminal](https://aka.ms/terminal) is recommended. The binary is fully
self-contained — no Visual C++ Redistributable needed. Config and logs live in
`%APPDATA%\gukab\`; credentials are stored in the Windows Credential Manager. Serial
consoles use `COMx` port names.

## macOS — one-liner

```sh
curl --proto '=https' --tlsv1.2 -LsSf \
  https://github.com/GokhanTurk/gukab/releases/latest/download/gukab-installer.sh | sh
```

The same script as on Linux: it picks the Apple Silicon or Intel build, installs to
`~/.local/bin` and adds it to your `PATH` (open a new terminal afterwards). If `gukab` is
still not found (zsh is the default shell):

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

Credentials are stored in the macOS Keychain. After installing (and after each update)
run `gukab --trust-keychain` once — see [Updating](#updating).

## Manual download

Grab the archive for your platform from the
[latest release](https://github.com/GokhanTurk/gukab/releases/latest):

| Platform | Archive |
|----------|---------|
| Linux x86_64 | `gukab-x86_64-unknown-linux-gnu.tar.xz` |
| Windows x86_64 | `gukab-x86_64-pc-windows-msvc.zip` |
| Apple Silicon Mac | `gukab-aarch64-apple-darwin.tar.xz` |
| Intel Mac | `gukab-x86_64-apple-darwin.tar.xz` |

**Linux**

```sh
tar xf gukab-x86_64-unknown-linux-gnu.tar.xz
mkdir -p ~/.local/bin && mv gukab-*/gukab ~/.local/bin/   # or: sudo mv gukab-*/gukab /usr/local/bin/
```

**Windows** (PowerShell)

```powershell
Expand-Archive gukab-x86_64-pc-windows-msvc.zip -DestinationPath gukab-zip
New-Item -ItemType Directory -Force "$env:USERPROFILE\.local\bin" | Out-Null
Move-Item gukab-zip\gukab.exe "$env:USERPROFILE\.local\bin\" -Force
Unblock-File "$env:USERPROFILE\.local\bin\gukab.exe"   # clears the "downloaded from the internet" mark (SmartScreen)
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$env:USERPROFILE\.local\bin", "User")
```

Run the last line only once; open a new terminal so the `PATH` change takes effect.

**macOS**

```sh
tar xf gukab-*-apple-darwin.tar.xz
mkdir -p ~/.local/bin && mv gukab-*/gukab ~/.local/bin/
xattr -d com.apple.quarantine ~/.local/bin/gukab   # avoids "developer cannot be verified"
```

## From source

Requires a [Rust toolchain](https://rustup.rs):

```sh
git clone https://github.com/GokhanTurk/gukab
cd gukab && cargo install --path .
```

On Linux the build also needs the libudev headers (`libudev-dev` on Debian/Ubuntu,
`systemd-devel` on Fedora; included in `systemd-libs` on Arch). Windows needs the MSVC
build tools; macOS needs the Xcode command-line tools.

## Updating

If you used a one-liner, the self-updater was installed alongside — the same command
on every platform:

```sh
gukab-update
```

Or re-run the install one-liner (it always fetches the latest). From-source installs
update with `git pull && cargo install --path .`. Manual downloads: replace the binary
the same way you installed it.

After an update:

- **Linux / Windows:** nothing else to do — the Secret Service and the Windows
  Credential Manager don't tie stored passwords to the binary, so there are no new
  prompts.
- **macOS:** run `gukab --trust-keychain` once to stop the keychain re-prompting for
  every host — see [Security](Security#keychain-prompts-macos).

## Version / help

```sh
gukab --version    # or -V
gukab --help       # or -h
```
