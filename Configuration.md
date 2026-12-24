# Configuration

relik stores its user configuration in a TOML file and keeps per-container
metadata, logs, and resources under a platform data directory. Most settings
affect only containers created after the change. The `logging` setting sets
the default saved into new containers; existing containers can be changed
individually with `--logging` or `--logging=false` on `start` or `enter`.

## Configuration file location

The default configuration paths are:

| Platform | Path |
| --- | --- |
| Linux | `~/.config/relik/relik.conf` (or `$XDG_CONFIG_HOME/relik/relik.conf`) |
| macOS | `~/Library/Application Support/relik/relik.conf` |
| Windows | `%AppData%\relik\relik.conf` |

Set `RELIK_CONFIG` to use a different file path.

## First-run setup and editing

On first run, run a command such as `relik shell` or `relik start`. If the
configuration file does not exist, relik starts an interactive setup helper
when stdin is a terminal. It prompts for the default
image, timezone override, logging and VNC defaults, resources directory, and
any default mounts. In a non-interactive environment, built-in defaults are
saved without prompting.

Change settings later by editing the TOML file or running:

```sh
relik config                 # show the current configuration
relik config show            # show the current configuration
relik config init            # run the helper; keeps existing config unless --force
relik config init --force    # overwrite with the helper
```

The wizard does not prompt for `vnc_geometry` or `vnc_scale`; edit the file
when you want to override their automatic defaults.

## Configuration reference

```toml
# relik configuration
image = "ghcr.io/parallaxnorth/relik:latest"
default_mounts = ["~/Projects/CTF:/CTF:ro"]
logging = false
vnc = false
vnc_geometry = "auto"
vnc_scale = 0
timezone = ""

[resources]
  enabled = true
  dir = "~/Projects/kali-resources"
```

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | string | `ghcr.io/parallaxnorth/relik:latest` | Image used for new containers. Overridden by `--image` or `RELIK_IMAGE`. |
| `default_mounts` | array of strings | `[]` | Host mounts, in `HOST[:CONTAINER[:MODE]]` form, applied to every new container. CLI `--mount` entries are merged on top. |
| `logging` | bool | `false` | Default logging preference saved into new containers. `enter` with no logging flag uses the container's saved preference. |
| `vnc` | bool | `false` | Enable the NoVNC web desktop automatically for new containers. |
| `vnc_geometry` | string | `"auto"` | NoVNC desktop framebuffer size: `"auto"` or `WIDTHxHEIGHT`. |
| `vnc_scale` | integer | `0` (auto) | NoVNC desktop UI scale: `0` auto (2x on 4K/HiDPI, 1x otherwise), or an explicit `1`–`4`. |
| `timezone` | string | `""` | IANA timezone override for new containers (e.g. `America/New_York`). Empty uses the host timezone. |
| `resources.enabled` | bool | `true` | Mount the resources directory into new containers. |
| `resources.dir` | string | `<data-dir>/resources` | Host resources directory. `~` is expanded and the path is made absolute. |

### Validation rules

- `image` cannot be empty.
- Each `default_mounts` entry must be non-empty and pass mount syntax
  validation when the configuration loads. Host paths must exist when a
  container is created.
- `timezone` must be a valid IANA name; `Local` is rejected (use e.g. `UTC` or
  `America/New_York`).
- `vnc_scale` must be `0` (auto) or between `1` and `4`.
- `vnc_geometry` must be `auto` or `WIDTHxHEIGHT` with each dimension between
  320 and 16384 pixels.
- A blank `resources.dir` uses `<data-dir>/resources`.

See [NoVNC Desktop](NoVNC-Desktop) for how `vnc_geometry` and `vnc_scale` are
resolved.

## Environment variables

| Variable | Effect |
| --- | --- |
| `RELIK_CONFIG` | Override the full path to `relik.conf`. |
| `RELIK_DATA_DIR` | Override the full relik data directory path. |
| `RELIK_IMAGE` | Image used for new containers when `--image` is not passed. |
| `RELIK_DOCKER_DETACH_KEYS` | Override Docker's interactive `--detach-keys` sequence (default `ctrl-^`). |
| `NO_COLOR` | Non-empty value disables colored output when `--color auto` is active. |
| `XDG_DATA_HOME` | Changes the base directory for the default data directory and resources directory when `RELIK_DATA_DIR` is not set. |
| `TZ` | Used when detecting the host timezone for new containers. |

Option precedence is: explicit flag, then environment variable (where
applicable), then saved configuration, then built-in defaults.

## Data directory layout

The default data directory is:

| Platform | Path |
| --- | --- |
| Linux | `~/.local/share/relik` (or `$XDG_DATA_HOME/relik`) |
| macOS | `~/Library/Application Support/relik` |
| Windows | `%LOCALAPPDATA%\relik` |

Set `RELIK_DATA_DIR` to override it entirely. `XDG_DATA_HOME` takes precedence
over the platform default when set. By default relik stores:

```text
<data-dir>/
  resources/                  # user binaries and scripts (mode 0755)
  <name>/
    info.json                 # per-container metadata (mode 0600)
    logs/
      session-YYYYMMDD-HHMMSS.log
```

- `info.json` contains the container's NoVNC URL, port, and password, so it is
  written with owner-only permissions (`0600`) inside an owner-only (`0700`)
  directory.
- Each container's log directory is created with mode `0700`.
- Log files are kept when a container is removed with `relik rm`.

## Container timezone

When a container is created, relik resolves its timezone as follows:

1. If `timezone` is configured, use that IANA name and set `TZ` in the
   container.
2. Otherwise detect the host timezone from `TZ`, `/etc/localtime`,
   `/etc/timezone`, or the local runtime location, and set `TZ` in the
   container to the detected name.

If no timezone can be determined, relik does not set `TZ`. The zsh prompt shows
the current time and timezone abbreviation alongside user/host, directory, and
git status. Existing containers keep the `TZ` they were created with.

## Resources directory

By default relik creates `<data-dir>/resources` (on Linux usually
`~/.local/share/relik/resources`). Containers created with resources enabled
mount it read-only at `/opt/relik/resources`, and the default zsh configuration
prepends that path to `PATH`. Put your own scripts, binaries, or wordlist
helper tools there.

To disable the mount:

```toml
[resources]
  enabled = false
```

To use another host directory:

```toml
[resources]
  enabled = true
  dir = "~/Projects/kali-resources"
```

Files added to the resources directory are visible immediately in containers
that already mount it. Changing `resources.enabled` or `resources.dir` affects
only newly created containers, so remove and recreate a container to change
its mount.

## Per-container metadata and logging

relik persists per-container preferences in `<data-dir>/<name>/info.json`:

- logging enabled/disabled state,
- NoVNC URL, published port, and password,
- resources directory and log directory paths,
- image, hostname, container name, creation time, and mounts.

Use `relik info [NAME]` to display the live Docker state merged with this
metadata. `relik rm` removes the container and its info file but keeps logs.

## Resetting configuration

To regenerate configuration interactively:

```sh
relik config init --force
```

Or remove the config file and run a command that loads configuration, such as
`relik config` or `relik enter work`. Commands that do not load configuration
(`relik version`, `relik help`, and `relik completion`) do not create a config
file. Existing containers and data under the data directory are unaffected by
resetting configuration.
