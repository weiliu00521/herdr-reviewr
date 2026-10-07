# Restore reviewr panes after a herdr restart

Status: Implemented
Date: 2026-09-08

## Problem

Restart herdr and the reviewr pane comes back as a bare shell. The tab, the split and the cwd are
all right; only the program is gone. Reopening it is a manual toggle in every workspace, every
restart.

herdr saves enough to fix it and does not use it. `session.json` holds the pane's `cwd`, `label`
and `launch_argv`, but restore respawns every pane as a plain login shell and only re-drives agent
panes — `launch_argv` is never replayed (verified on 0.8.0: `pane.spawned` for every pane,
`agent changed` only for the Claude panes, no `plugin.pane.open`). No event fires either: the
auto-open hooks are `worktree.created` / `worktree.opened`, and a restore emits neither. There is
no `session.*` restore event to hook. 0.9.0 does not fix it.

## Proposal

Wire `[[startup]]`, which herdr runs once per server start, **after** session restore, to a new
`pane.sh restore`.

Identify a dropped pane by its `label`. The binary stamps `reviewr` at startup and clears it on a
normal exit; a killed server never clears it, and herdr persists it. So a labeled pane running a
bare shell is exactly a reviewr pane that lost its process — the same converge-on-live-state rule
the actions already use, with the label carrying the one fact the process list cannot.

Relaunch with `herdr pane run <pane_id> <binary>`, not `plugin pane open`: the pane, its tab and
the layout are already correct, and an open would make a second one.

Per labeled pane, across every workspace (the startup context names only the focused one):

| Pane state | Restore |
| ---------- | ------- |
| Bare shell, cwd is a git repo | Relaunch in place |
| Already running the review UI | Leave alone — herdr never dropped it |
| Running anything else | Leave alone, keep watching until the settle deadline |
| cwd is not a git repo | Skip — herdr falls back to `$HOME` for a cwd that is gone, and a worktree can be removed between sessions |

**Settling.** The hook fires while the respawned shells are still sourcing their rc files, whose
processes sit in the pane's foreground group (observed: a `tail` from the user's `.bashrc`). That
is indistinguishable from a pane the user is working in, so a first read is not an answer: poll
each pane until it settles at a bare shell, up to 20s, and leave the rest alone. `pane run` types
into the shell — mistaking a busy pane for an empty one would type into the user's program.

`auto_open = false` opts out, as it does for the worktree events: it means reviewr never launches
itself, and a layout or session plugin that owns reviewr's placement stays the only thing that
opens it.

Failures report on stderr for herdr's plugin log and still exit 0. A startup hook has no user to
refuse to, and one unreachable workspace must not abandon the rest.

README and changelog: reviewr panes come back running after a restart. The herdr-side findings
(what restore does and does not replay, the startup hook's timing, env and context, `pane run`)
belong in `docs/herdr-api-notes.md`.
