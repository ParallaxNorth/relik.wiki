# relik User Guide

`relik` manages persistent Kali Linux containers from a single binary. It wraps
Docker with commands for named containers, host mounts, an optional NoVNC
desktop, session logging, and clone images, and uses a preconfigured Kali image
for authorized security testing and lab work.

> New to relik? Follow [Installation](Installation) and then
> [Quick Start](Quick-Start).

## Guide map

| Page | What it covers |
| --- | --- |
| [Installation](Installation) | Requirements, prebuilt binaries, `go install`, Docker setup, and building the container image. |
| [Quick Start](Quick-Start) | First-run setup, creating a container, entering it, and trying common workflows. |
| [Commands and Flags](Commands-and-Flags) | CLI reference, aliases, global flags, option precedence, and mount syntax. |
| [Configuration](Configuration) | TOML configuration reference, environment variables, data directories, timezone, and resources. |
| [Containers and Workflows](Containers-and-Workflows) | Container lifecycle, persistent workspaces, mounts, cloning, clone images, and pruning. |
| [NoVNC Desktop](NoVNC-Desktop) | Optional web desktop, 4K/HiDPI auto-detection, scaling, security, and image requirements. |
| [Session Logging](Session-Logging) | Recording interactive shell sessions to host files and managing logging defaults. |
| [Firefox and Included Tools](Firefox-and-Tools) | Default image packages, Firefox ESR policies and extensions, zsh/Atuin setup, and desktop menu. |
| [Lootbox](Lootbox) | Standalone pentest environment and loot store with workspaces, optional encryption, shell integration, and a TUI. |
| [Troubleshooting](Troubleshooting) | Common Docker, mount, NoVNC, logging, image, and configuration problems. |
| [Development and Releases](Development-and-Releases) | Building, testing, project layout, notices, and GitHub release/image workflows. |

## Features

- Named `relik-<name>` containers that stay available after you exit and can be
  stopped, started, cloned, listed, and removed.
- Runs as a passwordless non-root `relik` user with auto-login and passwordless
  `sudo`, keeping browser sandboxes usable while allowing privileged commands.
- A preconfigured Kali image with `kali-linux-headless`, `tmux`, `neovim`,
  `atuin`, zsh, Firefox ESR, common command-line tools, and an optional NoVNC
  desktop stack.
- Optional NoVNC web desktop with TigerVNC, Xfce, and noVNC, published only
  on the host loopback interface with a generated per-container password.
- Automatic NoVNC sizing: detects the host monitor resolution at container
  creation and uses 2x desktop scaling on 4K/HiDPI displays by default. Both
  values can be overridden in configuration.
- Repeatable host mounts for wordlists, projects, CTF files, or scratch
  directories.
- A resources directory (enabled by default) mounted read-only into new
  containers and added to `PATH` for your own binaries and scripts.
- Optional session logging of interactive shells to timestamped files on the
  host.
- Clone images and containers for snapshots or branching an engagement
  workspace, plus pruning of unused clone images.
- Firefox ESR with enterprise policies, managed bookmarks, and pinned security
  extensions.
- The standalone [Lootbox](https://github.com/ParallaxNorth/lootbox)
  environment and loot store with a TUI, workspaces, and optional at-rest
  encryption.
- Binaries for Linux, macOS, and Windows (`amd64` and `arm64`).

## Core concepts

- **Container names:** A container named `work` is created as Docker container
  `relik-work` and uses hostname `work`. If no name is given, `default` is
  used. Names must start with a letter or digit and may contain letters,
  digits, `_`, `.`, and `-`, up to 63 characters.
- **Creation-time settings:** Image, mounts, the resources mount, NoVNC
  enablement, VNC geometry/scale, and timezone are applied when a container is
  created. Existing containers keep what they were created with; remove and
  recreate a container to change those settings. The saved logging preference
  is the exception and can be changed on `start` or `enter`.
- **Host data directory:** By default relik stores data under:
  - Linux: `~/.local/share/relik` (or `$XDG_DATA_HOME/relik`)
  - macOS: `~/Library/Application Support/relik`
  - Windows: `%LOCALAPPDATA%\relik`
  - Override with `RELIK_DATA_DIR`.
- **Configuration file:** Stored at `~/.config/relik/relik.conf` on Linux
  (`$XDG_CONFIG_HOME/relik/relik.conf` if set), `~/Library/Application
  Support/relik/relik.conf` on macOS, or `%AppData%\relik\relik.conf` on
  Windows. Override with `RELIK_CONFIG`.

See [Configuration](Configuration) for the full reference.

## Quick start

```sh
# Install (see Installation for all platforms)
go install github.com/ParallaxNorth/relik@latest

# First run asks setup questions and enters the default container
relik shell

# Show help
relik

# Later, work with named containers
relik enter work
relik start work
relik info work
relik stop work
relik rm work

# Enable the NoVNC desktop when creating a container
relik --vnc enter desktop
relik vnc desktop --open

# Mount a host directory into a new container
relik --mount ~/Projects/CTF:/CTF enter ctf

# Log an interactive session to the host
relik enter work --logging
```

## Getting help

- Run `relik help`, `relik <command> --help`, or `relik version`.
- Use `relik info [NAME]` to inspect a container, its mounts, logging state,
  and NoVNC URL/password.
- Report bugs and feature requests on [GitHub
  Issues](https://github.com/ParallaxNorth/relik/issues).
- Download binaries from [GitHub
  Releases](https://github.com/ParallaxNorth/relik/releases/latest).
- Project source, license, and notices:
  [github.com/ParallaxNorth/relik](https://github.com/ParallaxNorth/relik).

## Responsible use

relik is intended for authorized security testing, lab work, and education.
You are responsible for complying with all applicable laws and obtaining
permission before testing systems you do not own. The software is provided
"as is", without warranty of any kind, as described in the license.
