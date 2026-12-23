# Lootbox

`lootbox` is a local JSON store and environment manager bundled in the default
relik image. It keeps values used by the command cheatsheet so you do not have
to re-type `export` commands or remember previously found targets, domains,
credentials, and listener settings.

It is available as `lootbox` and through the zsh alias `lb`.

## Managed variables

| Variable | Managed value |
| --- | --- |
| `LB_TARGET` | Active target entry |
| `LB_DOMAIN` | Active domain entry |
| `LB_USER` | Active credential username |
| `LB_PASS` | Active credential password (may be empty) |
| `LHOST` | Listening host/IP |
| `LPORT` | Listening port (1-65535) |

`LB_*` names avoid clashes with standard shell variables and other tools.
`LHOST` and `LPORT` are also managed.

## State and environment files

By default lootbox stores its files under `~/.local/share/lootbox/`:

- State: `lootbox.json` (mode `0600`)
- Generated shell environment: `env.sh` (mode `0600`)

Overrides:

- `LOOTBOX_STATE`: full path to the state JSON file. Unless overridden, the
  environment file is `env.sh` in the same directory as the state file.
- `LOOTBOX_ENV_FILE`: full path to the generated environment file.

Both override paths support `~`.

The default zsh configuration defines a `lootbox` shell function that runs the
command and then reloads active values into the current shell. The generated
environment file is also loaded when a shell starts and rewritten after each
`lootbox` command, so active values persist across shells and container
restarts.

## Shell integration

The default zsh configuration provides:

- `alias lb='lootbox'`
- a `lootbox` wrapper function that runs the real binary and reloads the
  generated environment after the command finishes

In another shell, or when invoking the binary directly, apply the stored values
with:

```sh
eval "$(lootbox env)"
```

Manual overrides such as `export LB_TARGET=10.10.10.10` still work. In zsh,
the `lootbox` wrapper reloads managed variables from the stored state after
each command. In another shell, run `eval "$(lootbox env)"` to apply changes.

## Command reference

Run `lootbox` with no arguments or `lootbox tui` for the interactive curses
interface.

### Targets, domains, and credentials

The three groups share the same actions:

- `target` (aliases `t`, `targets`)
- `domain` (aliases `d`, `domains`)
- `cred` (aliases `c`, `creds`, `credentials`)

```sh
lootbox <group> add <value> [--note TEXT] [--active]
lootbox <group> list        # alias: ls
lootbox <group> use <ID>
lootbox <group> note <ID> [TEXT...]
lootbox <group> rm <ID>     # aliases: remove, delete, del
lootbox <group> unset       # aliases: clear, none
```

For `cred`, `add` takes a username and password instead of a single value:

```sh
lootbox cred add <USERNAME> [--password PASSWORD] [--note TEXT] [--active]
lootbox cred add alice -p 'Password123!' --note 'found in share'
lootbox cred add guest -p '' --note 'anonymous login'
```

- `-p`, `--password`, and `--pass` all set the password.
- If the password option is omitted and stdin is a terminal, lootbox prompts
  with hidden input (blank means an empty password). In a non-interactive
  shell, an omitted password is stored as empty.
- Empty passwords are valid.
- Duplicate values (or duplicate username/password pairs for credentials) are
  rejected.
- The first entry added to a category becomes active automatically unless an
  active entry already exists.
- `--active` switches to the new entry immediately.
- `list` shows stored entries and marks the active one with `*`.
- `note` updates a note; omit the text argument to clear it.
- `rm` deletes an entry and clears it if it was active.
- `unset` clears only the active selection; stored entries remain.

### Listener settings

```sh
lootbox lhost set <HOST>
lootbox lhost show
lootbox lhost clear        # alias: unset

lootbox lport set <PORT>
lootbox lport show
lootbox lport clear        # alias: unset
```

`lhost` has the alias `lh`, and `lport` has the alias `lp`. Running `lootbox
lhost` or `lootbox lport` without an action shows the current value. `lport
set` accepts an integer from 1 to 65535.

### Status and environment output

```sh
lootbox status            # alias: show
lootbox env               # print shell exports for active values
lootbox tui               # open the interactive TUI
lootbox                   # no subcommand also opens the TUI
lootbox --version
```

Example session:

```sh
lootbox target add 10.10.10.10 --note 'initial host'
lootbox target add 10.10.10.25 --note 'pivot target'
lootbox target list
lootbox target use 2

lootbox domain add corp.local --note 'main AD domain'
lootbox domain use 1

lootbox cred add alice -p 'Password123!' --note 'found in share'
lootbox cred use 1

lootbox lhost set 10.10.14.20
lootbox lport set 4444

lootbox status
echo "$LB_TARGET $LB_DOMAIN $LB_USER"
```

## Interactive TUI

`lootbox tui` opens a curses interface for browsing and editing all entries and
listener settings. It requires an interactive terminal.

Key bindings:

- Up/Down or `j`/`k`: move between rows.
- Enter: activate the selected entry. On `LHOST`/`LPORT` rows, edit the value.
- `a`: add a target, domain, or credential. Lootbox asks for the type, then
  the value and an optional note.
- `e`: edit the note for an entry. On `LHOST`/`LPORT` rows it edits the value.
- `x`: delete the selected entry or clear the selected setting after asking
  for confirmation.
- `u`: clear the active selection for the selected category, or clear
  `LHOST`/`LPORT`.
- `q`: quit.

Changes are saved immediately to the state file and refreshed in the generated
environment file.

## Related pages

- [Firefox and Included Tools](Firefox-and-Tools)
- [Containers and Workflows](Containers-and-Workflows)
