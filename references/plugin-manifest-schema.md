# DMS `plugin.json` & Component Schema

## `plugin.json` Specification

```json
{
  "id": "myConvertedPlugin",
  "name": "My Converted Plugin",
  "description": "Concise description of what the plugin does.",
  "version": "1.0.0",
  "author": "Original Author (DMS port)",
  "icon": "widgets",
  "type": "widget",
  "component": "./Widget.qml",
  "settings": "./Settings.qml",
  "permissions": [
    "settings_read",
    "settings_write"
  ]
}
```

### Field Reference
- `id` (required): Unique `camelCase` identifier matching the directory name (`~/.config/dms/plugins/<id>/`).
- `name` (required): Human-readable display name shown in DMS Settings.
- `description` (required): Single-sentence summary.
- `version` (required): SemVer string (`"1.0.0"`).
- `author` (required): Credit original Omarchy plugin author plus porter.
- `icon` (required): Material Symbols icon name (e.g., `"schedule"`, `"memory"`, `"music_note"`, `"widgets"`).
- `type` (required): `"widget"` (bar pill + optional popout) or `"daemon"` (background service/hook without a bar pill).
- `component` (required): Relative path to root QML file (`"./Widget.qml"`).
- `settings` (optional): Relative path to settings QML file (`"./Settings.qml"`).
- `permissions` (optional): Array of required capabilities (`"settings_read"`, `"settings_write"`).

## `Widget.qml` Skeleton (`PluginComponent`)

```qml
import QtQuick
import QtQuick.Layouts
import Quickshell
import Quickshell.Io
import qs.Common
import qs.Services
import qs.Widgets
import qs.DCommon.Widgets
import qs.Modules.Plugins

PluginComponent {
    id: root

    property string displayValue: pluginData.defaultLabel || "Ready"

    horizontalBarPill: Component {
        RowLayout {
            spacing: Theme.spacingS

            DIcon {
                name: "widgets"
                size: Theme.iconSizeSmall
                color: Theme.primary
            }

            StyledText {
                text: root.displayValue
                color: Theme.surfaceText
                font.pixelSize: Theme.fontSizeSmall
            }
        }
    }

    verticalBarPill: Component {
        ColumnLayout {
            spacing: Theme.spacingXS

            DIcon {
                name: "widgets"
                size: Theme.iconSizeSmall
                color: Theme.primary
            }
        }
    }
}
```

## `Settings.qml` Skeleton (`PluginSettings`)

```qml
import QtQuick
import qs.Common
import qs.Widgets
import qs.Modules.Plugins

PluginSettings {
    id: settingsRoot
    pluginId: "myConvertedPlugin"

    StringSetting {
        settingKey: "defaultLabel"
        label: "Default Label"
        description: "Text displayed in the bar pill"
        placeholder: "Ready"
        defaultValue: "Ready"
    }
}
```
