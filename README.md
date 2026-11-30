<div align="center">

# ⌨️ focused-omarchkeys ⌨️

### 🗝️ One key to rule them all. 🗝️

## <kbd>super</kbd> + <kbd>shift</kbd> + <kbd>K</kbd>

*One key to find them, one key to show them all,*<br>
*and in the menu bind them.* 💍

🎹 🔑 ⌨️ 🔑 🎹 🔑 ⌨️ 🔑 🎹

**The most fun way ever to learn keybindings.** 🎉

</div>

---

> Really have enjoyed learning Omarchy, but I swear to my keyboard, to the Arch wiki, to
> whoever made this app… 🤬 I guess I'm just swearing because I can't figure out what the
> keybindings are for this app and can't be bothered to search online for an unofficial
> cheat sheet.

So: 💥 press `super shift k` in any app 💥 and get a searchable menu of that app's keys.

<p align="center">
  <img src="docs/menu-foot.png" width="600"
       alt="The menu over a foot terminal: SHIFT + PAGE UP → Scrollback up page, CTRL + SHIFT + C → Clipboard copy, and more">
</p>

## What it does

- 💍 **One key to rule them all.** `super shift k` shows the keys of whatever window is in front of
  you. It sits next to Omarchy's own `super k` menu, which covers Omarchy's keys.
- 🔍 **The keys come from the app itself**, read each time, so they match your version and your
  own settings. No list that goes out of date.
- 🧩 **Works with** foot, Chromium and web apps, Omarchy's own apps (omawrite, Hype, Monologue,
  Omacut, signed, omacalc, omasnap), Files, Document Viewer, mpv, imv, LibreOffice, Moonlight
  and more.
- 🪟 **Sees inside foot:** with tmux, herdr or nvim running in foot, their keys come first
  (innermost first: nvim's, then tmux's), and the rows of the apps around them are tagged
  `(tmux)`, `(foot)`. nvim's keys are asked from the nvim you have open, so they include your
  plugins and the keys for the open file; other modes are tagged `(visual)`, `(insert)`. These
  rows are shown only (🚫) for now.
- 🪄 **Pick a row and it presses the keys for you**, in foot, Chromium, Omarchy's own apps, and
  any app with a cheat sheet. Rows marked 🚫 are shown only, for now.
- 📝 **Add your own cheat sheet** for any app it can't read, or to replace what it finds.

## Install

It's an Omarchy plugin:

```bash
omarchy plugin add https://github.com/MichaelDimmitt/focused-omarchkeys --enable
~/.config/omarchy/plugins/dimmitt.focused-omarchkeys/bin/focused-omarchkeys setup
```

`setup` puts the commands in `~/.local/bin`, says if anything it needs is missing, and binds
<kbd>super</kbd> + <kbd>shift</kbd> + <kbd>K</kbd>. It's safe to run again. If your
`~/.config/hypr/bindings.lua` already has a bind for `focused-omarchkeys`, it asks before
moving it (the old line is commented out and a backup is kept).

`omarchy plugin update` keeps it current. Plain `git clone` and `./install` (the same as
`setup`) works too.

### Change the key

```bash
focused-omarchkeys bind "SUPER + CTRL + SHIFT + K"
focused-omarchkeys unbind     # no key at all
```

`bind` warns if the key is already in use and asks before taking it. The key is kept in
`~/.local/state/omarchy/toggles/hypr/focused-omarchkeys.lua` (Omarchy loads it on reload), not
in your `bindings.lua`. `focused-omarchkeys-check` also warns if an Omarchy update starts
using your key.

### Uninstall

Run `uninstall` **before** `omarchy plugin remove`. Removing the plugin runs nothing, so the
key and the commands would be left pointing at a deleted folder.

```bash
focused-omarchkeys uninstall
omarchy plugin remove dimmitt.focused-omarchkeys
```

`uninstall` removes the key, the commands in `~/.local/bin`, dark mode switching and the
after-update check. Your cheat sheets in `~/.config/focused-omarchkeys/` stay.

## Your own cheat sheet

Make `~/.config/focused-omarchkeys/<window class>.txt` with one `KEYS → description` per line
(`#` lines are ignored). It always wins over what the app lists, and updates never touch that
folder. To find a window's class,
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

## 🌗 Bonus: dark mode / light mode for the app you're in

Off until you turn it on:

```bash
app-darkmode enable    # adds super shift d
app-darkmode disable   # takes it away again
```

Then `super shift d` flips the focused app between dark and light.

- **foot**: just that terminal window changes. (Windows started with `footclient` share
  one foot behind the scenes, so they all change together.)
- **Chromium and web apps**: Chromium follows the system's dark/light setting, so this
  changes it for the whole system, not one window.
- Other apps aren't covered yet.

While it's on, `super shift d` shows up in the foot and Chromium menus too.

## Troubleshooting

- **"No keybindings found for the app…"**: the app ships nothing it can read. The notification
  names the file to create, like `~/.config/focused-omarchkeys/<window class>.txt` (see
  [Your own cheat sheet](#your-own-cheat-sheet)). The same text is on your clipboard.
- **`setup` says a command is missing**: run `focused-omarchkeys-check --deps` to see which.
  Install what it names, for example `sudo pacman -S jq wl-clipboard libnotify zstd`, then run
  `focused-omarchkeys setup` again.
- **The key does nothing**: run `hyprctl configerrors`. If it lists
  `focused-omarchkeys.lua`, run `focused-omarchkeys bind` to write the key again. If another
  app took the key, pick a new one with `focused-omarchkeys bind "…"`.
- **Something broke after an Omarchy update**: run `focused-omarchkeys-check`. It tests each
  thing the menu relies on and shows what failed.

## More

- Where each app's keys are read from, apps with nothing to read, and the words used:
  [docs/where-keys-come-from.md](docs/where-keys-come-from.md).
- A printable cheat sheet of Omarchy's own keys (windows, workspaces, tmux, herdr, nvim,
  Chromium): [docs/omarchy-keybindings.md](docs/omarchy-keybindings.md).
- Not done yet: terminal apps that open in a window of their own (Superwhisper's settings,
  cliamp, disktree) show "not found".
