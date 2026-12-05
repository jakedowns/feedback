# FB-012 · Time-boxed questions: proceed with a default, or fork the alternatives

[← Back to the index](README.md)

| Area | Type | Status |
| --- | --- | --- |
| opencode · `question` tool | feature request | `filed` |

**Upstream:** filed as [#68470](https://github.com/anomalyco/opencode/issues/68470) on 2026-12-05,
and [commented on #53957](https://github.com/anomalyco/opencode/issues/53957#issuecomment-7437795065) to
link the two designs. Prior-art sweep (open **and** closed, both repos) found nothing that adds an
expiry to the question itself, but it did find a competing design and a plugin-API ceiling — both are
load-bearing, see *Prior art*.

## The idea

A question that blocks forever is a deadlock. Give the tool a clock and a policy for when it runs out.

```ts
question({
  text: "Which layout?",
  options: ["A", "B"],
  timeout: "10m",
  on_timeout: "default" | "fork" | "abort",
  default: "A",           // required when on_timeout is "default"
  priority: "low" | "medium" | "high",
})
```

**Three expiry behaviours, because they answer different questions:**

| `on_timeout` | What happens | Good when |
| --- | --- | --- |
| `default` | Proceed with the stated default, log it as a decision | The choice is reversible and cheap to redo |
| `fork` | Spawn the alternatives into worktrees, carry on, leave them for review/prune/merge | The choice is expensive to redo but parallelizable |
| `abort` | Stop that branch, report what was blocked | The answer is a genuine gate |

`fork` is the interesting one. It converts a blocking question into *parallel work plus a later
review*, which is a much better failure mode than a run sitting idle at 60% complete. It is also the
expensive one: a fork costs a worktree, a build, and a merge decision later.

**Priority is about blast radius, not urgency.** The flag decides *which expiry policy is acceptable*,
not how loudly it notifies:

- `low` — answer whenever; default is fine; never blocks.
- `medium` — default after the timeout, or fork if the branches are cheap.
- `high` — genuinely blocks; forking would produce work you'd throw away, so `abort` only.

`high` + `default` is a contradiction and should be rejected at the schema.

## Fork is a grant, not a policy

The first draft had forking as an opt-in on the individual question, which hands the expensive
decision to the agent that is about to hit the timeout — the party with the least incentive to weigh
it. Corrected: `on_timeout: "fork"` is a **request**, and a separate human-held capability decides
whether it is honoured, at session, workspace or global scope, nearest explicit wins, **off by
default**. A session toggle expires with the session and never promotes itself upward. The agent has
no path to any of the three scopes.

An ungranted request **downgrades visibly** — `meta.onTimeout: "default"`, `meta.downgraded: true`,
and a line in the transcript saying forking was not enabled. That is also the cheapest discovery
mechanism: the human sees what the agent wanted and can grant it next time.

## Measured, not assumed

A stopgap plugin (`question-timeout`, local) wraps the built-in tool and races it against a timer.
Verified on `opencode` 2.4.2 against a real session, 15 s timeout:

- The timer fires and the tool completes on time; the model continues with `answeredBy: "policy"`.
- **The tool declares an output schema** (`{ answers: string[][] }`), so a policy answer must produce a
  valid `output`, not just text. A `{ content }`-only result fails with *"Tool did not return its
  declared output"*.
- **A completed tool call does not cancel the pending form.** The picker stayed until something
  replied. So "expire the form" is real work in the form service — the deadline belongs on
  `Form.ask`, not on the tool, or every future form-asking surface needs its own timer.
- A reply after expiry is discarded safely: 204, no new message, no second tool part. The
  double-apply invariant holds for free once the tool has returned.

## Why it matters

At swarm scale the cost of a blocking question isn't the wait, it's that the whole fan-out stops while
one branch is stuck — and the questions that get skipped are exactly the ones with consequences. A
clock turns "forgotten" into "decided by policy", which is auditable.

## Prior art upstream

| Item | State | Relationship |
| --- | --- | --- |
| [#53957](https://github.com/anomalyco/opencode/issues/53957) — make the question tool non-blocking | open, maintainers "will consider it" | **Competing design.** Removes the wait entirely: the tool returns and the answer arrives as the next user message. This bounds the wait instead. They compose — if #53957 lands, `timeout` becomes "when does the pending form expire". Not a duplicate, and #68470 says so. |
| [#57450](https://github.com/anomalyco/opencode/issues/57450), [#56554](https://github.com/anomalyco/opencode/issues/56554) | closed, duplicate | Plugins cannot create a form, so this cannot be a third-party tool. Confirms it belongs in core. |
| [#59655](https://github.com/anomalyco/opencode/pull/59655) | open PR | Exposes form `list/get/reply/cancel` to plugins — explicitly **not** `create`. Even when it lands, a plugin cannot post the picker. |
| [#51108](https://github.com/anomalyco/opencode/issues/51108) | closed as completed 2026-12-04 | The plugin *reply* half landed; creation did not. |
| [#46135](https://github.com/anomalyco/opencode/issues/46135), [#42272](https://github.com/anomalyco/opencode/issues/42272) | open | The cost of the wait: queued messages and cross-session prompts stall behind a pending question. A timeout relieves these too. |
| [#66682](https://github.com/anomalyco/opencode/issues/66682), [#57029](https://github.com/anomalyco/opencode/issues/57029) | open | ACP/MCP elicitation has the same "human never answers" problem, with a protocol-level decline already in the model. Keep the semantics aligned. |

## Acceptance

- A question with `timeout` resolves on its own, and the transcript says which policy fired.
- `meta.answeredBy: "policy"` distinguishes a default from an answer, in the stored message and the UI.
- A late answer after expiry is delivered as a message, not as an answer.
- `high` + `default`, and `on_timeout` without `timeout`, are rejected at validation.
- A question whose deadline passed while the server was down aborts on resume.
- Timed-out permissions still deny.

## Decisions (were open questions)

1. **Default timeouts:** 60 s / 10 min / 60 min for low / medium / high. One number does not fit; a
   `high` abort is a real cost so it gets a realistic window.
2. **Who owns the fork:** the host, not the agent. The agent supplies option → task; the host owns
   worktrees, naming, the cap of 3, the TTL and the review surface.
3. **Restart:** a deadline that passes while the server is down resolves as `abort` on resume, with
   `meta.expiredWhileDown`, never as a stale default.
4. **Accounting:** a policy answer is a *decision*, labelled and counted separately — not an
   approval, and not held against the model, which did the right thing by declaring it.

## Local artefacts

Not upstreamed, but the reasoning and the evidence live with this entry's session:
`~/Desktop/scratch/007-question-timeout-proposal/` — proposal, filed issue text, the verified plugin,
and a draft core patch (timer on `Form.ask`, expiry as `cancelled` + `reason: "expired"`).

## Related

- [FB-011](fb-011-question-answers-cannot-carry-media.md) — the other thing the answer surface can't do.
- [FB-010](fb-010-permission-sheet-steals-focus.md) — the permission version of "this surface interrupts you".
- Rune question-dock (#1444, #2302, #2316) — answering without leaving the composer; the non-blocking
  half already shipped.