# app-keybindings

`super shift k` opens a searchable Omarchy menu with the keybindings of the app in the focused
window. Omarchy's own `super k`, `super alt k` and `super ctrl k` menus cover Hyprland, tmux and
herdr; this covers everything else.

```bash
./install                                   # symlink into ~/.local/bin and ~/.config/app-keybindings
app-keybindings                             # menu for the focused window
app-keybindings --print --class omawrite    # print instead of opening the menu
hyprctl activewindow -j | jq -r .class      # find an app's window class
```

## Where the bindings come from

One source is used per app, first match wins:

1. **Your cheat sheet**, `sheets/<window class>.txt` (installed as `~/.config/app-keybindings/`).
   One `KEYS → description` per line; `#` lines are ignored. Always wins, so it can override
   any live source.
2. **The app's live source:**
   - **foot** (also `org.omarchy.agent`, which is foot running Claude Code): parsed from
     `/etc/xdg/foot/foot.ini` defaults with `~/.config/foot/foot.ini` on top.
   - **Chromium and Omarchy web apps** (`chromium`, `chrome-*`): `sheets/chromium.txt`.
     Chromium can't list its own shortcuts.
   - **Anything else:** `bin/qt-app-shortcuts` reads the shortcut list compiled into the
     focused window's program. Qt 6 apps (omawrite and other Omarchy apps) keep their QML
     zstd-compressed inside the binary; this finds the `{ key: …, desc: … }` list their
     shortcuts dialog uses, or falls back to bare `Shortcut { sequence: … }` declarations.

If nothing matches, a notification names the file to create and the same text is copied to the
clipboard, since notifications can't be copied from.

## Not done yet

- Detecting tmux, herdr or nvim running inside a terminal (it shows foot's bindings).
