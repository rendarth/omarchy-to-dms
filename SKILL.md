---
name: omarchy-to-dms
description: Port Omarchy Quickshell plugins into native, compositor-agnostic Dux Modular Shell (DMS) plugins, verify them locally, and optionally submit a pull request to the official DMS plugin registry.
---

# Omarchy to DMS Plugin Porter

Convert an Omarchy Quickshell plugin into a native Dux Modular Shell (DMS) plugin that runs across Niri, Hyprland, MangoWM, Sway, labwc, and Miracle WM.

## Pre-Loaded Reference Bundle

Do not spend turns cloning or searching `dux-shell` unless a specific symbol is missing from these bundled references:
- `references/dms-paths-and-cli.md` — Install paths, lockfiles, `dms ipc` commands, and Qt directory caching rules.
- `references/qml-modules-and-tokens.md` — DMS QML imports (`qs.Modules.Plugins`, `qs.Common`, `qs.Services`, `qs.DCommon.Widgets`), theme tokens, and Omarchy-to-DMS mapping tables.
- `references/plugin-manifest-schema.md` — `plugin.json` schema, permissions, `PluginComponent`, and `PluginSettings` structures.
- `references/first-party-patterns.md` — Idiomatic patterns from `duxlabs-dev/dux-plugins` and PR conventions for `duxlabs-dev/dux-plugin-registry`.

## Step 1: Inspect the Source Omarchy Plugin

1. Read the source plugin's `manifest.json` and all `.qml`, `.js`, and helper script files (from a local path or shallow clone in `/tmp/omarchy-port-<id>`).
2. Inventory every external dependency:
   - Omarchy singletons and tokens (`Commons`, `Style`, `Colors`, `Theme`, etc.)
   - `Quickshell.Io.Process` commands and polling intervals
   - Hyprland-coupled code (`Quickshell.Hyprland`, `hyprctl`, `omarchy-shell` IPC calls)
   - Configurable settings keys

## Step 2: Generate Native DMS Plugin Files

Create `~/.config/dms/plugins/<PluginId>/` (and optionally a clean standalone repo directory if preparing a registry PR) using `references/plugin-manifest-schema.md` and `references/qml-modules-and-tokens.md`:

1. **`plugin.json`:** Map Omarchy's `manifest.json` (`id`, `name`, `description`, `version`, `author`, `icon`, `type`, `component`, `settings`, `permissions`).
   - **Naming rule:** Never include `"omarchy"` / `"Omarchy"` in the converted plugin's `id`, `name`, or `description`. Preserve the original creator's name and upstream GitHub URL in `README.md` and `LICENSE`.
   - **IPC collision check:** Avoid colliding with built-in DMS IPC targets (e.g. `spotlight`); namespace as `dms<Name>` (e.g. `dmsSpotlight`) when needed.
2. **Entry-point QML (`Widget.qml` / `Daemon.qml`):**
   - Root element MUST inherit `PluginComponent` from `qs.Modules.Plugins`.
   - Implement `horizontalBarPill` and `verticalBarPill` (and `popoutContent` if the Omarchy plugin had a panel/drawer) using `Theme.*` tokens, `DIcon`, and `StyledText`.
   - For large multi-file plugins, add a local `compat/` QML module (`qmldir` + `Color.qml`, `Style.qml`, `Util.qml`, and any `qs.Ui` helpers) wired to DMS `Theme.*` tokens rather than hand-editing dozens of UI files. Note that `Commons.Color.menu` (`{text, background, scrim, selectedText}`) and `Commons.Color.popups` (`{background}`) are nested objects, and `Style.space(n)` is 1:1 pixels (`Math.round(n)`).
   - Inline any standalone helper logic or `Process` pollers directly into the plugin so it does not rely on missing Omarchy background services.
   - Translate Omarchy CLI wrappers (`uwsm-app --`, `omarchy-launch-browser`, `omarchy-launch-terminal`, `omarchy launch editor`, `omarchy notification send`) in `compat/Util.qml`, including an editor fallback chain (`$VISUAL` → `$EDITOR` → exact MIME → `text/plain` → terminal editor) since `application/json` often has no default MIME handler.
3. **`Settings.qml` (if configurable):**
   - Root element inherits `PluginSettings` from `qs.Modules.Plugins` and reads/writes via `pluginData`.

## Step 3: Enforce Multi-WM Portability

Never leave hardcoded `hyprctl`, `Quickshell.Hyprland`, or `omarchy-shell` calls in the converted plugin:
- **Window & workspace state:** Use DMS's `Services/` layer (`CompositorService` and Wayland `foreign-toplevel` / `ext-workspace` models).
- **Shell actions & launchers:** Route through `dms ipc` commands instead of `omarchy-shell`.
- **Compositor-specific actions:** If a feature requires WM-specific CLI commands (e.g., MangoWM `mmsg` vs. Niri `niri msg` vs. Hyprland `hyprctl`), branch at runtime using environment variables (`NIRI_SOCKET`, `HYPRLAND_INSTANCE_SIGNATURE`, or `XDG_CURRENT_DESKTOP`) so one plugin bundle works on every supported compositor.
- **Wayland overlay focus & first-run tours:** Keep `WlrLayershell.keyboardFocus: root.opened ? WlrKeyboardFocus.Exclusive : WlrKeyboardFocus.None` (switching to `OnDemand` or dismissing on `ToplevelManager.onActiveToplevelChanged` causes immediate self-dismissal on wlroots/MangoWM/Niri). Bypass Hyprland-only first-run flows that try to edit `~/.config/hypr/bindings.lua` and direct users to `dms ipc call <pluginId> toggle`.

## Step 4: Local Live Verification

1. Load or reload the plugin:
   - Existing top-level widget file only: `dms ipc call plugins reload <pluginId>`
   - Newly created directory, newly added QML files, or edits to imported sub-components/singletons (which Qt caches in memory): run `dms restart`.
2. Run `dms ipc call plugins list` and inspect live Quickshell logs (`/run/user/$UID/quickshell/by-id/*/log.qslog` via `strings "$LATEST" | rg -i 'error|typeerror|unable|cannot'`, in addition to `journalctl --user -u dms -n 50`) to confirm:
   - Zero QML import, binding, or token errors.
   - Bar pill, overlay, and popout render and stay open cleanly.
3. Clean up `/tmp/omarchy-port-<id>` staging files.

## Step 5: Offer Official Registry Pull Request (Opt-In Only)

Never push branches or open pull requests automatically without explicit user approval. Once local verification passes:

1. Summarize the converted plugin files, license compatibility, and multi-WM support.
2. Ask the user: *"Would you like me to stage this plugin and submit a pull request to the official DMS plugin registry (`duxlabs-dev/dux-plugin-registry`)?"*
3. If the user confirms:
   - Check `gh auth status` to verify GitHub CLI authentication.
   - Follow `references/first-party-patterns.md` (Registry PR section) to publish/verify the plugin source repo, fork `duxlabs-dev/dux-plugin-registry`, add the plugin entry in alphabetical order, validate JSON formatting, commit on a feature branch (`feat/add-<pluginId>`), push to the user's fork, and open the PR via `gh pr create`.
