# CLAUDE.md — omarchy-app-keybindings

`super shift k` opens a searchable Omarchy menu listing the keybindings of the app in the focused
window. The goal is to publish it as an **Omarchy plugin**. The work is planned as GitHub issues
#1–#9 on this repo. Start with the handoff section below.

This repo is **public**. Never commit secrets, the user's email, or personal config contents.

## Handoff (2026-11-29)

### Where things stand
- Working prototype, used daily on the author's machine (Omarchy 4.5, Hyprland, foot, Chromium).
- Moved here from the author's notes repo (`MichaelDimmitt/omarchy`, folder `app-keybindings/`,
  history kept with `git subtree split`). That repo now only links here.
- No plugin packaging exists yet: no `manifest.json`, no `setup`/`sync`/`bind` commands.
### Issues, and a suggested order
0. **Discussion #11 Current keybinding path, and proposed alternative. Read first.** Was issue
   #10 (converted 2026-11-29; originally MichaelDimmitt/omarchy#1). It documents how the lookup
   works today, proposes making live sources the single source of truth (snapshot them,
   regenerate docs), and its comment ranks the keybinding sources and explains why the script
   checks cheat sheets first. #3 and #6 build on it. It's a design conversation, not a task:
   decisions from it go into #3/#6.
   **Discussion #12** records the direction: plugin now, proposing it to Omarchy is a long-term
   idea only. Keep bash + `omarchy-menu-select`; do a small #1, then #5/#6 before polish.
   **Discussion #15**: `app-darkmode` (#14) is outside the original intent. Kept by the author's
   choice, but it's a revert candidate if it holds up a merge (#1, #12). The revert steps are there.
1. **#24 Every app on an Omarchy system** (show-only; running new rows is #25). The author
   made this the next task, ahead of #1. Done one app group at a time, each its own design →
   approval → PR, with #24's checklist updated as each lands. Groups, in order: (1) Omarchy's
   Qt apps' `?` lists (Hype, Monologue, Omacut, signed, omacalc); (2) mpv and imv config
   files; (3) GTK shortcuts windows in the binary (Nautilus, Evince; `gresource` isn't
   installed, but the `.ui` XML is readable with `strings`); (4) the rest, checked one by
   one, else a plain "not found".
2. **#1 Package as an Omarchy plugin.** Next after #24: it decides the architecture (keep bash +
   `omarchy-menu-select`, or rebuild the UI as a QML `panel`) and everything else builds on it.
   Bring the options to the author before building; don't pick alone.
3. **#2 Setup + dependency check + uninstall** and **#4 Change the keybinding + conflict check**.
   `setup` calls `bind`, so do #4's `bind` with or before #2.
4. **#3 sync** (scan and refresh). Note its design point: scanned results go in a separate
   folder from hand-written sheets, or the saved copies would hide later app changes.
5. **#7 User-ready README**, once the commands exist.
6. **#8 Tests and CI** alongside any of the above.
   **#20** (closed): `app-keybindings-check` and `test/smoke`. Each feature adds its own check;
   the follow-ups are comments on #2, #5, #6, #8, #9, #17.
7. **#5 other terminals/browsers**, **#6 tmux/herdr/nvim inside a terminal**, **#9 translations**
   are independent.

### How the author works
- Proposes → reviews → approves. Draft issue lists, designs and plugin decisions as bullets for
  review **before** creating anything on GitHub or making a large change. Creating GitHub issues
  without explicit approval was blocked once.
- Wants things version controlled and pushed. **Work on a branch and open a pull request; don't
  commit to `main` and don't merge.** The author reviews and merges. Every push to `main` reaches
  users on `omarchy plugin update`, which pulls the default branch with no tags.
- An issue isn't done until everything on it is resolved, comments included. Anything found or
  put off along the way becomes its own issue (drafted for approval first) and is linked back.
- Prefers plain, short explanations; say what was tested and what wasn't.

## Layout

```
bin/app-keybindings    bash: finds the focused app, picks one source, shows the menu (or --print)
bin/qt-app-shortcuts   python: reads the shortcut list compiled into a Qt 6 binary; --sheet adds keys to sheet rows
bin/gtk-app-shortcuts  python: reads a GTK app's shortcuts window from its binary (Nautilus, Evince); --missing lists items with no key
bin/app-darkmode       bash: dark/light toggle for the focused app (foot, Chromium); off by default (#14)
bin/app-keybindings-check  bash: checks everything we rely on still works; --report for after updates
test/smoke             bash: developer checks (bash -n, shellcheck) + app-keybindings-check
docs/tech-stack.md     the stack, and whether each tool fits
sheets/chromium.txt    hand-written cheat sheet (Chromium can't list its own shortcuts)
sheets/defaults/imv.txt  imv's built-in keys, in imv's config format (one-letter keys can't be read from the binary); read under the live config, never wins over it
sheets/defaults/nautilus.txt  keys Nautilus sets in its code (action-name key …, GTK syntax); used only for items with no key in the binary
install                symlinks into place; to be replaced by `setup` (#2)
README.md              current README, not yet user-ready (#7)
```

`install` creates:
- `~/.local/bin/app-keybindings` → `bin/app-keybindings`
- `~/.local/bin/qt-app-shortcuts` → `bin/qt-app-shortcuts`
- `~/.local/bin/app-darkmode` → `bin/app-darkmode`
- `~/.local/bin/app-keybindings-check` → `bin/app-keybindings-check`
- `~/.config/app-keybindings` → `sheets/` (so sheets a user adds land in this repo)

`app-darkmode enable` writes its `SUPER + SHIFT + D` bind to
`~/.local/state/omarchy/toggles/hypr/app-darkmode.lua` (Omarchy loads every `.lua` there on
reload); `disable` deletes it. `bindings.lua` is never touched. While enabled, `app-keybindings`
adds that bind to the foot and Chromium lists.

`app-keybindings`' own keybinding is one line the author added by hand to `~/.config/hypr/bindings.lua`:
`o.bind("SUPER + SHIFT + K", "App keybindings", "~/.local/bin/app-keybindings")`

## How the lookup works today

1. `hyprctl activewindow -j` gives the class and PID. `--class X` overrides the class and uses the
   first open window of that class for the PID.
2. One source is used, first match wins, never merged:
   1. `~/.config/app-keybindings/<class>.txt`. Always wins, so it can override a live source.
   2. Live source by class:
      - `foot`, `footclient`, `org.omarchy.agent` (that one is foot running Claude Code):
        `/etc/xdg/foot/foot.ini` defaults (documented there as `# name=keys` comments) with
        `~/.config/foot/foot.ini` on top. Sections: key-bindings, search-bindings, url-bindings.
      - `chromium`, `Chromium`, `chrome-*` (Omarchy web apps): `sheets/chromium.txt`.
      - `mpv` (#24): `/usr/share/doc/mpv/input.conf` (a copy of the list baked into mpv:
        lines after `#default-bindings start` that start with `#` and no space,
        `#KEY command # description`; no description → the command) with
        `${XDG_CONFIG_HOME:-~/.config}/mpv/input.conf` on top. Same key (compared as
        display text) replaces the default; `ignore` removes it. `{encode}`-style mode rows
        are skipped. `Q` is shown `SHIFT + Q`, `g-m` is `G M`, mouse names become
        `LEFT CLICK`, `SCROLL UP`, etc. All rows 🚫 (running them is #25).
      - `imv` (#24): `sheets/defaults/imv.txt`, in imv's config format (imv 5.0.1's compiled-in binds; the man
        page's list is out of date: the binary has `[`/`]` and no `Ctrl+r`), then the
        `[binds]` of the first config imv finds (`$imv_config`, `~/.config/imv/config`,
        `~/.imv_config`, `~/.imv/config`, `/usr/local/etc/imv_config`, `/etc/imv_config`).
        A `#` line right above a bind describes it. `suppress_default_binds = true` → only
        the config's binds. `gg` → `G G` (author's choice: vim's style, in our capitals),
        `<bracketleft>` → `[`. All rows 🚫.
      - Anything else: `/proc/<pid>/exe` (or `command -v <class>`) → `qt-app-shortcuts`.
        It reads the list from the app's own shortcuts window (omawrite `{ key, desc }`,
        Omacut `{ keys, action }`, Hype/Monologue/signed nested `[["Ctrl+N", "New"], …]`).
        A row's key runs only if the app declares it in a `Shortcut { sequence(s): … }`
        (`StandardKey.Open` etc. mapped to Linux keys). Shorthand like `Ctrl+Up / Down` or
        `Alt ← / →` carries the modifier when the app declares that combination. Declared
        shortcuts the list leaves out are added after it, named from `onActivated`
        (`backend.redo()` → "Redo"); omacalc has no list, so all of its rows are. omawrite's
        `{ key, desc }` path is unchanged and adds no leftovers.
        If no open window (`--class`) and `command -v` finds nothing, the program comes
        from `Exec=` in `<class>.desktop` (GTK apps name the file after their class).
      - Same program, if the Qt reader finds nothing (#24): `gtk-app-shortcuts`. It reads
        the shortcuts window's GtkBuilder XML from the binary: `GtkShortcutsShortcut`
        (GTK 3's window, Evince) or `AdwShortcutsItem` (libadwaita's dialog, Nautilus).
        `accelerator` can hold several keys separated by spaces → one row per key.
        Right-to-left duplicates (`direction` 2/rtl) are dropped. Items with only
        `action-name`: the key comes from a `{ "win.open", "<Ctrl>O", NULL, … }` string
        table in the binary, found by following its pointers (Evince), else from
        `sheets/defaults/<program>.txt` (Nautilus). Not found → left out (Evince's
        `win.show-help-overlay`: GTK sets its key itself). `GtkShortcutsGroup` titles go in
        brackets after the description (author's choice; libadwaita titles are dropped,
        Nautilus names only the first section of a group). Touchpad gestures show as
        `TOUCHPAD PINCH` etc. Keys: `<Primary>` is CTRL, modifier order kept, a letter is
        lowercased first (GTK's `<Ctrl>O` is Ctrl+o), then `press_text … keysym`. The menu
        title is `Name=` from the `.desktop` file ("Files", "Document Viewer"). All rows 🚫.
   3. Nothing found: a notification, and the same text copied to the clipboard with `wl-copy`
      (notifications can't be copied from).
3. Records are `KEYS → description<TAB>kind<TAB>arg`. Only field 1 goes to
   `omarchy-menu-select`, and the picked line is matched back with `awk '$1 == selection'`,
   the same way Omarchy's `omarchy-menu-keybindings` does it. `--print` prints field 1 only.
4. Picking a row runs it (#17: foot, Qt apps, Chromium and every sheet):
   - `keys`: arg is foot's raw key names, the row's own key first, then the action's other
     keys. Each is sent with `hl.dsp.send_key_state` (down, 0.05s, up) to the window
     address saved at startup. The first one Hyprland finds is used, so `CTRL + PLUS` runs
     as `Control+equal`. Qt rows: `qt-app-shortcuts` turns Qt keys (`Ctrl+Shift+Z`) into the
     same form (`Control+Shift+z`). Sheets (chromium.txt and the user's own):
     `qt-app-shortcuts --sheet` turns the display text (`CTRL + SHIFT + PAGE DOWN`) into Qt
     names and uses the same map and rules, and prints each line unchanged. `plus` always
     gets an `equal` fallback. If Python fails, sheet rows are still shown, as 🚫.
   - `darkmode`: the `SUPER + SHIFT + D` row runs `app-darkmode` (it's a Hyprland bind).
   - No kind: shown only. The menu adds ` 🚫` to the row (at the end, so the wide emoji
     doesn't shift the `→` column) and the title becomes
     `<app> keybindings (🚫 shows only, can't run)`. That's foot's search/URL-mode rows,
     and Qt rows with only mouse (`SCROLL`), SUPER, or bare keys (no CTRL
     or ALT, not an F-key: `ENTER`, `ESCAPE` only make sense inside a mode like Find).
     Sheet rows use the same rule, but Shift alone counts (Chromium's `SHIFT + ESC` works
     anywhere). Sheet rows with an unknown key name, a range (`CTRL + 1..8`), or a
     description starting with `(taken by` also get 🚫.

## Things learned the hard way

- **Omarchy's menu can't wrap a row or show it in full on hover.** Every row is cut off
  with "…" at the card's width (`Menu.qml`, `elide: Text.ElideRight`); hover only moves the
  highlight. So `app-keybindings` sets `--width` from the longest row: about 10 menu units a
  character plus 80 (the units grow with the font, like the text), at least 800, at most 1400
  (mpv, the widest today, needs 1350) and 90% of the screen's logical width. Checked on a
  1800-wide screen: a 124-character row fits at 1320.
- **Qt 6 apps store QML zstd-compressed, not zlib.** Search the binary for the zstd magic
  `28 b5 2f fd` and decompress. Omarchy's own Qt apps each have a shortcuts window,
  each written differently: omawrite `{ key: "Ctrl+S", desc: "Save" }` (`ShortcutsDialog.qml`,
  `Ctrl+/` or `F1`); Omacut `{ keys: "Ctrl S", action: … }`; Hype, Monologue, signed nested
  string lists (signed has two pairs per row). All open with `?`. Their key text is display
  text (`Arrows`, `← →`, `0–9`, `Ctrl+= / − / 0`). Bare `Shortcut { sequence(s): … }` has
  no descriptions, but `onActivated` names what it runs. Split keys with `\+(?=.)` so `Ctrl++`
  works.
- **Python:** the machine has 3.14 with `compression.zstd`; the script falls back to the `zstd`
  command. Run Python with `-I` when reading untrusted binaries.
- **Omarchy plugins** (see the `omarchy` skill, its `plugins.md`, and
  `/usr/share/omarchy/shell/plugins/README.md`; the `docs/omarchy-shell.md` that README links to is
  missing on this install):
  - `omarchy plugin add <git-url>` clones into `~/.config/omarchy/plugins/<id>/`, needs
    `manifest.json` at the repo root (read `.id`), and runs **no install step**.
  - Manifest `kinds`: `bar`, `bar-widget`, `menu`, `overlay`, `panel`, `service`. Manifests can't
    declare Hyprland keybindings or put commands on PATH, hence `setup` (#2).
  - Example manifests: `/usr/share/omarchy/shell/plugins/*/manifest.json`. Check with
    `omarchy plugin validate <folder>`.
  - QML plugins must follow the plugin safety rules (`Text.PlainText` for dynamic text),
    `Style.duration()` for motion, and `i18n/` catalogs (#9).
- **Never edit `/usr/share/omarchy/`** (package-owned). Reading it is fine.
- **Hyprland config is Lua.** Binds: `o.bind(keys, description, command | {menu=…} | {panel=…})`,
  `o.rebind`, `hl.unbind`. After any change run `hyprctl reload && hyprctl configerrors`.
  To fire a command through Hyprland from a shell:
  `hyprctl dispatch 'hl.dsp.exec_cmd("~/.local/bin/app-keybindings")'`. The old
  `hyprctl dispatch exec …` form errors.
- **`SUPER + SHIFT + K` is free** on stock Omarchy 4.5: not in
  `/usr/share/omarchy/default/hypr/bindings/*.lua`. List all bindings with
  `omarchy menu keybindings --print`.
- **Omarchy's `super k` menu writes `SUPER SHIFT + D`** (no `+` between modifiers, fixed order
  SUPER SHIFT CTRL ALT, plus key renames). Undocumented; the rules are in
  `/usr/share/omarchy/bin/omarchy-menu-keybindings`. We keep `SUPER + SHIFT + D` on purpose:
  one `+` between every key is one simple rule, with no special cases. Capitals and spelled-out
  key names (`ESCAPE`, `MINUS`) still match Omarchy. We also keep each app's modifier order.
  Discussion #16 has the full list and the option to match Omarchy later.
- **`send_key_state` seems to look key names up in the keymap of the last keyboard used.** After
  `wtype`, that's wtype's tiny keymap, and keys it didn't type (`0`, `equal`) fail with
  `key not found`. Test picking rows with the real keyboard, not `wtype`. Keys that need
  Shift to type (`plus`) are never found.
- **imv's built-in binds can't all be read from the binary.** `/usr/bin/imv` is a shell
  script that runs `imv-wayland` or `imv-x11`. Its `<...>` keys are plain text there (the
  check compares them, in order, with `sheets/defaults/imv.txt`), but one-letter keys are too short to
  find, and `/etc/imv_config` is a sample that suppresses the defaults, not the defaults.
- **GTK keys set in C can't be read the same way in every app.** Evince keeps them in a
  static array of string pointers: this binary uses RELR relocations, so each pointer's
  address is written in the file itself (with RELA it's in `.rela.dyn`; the reader handles
  both). Reading plain strings instead loses one-letter keys (`f`, `w`): the linker stores
  short strings inside longer ones. Nautilus calls `gtk_application_set_accels_for_action`
  once per action, so its keys are only in the machine code (found once with `objdump -d`
  to write `sheets/defaults/nautilus.txt`; not something to do at run time). libadwaita
  sets `app.shortcuts` to `<Control>question` itself.
- **Opening a Nautilus window joins the user's running Nautilus process** (it runs as a
  `--gapplication-service`), so it can't be closed by PID. Focus it, check
  `hyprctl activewindow -j` shows your window's title, then `hyprctl dispatch 'hl.dsp.window.close()'`.
- **Testing the missing-sheet path overwrites the user's clipboard.** Don't run it without asking.

## Testing

`test/smoke` runs everything below that's safe to automate. `app-keybindings-check
--on-update enable` (off by default) runs the user-facing checks after `omarchy update` via
`~/.config/omarchy/hooks/post-update.d/`. It prints nothing when all pass. On a failure it writes
`/tmp/app-keybindings-report.md` (tmpfs, one file, deleted on the next passing run) and prints
one line saying the user can have their agent send it as an issue, or ignore it. The plugin
itself never calls an AI or sends anything, and the report never includes config contents.

```bash
test/smoke
bash -n bin/app-keybindings
app-keybindings -p --class foot                          # foot live source
app-keybindings -p --class omawrite                      # Qt binary reader (23 shortcuts)
app-keybindings -p --class chrome-chatgpt.com__-Default  # web app → chromium.txt
app-keybindings -p --class org.omarchy.agent             # → foot
app-keybindings -p --class mpv                           # mpv defaults + your input.conf (187 rows)
app-keybindings -p --class imv                           # imv built-ins + ~/.config/imv/config (35 rows)
app-keybindings -p --class org.gnome.Nautilus              # Files: shortcuts window + sheets/defaults/nautilus.txt (62 rows)
app-keybindings -p --class org.gnome.Evince                # Document Viewer: shortcuts window + key table (76 rows)
printf 'CTRL + Q → test\n' > sheets/foot.txt && app-keybindings -p --class foot; rm sheets/foot.txt  # sheet wins
hyprctl dispatch 'hl.dsp.exec_cmd("~/.local/bin/app-keybindings")'; sleep 1.5; pgrep -af omarchy-menu-select; omarchy menu close
```
