# DMS QML Modules, Tokens & Omarchy Mapping

## Standard DMS Imports
Always use current DMS 2.2+ module paths (avoid legacy pre-2.0 `DuxWidgets` names):

```qml
import QtQuick
import QtQuick.Layouts
import Quickshell
import Quickshell.Io
import Quickshell.Wayland
import qs.Common
import qs.Services
import qs.Widgets
import qs.DCommon.Widgets
import qs.Modules.Plugins
```

## Omarchy -> DMS Token & Component Mapping

| Omarchy Reference | DMS Equivalent | Notes |
| --- | --- | --- |
| `Commons.Color.primary` / `accent` | `Theme.primary` | Active theme accent color |
| `Commons.Color.onPrimary` | `Theme.primaryText` | Text on primary accent surfaces |
| `Commons.Color.surface` | `Theme.surface` | Base panel/bar background |
| `Commons.Color.surfaceContainer` | `Theme.surfaceContainer` | Elevated card/pill background |
| `Commons.Color.onSurface` | `Theme.surfaceText` | Primary foreground text |
| `Commons.Color.onSurfaceVariant` | `Theme.surfaceVariantText` | Muted/secondary text |
| `Commons.Color.error` | `Theme.error` | Warning/error highlight |
| `Style.radiusM` / `Style.radiusL` | `Theme.cornerRadius` | Standard rounded corner radius |
| `Style.spacingS` / `Style.spacingM` | `Theme.spacingS` / `Theme.spacingM` | Standard layout spacing |
| `Style.fontSizeS` / `Style.fontSizeM` | `Theme.fontSizeSmall` / `Theme.fontSizeMedium` | Theme-scaled typography |
| Omarchy Material/Nerd icon | `DIcon { name: "..."; size: Theme.iconSizeSmall }` | Material Symbols icon name |
| Omarchy label `Text` | `StyledText { text: "..."; color: Theme.surfaceText }` | Inherits DMS font family |
| Omarchy button | `DButton { text: "..."; onClicked: ... }` | From `qs.DCommon.Widgets` |

## Multi-WM Compositor Abstraction Rules
- **Active Toplevel / Window Title:** Use `ToplevelManager.activeToplevel` from `Quickshell.Wayland` or DMS's `CompositorService` instead of `Hyprland.activeToplevel`.
- **Workspaces:** Use DMS's `CompositorService` workspace models instead of `Hyprland.workspaces`.
- **Runtime Compositor Detection (for WM-specific CLI actions):**

```qml
readonly property string activeWm: {
    if (Quickshell.env("NIRI_SOCKET")) return "niri";
    if (Quickshell.env("HYPRLAND_INSTANCE_SIGNATURE")) return "hyprland";
    const desktop = (Quickshell.env("XDG_CURRENT_DESKTOP") || "").toLowerCase();
    if (desktop.includes("mango")) return "mangowm";
    if (desktop.includes("sway")) return "sway";
    return desktop || "unknown";
}
```
