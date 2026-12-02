# omarchy-to-dms

An Agent Skill for porting Omarchy Quickshell plugins into native, compositor-agnostic **Dux Modular Shell (DMS)** plugins that run across Niri, Hyprland, MangoWM, Sway, labwc, and Miracle WM.

## What It Covers

- **Automated inventory** of Omarchy singletons (`qs.Commons`, `qs.Ui`), `Process` pollers, and Hyprland-coupled code.
- **Local `compat/` QML module** pattern (`Color`, `Style`, `Util`, and UI helpers) wired to DMS `Theme.*` tokens so large multi-file plugins port cleanly without hand-rewriting every UI file.
- **Multi-WM portability** — replaces `Quickshell.Hyprland` / `hyprctl` / `bindings.lua` with Wayland `Toplevel` / `ToplevelManager`, `WlrKeyboardFocus.Exclusive`, runtime compositor detection, and portable CLI/editor fallbacks.
- **Live DMS verification** — covers Qt's QML component cache (`dms restart` vs `plugins reload`) and inspecting active Quickshell `.qslog` files.
- **Opt-in registry PR workflow** for `duxlabs-dev/dux-plugin-registry`.

## Install

Clone into your skills directory:

```bash
git clone https://github.com/rendarth/omarchy-to-dms.git ~/.agents/skills/omarchy-to-dms
```

## Contents

- `SKILL.md` — Main skill instructions and 5-step porting workflow.
- `references/dms-paths-and-cli.md` — DMS paths, lockfiles, and CLI commands.
- `references/qml-modules-and-tokens.md` — DMS QML imports, `Theme.*` token mappings, and multi-WM patterns.
- `references/plugin-manifest-schema.md` — `plugin.json`, `PluginComponent`, and `PluginSettings` schemas.
- `references/first-party-patterns.md` — First-party DMS plugin idioms and registry PR conventions.

## License

MIT — see [LICENSE](LICENSE).
