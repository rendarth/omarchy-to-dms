# First-Party DMS Patterns & Registry PR Guide

## Idiomatic DMS Plugin Patterns (`duxlabs-dev/dux-plugins`)

1. **Background Command Execution (`Quickshell.Io.Process`):**
   Keep external shell commands non-blocking using `Process` + `StdioCollector` + `Timer`, never synchronous calls:

   ```qml
   Process {
       id: cmdProc
       command: ["sh", "-c", "your-command"]
       stdout: StdioCollector {
           onStreamFinished: {
               root.displayValue = this.text.trim();
           }
       }
   }

   Timer {
       interval: (pluginData.pollSeconds || 30) * 1000
       running: true
       repeat: true
       triggeredOnStart: true
       onTriggered: cmdProc.running = true
   }
   ```

2. **Popout / Drawer Panels:**
   When porting an Omarchy plugin that opens a click-triggered panel (`entryPoints.panel`), attach `popoutContent` and `popoutWidth` / `popoutHeight` to `PluginComponent` instead of creating a standalone `PanelWindow`:

   ```qml
   popoutWidth: 320
   popoutHeight: 240
   popoutContent: Component {
       ColumnLayout {
           anchors.fill: parent
           anchors.margins: Theme.spacingM
           spacing: Theme.spacingS

           StyledText {
               text: "Plugin Details"
               color: Theme.surfaceText
               font.pixelSize: Theme.fontSizeMedium
               font.bold: true
           }
       }
   }
   ```

## Submitting a PR to `duxlabs-dev/dux-plugin-registry`

Third-party and community-ported plugins are indexed in `duxlabs-dev/dux-plugin-registry` rather than committed directly into `dux-shell`.

### Pre-PR Checklist
- **License Check:** Verify the upstream Omarchy plugin has a permissive open-source license (MIT, GPL, Apache-2.0, BSD) allowing redistribution/porting, and preserve its `LICENSE` file and attribution.
- **Standalone Plugin Repo:** Ensure the converted plugin lives in a public GitHub repository with `plugin.json`, `README.md` (documenting dependencies and multi-WM support), `LICENSE`, and QML files at the repo root.
- **Registry Entry Format:** In `duxlabs-dev/dux-plugin-registry`, plugins are listed in `plugins.json` (sorted alphabetically by `id`):

```json
{
  "id": "myConvertedPlugin",
  "name": "My Converted Plugin",
  "description": "Concise description of what the plugin does.",
  "author": "YourGitHubHandle",
  "repo": "https://github.com/YourGitHubHandle/dms-my-converted-plugin",
  "icon": "widgets",
  "type": "widget",
  "tags": ["utility", "port"]
}
```

### PR Submission Sequence (Run Only After User Confirmation)

```bash
# 1. Fork and clone the official registry
gh repo fork duxlabs-dev/dux-plugin-registry --clone=true --remote=true
cd dux-plugin-registry

# 2. Create a feature branch
git checkout -b feat/add-<pluginId>

# 3. Insert the new entry into plugins.json (keep alphabetical order) and validate JSON
jq '.' plugins.json > /dev/null

# 4. Commit, push, and open PR
git add plugins.json
git commit -m "feat: add <pluginId> plugin"
git push -u origin feat/add-<pluginId>
gh pr create \
  --repo duxlabs-dev/dux-plugin-registry \
  --title "feat: add <Plugin Name> plugin" \
  --body "Adds <Plugin Name> (ported from Omarchy with multi-WM support for Niri, Hyprland, and MangoWM)."
```
