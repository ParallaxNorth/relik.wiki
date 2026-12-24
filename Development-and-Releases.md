# Development and Releases

This page covers building relik from source, running checks, project layout,
and how releases are produced.

## Requirements

- Go 1.27.5 for CI and releases, matching `mise.toml` and `THIRD_PARTY_NOTICES`
  (the minimum in `go.mod` is Go 1.23).
- Python 3 for the notices script.
- Docker for building the container image.

## Build and test targets

From the repository root:

```sh
make build     # build ./relik for the current platform
make test      # go test ./...
make vet       # go vet ./...
make fmt       # gofmt -w .
make notices   # regenerate THIRD_PARTY_NOTICES from Go dependencies
make cross     # cross-compile Linux/macOS/Windows amd64 and arm64 into dist/
make image     # build the container image locally
make clean     # remove dist and local binaries
```

Version metadata is injected through linker flags from `Makefile` using values
from `git describe`, the current commit, and the date.

Checks run by CI:

```sh
gofmt -l .
go vet ./...
go test ./...
python3 scripts/update-third-party-notices.py --check
go build ./...
```

CI also cross-compiles all release targets.

## Project layout

```text
main.go                     CLI entry point
internal/cli/               Cobra commands, config wiring, info/logging logic
internal/config/            TOML config load/save/validation and first-run wizard
internal/display/           Host display resolution and HiDPI detection
internal/docker/            Docker CLI wrapper and argument construction
internal/relik/             Names, mounts, info files, paths, secrets, formatting
internal/ui/                Lipgloss colored output
internal/buildinfo/         Version/build metadata injected via ldflags
image/                      Dockerfile, entrypoint, Xfce configs/helper, zshrc,
                            Atuin config, Firefox policy, history, notices/licenses
scripts/                    Utility scripts such as notice generation
```

## Container image build

The image is defined by `image/Dockerfile`:

- Base: `kalilinux/kali-rolling`.
- Installs Kali headless tooling, zsh, tmux, neovim, Firefox ESR, the NoVNC
  desktop stack, and supporting packages.
- Installs pinned, checksum-verified Atuin and `lootbox` release binaries from
  GitHub.
- Installs the Xfce desktop (`xfwm4`, `xfce4-panel`, `xfdesktop4`,
  `xfce4-session`, `xfce4-settings`, `xfconf`) with panel and session configs
  and a scaling helper for 4K/HiDPI VNC sessions.
- Copies in zsh configuration, tmux configuration (`set-clipboard on`),
  Atuin configuration, pentest history, Firefox policies, and `relik-start`.
- Downloads pinned Firefox extensions and verifies SHA-256 checksums.
- Pre-populates the `tldr` cache with `tldr --update`.
- Validates scripts and configuration during build.
- Generates `/usr/share/doc/relik/package-manifest.txt` and installs notices.

Building requires network access for apt, extension downloads, and
`tldr --update`.

Build locally:

```sh
make image
# or
docker build -f image/Dockerfile -t ghcr.io/parallaxnorth/relik:latest .
```

## Releases (GoReleaser)

Pushing a tag beginning with `v` (for example `v1.0.0`) triggers
`.github/workflows/release.yml`:

1. Checks out the repository with full history.
2. Sets up Go from `go.mod`.
3. Runs `go test ./...`.
4. Runs GoReleaser.

GoReleaser builds static (`CGO_ENABLED=0`) binaries for:

- `linux/amd64`, `linux/arm64`
- `darwin/amd64`, `darwin/arm64`
- `windows/amd64`, `windows/arm64`

Archives are named `relik_<version>_<os>_<arch>` with `.tar.gz` on Linux/macOS
and `.zip` on Windows. Archives include `LICENSE`, `NOTICE`,
`THIRD_PARTY_NOTICES`, and `README.md`. GoReleaser also produces
`checksums.txt` and attaches release assets to the GitHub release.

## Container image workflow

`.github/workflows/docker.yml` builds and publishes the image to
`ghcr.io/parallaxnorth/relik`:

The workflow runs:

- on pushes to `master` that touch `image/**` or
  `.github/workflows/docker.yml`,
- on version tags `v*`,
- on pull requests touching those paths (build only, no push),
- on manual `workflow_dispatch`,
- and on a weekly schedule to pick up Kali rolling updates.

Multi-arch builds target `linux/amd64` and `linux/arm64`. Images are tagged
`latest` on the default branch, with the version tag on `v*` tags and a
`sha-<short>` tag for commits.

## CI checks

`.github/workflows/ci.yml` runs on pushes to `master` and on pull requests. It
runs these checks:

- formatting (`gofmt -l .`),
- `go vet ./...`,
- `go test ./...`,
- third-party notices check,
- `go build ./...`,
- cross-compilation for all release targets.

## Third-party notices

Release archives include `THIRD_PARTY_NOTICES` for Go dependencies and the Go
runtime. Regenerate it after changing Go dependencies:

```sh
make notices
```

Commit the regenerated file. Container image third-party notices and license
texts live under `image/CONTAINER-NOTICES` and `image/licenses/` and are
installed into the image under `/usr/share/doc/relik/`.

## Wiki maintenance

The user guide is maintained in the repository's separate GitHub Wiki
repository:

```text
https://github.com/ParallaxNorth/relik.wiki.git
```

The wiki is independent of the main relik repository, so clone and update it
directly. Create a first page in the GitHub Wiki UI if the wiki repository does
not exist yet. Wiki pages are served at
`https://github.com/ParallaxNorth/relik/wiki/<Page-Name>`.
