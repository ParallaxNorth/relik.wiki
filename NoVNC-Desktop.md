# NoVNC Desktop

relik's default container image includes an optional lightweight web desktop:
TigerVNC (`Xtigervnc`), the Xfce desktop (`xfwm4`, `xfce4-panel`,
`xfdesktop4`, `xfce4-settings`), xterm, and noVNC served through websockify.
It is disabled by default.

## Enabling the desktop

For a new container:

```sh
relik --vnc enter desktop
relik --vnc start work
```

To enable it automatically for all new containers:

```toml
vnc = true
```

`--vnc=false` overrides `vnc = true` for one newly created container.

NoVNC must be enabled when a container is created. Existing containers that
were created without it do not publish a desktop port; recreate the container
with `--vnc` to enable it. Conversely, a container created with NoVNC keeps its
desktop settings; recreate it if you want to change geometry, scale, or turn it
off.

## Connecting

When NoVNC is enabled during creation, relik:

1. Generates a random 8-character VNC password (VNC authentication only uses
   the first eight characters).
2. Passes `RELIK_NOVNC=true`, `RELIK_VNC_PASSWORD`, the resolved geometry and
   scale, and `DISPLAY=:1` to the container.
3. Publishes container port `6080` on a random host port bound to
   `127.0.0.1`.
4. Saves the URL, port, and password in `<data-dir>/<name>/info.json` with
   owner-only permissions.

When the container starts, `/usr/local/bin/relik-start` writes
`~/.vnc/passwd` and starts:

- `Xtigervnc` on `127.0.0.1:5901` with `-localhost`,
- `dbus-launch --exit-with-session /usr/local/bin/relik-xfce-session`, which
  applies scaling settings and starts `xfce4-session` (`xfwm4`,
  `xfsettingsd`, `xfce4-panel`, and `xfdesktop`),
- `websockify` on container port `6080`, serving noVNC at `/vnc.html` and
  forwarding to `127.0.0.1:5901`.

View the endpoint later:

```sh
relik info work      # includes NoVNC URL, port, and password
relik vnc work       # prints URL and password; starts container if stopped
relik vnc work --open
```

The URL has this form:

```text
http://127.0.0.1:<PORT>/vnc.html?autoconnect=true&resize=scale&path=websockify
```

Inside the container, `Xtigervnc` listens only on loopback and websockify
bridges port `6080` to it. Docker publishes only the websockify port on the
host loopback interface, so the desktop is not exposed to your network.

## Security notes

- The NoVNC port is published only on `127.0.0.1` on the host. Do not expose
  it to untrusted networks; tunnel over SSH if you need remote access.
- The VNC password is random per container and stored in `info.json` (`0600`)
  inside an owner-only directory. Treat that file as sensitive.
- VNC authentication uses only the first eight password characters.
- The desktop runs as the container's non-root `relik` user, like the container
  shell. Chromium can therefore keep its sandbox enabled.

## Resolution and HiDPI scaling

relik automatically matches the VNC framebuffer to the host display and scales
the desktop UI for 4K/HiDPI screens. Both values are resolved at container
creation and passed into the container as environment variables.

### Default behavior

```toml
vnc_geometry = "auto"
vnc_scale = 0
```

`vnc_geometry = "auto"` detects the focused or primary host monitor resolution
using the first supported source available:

- **Hyprland**: `hyprctl monitors -j`
- **Sway**: `swaymsg -t get_outputs`
- **wlroots/wlr-randr**: `wlr-randr --json`
- **X11 / XWayland**: `xrandr --current`

A 1920x1080 host gets `RELIK_VNC_GEOMETRY=1920x1080`; a 4K host gets
`RELIK_VNC_GEOMETRY=3840x2160`. If detection fails, relik prints a warning and
falls back to `1920x1080`. If the detected resolution is outside the supported
range, geometry also falls back to `1920x1080`.

`vnc_scale = 0` means **auto**:

- `2` on 4K or similar HiDPI displays, detected from:
  - compositor logical scale ≥ 1.5, or
  - physical pixel density ≥ 140 PPI (when physical monitor dimensions are
    available), or
  - framebuffer at least 3840×2160.
- `1` otherwise.
- If display detection fails, auto scale falls back to `1`.

### Explicit overrides

Override either value in `relik.conf`:

```toml
vnc = true
vnc_geometry = "3840x2160"   # explicit framebuffer size
vnc_scale = 2                # explicit 1x-4x desktop scale
```

Ranges and values:

- `vnc_geometry`: `"auto"` or `WIDTHxHEIGHT`, each dimension from 320 to
  16384.
- `vnc_scale`: `0` (auto) or an integer `1`–`4`.

Explicit values disable auto-detection for that setting. For example,
`vnc_scale = 1` on a 4K display keeps the 4K framebuffer but renders the UI at
1x logical size.

### What scaling does inside the container

When the resolved scale is 2 (or any value greater than 1), relik adds these
environment variables to the container so desktop apps and shells opened with
`docker exec` / `relik enter` share the same scaling:

| Variable | Example for 2x |
| --- | --- |
| `GDK_SCALE` | `2` |
| `GDK_DPI_SCALE` | `0.5` |
| `QT_SCALE_FACTOR` | `2` |
| `XCURSOR_SIZE` | `40` |

The container entrypoint also configures Xfconf for Xfce and writes X
resources for the X server:

- `/xsettings/Gdk/WindowScalingFactor` = `scale`
- `/xsettings/Gdk/UnscaledDPI` = `98304` (96 DPI in 1/1024 units)
- `/xsettings/Xft/DPI` = `96 * scale`
- Xfwm4 theme: `Default-xhdpi` when `scale` > 1, otherwise `Default`
- Xfwm4 compositing disabled for reliable VNC rendering
- `Xft.dpi: 96 * scale` and `Xcursor.size: 24 * scale - 8` for scales above
  1 (`40` at 2x instead of `48`), keeping the HiDPI cursor one 8px size step
  smaller than pure scaling. At 1x the default 24px cursor is used. Xfce's
  `/Gtk/CursorThemeSize` is set to the same value by `relik-xfce-session`.

`GDK_DPI_SCALE=0.5` at 2x compensates for the larger `Xft.dpi`, so GTK and
Firefox fonts are not scaled twice. GTK/Firefox, Qt, and X11 apps render at 2x
logical size while the framebuffer stays at the native 4K resolution. This
keeps the Xfce panel, window decorations, desktop menu, and applications
consistent at 2x on 4K displays and 1x on 1920x1080 displays. For other scale
values, `Xft.dpi` is `96 * scale` and `GDK_DPI_SCALE` is approximately
`1 / scale`.

noVNC uses `resize=scale`, which fits the framebuffer to the browser window by
scaling locally. Matching the framebuffer to the host's physical resolution
keeps text crisp; on a 4K/2x browser a 3840x2160 canvas maps to the physical
display nearly 1:1 instead of being stretched up from 1920x1080.

### Applying changes

Geometry and scale are baked into the container when it is created. After
changing `vnc_geometry` or `vnc_scale`, remove and recreate the container:

```sh
relik rm work
relik start work
```

Existing containers keep their original geometry and scale.

## Desktop environment

The container entrypoint (`/usr/local/bin/relik-start`) starts:

- `Xtigervnc :1 -localhost -geometry ... -depth 24`
- `dbus-launch --exit-with-session /usr/local/bin/relik-xfce-session`, which
  configures Xfconf and starts `xfce4-session`
- `websockify` serving `/usr/share/novnc` and forwarding to `127.0.0.1:5901`

The Xfce session starts `xfwm4`, `xfsettingsd`, `xfce4-panel`, and
`xfdesktop`. The default panel is configured at
`/etc/xdg/xfce4/xfconf/xfce-perchannel-xml/xfce4-panel.xml` and provides:

- an **Applications** menu generated from installed `.desktop` files, so newly
  installed GUI applications appear automatically
- window buttons for switching between open applications
- a workspace pager, system tray, clock, and session actions

The Xfce desktop right-click menu is provided by `xfdesktop` and is also
generated from installed `.desktop` application entries. The session's
failsafe startup list is configured at
`/etc/xdg/xfce4/xfconf/xfce-perchannel-xml/xfce4-session.xml`.

When NoVNC is disabled, the entrypoint runs `sleep infinity` instead of
starting the desktop services. The container persists and can be started or
stopped normally.

## Custom images

NoVNC requires a relik image with the startup script and the label
`relik.image=true`; relik checks the label. If you request `--vnc` with another
image, relik warns and creates the container with NoVNC disabled. Containers
from other images start with `/bin/sleep infinity` instead of the relik
entrypoint.

## Troubleshooting

See [Troubleshooting](Troubleshooting), especially the NoVNC section for:

- URL/password missing or stale metadata,
- browser not connecting,
- unexpected resolution or 1x scaling on a HiDPI screen,
- detection fallbacks and unsupported display servers.
