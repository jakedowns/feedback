# FB-011 · A question answer cannot carry an image

[← Back to the index](README.md)

| Area | Type | Status |
| --- | --- | --- |
| opencode · `question` tool | feature request | `commented` |

**Upstream:** [![#49404](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/49404?style=flat-square&label=%2349404&logo=github)](https://github.com/anomalyco/opencode/issues/49404)
· our comment: [issuecomment-7400042629](https://github.com/anomalyco/opencode/issues/49404#issuecomment-7400042629)

## The problem

The `question` tool's answer path is text-only: pick an option or type a string. When the question is
visual — "does this render correctly?", "which of these two states?", "does the layout match what you
see?" — the only way to answer is to describe pixels in words.

The workaround is the tell: cancel the question, paste the screenshot into the composer, re-ask. That
loses the option already chosen, and it is exactly the context switch the question tool exists to avoid.

## Why it is cheaper than it looks

Two facts make this a UI gap rather than a capability gap:

1. **The composer already sends images.** They reach the model as file parts; only the question card
   can't carry one.
2. **The attachment shape is already client-usable.** A media panel I built sends
   `session.prompt({ sessionID, text, files })` with
   `{ uri: "data:image/png;base64,…", source: { type: "inline" }, name }` — no temp file, no path.

So an answer attachment could reuse `PromptInput.FileAttachment` unchanged.

## The ask

- Let the answer payload carry `files` in that same shape.
- Render a thumbnail on the chosen option, not just a filename.
- Two entry points: paste into the card, and a `+` button.

## Acceptance

- Answering a visual question with an image works without leaving the card.
- The image reaches the model as a normal file part (same handling as a composer attachment).
- It works on mobile, where an attached image may have **no filesystem path at all** — see
  [FB-009](fb-009-mobile-attachment-has-no-path.md). A path-based implementation would fail there; the
  `data:` URI shape is the one that survives both.

## Related

- Upstream #49404 — the request, open since 2026-09-16, with our comment added.
- [FB-009](fb-009-mobile-attachment-has-no-path.md) — a phone-attached image has no path, so any answer
  attachment must be URI-based rather than path-based.
- [FB-010](fb-010-permission-sheet-steals-focus.md) — the other "the surface interrupts the answer"
  defect on mobile.
