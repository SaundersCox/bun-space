# Kitty reference

This is a personal quick reference. It is not part of the default agent instructions. An agent should read it when asked to recall, configure, or troubleshoot Kitty.

## Configuration

Kitty searches for its user configuration in standard config locations; the usual path is `~/.config/kitty/kitty.conf`. A custom path can also be supplied when Kitty starts.

| Need | Shortcut or command | Notes |
| --- | --- | --- |
| Open the active configuration | `cmd+,` on macOS; `ctrl+shift+f2` elsewhere | Creates a commented `kitty.conf` if one does not exist. |
| Reload the configuration | `ctrl+cmd+,` on macOS; `ctrl+shift+f5` elsewhere | Kitty normally reloads configuration changes automatically. |
| Inspect the active configuration | `option+cmd+,` on macOS; `ctrl+shift+f6` elsewhere | Useful before changing a shortcut. |
| Open the command palette | `ctrl+shift+f3` | Search available actions and shortcuts. |

The default shortcut modifier is `ctrl+shift`; it can be changed with `kitty_mod` in `kitty.conf`. Record custom mappings below so this file remains accurate for this machine.

## Common defaults

| Action | Shortcut |
| --- | --- |
| Copy / paste | `cmd+c` / `cmd+v` on macOS; `ctrl+shift+c` / `ctrl+shift+v` elsewhere |
| New terminal window in the current tab | `cmd+enter` on macOS; `ctrl+shift+enter` elsewhere |
| New tab | `cmd+t` on macOS; `ctrl+shift+t` elsewhere |
| Close terminal window | `shift+cmd+d` on macOS; `ctrl+shift+w` elsewhere |
| Next / previous terminal window | `ctrl+shift+]` / `ctrl+shift+[` |
| Increase / decrease font size | `cmd++` / `cmd+-` on macOS; `ctrl+shift+=` / `ctrl+shift+-` elsewhere |
| Restore font size | `cmd+0` on macOS; `ctrl+shift+backspace` elsewhere |
| Scroll up / down | `cmd+up` / `cmd+down` on macOS; `ctrl+shift+up` / `ctrl+shift+down` elsewhere |

## Personal customizations

Add adopted preferences here. Include the mapping, its purpose, and why it exists.

| Mapping or setting | Purpose | Notes |
| --- | --- | --- |
| _To document_ |  |  |

## Sources

- [Kitty configuration documentation](https://sw.kovidgoyal.net/kitty/conf/)
- [Kitty default actions and shortcuts](https://sw.kovidgoyal.net/kitty/actions/)
