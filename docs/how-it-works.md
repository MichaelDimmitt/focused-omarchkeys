# How it works

Notes for changing the code: what each file does, how each app's keys are found, and what
was learned the hard way. The rules for working on this repo are in `CLAUDE.md`; what
users need is in the README.

## Layout

```
bin/focused-omarchkeys    bash: finds the focused app, picks one source, shows the menu (or --print); setup/uninstall/bind/unbind go to the next file
bin/focused-omarchkeys-setup  bash: setup, uninstall, bind, unbind (#2, #4); "conflicts" and "current-key" for the check
bin/qt-app-shortcuts   python: reads the shortcut list compiled into a Qt 6 binary; --sheet adds keys to sheet rows
bin/gtk-app-shortcuts  python: reads a GTK app's shortcuts window from its binary (Nautilus, Evince); --missing lists items with no key
bin/readme-shortcuts   python: reads "| Input | Action |" key tables under one heading of a README (omasnap)
bin/libreoffice-shortcuts  python: reads LibreOffice's key settings (*.xcd) and the user's registrymodifications.xcu
bin/focused-omarchkeys-demo  bash: opens every installed app this covers on one empty workspace; --close closes only those windows
bin/app-darkmode       bash: dark/light toggle for the focused app (foot, Chromium); off by default (#14)
bin/focused-omarchkeys-check  bash: checks everything we rely on still works; --report for after updates
test/smoke             bash: developer checks (bash -n, shellcheck) + focused-omarchkeys-check
docs/tech-stack.md     the stack, and whether each tool fits
docs/how-it-works.md   this file: how the code works
sheets/chromium.txt    hand-written cheat sheet (Chromium can't list its own shortcuts)
sheets/defaults/imv.txt  imv's built-in keys, in imv's config format (one-letter keys can't be read from the binary); read under the live config, never wins over it
sheets/defaults/nautilus.txt  keys Nautilus sets in its code (action-name key …, GTK syntax); used only for items with no key in the binary
manifest.json          Omarchy plugin manifest (id dimmitt.focused-omarchkeys, kind service)
Service.qml            empty on purpose: `omarchy plugin validate` needs one QML entry point that exists
install                old name: runs `focused-omarchkeys setup`
docs/where-keys-come-from.md  each app's key source, apps with nothing to read, words used (moved out of the README)
README.md              for users: what it does, install, cheat sheets (#7)
```

`focused-omarchkeys setup` (works from any folder: it finds the repo with `readlink -f`):
- links `focused-omarchkeys`, `qt-app-shortcuts`, `gtk-app-shortcuts`, `app-darkmode`,
  `focused-omarchkeys-check` from `bin/` into `~/.local/bin`
- makes `~/.config/focused-omarchkeys/`, a real folder for the user's own sheets. An older
  install's link to `sheets/` is turned into a folder, keeping any sheet git doesn't track.
- runs `focused-omarchkeys-check --deps` (only "Commands we call", so there's one list)
- runs `bind` with the key already in the bind file, else `SUPER + SHIFT + K`

`bind` writes `~/.local/state/omarchy/toggles/hypr/focused-omarchkeys.lua` (one `o.bind`
line); Omarchy loads every `.lua` there on reload. Order: tidy the key text (`super+alt+k` →
`SUPER + ALT + K`; only letters, digits and `_`, so nothing can break out of the Lua string),
check other binds on it, then offer to move a hand-written bind, then write and reload.
- Clash check: `hyprctl binds -j`, same `modmask` and `key`, any bind not described
  `App keybindings`. Modifier bits are Hyprland's fixed ones (SHIFT 1, CTRL 4, ALT 8,
  SUPER 64). Asks before taking a used key; `--force` or no terminal answer skips the ask
  (no terminal = no). Without Hyprland running it can't check, and says so.
- Hand-written bind: a non-comment line in `~/.config/hypr/*.lua` containing
  `focused-omarchkeys`. Only on a typed `y` is it commented out (backup `<file>.bak.<time>`);
  otherwise nothing is written, so there's never two binds.
- If `hyprctl configerrors` isn't empty after the reload, the old file is put back.

`unbind` deletes the file. `uninstall` runs `unbind`, `app-darkmode disable` and
`focused-omarchkeys-check --on-update disable` (each only if it's on), and removes the
`~/.local/bin` links that point into this repo. The sheets folder stays. `omarchy plugin
remove` runs no hooks, so `uninstall` has to come first.

`app-darkmode enable` writes its `SUPER + SHIFT + D` bind the same way, to
`~/.local/state/omarchy/toggles/hypr/app-darkmode.lua`; `disable` deletes it. While enabled,
`focused-omarchkeys` adds that bind to the foot and Chromium lists.

## How the lookup works today

1. `hyprctl activewindow -j` gives the class and PID. `--class X` overrides the class and uses the
   first open window of that class for the PID.
2. One source is used, first match wins, never merged:
   1. `<class>.txt`: the user's in `~/.config/focused-omarchkeys/` (`FOCUSED_OMARCHKEYS_DIR`
      overrides), else the repo's `sheets/`. Always wins, so it can override a live source.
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
      - `omasnap` (#24): `readme-shortcuts /usr/share/doc/omasnap/README.md Controls`.
        The binary is Qt Widgets (no QML); its strings are tooltip fragments, not a list.
        Only backticked keys count, one row per key: cells split on `, ` and ` · ` into
        inputs, each input on ` / ` into keys that share the words after the last one
        (`` `X` / `Super+W` while focused``). `` `Shift`+wheel `` → `SHIFT + SCROLL`;
        `` `1`–`8` `` → `1–8`; text in brackets in the cell is dropped. Description: up to
        the first `;` or `. ` outside brackets (author's choice), then `(<### heading>,
        <words>)`. All rows 🚫.
      - `libreoffice-*` (#24): `libreoffice-shortcuts <writer|calc|…>`. Every LibreOffice
        app is `soffice.bin`; the registry folder is found next to it
        (`<prefix>/program/soffice.bin` → `<prefix>/share/registry`). Keys:
        `Accelerators/{Primary,Secondary}Keys/{Global,Modules/<module>}` in `main.xcd`,
        node names like `PAGEDOWN_SHIFT_MOD1` (MOD1 Ctrl, MOD2 Alt, shown CTRL, ALT, SHIFT
        as LibreOffice's help writes them). Global first, then the module's; a module key
        replaces the global one, an empty command removes it. The class → module table
        (`writer` → `com.sun.star.text.TextDocument`) is LibreOffice's fixed naming, not
        keys. Labels: the module's command set from `Setup/Factories/<module>/
        ooSetupFactoryCommandConfigRef` (`WriterCommands`), then `GenericCommands`, then any;
        `~` and a trailing `...` removed. A command with arguments
        (`.uno:StyleApply?Style:string=Heading 1&…`) uses the full command's label if there
        is one, else the plain command's plus its first argument in brackets. Other schemes
        (`vnd.sun.star.findbar:FocusToFindbar`) without a label: the name split into words.
        The user's `~/.config/libreoffice/4/user/registrymodifications.xcu` `<item
        oor:path="/org.openoffice.Office.Accelerators/…">` nodes go on top (`oor:op="remove"`
        removes). All rows 🚫. The menu title is the `.desktop` `Name=`.
      - Anything else: `/proc/<pid>/exe` (or `command -v <class>`) → `qt-app-shortcuts`.
        It reads the list from the app's own shortcuts window (omawrite `{ key, desc }`,
        Omacut `{ keys, action }`, Hype/Monologue/signed nested `[["Ctrl+N", "New"], …]`).
        A row's key runs only if the app declares it in a `Shortcut { sequence(s): … }`
        (`StandardKey.Open` etc. mapped to Linux keys). A leftover is named after a
        tooltip `qsTr("Help") + (helpShortcut.nativeText …)` when its `Shortcut` has
        `id: helpShortcut` (Moonlight), else after `onActivated`. Shorthand like `Ctrl+Up / Down` or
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
   3. Inside foot (#6, `foot`, `footclient`, `org.omarchy.agent`, after foot's rows are found):
      `inside_apps` follows what runs on the terminal. Start at foot's child (the shell), take
      its terminal's foreground process (`tpgid`, field 8 of `/proc/<pid>/stat`), and look at
      its name:
      - `tmux: client`: the panes belong to the tmux *server*, which isn't under foot. So ask
        tmux which pane this client shows: `tmux [-L|-S from the client's args] display -p -c
        <client's tty> '#{pane_pid}'`, then that pane's foreground process.
      - `herdr`: `herdr [--session X] pane process-info --current` →
        `foreground_process_group_id`. (Its server can be under the client or not.)
      - `nvim`: stop.
      - Anything else (a shell): its child in the same process group, if any, else stop.
        `foot -e bash -c "tmux attach || tmux new"` keeps bash in front (no job control),
        with tmux under it in bash's group. A background job of an interactive shell has a
        group of its own, so it's skipped.
      Up to 6 layers. Rows: `<program>.txt` sheet, else tmux/herdr from Omarchy's
      `omarchy-menu-*-keybindings --print`, nvim from `nvim_bindings`. Innermost first; each
      outer layer's rows get ` (<name>)` added; the title becomes `nvim in tmux in foot`.
      Nothing inside → foot's rows unchanged. `--pid` sets the terminal's PID (the check uses
      a `script` pretend terminal running a tmux client of its own, so no window opens).
      - nvim: every nvim listens on `$XDG_RUNTIME_DIR/nvim.<pid>.0`; the window's nvim may be a
        UI whose `--embed` child holds the socket, so its children are tried too. `nvim --clean
        -n -i NONE --server <sock> --remote-expr "luaeval('(function() … end)()')"` (luaeval
        takes an expression, hence the function) returns `mode<TAB>lhs<TAB>text` lines:
        modes n, x, o, i, c, t; buffer-local maps first (they win), `<Plug>`/`<SNR>` left out,
        `keytrans(lhsraw)` for the keys. Timeout 3 s. Keys: `<C-W>` → `CTRL + W` (nvim can't
        tell `<C-W>` from `<C-w>`), `<Space>ff` → `SPACE F F`, `K` → `SHIFT + K`, `<PageUp>`
        → `PAGE UP`. All rows 🚫.
   4. Nothing found: a notification, and the same text copied to the clipboard with `wl-copy`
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

- **Omarchy's menu can't wrap a row or show it in full on hover**, so the width is set from
  the longest row (`docs/where-keys-come-from.md`, "Menu width").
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
  - `omarchy plugin add <git-url>` clones the default branch into
    `~/.config/omarchy/plugins/<id>/`, needs `manifest.json` at the repo root (read `.id`), and
    runs **no install step**. `update` fast-forwards to the default branch, so it overwrites
    the plugin folder: users' sheets live outside it.
  - `validate` needs a non-empty `kinds`, an `entryPoints` entry per kind, and that file must
    exist. A bash-only plugin fails, hence the empty `Service.qml` (kind `service`).
  - Manifest `kinds`: `bar`, `bar-widget`, `menu`, `overlay`, `panel`, `service`. Manifests can't
    declare Hyprland keybindings or put commands on PATH, hence `setup` (#2).
  - Example manifests: `/usr/share/omarchy/shell/plugins/*/manifest.json`. Check with
    `omarchy plugin validate <folder>`.
  - QML plugins must follow the plugin safety rules (`Text.PlainText` for dynamic text),
    `Style.duration()` for motion, and `i18n/` catalogs (#9).
- **Hyprland config is Lua.** Binds: `o.bind(keys, description, command | {menu=…} | {panel=…})`,
  `o.rebind`, `hl.unbind`. After any change run `hyprctl reload && hyprctl configerrors`.
  To fire a command through Hyprland from a shell:
  `hyprctl dispatch 'hl.dsp.exec_cmd("~/.local/bin/focused-omarchkeys")'`. The old
  `hyprctl dispatch exec …` form errors.
- **`SUPER + SHIFT + K` is free** on stock Omarchy 4.5: not in
  `/usr/share/omarchy/default/hypr/bindings/*.lua`. List all bindings with
  `omarchy menu keybindings --print`. `SUPER + ALT + K` (tmux) and `SUPER + CTRL + K` (herdr)
  are taken, so examples use `SUPER + CTRL + SHIFT + K`.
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

- **Not found, on purpose (#24 group 4):** LocalSend (Flutter: nothing readable), Aether
  (GTK 3 + WebKit, a web page), gliff (GTK 4, no shortcuts window; its README has one key in
  prose), Pinta (#34), Obsidian (#35). Moonlight's in-stream keys appear only in help
  sentences. Superwhisper's settings window (`com.superwhisper.settings`) is foot running a
  TUI under its own class; with cliamp and disktree it's #45 (inside-foot
  detection only runs for foot's own classes).
- **Obsidian updates itself** into `~/.config/obsidian/obsidian-<version>.asar` on first
  launch and runs that, not `/usr/lib/obsidian/obsidian.asar` (seen once: after that update
  it exited without a window).
- **Opening LibreOffice once creates `~/.config/libreoffice/`**, and its first window comes
  with a `soffice`-class "Welcome"/"Tip of the Day" dialog.
- **Opening a window on another workspace:** `hl.dsp.exec_cmd("cmd", { workspace = "N
  silent" })`. Apps that join a running process (Chromium, Nautilus) ignore it, so the demo
  moves them: `hl.dsp.window.move({ workspace = "N", follow = false, window =
  "address:0x…" })`. Close one window: `hl.dsp.window.close({ window = "address:0x…" })`.
  Hype and signed need `hype open` / `signed open` to open a window.

## Testing

`test/smoke` runs everything below that's safe to automate. `focused-omarchkeys-check
--on-update enable` (off by default) runs the user-facing checks after `omarchy update` via
`~/.config/omarchy/hooks/post-update.d/`. It prints nothing when all pass. On a failure it writes
`/tmp/focused-omarchkeys-report.md` (tmpfs, one file, deleted on the next passing run) and prints
one line saying the user can have their agent send it as an issue, or ignore it. The plugin
itself never calls an AI or sends anything, and the report never includes config contents.

```bash
test/smoke
bash -n bin/focused-omarchkeys
d=$(mktemp -d); env -u HYPRLAND_INSTANCE_SIGNATURE HOME=$d ./install </dev/null  # setup in a scratch HOME, no reload
focused-omarchkeys -p --class foot                          # foot live source
focused-omarchkeys -p --class omawrite                      # Qt binary reader (23 shortcuts)
focused-omarchkeys -p --class chrome-chatgpt.com__-Default  # web app → chromium.txt
focused-omarchkeys -p --class org.omarchy.agent             # → foot
focused-omarchkeys -p --class mpv                           # mpv defaults + your input.conf (187 rows)
focused-omarchkeys -p --class imv                           # imv built-ins + ~/.config/imv/config (35 rows)
focused-omarchkeys -p --class org.gnome.Nautilus              # Files: shortcuts window + sheets/defaults/nautilus.txt (62 rows)
focused-omarchkeys -p --class org.gnome.Evince                # Document Viewer: shortcuts window + key table (76 rows)
focused-omarchkeys -p --class com.moonlight_stream.Moonlight  # tooltip names (2 rows)
focused-omarchkeys -p --class omasnap                         # README tables (70 rows)
focused-omarchkeys -p --class libreoffice-writer              # LibreOffice settings (178 rows; calc 155)
focused-omarchkeys -p --class foot --pid <foot pid>           # nvim in tmux in foot: nvim's rows, then (tmux), then (foot)
bin/focused-omarchkeys-demo; bin/focused-omarchkeys-demo --close # every app on one workspace, with row counts
printf 'CTRL + Q → test\n' > sheets/foot.txt && focused-omarchkeys -p --class foot; rm sheets/foot.txt  # sheet wins
hyprctl dispatch 'hl.dsp.exec_cmd("~/.local/bin/focused-omarchkeys")'; sleep 1.5; pgrep -af omarchy-menu-select; omarchy menu close
```
