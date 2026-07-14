# Fedora Sway dotfiles

Minimal Fedora 44 ARM64 desktop for an Apple Silicon UTM VM. This is a
standalone chezmoi source, not an overlay for the macOS dotfiles.

## Stack

- Sway, Waybar, Mako and foot
- Vicinae as the Raycast-like launcher
- Yazi as the file manager
- greetd + tuigreet as the login manager
- Rootless Podman + Compose and a `dev` Toolbx for project environments
- VS Code as the primary GUI editor and IntelliJ IDEA for JVM projects
- zsh, Starship, mise, Neovim and tmux
- Zen Browser from Flathub
- Slack as a dedicated Zen web-app window
- UTM clipboard integration through `spice-vdagent`

Kanata is intentionally omitted. Keyboard remapping happens on the macOS host
before UTM forwards input to the guest.

## Install

Start from a Fedora 44 ARM64 minimal installation. Install Git and chezmoi,
then initialize this repository:

```bash
sudo dnf5 install -y git chezmoi
chezmoi init --apply YOUR_GITHUB_USER/dotfiles-fedora
```

For a local checkout, copy this directory into the VM and run:

```bash
chezmoi init --apply /path/to/chezmoi-fedora
```

The first apply:

1. Installs Fedora packages, enables the Vicinae, mise and Yazi COPRs, and
   adds Microsoft's signed VS Code repository.
2. Enables greetd with tuigreet.
3. Adds Flathub and installs the ARM64 Zen Browser Flatpak.
4. Applies the dotfiles.
5. Installs Node LTS, Python 3.14, Temurin 21, pnpm and baseline user CLI tools
   through mise.
6. Installs the curated VS Code extensions and the latest official IntelliJ
   IDEA ARM64 release. The IntelliJ download is large, so the first apply can
   take a while.
7. Creates a Fedora 44 `dev` Toolbx containing compilers, development headers,
   Git tooling, Neovim, tmux and mise.

Reboot after the first successful apply:

```bash
systemctl reboot
```

## First login

Create a guest-specific SSH key. Do not place the host private key in a shared
folder.

```bash
ssh-keygen -t ed25519 -C "you@example.com"
gh auth login -p ssh -w
gh ssh-key add ~/.ssh/id_ed25519.pub -t "fedora-utm"
```

Useful keys:

| Key | Action |
| --- | --- |
| `Super+Return` | Terminal |
| `Super+Space` | Vicinae |
| `Super+E` | Yazi |
| `Super+B` | Zen Browser |
| `Super+G` | Lazygit |
| `Super+C` | VS Code |
| `Super+I` | IntelliJ IDEA |
| `Super+S` | Slack |
| `Hyper+H/J/K/L` | Focus direction |
| `Alt+Shift+H/J/K/L` | Move window |
| `Hyper+U/I/M/N/O/T` | Web/Code/Files/Extra/Git/Terminal |
| `Alt+U/I/M/N/O/T` | Move window to workspace and follow |
| `Hyper+Semicolon` | System mode |

`Hyper` means Ctrl+Alt+Super+Shift, matching the existing host-side Kanata
mapping.

Slack uses its supported Firefox web client in a dedicated Zen window because
Slack does not publish an ARM64 Linux desktop package. It appears as its own
Vicinae application and is also available through the `slack` command. Allow
notifications when Zen asks. Slack windows are routed to the Extra workspace.

## Why foot instead of Ghostty?

Foot is native to Wayland, packaged by Fedora and reliable with UTM's virtual
GPU. Sway already supplies tabs, splits and window management, so Ghostty's
extra window chrome is mostly redundant here.

To use Ghostty later, enable its Fedora COPR, install it, change `$term` in the
Sway config, and change `xdg-terminals.list` to `com.mitchellh.ghostty.desktop`.

## Updating

```bash
fedora-update
dev-update
dotfiles-update
```

Updates are deliberately separated: `fedora-update` updates Fedora, VS Code
and Flatpaks; `dev-update` refreshes global mise tools and IntelliJ IDEA; and
`dotfiles-update` pulls and applies chezmoi changes.

## Editors and IDEs

VS Code runs directly on the base VM and gets its settings, keybindings and
extension manifest from chezmoi. The extension list is intentionally reduced
from the 45 extensions on the Mac to 22 portable, non-overlapping extensions:
language tooling, Neovim integration, containers, GitHub pull requests,
Markdown, LLDB, Claude Code and OpenAI ChatGPT. Multiple themes, redundant
Python/Rust helpers, extra Git/navigation tools and macOS-only Swift tooling
are omitted.

IntelliJ IDEA is installed from JetBrains' official ARM64 archive rather than
an unofficial Flatpak. `idea-update` verifies JetBrains' SHA-256 checksum,
switches the local installation atomically and retains only the newest release.
The managed plugin list contains IdeaVim, IdeaVim EasyMotion, Kotest and Claude.
Your minimal `~/.ideavimrc` is included.

On first IntelliJ launch, sign into the JetBrains account used for your license.
If you want the rest of the Mac IDE preferences, enable JetBrains Backup and
Sync; local caches, machine paths and license data are deliberately not copied
by chezmoi.

## Development environment

Enter the mutable development container with:

```bash
dev-shell
```

The Toolbx shares your home directory but keeps compilers, headers and build
packages off the base VM. It is a cleanliness boundary, not a security
boundary.

VS Code, IntelliJ, Neovim, tmux, Git, Node, Python and Java are installed on or
available from the base VM. Normal editing does not require Toolbx:

```bash
nvim .
```

Use `dev-shell` only when a build needs native compilers or Fedora development
headers. For a single command without entering an interactive shell, use:

```bash
toolbox run --container dev make
```

Global Node and Python are convenient defaults. Projects should still declare
their required runtime versions for reproducibility. For example:

```bash
mise use node@24 python@3.14 java@temurin-21 go@1.26
mise lock
```

Commit the project's `mise.toml` and `mise.lock` files.

Compose files can be used rootlessly with:

```bash
podman compose up
```

The Podman API socket is not enabled by default. Only tools that explicitly
expect a Docker-compatible socket need:

```bash
systemctl --user enable --now podman.socket
export DOCKER_HOST="unix://$XDG_RUNTIME_DIR/podman/podman.sock"
```

The setup enables periodic filesystem trimming and the QEMU guest agent. UTM
clipboard sharing and dynamic QEMU display resizing are supplied by
`spice-vdagent`.

The tmux configuration is intentionally plugin-free. In vi copy mode, `y`
copies directly to the Wayland clipboard through `wl-copy`.
