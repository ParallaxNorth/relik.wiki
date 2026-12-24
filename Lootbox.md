# Lootbox

`lootbox` is a standalone pentest environment and loot store bundled in the
default relik image. It keeps values commonly pasted into commands during an
engagement so you do not need to remember or re-create exports.

The application is maintained separately at
[github.com/ParallaxNorth/lootbox](https://github.com/ParallaxNorth/lootbox).
The relik image installs pinned release `v0.2.0` from a checksum-verified
GitHub release archive at `/usr/local/bin/lootbox`. It can also be used
outside relik by downloading a release binary or running:

```sh
go install github.com/ParallaxNorth/lootbox@latest
```

In relik containers it is available as `lootbox` and through the zsh alias
`lb`.

## Managed variables

| Variable | Managed value |
| --- | --- |
| `LB_IP` | Active host's IP address (unset if the host has none) |
| `LB_URL` | Active host's URL/domain (unset if the host has none) |
| `LB_USER` / `LB_PASS` | Active credential pair |
| `LHOST` / `LPORT` | Listening host and port for reverse shells |

Each value is stored in a JSON state file, and every change atomically
regenerates a small `env.sh` containing shell exports for the active values.

`LB_TARGET` and `LB_DOMAIN` are legacy variables from older releases. State
files are migrated automatically to the version 3 format, and generated env
scripts explicitly unset `LB_TARGET` and `LB_DOMAIN`.

## Shell integration

The default relik zsh configuration runs:

```sh
eval "$(lootbox shell-init zsh)"
```

`shell-init` installs a `lootbox` shell function that runs the binary and
then reloads the generated env file, plus a prompt hook that picks up lootbox
changes made in other terminals. It is safe to run without an existing state
file and does not create state or prompt for passphrases. The generated env
file is sourced when readable; if it is missing or deactivated, the lootbox
variables are unset (including legacy `LB_TARGET`/`LB_DOMAIN`).

The zsh configuration also defines `alias lb='lootbox'`.

For a one-off refresh in another shell:

```sh
eval "$(lootbox env)"
```

Or source the generated file directly:

```sh
source "${XDG_DATA_HOME:-$HOME/.local/share}/lootbox/env.sh"
```

## Quick start

```sh
# Launch the interactive TUI (also started by `lootbox` with no arguments)
lootbox

# Add hosts from the CLI
lootbox host add 10.10.10.10 --note "initial host"
lootbox host add --url corp.local --note "web"
lootbox host add 10.10.10.25 --url web.corp.local
printf '%s\n' 's3cret!' | lootbox cred add alice --password-stdin --note "found in share"
lootbox lhost set 10.10.14.20
lootbox lport set 4444

# Load active values into the current shell
eval "$(lootbox env)"
echo "$LB_IP"      # 10.10.10.10
echo "$LB_URL"     # corp.local (when the active host has a URL)
echo "$LB_USER"    # alice
```

## Storage and configuration

By default, state lives at:

```text
${XDG_DATA_HOME:-~/.local/share}/lootbox/lootbox.json      # Default lootbox
${XDG_DATA_HOME:-~/.local/share}/lootbox/lootbox-<id>.json # additional lootboxes
${XDG_DATA_HOME:-~/.local/share}/lootbox/lootboxes.json    # lootbox registry
${XDG_DATA_HOME:-~/.local/share}/lootbox/env.sh            # active env exports
```

On first start a `Default` lootbox is created. Existing single-lootbox state
files are treated as the `Default` lootbox. Version 1 state files using
`targets`/`domains` are migrated automatically: IP-like targets become IP
fields, other targets and domains become URL fields, and active entries are
combined when complementary.

Files are written atomically with mode `0600`, and their containing directory
is created with mode `0700`. Existing state files with looser permissions are
tightened on load.

| Variable | Purpose |
| --- | --- |
| `LOOTBOX_STATE` | Override the JSON state file path |
| `LOOTBOX_ENV_FILE` | Override the generated `env.sh` path (defaults to `env.sh` beside the state file) |
| `XDG_DATA_HOME` | Base data directory when `LOOTBOX_STATE` is not set |
| `LOOTBOX_PASSPHRASE` | Passphrase for an encrypted store (non-interactive use; may be visible in process environment) |
| `LOOTBOX_PASSPHRASE_FILE` | Read the passphrase from a file instead (recommended for automation; use mode `0600`) |

Run `lootbox encrypt` for client work or shared systems. The JSON store is
plaintext by default. The generated `env.sh` necessarily contains plaintext
exports for currently active values so shells can source it; it contains only
active values, not the full store. Run `deactivate` or `nuke` when switching
projects or finishing an engagement.

## CLI reference

```text
lootbox [status|env|tui|host|cred|lhost|lport|workspace|shell-init|encrypt|decrypt|deactivate|nuke]
```

With no arguments, `lootbox` starts the TUI.

### Hosts

A host has an IP address, a URL/domain, or both, plus an optional note.

```sh
lootbox host add <value> [--note TEXT] [--active]
lootbox host add [--ip IP] [--url URL] [--note TEXT] [--active]
lootbox host list           # alias: ls
lootbox host use <ID>
lootbox host note <ID> [TEXT...]
lootbox host rm <ID>        # aliases: remove, delete, del
lootbox host unset          # aliases: clear, none
lootbox host combine <IP-HOST-ID> <URL-HOST-ID>
```

A positional value is classified automatically: a valid IP address goes into
the IP field, anything else goes into the URL field.

```sh
lootbox host add 10.10.10.10 --note "initial host"   # IP only
lootbox host add --url corp.local --note "web"       # URL/domain only
lootbox host add 10.10.10.10 --url corp.local        # both
```

Selecting an IP-only host exports `LB_IP` and unsets `LB_URL`; selecting a
URL-only host exports `LB_URL` and unsets `LB_IP`; selecting a host with both
exports both. `host combine` merges an IP-only host and a URL-only host into
one host (keeping the IP-only host's id and joining notes). In the TUI, select
an incomplete host and press `c` to combine it with a complementary host.

`host` has the alias `hosts`.

### Credentials

```sh
lootbox cred add <USERNAME> [--password PASSWORD] [--password-stdin] \
  [--hash HASH] [--domain DOMAIN] [--note TEXT] [--active]
lootbox cred list           # alias: ls
lootbox cred use <ID>
lootbox cred note <ID> [TEXT...]
lootbox cred rm <ID>        # aliases: remove, delete, del
lootbox cred unset          # aliases: clear, none
```

`-p`, `--password`, and `--pass` set the password. If no password option is
given, lootbox prompts with hidden input in a terminal; `--password-stdin`
reads the password from standard input. Avoid password flags on shared
systems because they are visible in shell history and process listings.

```sh
lootbox cred add alice --note "share"                 # hidden prompt
printf '%s\n' 's3cret!' | lootbox cred add alice --password-stdin --note "share"
lootbox cred add guest --password ""                  # empty password
lootbox cred add svc --password 'pw' --hash 'NTLM...' --domain CORP --note "AD service"
```

Credentials have optional `hash` and `domain` fields in addition to username,
password, and note. Passwords and hashes are masked as `••••••••` in `status`,
`cred list`, and command messages by default. Use global `--reveal` when you
need them in output:

```sh
lootbox status --reveal
lootbox cred list --reveal
```

`lootbox env` intentionally prints real active values so shells can eval it.

`cred` aliases are `c`, `creds`, and `credentials`. The first host/credential
added to an empty collection becomes active automatically; adding more entries
leaves the active selection unchanged unless `--active` is used. Deleting the
active entry clears the active selection.

### Listener settings and status

```sh
lootbox lhost [show|set <host>|clear]
lootbox lport [show|set <port>|clear]
lootbox status          # alias: show
lootbox env             # print shell exports for active values
lootbox --version
```

`lhost` aliases are `lh`; `lport` aliases are `lp`. `lport` accepts integers
from 1 to 65535. `lhost` and every collection value must be non-empty single
lines without control characters.

### Workspaces

Lootbox supports multiple named collections:

```sh
lootbox workspace list          # aliases: lootbox ws / lootbox lootboxes
lootbox workspace create "Client A"
lootbox workspace use "Default"
lootbox workspace use "Client A"
```

`workspace create` creates an empty lootbox, makes it active, and loads it for
this and future sessions. `workspace use <name>` switches by name or id
(case-insensitive) and updates `env.sh` with that lootbox's active values. With
`shell-init` installed, the current shell refreshes automatically; otherwise
run `eval "$(lootbox env)"` or open a new shell.

### Encryption and lifecycle

```sh
# Encrypt the at-rest state store (prompts for a passphrase, or uses env vars)
lootbox encrypt

# Remove at-rest encryption (confirmation required; --yes for scripts)
lootbox decrypt --yes

# Clear active env vars and remove env.sh, keeping stored entries
lootbox deactivate --yes
eval "$(lootbox deactivate --yes --shell)"

# Permanently shred and delete the state store and env file
lootbox nuke --yes
eval "$(lootbox nuke --yes --shell)"
```

`deactivate` and `nuke` refuse to run non-interactively unless `--yes` is
passed. Interactively they ask for confirmation, and `nuke` requires typing
`NUKE`. `--shell` prints `unset LB_IP ...` lines (plus legacy `LB_TARGET` and
`LB_DOMAIN`) for scripting.

`encrypt` uses AES-256-GCM with a key derived from a passphrase via scrypt. The
passphrase is read from `LOOTBOX_PASSPHRASE_FILE`, `LOOTBOX_PASSPHRASE`, or an
interactive hidden prompt. Once encrypted, all CLI and TUI operations decrypt
on demand and re-encrypt on save.

## TUI

Run `lootbox` or `lootbox tui`. Wide terminals use a sidebar layout; narrower
terminals use tabs. The minimum supported size is 60x20. Passwords and hashes
display as `••••••••` until you press `p`.

Focus moves between the collection sidebar and the selected collection's list.
In the sidebar, `↑`/`↓` or `k`/`j` selects a collection; `→`, `l`, or `Enter`
moves into the list. In the list, `↑`/`↓` or `k`/`j` moves entries; `←`, `h`,
or `Esc` returns to the sidebar.

| Key | Action |
| --- | --- |
| `Enter` | Open the selected collection (sidebar) or activate/edit the selected entry (list) |
| `Tab` / `Shift+Tab`, `1`-`4` | Switch collections while keeping the current focus level |
| `a` | Add an entry to the selected collection |
| `c` | Combine an IP-only host with a URL-only host (Hosts list) |
| `y` | Open the Copy popup for the selected entry's filled fields (list) |
| `e` | Edit a note, or edit a setting in the list |
| `x` / `d` | Delete an entry or clear a setting (confirmation required) |
| `u` | Unset the active entry or clear a setting |
| `p` | Show or hide passwords and hashes |
| `D` | Deactivate the environment (confirmation required) |
| `N` | NUKE the store and env file (type `NUKE` to confirm) |
| `?` | Help overlay |
| `q` / `Ctrl+C` | Quit |

Inside forms, `Tab`, `↑`, and `↓` move between fields; `Enter` advances to the
next field and submits on the last one; `Ctrl+S` saves from any field; `Esc`
cancels. Confirmation prompts require `y`; `n` or `Esc` cancels.

The TUI Copy popup (`y`) uses `xclip`. With the NoVNC/Xfce desktop, relik's
`xclip` wrapper writes to the X11 clipboard so copy synchronizes with the
browser session. Shells started with `relik enter`/`relik shell` receive
`RELIK_HOST_TERMINAL=1`, which makes the wrapper use the terminal's OSC 52
clipboard escape (`ESC ] 52 ; c ; base64 BEL`) on the host terminal instead of
the container's X11 clipboard—even when NoVNC is running. With no X display it
also falls back to OSC 52, so copy works in OSC 52-capable host terminals
(such as Ghostty) without NoVNC. `tmux` is installed with a pre-loaded
configuration enabling `set-clipboard on`, so OSC 52 copy passes through tmux
sessions. If you run `relik` inside a host-side `tmux`, enable
`set-clipboard on` there too.

The **Settings** view manages workspaces and encryption:

- **Lootbox** dropdown switches the active workspace and updates `env.sh` to
  that lootbox's active values (or removes it if none are active).
- **`[ Create new Lootbox ]`** creates a new empty workspace and activates it.
- **Encryption status** shows `Not encrypted` or
  `Encrypted (AES-256-GCM)` and lets you encrypt the active lootbox using a
  passphrase or a `0600` passphrase file.

**Deactivate (`D`)** clears the active host/credential and `LHOST`/`LPORT`,
removes `env.sh`, and keeps stored entries. **NUKE (`N`)** unsets everything,
shreds and removes the env file and state store, and deletes all stored loot
after you type `NUKE`.

## Security notes

- Passwords and hashes are masked in both TUI and CLI by default; `--reveal`
  is explicit.
- Use the hidden prompt or `--password-stdin`; avoid `--password` on shared
  machines.
- New values reject control characters, and displayed values/notes are
  sanitized against terminal escape injection.
- The generated `env.sh` contains plaintext active values by design; protect
  the host/container filesystem accordingly.
- `nuke` can destroy an encrypted store without needing the passphrase.
- `shred` is best-effort on copy-on-write filesystems, SSDs, snapshots, and
  backups; full-disk encryption is still recommended.
- Active environment variables and decrypted values necessarily exist in
  process memory while in use; do not run on untrusted machines.

## Related pages

- [Firefox and Included Tools](Firefox-and-Tools)
- [Containers and Workflows](Containers-and-Workflows)
