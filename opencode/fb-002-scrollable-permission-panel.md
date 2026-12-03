# FB-002 · Permission request panel needs to be scrollable when a large script is posted

[← Back to the index](README.md)

| Field | Value |
| --- | --- |
| **Package** | opencode |
| **Version** | 2.4.2 |
| **Build** | 2.4.2 · desktop app 2.4.4 |
| **Area** | opencode · permissions / approvals |
| **Type** | bug |
| **Status** | `commented` |
| **Environment** | [`fb-002-scrollable-permission-panel.env.json`](fb-002-scrollable-permission-panel.env.json) |

**Re-open request:** [comment on #15497](https://github.com/anomalyco/opencode/issues/15497#issuecomment-7389851382) with the current repro and screenshot. No new issue filed.

**Upstream:** [![#15497](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/15497?style=flat-square&label=%2315497&logo=github)](https://github.com/anomalyco/opencode/issues/15497) [![#15499](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/15499?style=flat-square&label=%2315499&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/15499)

---

## Problem

When a permission is requested for a long command — a multi-line shell script,
or a Blender MCP Python script pasted as one `python3 - <<'PY' … PY` heredoc —
the request panel grows to fit the whole command instead of staying inside the
window. The command body has no scroll container of its own, so on a normal
sized window:

- the tail of the command is cut off below the viewport;
- the last lines run *under* the **Deny · Allow always · Allow once** button row,
  so the person cannot read the part of the command nearest the decision;
- the panel itself doesn't scroll, so there is no way to reach the hidden text
  except resizing the window or making the app full-screen.

A permission prompt is exactly the place where the user is expected to read what
they are about to approve. Hiding the tail — which is where the destructive bit
usually lives (`| sh`, `rm -rf`, the last shell step in a chained script) — is a
correctness problem, not just a layout annoyance.

## Screenshot

![permission requested panel needs to be scrollable when a large script is posted e.g. blender mcp python script in screenshot](images/fb-002-permission-panel-scroll.jpg)

A Blender render/finishing script posted as a single shell command. The panel
extends past the window, the bottom lines (`ffmpeg …`, `echo ok`) are covered by
the action buttons, and no scrollbar is offered.

## Proposal

1. **Give the command body its own scroll region.** Cap it at a fraction of the
   viewport (e.g. `max-height: 50vh`, growing only while the window allows) and
   make it the scrollable element, with a visible scrollbar that appears on
   hover or when content overflows.
2. **Pin the action row as a footer outside that scroll region**, so Deny /
   Allow always / Allow once never move and never cover text. Add bottom padding
   equal to the footer height so the last line is reachable, and a soft gradient
   at the scroll boundary so it's obvious more content exists.
3. **Collapse the command by default when it is long.** Show the first ~10 lines
   plus a "… 74 more lines" expander, and keep the footer visible in both states.
   Truncation must show **head *and* tail** (first N and last N lines), never
   only the head, so the end of a chained script is still reviewable at a glance.
4. **Report the size** next to the title: `Run shell commands · 96 lines`, so the
   person knows how much there is before expanding.
5. **Keyboard and wrapping.** PageUp/PageDown and wheel/trackpad scroll the
   command body only; the dialog still closes on Esc. Long single lines wrap at
   the panel width rather than clipping horizontally.

## Acceptance criteria

- A 200-line command never pushes the action row off-screen, at any window
  height down to the app's documented minimum.
- The command body scrolls independently and always shows a scrollbar when it
  overflows.
- The collapsed summary states the total line count and can be expanded without
  the footer jumping around.
- The final line of the command is readable while the buttons are visible.
- Deny is reachable by keyboard without scrolling the command body.

## Open questions

- Should the collapsed view default to on for every long command, or only above
  a threshold (e.g. 15 lines / 1200 characters)?
- Does the same overflow happen in the CLI/TUI prompt and in the web app, or is
  this desktop-layout specific?
- Should very long *outputs* in the same panel (e.g. tool result previews) use
  the same scroll/footer treatment for consistency?

## Non-goals

Changing what a command does, or making the prompt dismissible without a
decision.

---

[← Back to the index](README.md)
