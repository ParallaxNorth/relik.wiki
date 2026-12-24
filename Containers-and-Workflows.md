# Containers and Workflows

## Container lifecycle

relik manages Docker containers named `relik-<name>` with hostname `<name>`.
They persist on disk and stop or restart independently of your shell.

| Action | Command | Notes |
| --- | --- | --- |
| Enter | `relik enter [NAME]`, `relik shell [NAME]` | Creates and starts if missing; starts if stopped; then opens an interactive shell. |
| Start | `relik start [NAME]` | Creates and starts if missing, or starts an existing stopped container. Does not enter. |
| Stop | `relik stop [NAME]` | Stops a running container. |
| Remove | `relik rm [NAME]` | Force-removes the container and its info file. Log files are kept. |
| List | `relik list` | Lists all relik-managed containers. |
| Inspect | `relik info [NAME]` | Shows live status plus saved metadata and mounts. |
| Clone | `relik clone SRC NEW` | Commits a clone image and creates a new stopped container. |

The default name is `default` when `NAME` is omitted. Running `relik` with no
arguments shows help; use `relik shell` (alias for `enter`) or `relik start` to
create/start the default container.

### Creation-time settings

The following are applied at container creation and are not changed by later
edits to config:

- image,
- mounts (`default_mounts` and CLI `--mount`),
- resources directory mount,
- NoVNC enablement (`--vnc` / `vnc = true`),
- VNC geometry and scale (`vnc_geometry`, `vnc_scale`),
- timezone (`TZ`).

`start` and `enter` on an existing container reuse it as-is. Logging is the
exception: its saved preference can be changed with `--logging` or
`--logging=false` on `start` or `enter`. To apply other changed settings,
remove the container and create it again. Files in the container's writable
layer are lost when it is removed unless you cloned them or copied them out.

## User and permissions

Containers run as the non-root `relik` user (passwordless account, auto-logged
in) with passwordless sudo configured in `/etc/sudoers.d/relik`. Use `sudo` for
privileged commands:

```sh
sudo apt-get update
sudo apt-get install chromium
sudo -i
```

Normal GUI apps and shells run unprivileged so sandboxes work; `sudo` provides
full system access when needed. The `root` account remains available for
container administration via `docker exec -u root`.

## Shell selection

`--shell` controls the interactive shell for `enter`:

- `auto` (default): use zsh if present, otherwise bash, then sh.
- `zsh`, `bash`, or `sh`: run that shell explicitly.

## Mounts

Mount host paths into new containers with `-v` / `--mount`:

Examples (each command creates a new container):

```sh
relik --mount ~/Projects/CTF:/CTF enter ctf
relik --mount ~/wordlists enter wordlists
relik --mount ~/wordlists:/wordlists:ro enter wordlists-ro
relik -v ~/loot:/loot:rw -v ~/scripts:/scripts:ro enter engagement
```

Rules:

- Syntax is `HOST[:CONTAINER[:MODE]]`.
- A bare `HOST` mounts at `/mnt/<basename>`.
- `MODE` is `ro` or `rw`; omitted means Docker's default read-write.
- `~` is expanded and relative host paths are made absolute.
- Mounting over `/` is refused.
- Host paths must exist when the container is created.
- Config `default_mounts` and CLI mounts are merged. For duplicate container
  targets, the later mount overrides the earlier one.
- If the container already exists, CLI mount flags are ignored with a warning.
  Remove and recreate the container to change mounts.

Mounts are recorded in `info.json` and shown by `relik info`.

## Resources directory workflow

The resources directory holds tools you want available in every container
without rebuilding the image:

```sh
mkdir -p ~/.local/share/relik/resources
cp ~/bin/mytool ~/.local/share/relik/resources/
chmod +x ~/.local/share/relik/resources/mytool

relik enter tools
mytool --help
```

In containers created with resources enabled (the default),
`~/.local/share/relik/resources` is mounted read-only at
`/opt/relik/resources`, and zsh prepends that path to `PATH`. The directory is
bind-mounted, so adding or replacing files on the host is immediately visible
in existing containers. Changing `resources.enabled` or `resources.dir` affects
only containers created afterwards.

## Persistent workspace workflow

Typical persistent engagement or lab use:

```sh
# Create once with mounts and a web desktop
relik --vnc --logging --mount ~/Projects/Client:/work enter client

# Later, re-enter without recreating
relik enter client
relik info client
relik stop client

# Resume later
relik start client
relik enter client
```

Files created inside the container persist across `stop`/`start` and across
host reboots. Files written under a bind mount live directly on the host.

## Cloning containers and clone images

`relik clone <SRC> <NEW>` snapshots a container:

```sh
relik clone work work-backup
```

What happens:

1. relik commits the source container filesystem to a clone image named
   `relik-clone:<NEW>` (with `relik.clone.*` labels).
2. relik creates a new **stopped** container named `relik-<NEW>` from that
   clone image, using the current config or CLI mounts and resources/logging
   settings.
3. Start or enter the clone later with `relik enter work-backup`.

Important details:

- The new container name must not already exist, and the source and destination
  names must differ.
- The source container does not need to be running for the commit. Stop it
  first if you want a consistent filesystem snapshot.
- The clone image contains the source container's filesystem at commit time.
  Bind-mounted host data is not included; the new container uses current
  default or CLI mounts instead.
- Removing a clone container with `relik rm work-backup` leaves the clone image
  `relik-clone:work-backup` behind and prints a note. Remove the image
  separately with `relik image rm work-backup`.

### Listing and removing clone images

```sh
relik clones            # clone containers only
relik list              # all relik containers, with TYPE clone/base
relik images            # all clone images
relik image list
relik rm work-backup    # remove the clone container first
relik image rm work-backup   # or: relik rmi work-backup
relik prune             # remove unused clone images
relik image prune
```

`image rm` / `rmi` accept either a clone container short name (`work-backup`)
or a full clone image reference (`relik-clone:work-backup`). Removal is
refused when a container uses the image. Prune leaves alone clone images used
by any container. If removing an unused clone image fails (for example, because
dependent images exist), prune prints a warning and reports how many images
could not be removed.

### When to clone

- Branch an engagement workspace before risky changes or tool installs.
- Preserve a known-good configuration before experimenting.
- Create disposable variants from a prepared base container.

## Session logging workflow

`--logging` on `enter` records the session and saves logging as enabled for the
container. On `start`, the flag saves the logging preference without opening a
shell:

```sh
relik enter work --logging
relik start work --logging
relik enter work --logging=false
```

Logs land under `<data-dir>/<name>/logs/session-YYYYMMDD-HHMMSS.log`. See
[Session Logging](Session-Logging) for the full mechanism and persistence
rules.

## Inspecting containers

`relik info [NAME]` reports:

- short name, Docker container name, image, hostname, status, and creation
  time,
- NoVNC URL, published host port, and password (or disabled),
- logging state and log directory, including a warning if logging is enabled
  but the container has no `/var/log/relik` mount,
- resources directory mount source,
- container info file path,
- all mounts with host:container and mode.

Use Docker directly when needed:

```sh
docker ps --filter label=relik.managed=true
docker inspect relik-work
docker logs relik-work
```

## Useful workflow examples

```sh
# Throwaway scratch container
relik --mount ~/scratch:/scratch enter scratch

# Run a shell inside an existing container using bash
relik --shell bash enter work

# Disable the saved logging setting for a container
relik enter work --logging=false

# Disable VNC configured globally when creating a new container
relik enter plain --vnc=false

# Clone, inspect, and clean up
relik clone work snapshot1
relik clones
relik images
relik rm snapshot1
relik prune
```

## Related pages

- [NoVNC Desktop](NoVNC-Desktop)
- [Session Logging](Session-Logging)
- [Commands and Flags](Commands-and-Flags)
- [Troubleshooting](Troubleshooting)
