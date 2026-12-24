# The Editor

The editor for writing apps on the machine and running them there. Press `E` on the desktop, open it from
the launcher, or use `edit <file>` in the Shell.

<div align="center">
  <img src="/images/editor_tabs.png" width="640" alt="The editor, with tabs for its three open files, and what can follow draw_ in a list">
</div>

## Write and run

1. **File** → **Template** puts in the skeleton of an app.
2. Press `F5` to run what you wrote.
3. `Ctrl` + `Q` ends the app and brings you back to the editor.

When an app cannot start, a window says why. How to write one is in [Hello World](hello_world.md).

## Keys

`Alt` + `K` shows the list on the machine.

| Key | Effect |
|---|---|
| `F5` | Run |
| `Ctrl` + `S` | Save |
| `Ctrl` + `N` / `Ctrl` + `W` | New file / close the file |
| `Ctrl` + `C` / `Ctrl` + `V` / `Ctrl` + `A` | Copy / paste / select all |
| `Alt` + `S`, `F3` | Find, find next |
| `F11` | Fullscreen on and off |
| `Ctrl` + `X` | Leave the editor |

## Completion and help

In Ruby files the editor works out the types and helps:

| Key | Effect |
|---|---|
| `Tab` | Right after a name or a `.`, lists what can follow |
| Typing `(` or `,` | Shows the arguments |
| `F1` | Explains the method or class at the cursor |
| `Ctrl` + `T` | The type at the cursor |
| `Ctrl` + `E` | Goes through the type errors |

## Several files

Up to five files can be open **(since 3.1.0)**. With two or more, tabs appear under the menu bar. A `*` after a
name means unsaved changes.

| Key | Effect |
|---|---|
| `Alt` + `.` / `Alt` + `,` | The next / previous file |
| `Ctrl` + `PageDown` / `Ctrl` + `PageUp` | The same, for a keyboard without `Alt` |
| `Alt` + `1` to `5` | The file in that place |

A file opened from the File Manager or the Shell becomes a new tab of the running editor.

## Looks

The **View** menu switches highlighting, wrapping and fullscreen. **Font** picks 8, 12 or 16 dots, kept in
`/home/editor.toml`. For **Colors** see [Colours](../file_formats/colors.md).

Type Japanese with `Ctrl` + `Space` ([kana input](desktop.md#kana-input)).

## Related

- [Hello World](hello_world.md)
- [Shell Commands](shell.md)
- [Debugging](../tools/debugging.md)
