# FB-010 · Interrupting sheets — permission and question — must not steal focus from the composer

[← Back to the index](README.md)

| Area | Type | Status |
| --- | --- | --- |
| opencode (iOS) 1.0.178 · permission and question surfaces | bug | `filed` |

**Upstream:** filed as [mobile#3](https://github.com/anomalyco/opencode-mobile/issues/3) on 2026-12-04.
A prior-art sweep of all three repos — every issue and PR in `opencode-mobile` and
`opencode-rune`, keyword search in `opencode` — found the same defect reported separately for the
TUI and for the desktop question dock, and no issue that joins the permission sheet, the question
sheet and the composer into one rule. The matches are in *Prior art* below.

## What happens

A permission request arrives while a prompt is being typed. The sheet takes focus, dismisses the
keyboard, and the tap that was headed for the model picker lands on **Always Allow** — granting a
rule the person never read.

The question tool is the same surface with a different payload: it arrives unannounced, moves the
keyboard into its own dock, and — on the TUI — has already been recorded stealing focus from an
open rename dialog ([#52767](https://github.com/anomalyco/opencode/issues/52767)) and from dialog
input generally ([#45304](https://github.com/anomalyco/opencode/issues/45304)).

## Expected

A sheet that arrives mid-typing is non-modal: visible, dismissible, and it does not take focus from
the composer. If focus must move, a destructive action ("Always Allow") must never occupy the same
screen position as a composer control, and keys already being typed must land where the person
aimed them ([#68316](https://github.com/anomalyco/opencode/pull/68316) is the CLI doing exactly
this for dialogs).

## Why it is more than polish

On its own, "the modal steals focus" is a UX nit. Paired with
[#65467](https://github.com/anomalyco/opencode/pull/65467) — where `rm -f <specific path>` is offered as
`rm *` — a single mis-tap grants a destructive wildcard for the whole machine. The two defects compose
into an accident, which is what moves this from annoyance to triage.

The blocking half matters separately: the question tool holds the turn until answered
([#53957](https://github.com/anomalyco/opencode/issues/53957)), so a sheet that also blocks the
composer leaves no way to queue the thought that triggered the interruption.

## Repro

1. Open a session on iOS (also seen on Android).
2. Start typing a prompt.
3. Let a shell permission fire mid-sentence.
4. Tap where the model picker was.

## Prior art (open and closed)

| Thread | State | What it covers | Relation |
| --- | --- | --- | --- |
| [mobile#3](https://github.com/anomalyco/opencode-mobile/issues/3) | open | Permission sheet steals focus mid-typing; Always Allow under the composer | this entry, filed |
| [opencode#52767](https://github.com/anomalyco/opencode/issues/52767) | closed (completed) | The question tool steals focus from an open rename dialog; input goes to the ask prompt behind it | same defect, question payload, TUI |
| [opencode#14799](https://github.com/anomalyco/opencode/issues/14799) | closed (completed) | Root cause: a `createEffect` in the prompt calls `input.focus()` whenever `visible` re-evaluates, and `visible` depends on `permissions()` and `questions()` | the mechanism, named |
| [opencode#53957](https://github.com/anomalyco/opencode/issues/53957) | open | Make the question tool non-blocking: the turn, and queued messages, wait on the answer | the blocking half |
| [opencode#45304](https://github.com/anomalyco/opencode/issues/45304) | closed (not planned) | ESC in a dialog closes it **and** rejects a background question | question sheet colliding with dialog keys |
| [opencode#68316](https://github.com/anomalyco/opencode/pull/68316) | open (PR) | Hold keys typed as a dialog opens until the dialog's focus arrives | the fix shape for lost keystrokes |
| [opencode#57176](https://github.com/anomalyco/opencode/issues/57176) | open | Desktop composer loses input focus after every agent turn | adjacent: focus not restored to the composer |
| [opencode-rune#1557](https://github.com/anomalyco/opencode-rune/pull/1557) | closed (merged) | Allow focusing and typing in the New question UI composer | the question dock had the same blocker on desktop |
| [opencode-rune#2192](https://github.com/anomalyco/opencode-rune/issues/2192) · [#1551](https://github.com/anomalyco/opencode-rune/issues/1551) · [#1673](https://github.com/anomalyco/opencode-rune/issues/1673) | closed | Cannot type a custom answer while a question is open | question surface swallowing typing |
| [opencode-rune#2418](https://github.com/anomalyco/opencode-rune/pull/2418) | closed | New question UI on in every build; question dock sits against the composer | where the surfaces now meet |

Every `opencode-mobile` and `opencode-rune` issue and PR was listed and filtered by hand (9 and 75
records); `opencode` was searched by keyword because its history is too large to enumerate. The
queries and their results are recorded in
[`research/fb-010-upstream-links.md`](research/fb-010-upstream-links.md).

## Acceptance

- A sheet that arrives mid-typing does not take focus from the composer.
- It is dismissible without answering, and the answer can wait.
- "Always Allow" is never under a composer control, in either orientation.
- Keys typed as the sheet opens land in the field the person was typing in.
- A queued request is visible somewhere (count/badge) so "later" is not "forgotten".

## Related

- [FB-003](fb-003-permission-modal-fifo.md) — modals must display in FIFO order (the ordering half of the same surface).
- [FB-007](fb-007-hard-deny-malformed-permission-requests.md) — auto-deny malformed requests so the surface carries less.
- [FB-012](fb-012-time-boxed-questions.md) — the question that never expires is the other way this surface holds the turn.
- [FB-013](fb-013-always-allow-risk-levels.md) — label the risk of each rule the sheet offers to save.
- Upstream #65467 — the wildcard escalation this compounds with.
