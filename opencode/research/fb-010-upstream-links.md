# FB-010 · upstream sweep — permission and question surfaces vs the composer

Sweep run 2026-12-05 for [FB-010](../fb-010-permission-sheet-steals-focus.md).
Goal: every open **and** closed issue or PR that mentions the question tool or a required
permissions sheet stealing focus, dismissing the keyboard, or blocking the main composer input.

## Method

- `opencode-mobile`: all 9 issues/PRs listed (`gh api repos/.../issues?state=all`), filtered by hand.
- `opencode-rune`: all 75 issues/PRs listed, filtered by hand on `question|dock|prompt|permission|focus|keyboard`.
- `opencode`: ~4,150 open plus closed history is too large to list, so keyword search was used.

Search API is capped at 30 requests/minute; runs were spaced. Queries against
`anomalyco/opencode` (`gh search issues --include-prs`):

| Query | Useful hits |
| --- | --- |
| `"steals focus"` | #52767, #56873, #64418, #56273 |
| `"question tool"` | #53957, #68470, #49404, #52767-adjacent |
| `focus in:title question` | #68316, #68026, #57176, #60881 |
| `focus in:title permission` | #57176, #60881, #66662 |
| `focus in:title composer` | #57176, #64418, #56273 |
| `question dialog typing` | #43241, #43516, #44098 (closed paste bugs in the question field) |
| `non-blocking question` | #53957, #68470 |
| `permission prompt focus composer` | none new |
| `permission modal keyboard` | none |
| `modal steals keyboard` | none |

## Verdicts

### The filed report

- **mobile#3** — *open* — "permission sheet steals focus mid-typing; Always Allow sits under the
  composer". This is FB-010. No duplicate of it exists in `opencode-mobile` (nine issues total).

### Same defect, question payload (TUI)

- **opencode#52767** — *closed, completed* — "tui: question tool steals focus from open rename
  dialog". When the agent calls `question`, focus sits on the ask prompt behind a visible rename
  dialog; answering does not return focus. It names #14799 as the same class of bug. **Closest
  prior art**: the question surface taking focus from whatever the person was typing into.
- **opencode#14799** — *closed, completed* — "Rename dialog loses focus when subagents spawn".
  Contains the mechanism: a `createEffect` in
  `packages/opencode/src/cli/cmd/tui/component/prompt/index.tsx` calls `input.focus()` whenever
  `visible` re-evaluates, and `visible` depends on `permissions()` and `questions()`. That is the
  permission/question → composer focus claim stated in code terms.
- **opencode#45304** — *closed, not planned* — "ESC in dialog rejects background question".
  `QuestionPrompt` pushes a `question` mode onto the mode stack; with a dialog open the stack is
  `["modal","question"]` and the dialog's ESC binding has no mode restriction. Same collision
  between an arriving question and an open dialog, judged not worth fixing then.
- **opencode#60881** — *open* — "Closing a dialog leaves a stale focus target that later
  dialog.clear() calls restore". Mechanism-adjacent: focus restoration across dialogs.

### The blocking half

- **opencode#53957** — *open* — "make the question tool non-blocking". The question holds the turn,
  so queued messages never run and the model's follow-up text is never seen. This is the design-level
  version of "the sheet blocks the composer"; FB-012 is filed against it.
- **opencode#68470** — *open* (filed from FB-012) — expire a question with a declared default.
- **opencode#57176** — *open* — desktop composer loses input focus after every agent turn; must
  close and reopen the panel to type. Adjacent, not the same trigger.

### The fix shape

- **opencode#68316** — *open PR* — "hold keys typed as a dialog opens until its focus comes".
  Keys typed in the gap between a dialog opening and its field being focused are currently lost;
  the CLI now holds them. Directly reusable rule for a sheet that opens over a composer.

### Desktop question dock (Rune) — same surface, already fought once

- **opencode-rune#1557** — *closed* — "allow focusing and typing in the New question UI composer".
- **opencode-rune#2192**, **#1551**, **#1673** — *closed* — cannot type a custom answer while the
  question UI is open (issue #1673: "Cannot type custom text in the 'Type your answer...' input").
- **opencode-rune#1653**, **#1623**, **#2302**, **#2306**, **#2316**, **#2199** — *closed* — the
  question dock's input keeps what you typed; IME preedit commits on submit.
- **opencode-rune#2418** — *closed* — New question UI on in every build; the dock now sits against
  the composer by design. This is where the two surfaces actually meet on desktop, and why a
  focus rule has to be shared between them.
- **opencode-rune#2340** — *closed* — question docks morph in on server updates without snapping
  other animations (motion, not focus, but same arrival path).

### Permission surface (Rune)

- **opencode-rune#663** — *closed* — permission prompt dismiss and Escape focus parity.
- **opencode-rune#1577** — *closed* — Esc handled cleanly, 404 `PermissionNotFoundError` settled.
- **opencode-rune#2322** — *closed* — permission modal replaced the open request instead of
  queueing (FB-003).
- **opencode-rune#2407**, **#2318** — *closed* — permission dock scroll behaviour.

## Conclusion

No existing issue states the rule this entry asks for: *an interrupting sheet — permission or
question — does not take focus from the composer, and keystrokes already in flight land where the
person aimed them*. The pieces are all reported separately (#52767 / #14799 for the question side,
mobile#3 for the permission side, #53957 for blocking, #68316 for the fix shape), so FB-010 is not
a duplicate; it is the joint statement, with mobile#3 as its filed instance.
