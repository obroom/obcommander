# ObCommander on macOS

`config.toml` has the same format on Windows and macOS. The other reference files describe Windows; everything in them
also holds on a Mac **except what is listed here**.

## Where the files are

Everything is in `~/Library/Application Support/ObCommander/` (the path contains a space: quote it in a shell):
`config.toml`, `session.toml`, `obcmd.db`, `search_exclude.txt`, `compare_exclude.txt`, `lang/`.
Where another file says "next to obcmd.exe", read this folder. No `config.toml` = all defaults; create it.

## Applying a change

**The Mac version does not watch `config.toml`.** After editing it from outside, ask the user to quit ObCommander (⌘Q)
and open it again; until then only part of the change may show. Editing while it runs is safe: the app doesn't write
the file on exit. Changes made in the app apply at once: **ObCommander > Settings…**, or
**Options > Open config.toml (选项 > 打开配置文件)** and save there.

Settings, About and Quit are in the **ObCommander** menu, not in Options / Help / File.

## Keys

In `[keys]`:

| Written | Pressed on a Mac |
|---|---|
| `Ctrl+` | ⌘ or ⌃, either one |
| `Cmd+` | ⌘ only |
| `Control+` | ⌃ only |
| `Alt+` | ⌥ |

So the default keys in commands.md work with ⌘ in place of Ctrl. These defaults differ:

| Command | Mac default |
|---|---|
| `quit` | `Cmd+Q` |
| `quickview` | `Ctrl+Y \| Control+Q` |
| `redo` | `Ctrl+Shift+Z` |
| `delete` | `Cmd+Backspace \| F8 \| Delete` |
| `properties` | `Alt+Enter \| Ctrl+I` |
| `path` | `Alt+D \| Ctrl+Shift+G` |
| `back` / `forward` | `Cmd+[ \| Alt+Left` / `Cmd+] \| Alt+Right` |
| `search` | `Cmd+F \| Ctrl+Shift+F` |

Commands that exist only on the Mac:

| Command | Does | Default key |
|---|---|---|
| `quick_open` | Quick Open: type to jump to a folder or file / 快速打开 | `Cmd+P` |
| `quick_open_global` | The same, from any app | `Cmd+Alt+P` |
| `toggle_window` | Show / hide the ObCommander window, from any app | `Alt+E` |
| `show_hidden` | Show hidden files / 显示隐藏文件 | `Ctrl+Shift+.` |
| `drive_bar` | Drive bar on/off / 盘符栏 | — |
| `terminal_focus` | Move between the list and the integrated terminal | ``Ctrl+Shift+` `` |
| `terminal_new` / `terminal_next` / `terminal_prev` | New / next / previous terminal in the panel | — |
| `trash_empty` | Empty the Trash / 清空废纸篓 | — |

Not on the Mac: `copy_wsl`, `wsl_N`, `drive_a` … `drive_z`, the unlocker, and `shell_more` / `shell` in the
right-click menus. They are left out silently.

Dragging: ⌥ = copy, ⌘ = move, ⌥⌘ = link (instead of Ctrl / Shift / Ctrl+Shift).

## Settings that differ

| Key | On the Mac |
|---|---|
| `theme` | `""` follows the system: its accent color and light / dark appearance. `"dark"` = always dark |
| `font_size` / `ui_font_size` | `0` = 14 / 12 pt |
| `font_name` | `""` = the system font |
| `terminal` | `""` = the system's Terminal. Or an app path (`"/Applications/iTerm.app"`) or a command line (`"/opt/homebrew/bin/alacritty --working-directory {dir}"`) |
| `drive_bar_extras` | Default `["desktop", "home", "downloads"]` |
| `[[drive_group]]` items | `drives` = mounted volumes. Extra names: `applications`, `icloud`, `tags` (Finder tags). Folder paths may start with `~`. `wsl` shows nothing |
| `everything_max_results`, `everything_min_chars` | Still apply, although search uses Spotlight (all drives) or reads the current folder; Everything isn't needed |

Only on the Mac:

| Key | Default | Meaning |
|---|---|---|
| `drive_bar` | `false` | Show the drive bar. Off because drives and favorites are in the sidebar |
| `show_hidden` | `false` | Show files whose name starts with a dot |
| `hide_names` | `[".DS_Store"]` | Names never shown, even with `show_hidden` on |
| `app_names` | `true` | In Applications, show app names the way Finder does (localized, without `.app`) |
| `space_quicklook` | `false` | Space opens the system's Quick Look instead of selecting / measuring a folder |
| `file_dialog_follow` | `true` | Open / Save dialogs of other apps jump to the active panel's folder (needs the Accessibility permission) |
| `toolbar_align` | `""` = `"left"` | Toolbar buttons at the `"left"` or `"right"` |

No effect on the Mac: `toolbar_height`, `toolbar_icon_size`, `preview_icon_size`, `close_action`, `config_editor`,
`autosave_seconds`, `wsl_hide`, `wsl_labels`, `dirsize_confirm_gb`, `preview_max_mb`, `preview_handler`,
`quickview_popup`, `everything_instance`, `sevenzip`. Previews don't need WebView2.

## Icons

`icon` takes the name of an [SF Symbol](https://developer.apple.com/sf-symbols/) (`icon = "star.fill"`) or a single
character. The common Windows code points (`"E756"`) are mapped to a similar symbol; others fall back to the command's own icon.

## Custom commands

- `run` goes through `/bin/sh -c`, so pipes, `&&` and redirection work. Use `/` in paths.
- Every placeholder is escaped for the quotes it sits in: `{cur}`, `"{cur}"` and `"{dir2}/{cur_base}.mp4"` are all safe
  with spaces and special characters. `{sel}` must stay **outside** quotes to be one argument per file.
- `{app}` is the folder in "Where the files are". `hide` has no effect.
- Homebrew's folders are on the `PATH`; for other tools write the full path.

```toml
[[commands]]
name = "to_png"
text = "Convert to PNG"
run  = 'sips -s format png "{cur}" --out "{dir2}/{cur_base}.png"'
each = true
wait = true
refresh = true
types = ["jpg", "jpeg", "heic", "webp"]
```

## Exclusion lists and the database

- `search_exclude.txt`: subpaths use `/` (`.cargo/registry`). The defaults have `.cache`, `.Trash`, `.Trashes` and
  `Library/Caches` instead of the two Windows system folders.
- `obcmd.db`: paths keep their upper / lower case, e.g. `/Users/me/Code`, without a trailing slash.
