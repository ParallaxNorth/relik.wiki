# Troubleshooting

## Inside the container

### Permission denied running apt or system commands

The shell runs as the non-root `relik` user. Prefix privileged commands with
`sudo`; the account has passwordless sudo:

```sh
sudo apt-get update
sudo apt-get install chromium
```

Use `sudo -i` for a root shell. Avoid launching GUI browsers as root when
possible; the normal `relik` user keeps Chromium's sandbox enabled.

## Docker and permissions

### "docker CLI not found in PATH"

Install Docker Engine or Docker Desktop and make sure `docker` is on your
`PATH`:

```sh
docker --version
docker info
```

### Docker permission denied on Linux

relik probes `docker info` on Linux. If the probe reports `permission denied`
and `sudo` is available, relik uses `sudo docker` for its Docker commands. For
passwordless operation, add your user to the `docker` group and log out and
back in:

```sh
sudo usermod -aG docker "$USER"
```

### Docker daemon not running

Start Docker (for example `sudo systemctl start docker` or start Docker
Desktop), then verify with `docker info`.

### Image pull authorization error

The default image is `ghcr.io/parallaxnorth/relik:latest`. If pulling fails
with denied/unauthorized:

- check that the GitHub Container Registry package `relik` is set to
  **Public**,
- or authenticate with `docker login ghcr.io`,
- or build locally with `make image`, which tags the default image name locally
  so relik will use it without pulling. For another tag, pass `--image` or set
  `image` in the config.

## NoVNC desktop

### `VNC is not enabled for container 'X'`

NoVNC was not enabled when the container was created. Remove and recreate the
container with `--vnc` (and optionally `vnc = true` in config):

```sh
relik rm work
relik --vnc start work
relik vnc work --open
```

NoVNC is a creation-time setting.

### NoVNC URL unavailable / no published port

Check `relik info work`. If NoVNC is enabled but the URL is unavailable, the
container may have stale metadata or Docker may not have published container
port `6080`. Verify with:

```sh
docker port relik-work 6080/tcp
docker inspect relik-work
```

If the container was recreated or modified outside relik, recreate it through
relik.

### Wrong resolution or blurry/too-small desktop on 4K/HiDPI

Geometry and scale are resolved when the container is created. Check the
config values in `relik config` and recreate the container after changing
them:

```toml
vnc_geometry = "auto"
vnc_scale = 0
```

- `vnc_geometry = "auto"` uses the focused/primary host display resolution if
  detection succeeds (Hyprland, Sway, wlr-randr, or XRandR/XWayland).
- `vnc_scale = 0` auto-selects 2x on 4K/HiDPI displays and 1x otherwise.
- With both values set to auto, if detection fails relik warns and falls back
  to `1920x1080` at 1x.
- Explicit values override auto detection. For example, `vnc_scale = 1`
  forces 1x even on a 4K display.

If auto detection is not finding the right monitor, set an explicit geometry:

```toml
vnc_geometry = "3840x2160"
vnc_scale = 2
```

Then recreate the container (`relik rm work && relik start work`). Existing
containers keep their old environment values.

NoVNC requires a relik image: one with the relik entrypoint and the
`relik.image=true` label that relik checks. For other images, NoVNC is disabled
with a warning.

### Password/URL lost or not shown

The URL and password are stored in
`<data-dir>/<name>/info.json` (mode `0600`) and also in container environment
variables (`RELIK_VNC_PASSWORD`). `relik info` and `relik vnc` read live
container inspect data and merge saved metadata. If you removed the info file
and the container no longer has the environment, recreate the container for a
new password.

### Browser opens but connection fails

- Make sure you are using the full URL including `path=websockify`.
- Check the container is running: `relik start work`.
- Verify the published port: `docker port relik-work 6080/tcp`.
- NoVNC is published only on host loopback (`127.0.0.1`); it is not reachable
  from other machines unless you tunnel/forward it yourself.

## Mounts

### "mount host path does not exist"

The host path must exist when the container is created. Create the directory
first or fix the path in `--mount` / `default_mounts`.

### Mount options ignored with a warning

Mounts apply only at creation. If a container already exists, relik warns that
CLI mount flags were ignored. Remove and recreate the container (or copy data
via another method) to change mounts.

### Invalid mount specification

Use `HOST[:CONTAINER[:MODE]]` with an absolute container path and an optional
mode of `ro` or `rw`. Mounting over `/` is refused. A bare host path mounts at
`/mnt/<basename>`. On Windows, drive-letter paths like `C:\data` are handled.

## Logging

### "logging is unavailable" warning

The container lacks the `/var/log/relik` bind mount (older container or custom
image). relik runs the shell without logging. Recreate the container to get
the mount.

### Where are logs?

`<data-dir>/<name>/logs/session-YYYYMMDD-HHMMSS.log` (a numeric suffix is
added if a name collision occurs). Logs are kept when removing the container.
See [Session Logging](Session-Logging).

### Logging setting did not change on start

Use `relik start work --logging` or `relik start work --logging=false` to
persist the choice. Without a flag, `start` leaves the container's saved
setting unchanged.

## `/dev/net/tun` warning

If the Docker host cannot provide `/dev/net/tun`, container creation retries
without the VPN device and prints a warning:

```text
Could not attach /dev/net/tun; creating container without VPN device support.
```

The container works, but VPN software requiring a TUN device will not. Fix TUN
availability on the host, remove the container, and recreate it to attach it.

## Clone images and containers

### Clone image still exists after container removal

`relik rm <clone>` removes only the container. The clone image
`relik-clone:<name>` remains until you remove it:

```sh
relik image rm <name>
relik prune
```

### Clone image is in use

`relik image rm` refuses while any container uses the image. Remove the
containers using it first. `relik prune` skips in-use images and images needed
as dependencies of other images.

### "container already exists" / names

Container short names map to `relik-<name>`. Source and destination names for
`relik clone` must differ, and the destination must not already exist. Names
allow letters, digits, `_`, `.`, and `-`, starting with a letter or digit, up
to 63 characters.

## Configuration

### Config validation errors

Examples and fixes:

- `image cannot be empty`: set a valid image reference.
- `invalid timezone '...'` or `timezone: invalid timezone 'Local'`: use an IANA
  name such as `UTC` or `America/New_York`, or leave empty for host timezone.
- `vnc_geometry: ...`: use `auto` or `WIDTHxHEIGHT` with dimensions 320–16384.
- `vnc_scale must be 0 (auto) or between 1 and 4`: set `0` or an integer 1–4.
- `default_mounts[...]: ...`: fix the mount syntax. Host path existence is
  checked when a container is created.

Reset interactively or replace the file:

```sh
relik config init --force
```

Use `RELIK_CONFIG` to point relik at a different config file when debugging.

### Settings changed but existing container is unchanged

Creation-time settings (image, mounts, resources, VNC, geometry/scale,
timezone) only apply to new containers. Remove and recreate the container to
apply them. The saved logging preference can be changed on `start` or `enter`
with `--logging` or `--logging=false`.

## Colors not showing

- Explicit `--color never` or terminal piping (`auto` disables colors when not
  a TTY) can disable colors.
- If `NO_COLOR` is set to a non-empty value, `--color auto` disables colors.
- Force colors with `--color always`.

## Getting diagnostic information

For bug reports, include:

```sh
relik version
relik config show
relik info <name>
docker --version
docker inspect relik-<name>
```

Review output for sensitive values (especially the NoVNC password) before
posting publicly. File issues at
[github.com/ParallaxNorth/relik/issues](https://github.com/ParallaxNorth/relik/issues).
