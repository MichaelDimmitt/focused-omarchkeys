# Tech stack and fit

Written 2026-11-29, on Omarchy 4.5.0, Hyprland 0.56.2, foot 1.28.0.

## The problem

Apps don't share one way of listing their shortcuts. foot has them in an ini file, Qt apps have
them compiled into the binary, and Chromium has no list at all. focused-omarchkeys hides those
differences behind one record format (`display<TAB>kind<TAB>arg`), shows the list in a
searchable menu (`super shift k`), and runs the shortcut you pick.

## Stack

| Part | Tool | Size |
|---|---|---|
| Main script: finds the app, picks a source, shows the menu, sends keys | Bash 5 (`bin/focused-omarchkeys`) | 254 lines |
| Reads Qt 6 binaries: finds zstd-compressed QML, pulls out the shortcut lists | Python 3, standard library only (`compression.zstd`, falls back to the `zstd` command) (`bin/qt-app-shortcuts`) | 102 lines |
| Dark/light toggle (#14, off by default) | Bash (`bin/app-darkmode`) | 134 lines |
| Hand-written cheat sheets | Plain text, `KEYS → description` (`sheets/`) | 1 file (Chromium) |
| Window info and sending keys | `hyprctl` (Hyprland IPC) + `jq`, `hl.dsp.send_key_state` | n/a |
| Menu UI | `omarchy-menu-select` (Omarchy's own menu) | n/a |
| Errors and fallback text | `notify-send`, `wl-copy` | n/a |
| Install | `install` (symlinks), plus one bind added by hand to `bindings.lua` | 36 lines |

There are no tests, no CI and no plugin manifest yet (#1, #2, #8).

## Is each tool the right one?

- **Bash + `omarchy-menu-select`: yes.** Omarchy's own `omarchy-menu-keybindings` works the
  same way: bash, `omarchy-menu-select … --width 800`, and matching the picked line back with
  awk. Most of the work is calling CLIs (`hyprctl`, `jq`, the menu), which is what bash is good
  at. A QML `panel` (#1) would bring the plugin safety rules, i18n and motion rules with it, and
  wouldn't fix anything that's broken today.
- **Python for reading binaries: yes.** Searching a binary for zstd magic bytes and decompressing
  chunks isn't realistic in bash. Running it with `python3 -I` and using only the standard
  library keeps it safe on untrusted binaries and adds nothing to install.
- **Text sheets for Chromium: yes.** Chromium has no way to list its shortcuts.
- **`send_key_state` for running a shortcut: right for Hyprland, with a known limit.** Keys
  that need Shift to type (`plus`, `?`) are never found, and after using `wtype` key lookups
  fail (see docs/how-it-works.md). `wtype` and `ydotool` have worse problems here.

## Where it will strain

1. **The list of sources is a `case` statement in the main script, and the class lists are
   repeated.** `foot|footclient|org.omarchy.agent|chromium|…` appears once for the source and
   again for the darkmode row. #5 and #6 will make both lists grow. `qt-app-shortcuts` already
   shows a cleaner pattern: a separate program that prints records. Moving foot parsing into its
   own program too (say `bin/sources/foot`), with a small class → source table, would make #5
   and #6 mostly "add a file". Each source could be written in whichever language suits it, and
   each could be tested alone (#8).
2. **foot.ini is parsed with bash regexes.** That's about 40 lines, the most fragile part of
   the code (comment stripping, `[command]` prefixes). If it breaks, it's the first thing to
   move to Python.
3. **The picked row is matched back by its display text.** If two rows look the same, the
   first one wins. `omarchy-menu-select` can return a hidden subtext as a stable key
   (`<label><TAB><subtext>`), which would remove that risk.
4. **Finding Qt shortcuts relies on a convention.** The `{ key:, desc: }` pattern only exists
   in Omarchy-style Qt apps. GTK and Electron apps get nothing back and fall through to "add a
   sheet". That's fine as a last resort, but it shouldn't be described as covering all apps.
