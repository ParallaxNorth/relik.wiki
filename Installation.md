# Installation

relik is a client for Docker. It installs as a single static binary and uses
the `docker` CLI to create and manage containers.

## Requirements

- **Docker Engine or Docker Desktop** installed and running.
- The **`docker` CLI** available on your `PATH`.
- On Linux, either membership in the `docker` group or `sudo` available. When
  a `docker info` probe reports a permission error on Linux, relik runs its
  Docker commands through `sudo docker`.
- Network access to pull the default container image on first use.
- Optional, for the NoVNC desktop: a modern web browser. Automatic HiDPI
  scaling needs a display backend relik can query on Linux (Hyprland, Sway,
  wlr-randr, or XRandR/XWayland); it falls back to 1920x1080 at 1x otherwise.

Verify Docker first:

```sh
docker info
```

If that fails with a permission error on Linux, add your user to the `docker`
group (log out and back in afterwards):

```sh
sudo usermod -aG docker "$USER"
```

## Prebuilt binaries (recommended)

Download the archive for your OS and CPU from [GitHub
Releases](https://github.com/ParallaxNorth/relik/releases/latest), unpack it,
and put `relik` somewhere on your `PATH`.

Release archives are named like
`relik_<VERSION>_<os>_<arch>.tar.gz` (or `.zip` on Windows), where `<VERSION>`
is the release version without the leading `v`, `os` is `linux`, `darwin`, or
`windows`, and `arch` is `amd64` or `arm64`. Releases also include
`checksums.txt`.

Linux example:

```sh
VERSION=v1.0.0
curl -LO "https://github.com/ParallaxNorth/relik/releases/download/${VERSION}/relik_${VERSION#v}_linux_amd64.tar.gz"
tar -xzf "relik_${VERSION#v}_linux_amd64.tar.gz"
sudo install -m 0755 relik /usr/local/bin/relik
relik version
```

macOS example:

```sh
VERSION=v1.0.0
curl -LO "https://github.com/ParallaxNorth/relik/releases/download/${VERSION}/relik_${VERSION#v}_darwin_arm64.tar.gz"
tar -xzf "relik_${VERSION#v}_darwin_arm64.tar.gz"
sudo install -m 0755 relik /usr/local/bin/relik
relik version
```

On Windows, download the `.zip` asset, extract `relik.exe`, and add its
directory to `PATH`.

Archives include `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES`, and `README.md`.

## Install with Go

With a Go toolchain installed:

```sh
go install github.com/ParallaxNorth/relik@latest
```

Make sure your Go binary directory (usually `~/go/bin`) is on `PATH`.

## Container image

The default image is:

```text
ghcr.io/parallaxnorth/relik:latest
```

If the image is not already present locally, relik pulls it automatically the
first time it is needed.

> **Image visibility:** If pulls fail with an authorization error, check that
> the `relik` package visibility is set to **Public** in the repository's
> package settings. Until then, authenticate with `docker login ghcr.io`.

You can build the image locally from a checkout instead:

```sh
make image
# or
docker build -f image/Dockerfile -t ghcr.io/parallaxnorth/relik:latest .
```

`make image` tags the default image name locally, so relik uses the local
image instead of pulling. To use a different local tag, pass `--image` or set
`image` in your configuration. See [Configuration](Configuration).

## Updating relik

Replace the `relik` binary with a newer release, or run `go install
github.com/ParallaxNorth/relik@latest` again. Existing containers and saved
configuration continue to work. After changing creation-time settings (image,
mounts, resources, NoVNC geometry/scale, or timezone), remove and recreate the
container to apply them.

## Next steps

- Continue with [Quick Start](Quick-Start).
- Review the [Configuration](Configuration) reference for setup questions and
  defaults.
