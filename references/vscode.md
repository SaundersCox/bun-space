# VS Code for macOS

VS Code is the primary development tool. This reference collects shortcuts, settings, and workflows that are useful to recall while working.

## Find anything first

| Need | macOS shortcut | Notes |
| --- | --- | --- |
| Run any command | `shift+cmd+p` | Open the Command Palette, then type what you want to do. |
| Open a file by name | `cmd+p` | Type a filename; prefix with `>` to run a command. |
| Search across the workspace | `shift+cmd+f` | Use this for text across project files. |
| Go to a symbol in the current file | `shift+cmd+o` | Type `:` after opening it to group by kind. |
| Go to a line | `ctrl+g` | Enter the line number. |
| Open Settings | `cmd+,` | Search settings before changing them. |
| Open Keyboard Shortcuts | `cmd+k`, then `cmd+s` | The two keys are a chord: release the first pair before the second. |

## Editing

| Action | macOS shortcut |
| --- | --- |
| Toggle line comment | `cmd+/` |
| Format document | `shift+option+f` |
| Rename symbol | `f2` |
| Show code actions / quick fixes | `cmd+.` |
| Go to definition | `f12` |
| Peek definition | `option+f12` |
| Find references | `shift+f12` |
| Move line up / down | `option+up` / `option+down` |
| Copy line up / down | `shift+option+up` / `shift+option+down` |
| Delete line | `shift+cmd+k` |
| Add line below / above | `cmd+enter` / `shift+cmd+enter` |
| Select next matching occurrence | `cmd+d` |
| Select all matching occurrences | `shift+cmd+l` |
| Toggle word wrap | `option+z` |

## Files and editor layout

| Action | macOS shortcut |
| --- | --- |
| New file | `cmd+n` |
| Save / Save As | `cmd+s` / `shift+cmd+s` |
| Close editor | `cmd+w` |
| Reopen closed editor | `shift+cmd+t` |
| Split editor | `cmd+\\` |
| Focus editor groups left / right | `cmd+1` / `cmd+2` or `cmd+option+left` / `cmd+option+right` |
| Open Explorer | `shift+cmd+e` |
| Open Source Control | `ctrl+shift+g` |
| Open Run and Debug | `shift+cmd+d` |
| Open Extensions | `shift+cmd+x` |

## Settings and shortcuts

Use Settings for ordinary preferences, and workspace settings when a choice belongs only to one project. Use the Keyboard Shortcuts editor to discover, change, or remove mappings. It also shows conflicts caused by extensions.

For versionable personal configuration, use these commands from the Command Palette:

- `Preferences: Open User Settings (JSON)`
- `Preferences: Open Workspace Settings (JSON)`
- `Preferences: Open Keyboard Shortcuts (JSON)`

Only version settings and keybindings after removing paths, tokens, account information, and other machine-specific details.

## Personal setup

Record choices after they have proved useful.

| Type | Choice | Why / notes |
| --- | --- | --- |
| Keybinding | _To document_ |  |
| Extension | _To document_ |  |
| Setting | _To document_ |  |
| Workflow | _To document_ |  |

## Sources

- [VS Code default keyboard shortcuts](https://code.visualstudio.com/docs/reference/default-keybindings)
- [VS Code keyboard shortcut customization](https://code.visualstudio.com/docs/configure/keybindings)
- [VS Code settings](https://code.visualstudio.com/docs/configure/settings)
