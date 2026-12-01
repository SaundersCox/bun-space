# Neovim for macOS

A compact reference for built-in Neovim commands. Plugins and personal mappings can change behavior; keep proven customizations at the end of this file.

## Help and configuration

| Need                             | Command                   | Notes                                |
| -------------------------------- | ------------------------- | ------------------------------------ |
| Open help                        | `:h {topic}`              | `:h` by itself opens the help index. |
| Follow / return from a help link | `ctrl+]` / `ctrl+t`       |                                      |
| Run the tutorial                 | `:Tutor`                  |                                      |
| Show the configuration directory | `:echo stdpath('config')` | Usually `~/.config/nvim`.            |
| Save under a new name            | `:sav {file}`             | Short for `:saveas`.                 |
| Open a terminal buffer           | `:ter`                    |                                      |
| Close the current split          | `:clo`                    | Closes a window, not the editor.     |

On macOS, Neovim normally reads `~/.config/nvim/init.lua` or `~/.config/nvim/init.vim`; use one, not both.

## Modes and selection

| Action                                      | Command              |
| ------------------------------------------- | -------------------- |
| Insert before / after cursor                | `i` / `a`            |
| Insert a new line below / above             | `o` / `O`            |
| Insert at start / end of line               | `I` / `A`            |
| Return to Normal mode                       | `esc`                |
| Visual character / line / block selection   | `v` / `V` / `ctrl+v` |
| Move to the other end of a Visual selection | `o`                  |
| Reselect the last Visual selection          | `gv`                 |

## Move and position the view

| Action                                               | Command                   |
| ---------------------------------------------------- | ------------------------- |
| Left, down, up, right                                | `h`, `j`, `k`, `l`        |
| Previous word / next word / end of word              | `b` / `w` / `e`           |
| Start, first nonblank, or end of line                | `0` / `^` / `$`           |
| First / last line of the file                        | `gg` / `G`                |
| Go to line number                                    | `{number}G`               |
| Find character on the current line; repeat / reverse | `f{character}`; `;` / `,` |
| Match bracket, parenthesis, or brace                 | `%`                       |
| Previous / next paragraph                            | `{` / `}`                 |
| Top / middle / bottom of the screen                  | `H` / `M` / `L`           |
| Put cursor line at top / middle / bottom             | `zt` / `zz` / `zb`        |
| Scroll view up / down one line                       | `ctrl+y` / `ctrl+e`       |
| Scroll half a page back / forward                    | `ctrl+u` / `ctrl+d`       |
| Scroll a page back / forward                         | `ctrl+b` / `ctrl+f`       |

## Edit, repeat, and case

Operators combine with movements and text objects: `ciw` changes the inner word, `d}` deletes through the next paragraph, and `yap` copies a paragraph.

| Action                                                | Command                                    |
| ----------------------------------------------------- | ------------------------------------------ |
| Delete line / change line / change inner word         | `dd` / `cc` / `ciw`                        |
| Copy line / paste after cursor                        | `yy` / `p`                                 |
| Join lines with / without inserting a space           | `J` / `gJ`                                 |
| Format the inner paragraph and retain cursor position | `gwip`                                     |
| Swap case / lowercase / uppercase a motion            | `g~{motion}` / `gu{motion}` / `gU{motion}` |
| Swap / lowercase / uppercase the current line         | `g~~` / `guu` / `gUU`                      |
| Undo / undo all latest changes to current line / redo | `u` / `U` / `ctrl+r`                       |
| Repeat the last change                                | `.`                                        |

## Registers and macros

| Action                                    | Command     | Notes                                                             |
| ----------------------------------------- | ----------- | ----------------------------------------------------------------- |
| View registers                            | `:reg`      |                                                                   |
| Copy a line                               | `yy`        | Uses the unnamed register.                                        |
| Copy a line to the system clipboard       | `"+yy`      | Requires clipboard support.                                       |
| Paste from the last yank register         | `"0p`       | Protects against a later deletion replacing the unnamed register. |
| Record into register `a` / stop recording | `qa` / `q`  |                                                                   |
| Play macro `a` / repeat the last macro    | `@a` / `@@` |                                                                   |

## Search, replace, and quickfix

| Action                                | Command                              |
| ------------------------------------- | ------------------------------------ |
| Search forward / backward             | `/pattern` / `?pattern` then `enter` |
| Next / previous match                 | `n` / `N`                            |
| Clear search highlighting             | `:noh`                               |
| Replace every match in the file       | `:%s/old/new/g`                      |
| Replace every match with confirmation | `:%s/old/new/gc`                     |
| Delete lines in a range               | `:{start},{end}d`                    |
| Delete every line matching a pattern  | `:g/{pattern}/d`                     |
| Search files with built-in grep       | `:vim /pattern/ {file}`              |
| Open the quickfix list after a search | `:copen`                             |

## Buffers, splits, and tabs

Buffers are files in memory; windows are split views; tabs are collections of windows.

| Action                                             | Command                                        |
| -------------------------------------------------- | ---------------------------------------------- |
| Edit a file                                        | `:e {file}`                                    |
| List buffers                                       | `:ls`                                          |
| Open / next / previous / delete / alternate buffer | `:b {name}` / `:bn` / `:bp` / `:bd` / `:b#`    |
| Open horizontal / vertical split                   | `:sp` / `:vs`                                  |
| Open all buffers as vertical splits / tabs         | `:vert ba` / `:tab ba`                         |
| Horizontal / vertical split using Normal mode      | `ctrl+w s` / `ctrl+w v`                        |
| Cycle splits / close current split                 | `ctrl+w w` / `ctrl+w q`                        |
| Equalize split sizes                               | `ctrl+w =`                                     |
| Focus split left, down, up, right                  | `ctrl+w h`, `ctrl+w j`, `ctrl+w k`, `ctrl+w l` |
| Move current split far left, bottom, top, right    | `ctrl+w H`, `ctrl+w J`, `ctrl+w K`, `ctrl+w L` |
| Move current split to a new tab                    | `ctrl+w T`                                     |
| Open a file in a new tab                           | `:tabnew {file}`                               |
| Next / previous / numbered tab                     | `gt` / `gT` / `{number}gt`                     |
| Move / close / close all other tabs                | `:tabm {position}` / `:tabc` / `:tabo`         |

## Command-line editing

While entering a `:`, `/`, or `?` command:

| Action                                | Command           |
| ------------------------------------- | ----------------- |
| Delete the word before the cursor     | `ctrl+w`          |
| Delete everything before the cursor   | `ctrl+u`          |
| Cancel the command                    | `esc` or `ctrl+c` |
| Open command-line history in a window | `ctrl+f` or `q:`  |

## Settings shorthand

Use `:set {option}` to inspect an option, `:set {option}?` to display its value, and `:set {option}` or `:set no{option}` to enable or disable a boolean option.

| Setting                              | Command                |
| ------------------------------------ | ---------------------- |
| Ignore case / smart case             | `:set ic` / `:set scs` |
| Line numbers / relative line numbers | `:set nu` / `:set rnu` |
| Shift width                          | `:set sw={number}`     |
| Expand tabs to spaces                | `:set et`              |

## Personal customizations

| Mapping, command, or plugin | Purpose | Notes |
| --------------------------- | ------- | ----- |
| _To document_               |         |       |

## Sources

- [Neovim documentation](https://neovim.io/doc/user/)
- [Neovim quick reference](https://neovim.io/doc/user/quickref/)
- [Neovim windows, buffers, and tabs](https://neovim.io/doc/user/windows/)
- [Neovim quickfix and `:vimgrep`](https://neovim.io/doc/user/quickfix/)
