# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

throne is a single-file X11 window rule daemon (`throne.py`). It polls for new windows and applies
wmctrl/xdotool/xprop actions (always-on-top, sticky, geometry, opacity, workspace, etc.) based on
rules matched against window class, title, or executable name. Config lives at
`~/.config/throne/rules.toml` and is hot-reloaded — no restart needed after editing.

## Commands

```bash
make deps      # uv add python-xlib tomli; apt install wmctrl xdotool x11-utils
make run       # python3 throne.py — run in foreground for debugging
make install   # copies throne.py -> ~/.local/bin/throne, seeds ~/.config/throne/rules.toml
make enable    # install + register/start the systemd --user service
make disable   # stop and remove the systemd service
make uninstall # disable + remove ~/.local/bin/throne
make reload    # systemctl --user restart throne.service
```

There is no test suite, linter, or build step — this is a single dependency-light script.

To identify a window's class/title/pid for writing a rule: `xprop WM_CLASS`, `xwininfo`, or
`xprop -id <id> WM_CLASS _NET_WM_NAME _NET_WM_PID` (see README.md).

## Architecture

Everything is in `throne.py`, structured in three layers:

1. **Rule compilation** (`compile_rules`, `load_config`) — runs once at load and again on every
   config file change. Lowercases match patterns and pre-parses parametrized actions
   (`opacity=`, `workspace=`, `geometry=`) into `(action, param)` tuples. State-changing actions
   (`always_on_top`, `sticky`, `maximize`, etc., listed in `_STATE_ACTIONS`) are batched into a
   single `wmctrl -b` call per rule rather than issued individually.

2. **Window discovery loop** (`main`) — polls `_NET_CLIENT_LIST` on the root window every 0.5s
   (no X11 event subscription) and diffs against a `seen` set of window IDs to detect newly
   opened windows. New windows are pushed onto a `queue.Queue` and processed by a single worker
   thread — python-xlib is not thread-safe, so all X11 property reads happen on that one thread.
   A separate daemon thread (`watch_config`) polls the config file's mtime every 2s and hot-swaps
   the `rules` list in place.

3. **Matching and action application** (`handle_window`, `matches`, `apply_actions`) — for each
   newly seen window, fields are fetched lazily: title is only read if some rule matches on
   `title`, and PID/executable are only resolved (via `_NET_WM_PID` and `/proc/<pid>/exe`) if some
   rule matches on `executable`. All matching rules apply (not just the first match). Actions are
   applied by shelling out to `wmctrl`/`xdotool`/`xprop` (`_run`), with a fixed `APPLY_DELAY` of
   0.15s before inspecting a window to let the WM finish decorating it.

Rules are declarative TOML (`rules.example.toml` is the canonical reference for available
`match.*` fields and `actions` values — keep it in sync with `_STATE_ACTIONS` and the action
parsing in `compile_rules` if you add new action types).

`~/.local/bin/throne` should be a symlink to this repo's `throne.py` (not a copy) so edits here
take effect immediately without re-running `make install`.
