# tinycast: aldo's patches

patched build of [abue-ammar/tinycast](https://github.com/abue-ammar/tinycast), a native macos launcher.

the [`aldo/patches`](https://github.com/aldosch/tinycast/tree/aldo/patches) branch merges upstream stable tags daily via `tinycast-sync` and builds locally.

## what's changed

- launcher placeholder text hidden
- search bar magnifying glass hidden
- footer action pill hidden ("Run System Action ⏎ / Actions ⌘K"): return and ⌘K still work

everything else is upstream. docs, screenshots, and releases live there.

## settings that pair with the patches

tracked at `~/.config/tinycast/settings.json` (tinycast's sync settings file):

- `automaticallyCheckForUpdates: false`: the official updater would replace the patched build with the release binary. `tinycast-sync` detects that clobber (teamidentifier check on the installed bundle) and rebuilds
- `launcherShortcut: cmd+space`, `compactMode: true`, `search.showsSuggestions: false`
- most extensions are off: ai, quicklinks, apple shortcuts, notes, file search, navigation, and window management. apps, clipboard history, snippets, calendar, and system actions stay on
