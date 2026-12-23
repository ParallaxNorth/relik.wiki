# Session Logging

relik can record an interactive shell session to a file on the host. The log
contains the terminal output produced by util-linux `script(1)` inside the
container.

## Enabling logging

Passing `--logging` (or `-l`) to `enter` records the session and saves logging
as enabled for that container:

```sh
relik enter work --logging
```

Passing `--logging=false` disables logging, does not record the current
session, and saves the disabled state for that container:

```sh
relik enter work --logging=false
```

Used with `start`, the flag only updates the container's saved logging
setting; `start` never opens a shell or creates a log:

```sh
relik start work --logging
relik start work --logging=false
```

To enable logging by default for new containers, set it in configuration:

```toml
# relik.conf
logging = true
```

## How it works

Each container has a host log directory:

```text
<data-dir>/<name>/logs/
```

When logging is enabled for an `enter` session, relik:

1. Makes sure the log directory exists with owner-only permissions.
2. Picks a new filename: `session-YYYYMMDD-HHMMSS.log`. If that name already
   exists, a numeric suffix is added (`-1.log`, `-2.log`, and so on).
3. Runs the shell through util-linux `script` inside the container:

```text
script -qefac <shell> /var/log/relik/session-YYYYMMDD-HHMMSS.log
```

4. Because `/var/log/relik` is bind-mounted to `<data-dir>/<name>/logs`, the
   log appears on the host at the same relative path.

relik prints the host log path before starting the shell and prints a saved
confirmation after the session exits successfully:

```text
Logging session to /home/user/.local/share/relik/work/logs/session-20260704-120000.log
...
Session log saved to /home/user/.local/share/relik/work/logs/session-20260704-120000.log
```

## Persistence rules

- Passing `--logging` or `--logging=false` to `enter` or `start` saves that
  choice for the container in `<data-dir>/<name>/info.json`.
- `relik enter` without a logging flag uses the container's saved preference.
  If no saved preference exists, the configured `logging` default applies.
- `relik start` without a logging flag leaves the saved preference unchanged on
  an existing container. On creation, it saves the configured `logging`
  default.
- The saved preference applies to later `enter` sessions. For example, after
  `relik start work --logging`, running `relik enter work` records the session.
- `relik info [NAME]` shows the current logging state and log directory.
- Log files are kept when a container is removed with `relik rm`.

## Shell and log notes

- Logging works with any shell selected by `--shell`
  (`auto`, `zsh`, `bash`, `sh`).
- Interactive applications can leave terminal escape sequences in the raw log.
  Use a pager that renders ANSI sequences or strip them when reading the file.
- Logs may contain credentials, captured output, or loot. The log directory has
  mode `0700`; review permissions before sharing log files.

## Limitations and older containers

- Logging requires util-linux `script` in the image and a `/var/log/relik`
  bind mount in the container.
- Containers created before logging support, or created from custom images
  without the mount, may lack `/var/log/relik`. relik warns and runs the shell
  without logging in that case. Recreate the container to add the mount.
- If logging is enabled on a container without the mount, `relik info` shows
  `enabled (unavailable: no /var/log/relik mount)`.

## Examples

```sh
# Record this session and remember logging is enabled
relik enter work --logging

# Start a container with logging enabled, then enter later
relik start work --logging
relik enter work

# Disable logging and remember the disabled state
relik enter work --logging=false
relik start work --logging=false
```

## Related pages

- [Configuration](Configuration)
- [Containers and Workflows](Containers-and-Workflows)
- [Troubleshooting](Troubleshooting)
