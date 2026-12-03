# FB-003 · Permission required modal must display in FIFO order

[← Back to the index](opencode-feedback.md)

| Field | Value |
| --- | --- |
| **Package** | opencode |
| **Version** | 2.4.2 |
| **Build** | 2.4.2 · desktop app 2.4.4 |
| **Area** | opencode · desktop app (Electron) · permissions / approvals |
| **Type** | bug |
| **Status** | `draft` |
| **Environment** | [`fb-003-permission-modal-fifo.env.json`](fb-003-permission-modal-fifo.env.json) |

**Upstream:** [![#63838](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/63838?style=flat-square&label=%2363838&logo=github)](https://github.com/anomalyco/opencode/issues/63838) [![#64010](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/64010?style=flat-square&label=%2364010&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/64010)

---

## Problem

In the desktop (Electron) app, when more than one permission request arrives in
the same session, a newly arriving request takes over the modal that is already
on screen. The person is mid-read — possibly mid-scroll through a long command
(see FB-002) — and the content under their cursor is swapped for something else.
The request they were answering is pushed aside, and it is no longer obvious
which request the buttons currently apply to.

That is a correctness problem, not just an annoyance: **Allow once** is a
decision about a specific command, and a modal that silently changes its payload
makes it possible to approve the wrong thing.

## Expected behaviour

- The modal is a **single-slot, first-in-first-out queue**. The request that
  arrived first is displayed first and stays displayed until it is resolved
  (allowed, denied, or cancelled by its session ending).
- A request arriving while a modal is open does **not** replace it, does not
  steal focus, and does not reset its scroll position or expander state.
- Queued requests wait and are shown one at a time, in arrival order, as each
  earlier one is answered.
- The queue is visible: a counter on the modal (`Request 1 of 3`) makes it clear
  that answering this one brings up another.
- Resolution is bound to the request it was shown for — answering the modal must
  never answer a request that was queued behind it.

## Proposal

1. Per-session FIFO queue of pending permission requests in the main process;
   the renderer subscribes to the head of the queue only.
2. Answering the head pops it and reveals the next one; if the queue is empty the
   modal closes and focus returns to where it was before the first prompt.
3. Queue badge + "3 waiting" line in the header; keep the buttons in the same
   place between requests so muscle memory doesn't misfire.
4. Do not animate the payload swap in a way that suggests it is the same request;
   a brief "next request" transition is enough.
5. If the same session queues several requests for the *same* command, keep them
   distinct entries rather than collapsing them — the FIFO order is the contract.

## Edge cases

- Session ends / is interrupted while its request is queued: drop the queued
  entries for that session without showing them.
- Request cancelled (timeout or abort): it leaves the queue without stealing the
  display from the current head.
- Window closed and reopened with requests still pending: the queue survives and
  still shows in arrival order.
- Multiple sessions pending at once: this entry only specifies same-session
  ordering; cross-session ordering is an open question below.

## Acceptance criteria

- Two requests fired back-to-back in one session produce two modal displays in
  the order they were raised; the second never appears before the first is
  answered.
- The modal's scroll position and expanded/collapsed state do not change while
  it is the one being displayed.
- Answering a modal always resolves the request currently displayed, never a
  queued one.
- Counter reflects the true number of pending requests for that session.

## Open questions

- Should the queue be global across sessions (one app-level FIFO) or one queue
  per session with the app picking one session to show? Global FIFO is simpler
  to reason about, but a long queue in one session could starve another.
- Should queued requests be inspectable ahead of time (a small "up next" list) or
  is the counter enough?
- Any interaction with FB-002's collapsed command view — should expansion state
  be remembered per queue entry?

## Non-goals

Changing which requests are raised, or auto-answering anything without a click.

---

[← Back to the index](opencode-feedback.md)
