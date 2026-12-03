# FB-006 · Pinned sessions never appear in Needs attention

[← Back to the index](opencode-feedback.md)

| Field | Value |
| --- | --- |
| **Package** | opencode (Rune) |
| **Version** | 0.0.0-dev-528 |
| **Build** | 528 · bundled CLI `0.0.0-dev-1391` |
| **Area** | opencode (Rune) · sidebar / inbox |
| **Type** | bug |
| **Status** | `draft` |
| **Environment** | [`fb-006-pinned-sessions-not-in-needs-attention.env.json`](fb-006-pinned-sessions-not-in-needs-attention.env.json) |


**Upstream:** [![#982](https://img.shields.io/github/issues/detail/state/anomalyco/opencode-rune/982?style=flat-square&label=%23982&logo=git-pull-request)](https://github.com/anomalyco/opencode-rune/pull/982) [![#1189](https://img.shields.io/github/issues/detail/state/anomalyco/opencode-rune/1189?style=flat-square&label=%231189&logo=git-pull-request)](https://github.com/anomalyco/opencode-rune/pull/1189) [![#65961](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/65961?style=flat-square&label=%2365961&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/65961)

No issue reports this. Prior art: **#982** added pinning to the inbox
("as official"), **#1189** added *archived* sessions that need attention, and
**opencode#65961** is the official spec #982 ports — its wording is that pinned
sessions lead the list "whatever their state". That is the design question this
entry is about.

---

## Problem

Pinning a session removes it from the **Needs attention** group entirely. A
pinned session that is waiting on a permission decision or on an answer
(`InboxStatus::Approval` / `Input`) stays in **Recent**, in pin order, and the
Needs attention section stays empty.

That inverts what the two things mean. Pinning says *keep this where I can see
it*; Needs attention says *this is blocked on me right now*. Excluding pins from
the second makes the section less reliable precisely for the sessions a person
cared enough to pin — and a long Recent list is exactly when a pinned row can sit
off-screen while its permission request waits.

## Screenshot

![sidebar Recent list with pinned sessions, and no Needs attention section](images/fb-006-pinned-sessions.png)

Pinned sessions (pin glyph) are all in **Recent**; nothing is surfaced under
**Needs attention**, even though the list is the sidebar's triage view.

## Evidence (dev branch)

The exclusion is structural, not a rendering accident:

- `apps/desktop/src/session/inbox/model.rs:232` builds `rest` as
  `list.iter().filter(|e| rank(e).is_none() && …)` — **pinned entries are
  removed** before any grouping happens.
- `model.rs:236` builds `needs` from `rest`:
  `rest.iter().filter(|e| e.waiting())`. A pinned session can therefore never be
  in `needs`.
- `model.rs:244–245` puts pins at the front of `recent` ("whatever the
  session's state").
- `model.rs:65–67` defines `waiting()` as `Approval | Input` — the exact states
  Needs attention is for.

## Expected behaviour

- **Pin decides placement, not urgency.** A pinned session that becomes
  `Approval` or `Input` should appear in Needs attention, with its pin glyph so
  it is still recognisable, and with the Needs attention count including it.
- Showing it once in Needs attention (rather than duplicating it in Recent) is
  fine, as long as it returns to its pin position when answered.
- Pin order is unchanged by the session changing state.
- The same rule should hold for a pinned *archived* session that starts waiting,
  which today is excluded twice (pinned from `rest`, then archived from `needs`).

## Repro

1. Pin any session in the sidebar.
2. Make it wait on a person: trigger a permission prompt, or leave a question
   unanswered in that session.
3. Look at the sidebar: the session sits in **Recent** with its pin glyph; the
   **Needs attention** group is empty.

## Proposal

1. Compute `needs` from the **whole** inbox list, not `rest`, and sort pinned
   waiting sessions in pin order (or by wait time, with pin as tiebreak).
2. Let the renderer dedupe: a row that is shown in Needs attention should not
   also be rendered in Recent, and should come back to its pin slot when it
   stops waiting. `shown()` already implements this dedupe for `current`.
3. If the exclusion is intentional for parity with official, then make the
   decision visible instead of silent: show the waiting badge on the pinned row
   and include pinned waiting sessions in the Needs attention count, or state in
   the empty section that pins are excluded.

## Acceptance criteria

- A pinned session in `Approval` or `Input` appears in Needs attention within
  one sidebar refresh, and the section count includes it.
- Answering it returns it to its pin position without reordering the pins.
- The total number of visible occurrences of a session is one: Needs attention
  **or** Recent, never neither and never both silently.
- Archived + pinned + waiting behaves the same as active + pinned + waiting.

## Open questions

- Should Needs attention take over the row entirely, or should the pinned Recent
  row stay and gain a "waiting" affordance instead?
- Sort pins inside Needs attention by wait age or by pin order? (Pin order keeps
  the list stable; wait age surfaces the oldest request.)
- Is "whatever their state" in opencode#65961 a deliberate rule for the Pinned
  *section* specifically, and if so should Rune keep a separate Pinned section
  rather than folding pins into Recent?

## Non-goals

Changing the pin/unpin UI, pin ordering, or the Working shelf.
