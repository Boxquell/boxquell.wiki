# Installation

Install the `boxquell` command and the desktop app with one script, with Homebrew, or from source.

> [!WARNING]
> Only Linux (x86_64, KVM) is built and tested. macOS and Windows are built by CI, but nobody has run a sandbox there yet. Release binaries for macOS and Windows are signed only once the signing certificates are configured, so they may be unsigned. See [[Security Model]].

## Installers

```sh
# Linux, macOS
curl -fsSL https://github.com/Boxquell/boxquell/releases/latest/download/install.sh | sh

# Homebrew
brew install boxquell/tap/boxquell

# Windows (PowerShell)
irm https://github.com/Boxquell/boxquell/releases/latest/download/install.ps1 | iex
```

The scripts download the latest release, check it against the release's `SHA256SUMS`, and install the `boxquell` command and the desktop app for your user. Nothing needs root or administrator rights. Run the script again to update. They also tell you what else your computer needs.

| | Linux and macOS (`install.sh`) | Windows (`install.ps1`) |
|---|---|---|
| Command goes to | `~/.local/bin` | `%LOCALAPPDATA%\Programs\Boxquell` (added to your PATH) |
| Desktop app | Application menu (Linux), Applications (macOS) | Start menu |
| Install elsewhere | `--dir <path>` | `-Dir <path>` |
| Command only | `--no-desktop` | `-NoDesktop` |
| Install missing dependencies without asking | `--deps` | `-Deps` |
| Never install dependencies | `--no-deps` | `-NoDeps` |
| Remove again | `--uninstall` | `-Uninstall` |

Sandboxes and settings stay when you uninstall. Environment variables: `BOXQUELL_INSTALL_DIR` (same as the directory option), `BOXQUELL_RELEASE_URL` (folder to download from; default is the latest release), `BOXQUELL_NO_DESKTOP` (`install.sh`), and `NO_COLOR` for plain output.

By default the script asks before it installs anything missing. Releases also carry the desktop packages on their own: AppImage and .deb, a macOS app and a Windows installer.

## What each platform needs

| Platform | Needs | Notes |
|---|---|---|
| Linux | libkrun and libkrunfw, or QEMU; access to KVM (`/dev/kvm`); an OpenSSH client | The script uses pacman, dnf or apt-get. On Debian and Ubuntu QEMU runs the sandboxes, because they do not package libkrun. If you were added to the `kvm` group, log out and in again. |
| macOS | libkrun (`brew tap slp/krun`, `brew install libkrun`) | Needs Homebrew for that. Untested. |
| Windows | QEMU, an OpenSSH client, the Windows Hypervisor Platform | Enabling the Hypervisor Platform needs administrator rights and a restart. Untested. |

If virtualization is off, enable it in the firmware (BIOS/UEFI) settings.

Check the result:

```sh
boxquell doctor
```

## Build from source (Linux)

You need KVM, an OpenSSH client, git, Docker (only to build the guest image), Rust and Node.js. For the default backend install [libkrun and libkrunfw](https://github.com/containers/libkrun); the `qemu` backend needs `qemu-system-x86_64` instead.

```sh
git clone https://github.com/Boxquell/boxquell && cd boxquell
(cd ui && npm ci && npm run build)        # the web UI is embedded into the binary
cargo build --release
export PATH="$PWD/target/release:$PATH"

boxquell doctor              # checks KVM, libkrun, QEMU and ssh
```

The desktop app is a small Tauri app in `apps/desktop`:

```sh
(cd apps/desktop && npm install && npx tauri build --no-bundle)
scripts/install-desktop-entry.sh        # Linux: adds this build to the application menu
```

## Shell completion

```sh
boxquell completions fish > ~/.config/fish/completions/boxquell.fish
boxquell completions bash > ~/.local/share/bash-completion/completions/boxquell
```

Supported shells: bash, elvish, fish, powershell, zsh.

## Verifying a release

```sh
sha256sum -c SHA256SUMS --ignore-missing
gh attestation verify <file> --repo Boxquell/boxquell
```

Releases also carry a software bill of materials (CycloneDX).

Next: [[Quick Start]] | [[Operating Systems]] | [[Troubleshooting and FAQ]]
