# focused-omarchkeys

**The most fun way ever to learn keybindings.**

Really have enjoyed learning Omarchy, but I swear to my keyboard, to the Arch wiki, to whoever
made this app… I guess I'm just swearing because I can't figure out what the keybindings are
for this app and can't be bothered to search online for an unofficial cheat sheet.

So: press `super shift k` in any app and get a searchable menu of that app's keys.

<!-- Placeholder until a real screenshot is taken (#7). These are real rows from omawrite. -->
```
┌ omawrite keybindings ────────────────────────────┐
│ > search…                                        │
│ CTRL + S                     → Save              │
│ CTRL + SHIFT + S             → Save As           │
│ CTRL + O                     → Open              │
│ CTRL + Z                     → Undo              │
│ CTRL + SHIFT + Z / CTRL + Y  → Redo              │
│ CTRL + F                     → Find              │
│ CTRL + H                     → Find & Replace    │
└──────────────────────────────────────────────────┘
```

## What it does

- **One key for every app.** `super shift k` shows the keys of whatever window is in front of
  you. It sits next to Omarchy's own `super k` menu, which covers Omarchy's keys.
- **The keys come from the app itself**, read each time, so they match your version and your
  own settings. No list that goes out of date.
- **Works with** foot, Chromium and web apps, Omarchy's own apps (omawrite, Hype, Monologue,
  Omacut, signed, omacalc, omasnap), Files, Document Viewer, mpv, imv, LibreOffice, Moonlight
  and more.
- **Pick a row and it presses the keys for you**, in foot, Chromium, Omarchy's own apps, and
  any app with a cheat sheet. Rows marked 🚫 are shown only, for now.
- **Add your own cheat sheet** for any app it can't read, or to replace what it finds.

## Install

```bash
git clone https://github.com/MichaelDimmitt/focused-omarchkeys
cd focused-omarchkeys && ./install
```

Then add this line to `~/.config/hypr/bindings.lua` and run
`hyprctl reload && hyprctl configerrors`:

```lua
o.bind("SUPER + SHIFT + K", "App keybindings", "~/.local/bin/focused-omarchkeys")
```

## Your own cheat sheet

Make `~/.config/focused-omarchkeys/<window class>.txt` with one `KEYS → description` per line
(`#` lines are ignored). It always wins over what the app lists. To find a window's class,
focus it and run `hyprctl activewindow -j | jq -r .class`.

If an app has nothing to read, the menu says so in a notification that names the file to
create. The same text is copied to the clipboard, since notifications can't be copied from.

## Opening these apps

Press `super space`, type the app's name, and press Enter. The launcher shows the app's
everyday name, not its program name:

- Nautilus → type **Files**
- Evince → type **Document Viewer**
- mpv → **mpv Media Player** (or open a video)
- imv isn't in the launcher; it opens when you open a picture.
- Omarchy's own apps (omawrite, Hype, Monologue, Omacut, signed, omacalc, Omasnap) and
  Chromium show under their own names. Omasnap opens its windowed editor with
  `omasnap --editor window --file <picture>`; its pins are windows too.
- LibreOffice → **LibreOffice Writer**, **LibreOffice Calc**, and so on.
- Moonlight → **Moonlight**

Then press `super shift k` in that app's window.

## More

- Where each app's keys are read from, apps with nothing to read, and the words used:
  [docs/where-keys-come-from.md](docs/where-keys-come-from.md).
- A printable cheat sheet of Omarchy's own keys (windows, workspaces, tmux, herdr, nvim,
  Chromium): [docs/omarchy-keybindings.md](docs/omarchy-keybindings.md).
- Not done yet: spotting tmux, herdr or nvim running inside a terminal (it shows foot's keys).
