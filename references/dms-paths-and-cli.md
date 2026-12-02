# DMS Paths, Runtime & CLI Reference

## Filesystem Layout
- **User plugins directory:** `~/.config/dms/plugins/<PluginId>/`
- **Plugin lockfile:** `~/.config/dms/plugins.lock.json`
- **DMS core QML installation:** `~/.config/quickshell/dms/` (upstream repo: `duxlabs-dev/dux-shell`, `quickshell/` subdirectory)
- **Shared QML widgets:** `quickshell/DCommon/` (`duxlabs-dev/dux-qml-common`)
- **First-party plugins repo:** `duxlabs-dev/dux-plugins`
- **Official plugin registry:** `duxlabs-dev/dux-plugin-registry`

## Runtime Architecture Notes
- DMS runs `dux-qt-base` (Dux's Quickshell fork compiled as a shared library) managed by a Go daemon over Unix sockets (`REQ/REP` and `PUB/SUB`).
- Standard upstream Quickshell QML imports (`Quickshell`, `Quickshell.Io`, `Quickshell.Wayland`, `Quickshell.Services.*`) work inside `dux-qt-base`.
- **Qt Directory Cache Gotcha:** `dms ipc call plugins reload <id>` reloads changes to *existing* QML files. Whenever you add a *new* plugin directory or add a *new* `.qml` file inside an existing plugin folder, you must run `dms restart` so Qt rescans the directory.

## Essential CLI Commands
```bash
# List loaded plugins and status
dms ipc call plugins list

# Hot-reload an existing plugin after editing QML
dms ipc call plugins reload <pluginId>

# Full shell restart (required for newly created plugins/files)
dms restart

# Export reproducible lockfile across machines/WMs
dms plugins lock --output ~/.config/dms/plugins.lock.json

# Restore plugins from lockfile
dms plugins restore ~/.config/dms/plugins.lock.json

# Add a custom Git registry for local/private testing
dms registry add <name> <git-url>
```
