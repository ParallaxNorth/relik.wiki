# Firefox and Included Tools

The default relik image is based on `kalilinux/kali-rolling` and adds a
browser, shell environment, desktop stack, command history, and helper tools
for authorized security work.

## Installed packages

The Dockerfile at
[`image/Dockerfile`](https://github.com/ParallaxNorth/relik/blob/master/image/Dockerfile)
installs:

- `kali-linux-headless`
- `tmux`, `neovim`, `zsh`, `htop`, `openvpn`
- `tealdeer` (`tldr`)
- `arsenal-ng`
- `iputils-ping`, `curl`, `ca-certificates`, `jq`, `python3`, `tzdata`
- `firefox-esr`
- `tigervnc-standalone-server`, `tigervnc-tools`, `novnc`, `websockify`
- `xfce4-session`, `xfwm4`, `xfce4-panel`, `xfdesktop4`, `xfce4-settings`,
  `xfconf`, `xfce4-appfinder`, `xfce4-terminal`, `thunar`
- `xterm`
- `adwaita-icon-theme`, `hicolor-icon-theme`
- `dbus-x11`, `fonts-dejavu-core`, `xfonts-base`, `x11-xserver-utils`

`lootbox` is not an apt package; it is installed from a pinned,
checksum-verified release archive of the standalone
[`ParallaxNorth/lootbox`](https://github.com/ParallaxNorth/lootbox)
application. Atuin is installed the same way because `atuin` is no longer
available in Kali rolling apt repositories. The image also pre-populates the
`tldr` page cache with `tldr --update`.

## Firefox ESR

Firefox ESR is installed with enterprise policies at
`/etc/firefox-esr/policies/policies.json` (also copied into
`/usr/lib/firefox-esr/distribution/policies.json`). Policies apply to the
default profile created on first launch.

### Policies

The policies:

- disable telemetry, Firefox studies, Pocket, and Mozilla recommendations,
- always show the bookmarks toolbar,
- disable extension/feature recommendations, What's New, and onboarding
  messaging,
- install pinned extensions from local `.xpi` files and configure their
  toolbar placement,
- provide managed bookmarks under **Relik Bookmarks**.

### Managed bookmarks

The managed bookmarks are grouped into:

- **References**: HackTricks, The Hacker Recipes, PayloadsAllTheThings,
  GTFOBins, LOLBAS, PortSwigger Web Security Academy, SecLists, Kali Tools,
  Exploit-DB, MITRE ATT&CK, OWASP WSTG.
- **Tools**: CyberChef, Reverse Shell Generator, Regex101, and **Local
  Resources** pointing at `/opt/relik/resources`.
- **CTF**: Hack The Box, TryHackMe, Root Me, CTFtime.

### Pinned extensions

The image downloads and SHA-256-verifies these extensions from
addons.mozilla.org during build and installs them via `ExtensionSettings`:

- FoxyProxy Standard (pinned to the navbar)
- User-Agent Switcher
- Cookie-Editor (pinned to the navbar)
- Multi-Account Containers
- DotGit
- JSONView
- Retire.js
- HackBar

Each extension keeps its own license. Notices and full license texts are
installed in the container under `/usr/share/doc/relik/CONTAINER-NOTICES` and
`/usr/share/doc/relik/licenses/`. Wappalyzer, Multi URL Opener, and Caido are
intentionally not included because their listings specify "All Rights
Reserved".

Launch Firefox from the desktop menu or by running:

```sh
firefox-esr
```

## Chromium

Chromium is not installed by default, but the image includes
`/etc/chromium.d/relik`, sourced automatically by Debian's `/usr/bin/chromium`
launcher if Chromium is installed later. It sets `GDK_SCALE=1` for Chromium
only, so it renders at normal size under the VNC session instead of inheriting
the Xfce session's 2x `GDK_SCALE`.

Containers run as the non-root `relik` user, so Chromium can use its normal
sandbox without `--no-sandbox`.

## tmux

`tmux` is installed by default with a pre-loaded configuration at
`/etc/tmux.conf`, `/home/relik/.tmux.conf`, `/etc/skel/.tmux.conf`, and
`/root/.tmux.conf`. It enables clipboard integration:

```tmux
set -g set-clipboard on
set -as terminal-features ',*:clipboard'
```

This allows applications in panes (such as lootbox's OSC 52 copy fallback) to
set the clipboard and lets tmux forward updates to the outer terminal, even
through nested terminals. Shells entered via `relik enter`/`relik shell` set
`RELIK_HOST_TERMINAL=1` so clipboard copies target the host terminal (through
tmux when active) rather than the container's X11 clipboard.

## Shell, prompt, Atuin, and command cheatsheet

The default zsh configuration is installed at `/home/relik/.zshrc` and
`/etc/skel/.zshrc` (and `/root/.zshrc` for the root account). It provides:

- Large history settings (`HISTSIZE`/`SAVEHIST` 100000), shared/append history,
  and history options such as `hist_ignore_space` and `hist_verify`.
- Aliases:
  - `reload='source $HOME/.zshrc'`
  - `ll='ls -lh --color=auto'`
  - `la='ls -lah --color=auto'`
  - `ars='arsenal-ng'`
  - `lb='lootbox'`
- A two-line prompt: the first line shows `┌──[HH:MM:SS TZ]─[user@host]─[dir]`
  with git branch/status; the second line shows `└─` and a status-colored
  prompt character.
- `/opt/relik/resources` prepended to `PATH`, and
  `XDG_RUNTIME_DIR` defaulted to `/tmp/runtime-root`.
- Atuin shell integration configured for offline/CTF use
  (`auto_sync = false`, `update_check = false`). The configuration is at
  `/home/relik/.config/atuin/config.toml`, `/etc/skel/.config/atuin/config.toml`,
  and `/root/.config/atuin/config.toml`.
- Lootbox shell integration via `eval "$(lootbox shell-init zsh)"`, which
  refreshes the active environment after lootbox commands and from a prompt
  hook.
- Up arrow opens Atuin history search. `Ctrl-P` recalls the previous command
  directly using zsh's own history widget, and `Ctrl-[` acts as Escape on the
  command line.

During image build, the built-in pentest command cheatsheet
(`image/pentest-history`) is installed as the history file for root,
`/etc/skel`, and the `relik` user, and imported into Atuin with
`atuin import zsh`. The resulting history database is copied to
`/etc/skel` and `/home/relik`, so new containers start with the cheatsheet.

## Desktop stack

When NoVNC is enabled, `/usr/local/bin/relik-start` starts `Xtigervnc`,
`relik-xfce-session` under `dbus-launch`, and websockify. `relik-xfce-session`
sets Xfconf scaling for the configured VNC scale and starts `xfce4-session`,
which launches `xfwm4`, `xfsettingsd`, `xfce4-panel`, and `xfdesktop`. The
Xfce panel provides an Applications menu generated from installed `.desktop`
files, window buttons, a workspace pager, tray, clock, and session actions.
The desktop right-click menu is also generated by `xfdesktop` from installed
applications. See [NoVNC Desktop](NoVNC-Desktop) for desktop details and HiDPI
handling.

The image installs `/usr/local/bin/relik-start` as the entrypoint and sets the
label `relik.image=true`. relik uses that label to determine whether NoVNC is
supported. Containers created from images without it are started with
`/bin/sleep infinity` and cannot use the built-in NoVNC desktop.

## Lootbox

The standalone `lootbox` application (pinned release `v0.2.0`) is installed
at `/usr/local/bin/lootbox` and aliased to `lb` in zsh. It stores hosts
(IP and/or URL), credentials, and listening settings in namespaced variables,
supports multiple workspaces and optional at-rest encryption, and includes a
full CLI and TUI. See the [Lootbox](Lootbox) page for commands, storage,
security, and shell integration details.

## User and permissions

The default image runs as a non-root user named `relik`:

- Passwordless account (`relik` has an empty password).
- Automatically logged in as the container's default user for `relik enter`
  shells and the Xfce NoVNC desktop session.
- Member of the `sudo` group with passwordless sudo configured in
  `/etc/sudoers.d/relik`: `relik ALL=(ALL:ALL) NOPASSWD: ALL`.
- Home directory `/home/relik`, with zsh, Atuin history/configuration, and
  lootbox shell integration preinstalled.

Use `sudo` for privileged commands inside the container:

```sh
sudo apt-get update
sudo apt-get install chromium
sudo -i                    # root shell
```

Running applications as the unprivileged user allows browser sandboxes and
other security features to work normally while `sudo` still gives full system
access when needed. The `root` account still exists for container
administration (for example `docker exec -u root`).

## Image build details

During `docker build` / `make image`:

- Xfce panel and session configs (`image/xfce4-panel.xml`,
  `image/xfce4-session.xml`) and the scaling/session helper
  (`image/relik-xfce-session`) are installed.
- Firefox policies and extensions are installed and checksum-verified.
- The pentest history is imported into Atuin.
- `tldr --update` populates the tealdeer cache.
- License and notice files are installed at `/usr/share/doc/relik/` with a
  package manifest; package copyright files remain under
  `/usr/share/doc/<package>/copyright`.

Building the image requires network access for apt, Firefox extension
downloads, and `tldr --update`.
