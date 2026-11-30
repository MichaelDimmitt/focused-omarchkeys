# CLAUDE.md — focused-omarchkeys

`super shift k` opens a searchable Omarchy menu listing the keybindings of the app in the focused
window. The goal is to publish it as an **Omarchy plugin**.

This repo is **public**. Never commit secrets, the author's email, or personal config contents.

How the code works (files, how each app's keys are found, test commands) is in
`docs/how-it-works.md`. Read it when you change that code. What users need is in the README.

## How the author works

- Proposes → reviews → approves. Draft designs, issue lists and plugin decisions as bullets for
  review **before** building anything large or creating anything on GitHub.
- **Work on a branch and open a pull request. Don't commit to `main` and don't merge** unless the
  author says to merge that PR. Every push to `main` reaches users on `omarchy plugin update`.
- No `Co-Authored-By` or other attribution lines in commits or PR bodies.
- An issue isn't done until everything on it is resolved, comments included. Anything found or
  put off becomes its own issue (drafted for approval first) and is linked back.
- Plain, short explanations; explain terms in plain words. Say what was tested and what wasn't.
  Never write that the author tested something unless they said so.
- Behaviour details go in the README. Keep this file to rules, a line each.

## Where keys come from

- Read an app's keys from what the app itself installs (its config, its docs file, the text in
  its program) whenever possible, each time it runs.
- If the app ships nothing readable, a hand-written `.txt` file is fine. Never put an app's list
  of keys in code. Fixed key-name tables (like Qt's `StandardKey` names) are fine.
- `sheets/<class>.txt` always wins. `sheets/defaults/<program>.txt` sits under the live source
  and never wins over it, so app defaults go there.

## Warnings

- Never edit `/usr/share/omarchy/` (package-owned). Reading it is fine.
- Testing the "not found" path overwrites the user's clipboard. Ask first.
- Close only windows you opened. Never `pkill -f` (it matched the agent's own shell once).
- Test picking rows with the real keyboard, not `wtype` (it breaks Hyprland's key lookups).
- Run Python with `-I` when it reads a program file.
- After any Hyprland config change: `hyprctl reload && hyprctl configerrors`.

## What's next

- **#24** every app on an Omarchy system, one app group at a time (design → approval → PR),
  keeping its checklist comment current. Rows from new sources are 🚫; running them is #25.
- Then **#1** plugin packaging: bring the options to the author, don't pick alone. Read
  Discussions #11, #12 and #15 first (#15: `app-darkmode` is a revert candidate if it blocks).
- Then **#7** README (#2 setup and #4 bind: PR #41). #3 sync was closed: keys are read live. **#8** CI deferred to the end, maybe never.
  **#5**, **#6**, **#9** are independent.

## Checks

Run `test/smoke` before every PR. Each new source or feature adds its own check to
`bin/focused-omarchkeys-check`, skipped when the app isn't installed, and it must fail on the old
code.
