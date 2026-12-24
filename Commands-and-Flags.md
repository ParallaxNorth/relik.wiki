# Commands and Flags

## Usage

```text
relik [COMMAND] [NAME]
```

Running `relik` with no arguments shows help. To create, start, and enter the
default container, use `relik shell` (alias for `enter`) or `relik enter`.
`relik start` creates and starts the default container without entering. A
single `relik NAME` argument enters the named container. If `NAME` is omitted
for commands that accept one, the default container name `default` is used.
Global flags can be placed before or after the subcommand.

## Commands

| Command | Aliases | Description |
| --- | --- | --- |
| `enter [NAME]` | `shell` | Enter a container, creating/starting it if needed. |
| `start [NAME]` | `create`, `up` | Create if needed and start a container without entering. |
| `stop [NAME]` | | Stop a running container. |
| `rm [NAME]` | `delete`, `remove`, `destroy` | Delete a container. Session log files are kept. |
| `info [NAME]` | | Show status, image, mounts, logging settings, resources, info file path, and NoVNC URL/port/password. |
| `vnc [NAME]` | `novnc` | Print the NoVNC URL and password. Starts the container if stopped. `--open` opens the URL in the default browser. |
| `list` | `ls`, `ps` | List all relik-managed containers. |
| `clones` | `list-clones` | List only clone containers. |
| `clone <SRC> <NEW>` | | Clone a container into a new stopped container and clone image. |
| `images` | `list-images` | List relik clone images. |
| `image list` | `image ls` | List relik clone images. |
| `image rm <NAME\|IMAGE>` | `image delete`, `image remove` | Remove a clone image. Accepts a clone container name or full `relik-clone:<name>` reference; fails while a container uses the image. |
| `image prune` | | Remove unused clone images. |
| `rmi <NAME\|IMAGE>` | | Alias for `image rm`. |
| `prune` | | Alias for `image prune`. |
| `config` | | Show current configuration (runs first-run setup if needed). |
| `config show` | | Show the current configuration. |
| `config init` | | Run the interactive configuration helper. If a config already exists, it shows the current config and exits unless `-f` / `--force` is passed. |
| `version` | | Print version, build information, and default image. |
| `help` | | Show help for relik or a command. |

## Global flags

| Flag | Default | Description |
| --- | --- | --- |
| `--image IMAGE` | `ghcr.io/parallaxnorth/relik:latest` | Image used when creating new containers. Also configured by `image` in relik.conf or `RELIK_IMAGE`. |
| `-v, --mount HOST:CONTAINER[:MODE]` | | Bind mount a host path into new containers. Repeatable. A bare `HOST` mounts at `/mnt/<basename>`. `MODE` is `ro` or `rw`. |
| `-l, --logging` | `false` | Record interactive sessions on `enter` and save the container's logging preference on `enter` or `start`. `--logging=false` saves the preference as disabled. |
| `--vnc` | `false` | Enable the NoVNC web desktop for new containers. `--vnc=false` overrides `vnc = true` in the config for a newly created container. |
| `--shell SHELL` | `auto` | Shell for `enter`: `auto`, `zsh`, `bash`, or `sh`. With `auto`, zsh is preferred, then bash, then sh. |
| `--color MODE` | `auto` | Color output: `auto`, `always`, or `never`. `auto` disables colors when output is not a terminal. `NO_COLOR` is respected. |
| `--version` | | Print the relik version. |

## Command-specific flags

- `relik vnc [NAME] --open`: open the NoVNC URL in the default browser.
- `relik config init --force` (`-f`): overwrite an existing configuration file
  using the interactive helper.

## Precedence

For options that can be set in multiple places, the order is:

1. Explicit command-line flag
2. Environment variable (for `--image`: `RELIK_IMAGE`)
3. Saved configuration
4. Built-in default

For logging, `enter` without either flag uses the container's saved setting.
`start` without either flag leaves that setting unchanged; it only saves a new
value when `--logging` or `--logging=false` is passed.

## Container names

Names must match `[A-Za-z0-9][A-Za-z0-9_.-]*`, start with a letter or digit,
and be at most 63 characters. Docker container names use the `relik-` prefix;
for example, `work` becomes `relik-work` with hostname `work`.

## Interactive shells and Docker detach keys

Interactive shells pass `--detach-keys ctrl-^` to Docker so Docker's default
`Ctrl-P` prefix does not swallow `Ctrl-P` before it reaches the container
shell. Set `RELIK_DOCKER_DETACH_KEYS` to override the detach sequence.

`--shell` selects the shell for `enter`. With `auto`, relik runs zsh if
available, then bash, then sh.

## Mounts

Mount syntax is `HOST[:CONTAINER[:MODE]]`:

- `~` at the start of the host path is expanded.
- Relative host paths are converted to absolute paths.
- If `CONTAINER` is omitted, the path is mounted at `/mnt/<basename>`.
- If `MODE` is omitted, Docker's default read-write mode is used.
- `ro` mounts read-only; `rw` explicitly mounts read-write.
- Mounting over container root `/` is refused.
- Host paths must exist when the container is created.
- Default mounts from config and CLI `--mount` flags are merged. A later mount
  with the same container target replaces an earlier one.
- Mounts are only applied at container creation. If the container already
  exists, CLI mount flags are ignored with a warning. Remove and recreate the
  container to change its mounts.

Examples (each creates a new container):

```sh
relik --mount ~/Projects/CTF:/CTF enter ctf
relik --mount ~/wordlists enter wordlists
relik --mount ~/wordlists:/wordlists:ro enter wordlists-ro
relik start scratch --mount ~/scratch
```

## Examples

```sh
# Show help
relik

# Default container (shell is an alias for enter)
relik shell
relik enter
relik start
relik stop
relik rm

# Named container
relik enter work
relik info work
relik vnc work --open
relik stop work
relik rm work

# Clone, then remove the clone container and its image
relik clone work work-backup
relik clones
relik images
relik image list
relik rm work-backup
relik image rm work-backup    # or: relik rmi work-backup
relik prune                   # remove all unused clone images

# Configuration
relik config
relik config show
relik config init
relik config init --force

# Select an image explicitly
relik --image ghcr.io/parallaxnorth/relik:latest start fresh
RELIK_IMAGE=ghcr.io/parallaxnorth/relik:latest relik enter fresh

# Logging and VNC toggles for new containers
relik enter work --logging
relik enter work --logging=false
relik --vnc enter desktop
relik enter plain --vnc=false

# Colors
relik --color always list
relik --color never list
NO_COLOR=1 relik list
```

## Related pages

- [Configuration](Configuration)
- [Containers and Workflows](Containers-and-Workflows)
- [NoVNC Desktop](NoVNC-Desktop)
- [Session Logging](Session-Logging)
