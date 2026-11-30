# focused-omarchkeys

`super shift k` opens a searchable Omarchy menu with the keybindings of the app in the focused
window. Omarchy's own `super k`, `super alt k` and `super ctrl k` menus cover Hyprland, tmux and
herdr; this covers everything else.

```bash
./install                                    # symlink into ~/.local/bin and ~/.config/focused-omarchkeys
focused-omarchkeys                           # menu for the focused window
focused-omarchkeys --print --class omawrite  # print instead of opening the menu
hyprctl activewindow -j | jq -r .class       # find an app's window class
bin/focused-omarchkeys-demo                  # open every app this covers on one empty workspace
bin/focused-omarchkeys-demo --close          # close the windows the demo opened
```

The demo is for showing people the menu and for checking everything at a glance: it prints
each window's class and how many rows its menu has ("none" for apps with nothing to read).

For a printable cheat sheet of Omarchy's own keys (windows, workspaces, tmux, herdr, nvim,
Chromium), see [docs/omarchy-keybindings.md](docs/omarchy-keybindings.md).

## Where the bindings come from

One source is used per app, first match wins:

1. **Your cheat sheet**, `sheets/<window class>.txt` (installed as `~/.config/focused-omarchkeys/`).
   One `KEYS → description` per line; `#` lines are ignored. Always wins, so it can override
   any live source.
2. **The app's live source:**
   - **foot** (also `org.omarchy.agent`, which is foot running Claude Code): parsed from
     `/etc/xdg/foot/foot.ini` defaults with `~/.config/foot/foot.ini` on top.
   - **Chromium and Omarchy web apps** (`chromium`, `chrome-*`): `sheets/chromium.txt`.
     Chromium can't list its own shortcuts.
   - **mpv** (video player): mpv's default list, `/usr/share/doc/mpv/input.conf`, with
     your `~/.config/mpv/input.conf` on top (a key set to `ignore` there is left out).
     Shown only (🚫) for now.
   - **imv** (image viewer): imv's built-in keys (written out in `sheets/defaults/imv.txt`), then the `[binds]` of the one config file
     imv reads (Omarchy's is `~/.config/imv/config`), each described by the `#` line above
     it. With `suppress_default_binds = true` only that file's keys show. Shown only (🚫).
     Two-key sequences show with a space: `G G` is g, then g.
   - **omasnap** (screenshot tool): the three key tables in its README,
     `/usr/share/doc/omasnap/README.md` ("Controls"). The program has no list of its own.
     Only keys in backticks count, a row per key, with the table's heading and any words
     like "while hovered" in brackets. Each description stops at its first `;` or sentence
     end, because the menu can't show a paragraph. Shown only (🚫). The capture picker and
     the fullscreen editor sit on top of everything rather than in a window, so
     `super shift k` there shows the window underneath; the windowed editor (`W`) and pins
     are windows.
   - **LibreOffice** (Writer, Calc, Impress, Draw, Math, Base): the key settings LibreOffice
     installs, `/usr/lib/libreoffice/share/registry/main.xcd`. Each app gets the keys every
     LibreOffice app shares plus its own, described by LibreOffice's own menu labels
     (`Select All`). Your changes from Tools → Customize → Keyboard
     (`~/.config/libreoffice/4/user/registrymodifications.xcu`) go on top. Shown only (🚫).
   - **GTK apps with a shortcuts window** (Files and Document Viewer, see below):
     `bin/gtk-app-shortcuts` reads the window's layout, which is stored as plain text in the
     program. Some items there name only an action, not a key. Document Viewer keeps those
     keys in a table in the program, which is read too. Files sets them in its code, so
     they're written out in `sheets/defaults/nautilus.txt`. A section title is added in
     brackets when the app has one per group ("Toggle black screen (Presentation mode)").
     Shown only (🚫). Tried for any app the Qt reader finds nothing in.
   - **Anything else:** `bin/qt-app-shortcuts` reads the shortcut list compiled into the
     focused window's program. Qt 6 apps (omawrite and other Omarchy apps) keep their QML
     zstd-compressed inside the binary. This finds the list the app shows in its own
     shortcuts window (omawrite's `Ctrl+/`, or `?` in Hype, Monologue, Omacut and signed).
     Shortcuts the app has but leaves out of that list are added after it, named after
     the code they run (`backend.redo()` → "Redo"), or after the tooltip that shows the
     key, when there is one (Moonlight's `CTRL + N → Add PC manually`). omacalc has no
     list, so all its rows are named after the code. A row runs only if its key is one the
     app really declares.

**Nothing to read** (you get "not found"; a cheat sheet of your own still works):
- **Pinta**: its keys are inside its .NET program files, but which key belongs to which
  action can't be read from the text alone (#34).
- **Obsidian**: its default keys are in its app bundle, as compressed JavaScript (#35).
- **LocalSend**, **Aether**: no key list anywhere in what they install.
- **gliff**: no key list; its README names one key, `Shift+Esc`, which can be changed.
- **Moonlight's streaming keys** (`Ctrl+Alt+Shift+Q` and others) only appear inside help
  sentences, so only its two window shortcuts show.
- **Superwhisper**'s settings window is a terminal app running in foot, which is #6.

If nothing matches, a notification names the file to create and the same text is copied to the
clipboard, since notifications can't be copied from.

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
- LibreOffice → **LibreOffice Writer**, **LibreOffice Calc**, and so on (each app has its
  own window class, `libreoffice-writer`, and its own list).
- Moonlight → **Moonlight**

Then press `super shift k` in that app's window.

## Menu width

The menu is as wide as the app's longest row, so rows aren't cut off. It's never narrower
than 800 and never wider than 1400 (or 90% of the screen, on a small one). A row longer
than that ends in "…": Omarchy's menu can't wrap rows or show them in full on hover.

## Words used here

- **Qt** (said "cute"): a toolkit programmers use to build app windows: buttons, menus, text
  boxes. It's a name, not an abbreviation: the "Q" was picked because its creators liked how
  the letter looked, and the "t" stands for "toolkit". Omarchy's own apps (omawrite, Hype,
  Monologue, Omacut, signed, omacalc) are built with Qt 6, so they all store their shortcut
  lists the same way, and `qt-app-shortcuts` can read any of them.
- **QML**: the language Qt apps use to describe their windows. The shortcut lists are
  written in it.
- **mpv**: the video player Omarchy opens videos with. It's controlled almost entirely from
  the keyboard and has no menus, so its keys are hard to discover. The name comes from
  MPlayer, the older player it grew out of. It ships its full default key list as a text
  file, which is what this reads.
- **imv**: the image viewer Omarchy opens pictures with (short for "image viewer"). Like mpv
  it's keyboard-driven with no menus. Its default keys are built into the program, so they're
  written out in `sheets/defaults/imv.txt`; your own imv keys are read from its config file.
- **GTK**: another toolkit for building app windows, the one GNOME's apps use (it started
  as the "GIMP Toolkit"). GTK apps describe a window's layout in an XML file kept inside
  the program, and the shortcuts window is one of those, so its list can be read.
- **libadwaita**: an add-on to GTK 4 with GNOME's newer window parts. Its shortcuts dialog
  replaces GTK's older shortcuts window; Files uses the new one, Document Viewer the old.
- **Nautilus**: the file manager Omarchy opens folders with. Its window class is
  `org.gnome.Nautilus`, but it's called **Files** in the app launcher and
  in its own window, so the menu is titled "Files keybindings".
- **Evince**: the PDF and document viewer Omarchy opens PDFs with. It's called **Document
  Viewer** in the app launcher, and the menu is titled "Document Viewer keybindings".
- **Moonlight**: an app for playing games that run on another computer, streamed to this one.
- **omasnap**: Omarchy's screenshot and annotation tool. It documents its keys in tables in
  its README, which is what this reads.
- **LibreOffice**: the office suite (Writer for documents, Calc for spreadsheets, Impress
  for slides). It's built with its own toolkit, not Qt or GTK, and keeps its keys in XML
  settings files, which is what this reads.
- **Pinta**: a simple image editor, built with GTK 4 but written in C# (.NET), so its
  program is a set of `.dll` files run by `dotnet`.
- **Obsidian**: a notes app built with Electron (a web page in its own window).
- **LocalSend**: sends files between nearby devices. Built with Flutter, Google's toolkit.
- **Aether**: an app for making desktop themes. Its window is a web page.
- **gliff**: remote desktop for Hyprland: another computer's screen in a window, to control it.
- **Superwhisper**: voice dictation. Its settings window is a terminal app.
- **Cheat sheet**: a hand-written text file listing an app's shortcuts, one
  `KEYS → description` per line, for apps that can't list their own (like Chromium).
- **Defaults file** (`sheets/defaults/`): a hand-written list of an app's built-in keys, used
  only when the app can't be read. Unlike a cheat sheet it never hides your own config for
  that app: your keys are shown on top of it.
- **🚫** at the end of a row: the menu only shows that shortcut. Picking it does nothing.
  Picking any other row runs the shortcut in the app.

## Not done yet

- Detecting tmux, herdr or nvim running inside a terminal (it shows foot's bindings).
