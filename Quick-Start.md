# Quick Start

This page covers the first run, creating containers, and common tasks.

## 1. First run

Run `relik shell` (or another command that loads configuration) to trigger the
first-run helper and enter the default container:

```sh
relik shell
```

Running `relik` with no arguments shows help instead of starting a container.

On first run, relik creates its configuration directory and starts an
interactive setup helper when stdin is a terminal. It asks for:

- the default container image,
- an optional timezone override,
- whether logging and the NoVNC desktop should be enabled by default,
- whether to mount a resources directory and where it should live,
- and any default host mounts.

Press Enter to accept each default. In a non-interactive environment, relik
saves built-in defaults without prompting.

Defaults are saved to `~/.config/relik/relik.conf` on Linux (see
[Configuration](Configuration) for all platform paths). With resources enabled
(the default), a resources directory is created at `<data-dir>/resources` (by
default `~/.local/share/relik/resources`) and mounted read-only at
`/opt/relik/resources` in new containers.

## 2. Create and enter a container

With `relik shell` (or `relik enter` with no name), relik creates, starts, and
enters the default container:

```sh
relik shell
```

Running `relik` with no arguments prints help.

The container exists in Docker as `relik-default`. To use a name:

```sh
relik enter work
```

This creates and starts `relik-work` if it does not exist, starts it if it is
stopped, then opens an interactive shell as the non-root `relik` user. When you
exit the shell, the container keeps running and its files persist. Use `sudo`
for system-level commands (for example `sudo apt-get install ...`).

Other named commands:

```sh
relik start work      # create if needed and start, without entering
relik stop work       # stop the container
relik info work       # status, image, mounts, logging, NoVNC details
relik list            # list relik containers
relik rm work         # delete the container (log files are kept)
```

## 3. Mount host directories

Mounts are applied when a container is created. Use `-v` / `--mount`:

```sh
# Mount a host directory at a specific container path
relik --mount ~/Projects/CTF:/CTF enter ctf

# Bare host path: mounted at /mnt/<basename>
relik --mount ~/wordlists enter wordlists

# Read-only mount
relik --mount ~/wordlists:/wordlists:ro enter wordlists-ro

# Mounts can be repeated
relik -v ~/loot:/loot:rw -v ~/scripts:/scripts:ro enter engagement
```

Each example uses a new container name. Default mounts can also be configured
in `relik.conf` under `default_mounts`. Mount flags passed when a container
already exists are ignored with a warning; remove and recreate the container
to change its mounts.

## 4. Use the NoVNC desktop

Enable the web desktop for a new container with `--vnc`:

```sh
relik --vnc enter desktop
relik vnc desktop --open
```

The NoVNC URL and generated password are printed when the container is
created and can be viewed later with `relik info desktop` or `relik vnc
desktop`. `relik info` also shows the published host port. The port is
published only on the host loopback interface (`127.0.0.1`).

To enable NoVNC automatically for all new containers, set `vnc = true` in the
config. The desktop geometry defaults to the detected host resolution and
uses 2x UI scaling on 4K/HiDPI screens. See [NoVNC Desktop](NoVNC-Desktop) for
details and overrides.

Containers created without NoVNC do not publish a desktop port. Recreate the
container with `--vnc` if you need the desktop later.

## 5. Record or disable session logging

Passing `--logging` to `enter` records the session and saves logging as
enabled for that container:

```sh
relik enter work --logging
```

To change the saved setting without opening a shell, use `start`:

```sh
relik start work --logging
relik enter work --logging=false
```

Logs are written as timestamped files under `<data-dir>/<name>/logs/`. See
[Session Logging](Session-Logging) for file naming and persistence rules.

## 6. Share tools with containers

The resources directory is mounted read-only at `/opt/relik/resources` in new
containers and prepended to `PATH` in the default zsh configuration. Add your
own scripts and binaries there:

```sh
cp myscript ~/.local/share/relik/resources/
chmod +x ~/.local/share/relik/resources/myscript
```

Containers that already mount the resources directory see new or updated files
immediately, because the directory is bind-mounted. Changing
`resources.enabled` or `resources.dir` in the configuration affects only new
containers.

## 7. Clone a workspace

Snapshot a container into a new stopped clone container and clone image:

```sh
relik clone work work-backup
relik clones
relik images
relik enter work-backup

# The clone image can only be removed after the clone container is gone
relik rm work-backup
relik image rm work-backup
# or remove all unused clone images with:
relik prune
```

A clone captures the source container's filesystem and creates a new container
from the resulting `relik-clone:<name>` image. Removing a clone container
leaves its clone image behind; remove it explicitly or use `relik prune`. See
[Containers and Workflows](Containers-and-Workflows).

## Common examples

```sh
# Authorized CTF workspace with two mounts
relik --mount ~/Projects/CTF:/CTF --mount ~/wordlists:/wordlists:ro enter ctf

# Persistent engagement container with logging and a web desktop
relik --vnc --logging enter client

# Start an existing container and inspect it
relik start client
relik info client

# Pass an image explicitly when creating a container
relik --image ghcr.io/parallaxnorth/relik:latest enter fresh

# Override configured defaults for new containers
relik --vnc=false enter work
relik enter plain --logging=false
```

## What next?

- Full command and flag reference: [Commands and Flags](Commands-and-Flags)
- Configuration options: [Configuration](Configuration)
- Desktop and HiDPI details: [NoVNC Desktop](NoVNC-Desktop)
- Tools inside the image: [Firefox and Included Tools](Firefox-and-Tools)
  and [Lootbox](Lootbox)
