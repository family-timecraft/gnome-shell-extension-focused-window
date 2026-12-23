# GNOME Shell Extension — Focused Window

GNOME Shell 45+ extension exposing focused/visible windows per monitor over
session D-Bus. Usage Capture sensor feeding `timecraft-wayland-tracker`.

## D-Bus interface

- Service: `org.gnome.Shell.Extensions.FocusedWindow`
- Path: `/org/gnome/Shell/Extensions/FocusedWindow`
- `Get()` → `(s)` JSON object of the currently focused window
- `GetVisibleWindows()` → `(s)` JSON array of trackable windows on every monitor
- `GetAllWindows()` → `(s)` JSON array of all open windows, including
  minimized, hidden, and other-workspace ones (same row shape; the
  `is_skip_taskbar` filter is lifted for the tracker startup snapshot)
- Signal `FocusChanged` → `(s)` JSON payload, emitted on `notify::focus-window`
  and on focused-window `notify::title`

`GetVisibleWindows` iterates window actors, skips `is_skip_taskbar` entries,
marks focus by PID match. Each entry carries `app_id`, `title`, `pid`,
`window_id` (stable per-window discriminator for same-title windows of a
single-process app), `monitor_index`, `monitor_connector`, `geometry`,
workspace and state flags.

Contract authority: [`dbus/org.gnome.Shell.Extensions.FocusedWindow.xml`](dbus/org.gnome.Shell.Extensions.FocusedWindow.xml)
in this repository (rendered as [`docs/dbus-reference.md`](docs/dbus-reference.md))
— implementation and consumers must not drift from that XML.

## Files

- `extension.js` — the only implementation (GJS ESM, Shell 45+ `enable()` /
  `disable()`)
- `metadata.json` — EGO manifest (`uuid: focused-window-dbus@local`,
  Shell 45–48 required, 49–50 forward-compatible)

## Consumers

- `timecraft-wayland-tracker` — polls `Get()` every cycle, calls
  `GetAllWindows()` for the startup snapshot (falling back to
  `GetVisibleWindows()` on older extension versions)
- Desktop GUI — optional live active-window read

## Install

Prerequisites: GNOME Shell 45+, Wayland session, `gnome-extensions` CLI.

### User install (recommended, no root)

```bash
EXT_DIR="$HOME/.local/share/gnome-shell/extensions/focused-window-dbus@local"
mkdir -p "$EXT_DIR"
cp extension.js metadata.json "$EXT_DIR/"
gnome-extensions enable focused-window-dbus@local
```

Then log out and back in (Wayland has no Shell restart; `Alt+F2 r` works
on X11 only).

### System-wide install (root, all users)

```bash
sudo mkdir -p /usr/share/gnome-shell/extensions/focused-window-dbus@local
sudo cp extension.js metadata.json \
  /usr/share/gnome-shell/extensions/focused-window-dbus@local/
sudo chmod 644 \
  /usr/share/gnome-shell/extensions/focused-window-dbus@local/{extension.js,metadata.json}
gnome-extensions enable focused-window-dbus@local
```

Log out and back in.

### Verify

```bash
gnome-extensions info focused-window-dbus@local
gdbus call --session --dest org.gnome.Shell.Extensions.FocusedWindow \
  --object-path /org/gnome/Shell/Extensions/FocusedWindow \
  --method org.gnome.Shell.Extensions.FocusedWindow.Get
```

## Remove

Disable keeps files, remove deletes them.

```bash
# Disable only
gnome-extensions disable focused-window-dbus@local

# User install remove
gnome-extensions disable focused-window-dbus@local
rm -rf "$HOME/.local/share/gnome-shell/extensions/focused-window-dbus@local"

# System-wide remove
gnome-extensions disable focused-window-dbus@local
sudo rm -rf /usr/share/gnome-shell/extensions/focused-window-dbus@local
```

Log out and back in for removal to take effect.

## Management

```bash
gnome-extensions enable focused-window-dbus@local
gnome-extensions disable focused-window-dbus@local
gdbus call --session --dest org.gnome.Shell.Extensions.FocusedWindow \
  --object-path /org/gnome/Shell/Extensions/FocusedWindow \
  --method org.gnome.Shell.Extensions.FocusedWindow.GetVisibleWindows
gdbus monitor --session --dest org.gnome.Shell.Extensions.FocusedWindow
```

Logs: `journalctl -f -o cat /usr/bin/gnome-shell`.

## License

GPL-2.0-or-later, see `LICENSE`. SPDX identifier in `extension.js`.

---

## Contributing

Code contributions are not currently accepted; suggestions, bug reports, and
comments are welcome. See the
[organization contributing guide](https://github.com/family-timecraft/.github/blob/main/CONTRIBUTING.md)
and this repository's [CONTRIBUTING.md](./CONTRIBUTING.md).
