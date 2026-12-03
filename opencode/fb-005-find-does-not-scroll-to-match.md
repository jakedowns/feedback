# FB-005 · Cmd+F does not scroll to the match

[← Back to the index](opencode-feedback.md)

| Field | Value |
| --- | --- |
| **Package** | opencode (Rune) |
| **Version** | 0.0.0-dev-528 |
| **Build** | 528 · bundled CLI `0.0.0-dev-1391` |
| **Area** | opencode (Rune) · session find / navigation |
| **Type** | bug |
| **Status** | `draft` |
| **Environment** | [`fb-005-find-does-not-scroll-to-match.env.json`](fb-005-find-does-not-scroll-to-match.env.json) |


**Upstream:** [![#627](https://img.shields.io/github/issues/detail/state/anomalyco/opencode-rune/627?style=flat-square&label=%23627&logo=git-pull-request)](https://github.com/anomalyco/opencode-rune/pull/627) [![#656](https://img.shields.io/github/issues/detail/state/anomalyco/opencode-rune/656?style=flat-square&label=%23656&logo=git-pull-request)](https://github.com/anomalyco/opencode-rune/pull/656)

No issue or PR reports this exact bug. The two chips above are the nearest
merged prior art: **#627** makes find "settle without scrolling on tab switch",
and **#656** centers the active match by its inline range midpoint. Both imply
match-reveal exists, which makes a silent no-scroll a regression rather than a
missing feature.

---

## Problem

Cmd+F opens the find bar and the counter works — typing `approve` shows `1/2` —
but neither the up/down chevrons nor `Enter` / `Shift+Enter` scroll the view to
the active match. The counter advances while the viewport stays exactly where it
was, so the highlighted match stays out of sight if it is above the fold, below
the fold, or inside a nested surface (a long permission prompt, a code block, a
side panel).

Find is a navigation tool: a count without a jump leaves the person manually
scrubbing a long transcript to find what the counter is pointing at. In a
permission dialog it is worse — the text being searched is often the long command
you are trying to review before approving.

## Screenshot

![find bar showing 1/2 for "approve" while the viewport stays on unrelated content](images/fb-005-find-not-scrolling.png)

The bar reports `1/2`, but the viewport is on unrelated content: the active match
is off-screen and nothing moves when the counter changes.

## Expected behaviour

- On query change and on every `next` / `prev`, the active match is scrolled into
  view in **its own** scroll container — minimal movement, centred when possible,
  respecting any sticky header offset.
- `1/2` always names a match that is actually visible; no match stays "active"
  while off-screen.
- The chevrons, `Enter`/`Shift+Enter`, and keyboard shortcuts all funnel through
  the same reveal path.
- Manual scrolling while the bar is open is not overridden on every keystroke,
  but the next explicit navigation re-reveals the active match.
- A match inside collapsed content (e.g. a long command preview) is expanded or
  explicitly reported as unreachable — never a silent no-op.

## Repro

1. Open a session with a long permission request, or a transcript longer than
   the viewport.
2. Scroll so the matching text is off-screen.
3. Press `Cmd+F` and type `approve` — the bar shows `1/2`.
4. Press `↓` or `Enter` to go to `2/2`, then `↑` back to `1/2`.
5. The counter changes; the viewport does not move to either match.

## Likely causes (for whoever picks this up)

- Active-index state updates, but the reveal call targets the timeline scroller
  even when the match lives in a dialog or nested panel.
- The deliberate "settle without scrolling on tab switch" behaviour (#627) may
  be suppressing the reveal for *all* programmatic active changes, not just the
  tab-switch case.
- In a virtualised timeline, off-screen matches may have no mounted row, so the
  matched range has no layout box to scroll to; reveal needs an offset-map
  fallback rather than `scrollIntoView`.

## Proposal

- Put match navigation behind one `revealMatch(index)` in the find controller:
  resolve the match to its owner scroll container, then reveal with
  `block: "nearest"` plus header offset; for virtualised content, compute the
  target offset from the range map when the row is unmounted.
- Make `next`/`prev` call it unconditionally. The only thing that should skip a
  reveal is the user actively scrolling the container themselves.
- Test: two matches, scroll away, press next, assert the container's
  `scrollTop` changed and the active match's rect intersects the viewport; repeat
  for a match inside a permission dialog.

## Acceptance criteria

- Opening find, next, and prev always bring the active match into view, including
  when the match is above the current viewport.
- Works in the session timeline **and** in dialogs/panels with their own scroller.
- Long virtualised sessions reveal matches whose rows are unmounted.
- The counter and the highlighted match never disagree about what is active.

## Open questions

- Should reveal use the nearest scrollable ancestor, or always the outermost
  timeline scroller (dialog content can be taller than the dialog)?
- On open, jump to the first match, or the nearest match to the current viewport?
- Should matches inside collapsed widgets auto-expand, or should the bar report
  "match in 3 collapsed sections" and jump to the section?

## Non-goals

Changing match rules, case sensitivity, regex support, or cross-session search.
