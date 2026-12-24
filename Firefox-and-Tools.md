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
- `openbox`, `xterm`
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

## Shell, prompt, Atuin, and command cheatsheet

The default zsh configuration is installed at `/root/.zshrc` and
`/etc/skel/.zshrc`. It provides:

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
  `/root/.config/atuin/config.toml` and copied to `/etc/skel`.
- Lootbox shell integration via `eval "$(lootbox shell-init zsh)"`, which
  refreshes the active environment after lootbox commands and from a prompt
  hook.
- Up arrow opens Atuin history search. `Ctrl-P` recalls the previous command
  directly using zsh's own history widget, and `Ctrl-[` acts as Escape on the
  command line.

During image build, the built-in pentest command cheatsheet
(`image/pentest-history`) is installed as `/root/.zsh_history` and imported
into Atuin with `atuin import zsh`. The resulting history database is also
copied into `/etc/skel`, so newly created users get the cheatsheet.

## Desktop stack

When NoVNC is enabled, `/usr/local/bin/relik-start` starts `Xtigervnc`, openbox,
and websockify. The openbox root menu provides Firefox ESR, Terminal, Terminal
(htop), and Openbox reconfigure/restart entries. See
[NoVNC Desktop](NoVNC-Desktop) for desktop details and HiDPI handling.

The image installs `/usr/local/bin/relik-start` as the entrypoint and sets the
label `relik.image=true`. relik uses that label to determine whether NoVNC is
supported. Containers created from images without it are started with
`/bin/sleep infinity` and cannot use the built-in NoVNC desktop.

## Lootbox

The standalone `lootbox` application (pinned release `v0.1.0`) is installed
at `/usr/local/bin/lootbox` and aliased to `lb` in zsh. It stores targets,
domains, credentials, and listening settings in namespaced variables,
supports multiple workspaces and optional at-rest encryption, and includes a
full CLI and TUI. See the [Lootbox](Lootbox) page for commands, storage,
security, and shell integration details.

## Image build details

During `docker build` / `make image`:

- Openbox menu files (`image/openbox-menu.xml`,
  `image/openbox-debian-menu.xml`) are installed.
- Firefox policies and extensions are installed and checksum-verified.
- The pentest history is imported into Atuin.
- `tldr --update` populates the tealdeer cache.
- License and notice files are installed at `/usr/share/doc/relik/` with a
  package manifest; package copyright files remain under
  `/usr/share/doc/<package>/copyright`.

Building the image requires network access for apt, Firefox extension
downloads, and `tldr --update`.
