# FB-001 · Permission prompts should offer to remember the answer

[← Back to the index](README.md)

| Field | Value |
| --- | --- |
| **Package** | opencode |
| **Version** | 2.4.2 |
| **Build** | 2.4.2 · desktop app 2.4.4 |
| **Area** | opencode · permissions / approvals |
| **Type** | feature request |
| **Status** | `filed` |
| **Environment** | [`fb-001-permission-prompts-remember-the-answer.env.json`](fb-001-permission-prompts-remember-the-answer.env.json) |

**Filed:** [#68055 — Offer to widen a permission rule after repeated identical approvals](https://github.com/anomalyco/opencode/issues/68055)

**Upstream:** [![#59623](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/59623?style=flat-square&label=%2359623&logo=github)](https://github.com/anomalyco/opencode/issues/59623) [![#61465](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/61465?style=flat-square&label=%2361465&logo=github)](https://github.com/anomalyco/opencode/issues/61465) [![#49165](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/49165?style=flat-square&label=%2349165&logo=github)](https://github.com/anomalyco/opencode/issues/49165)

---

## Problem

Every tool call not already covered by a permission rule asks again — even when
the user has approved the exact same thing ten times in a row. The prompt is
binary (approve / deny) and forgets immediately, so a repetitive workflow
(`git status`, `npm test`, `ls`) costs ten identical clicks. OpenCode already
knows the acceptance rate for that command; it just doesn't use it.

Original sketch as submitted:

> "this shell command has been request 10x today. you have hit approve once 10x.
> that's a 100% acceptance rate. consider approving for 60m|1h|24w|permanently
> for session|permanently for workspace/project|permanently globally"

## Proposal

When the same command keeps getting approved, the prompt should say so and offer
to widen the rule instead of asking the same question an eleventh time.

Suggested prompt copy:

> `git status --short` has been approved 10 times today (10 / 10).
> Keep answering this one by hand, or stop asking?

Buttons: **Allow once** (default) · **Allow for a while…** · **Allow in this
project** · **Allow everywhere** · **Deny**. The middle option expands into the
duration/scope grid below; nothing is written until the rule text is shown.

## Option matrix

Two independent axes matter, and the original list mixed them: **scope** (what
the rule covers) and **lifetime + storage** (how long it applies, and which file
it lands in). Storage is the part people actually care about — a "permanent"
rule is either project-local or global, and that is a real decision.

| Choice | Scope | Lifetime | Stored in |
| --- | --- | --- | --- |
| Allow once | the exact command | this call | nothing |
| Allow for this session | the exact command | until OpenCode exits | session state |
| Allow for 1 hour | the exact command | 1 hour | session state |
| Allow for 24 hours | the exact command | 24 hours, survives restarts | project state (timestamped) |
| Allow in this project | a pattern the user picks | until the rule is removed | project config (`opencode.json`) |
| Allow everywhere | a pattern the user picks | until the rule is removed | global config (`~/.config/opencode`) |

Scope selector, shown only for the persistent options:

| Scope | Example rule | Fits |
| --- | --- | --- |
| Exactly this command | `git status --short` | one-off scripts |
| This program's subcommand | `git status *` | the common case |
| This program | `git *` | power users, risky |
| This tool, any argument | `bash` … | almost never; requires a second confirm |

Notes on the original phrasing, before it goes upstream:

- `60m` and `1h` are the same duration — collapse to one.
- `24w` is ambiguous (24 weeks? 24 hours, i.e. "a day"?). Split into an
  explicit `1 hour` / `24 hours` pair.
- "permanently for session" is contradictory: a session rule ends when the
  session ends. It should read "for this session".
- "permanently for workspace/project" and "permanently globally" are the good
  ones, and need a third column: *which file gets the rule*. A user who writes
  to the global config by accident has granted something everywhere, forever.

## Behaviour

- Count approvals per **normalized** command (program + subcommand, arguments
  collapsed) rather than per raw string, so `git status` and `git status --short`
  feed the same counter.
- Threshold default 3 identical approvals, configurable; the hint appears above
  the normal prompt, never instead of it.
- Declining the hint does not reset the counter, but it silences the hint for
  that command for the rest of the session.
- After a rule is written, show a one-line confirmation naming the file
  (`added to opencode.json`) with an undo affordance.

## Safety

- Never offer widening for commands flagged destructive: `rm -rf`,
  `sudo`, `git push --force`, `curl … | sh`, anything reading credentials.
- "Allow everywhere" needs an explicit second confirmation.
- Always display the literal rule text and destination path before writing.
- Prefer the narrowest pattern that still covers the observed approvals.

## Open questions

- Should the counter be per session, or per project across sessions? (Per
  project is more useful; it also needs pruning so old counts don't linger.)
- Should the hint ever pre-select a non-default button? (Probably not — the
  default should stay "Allow once".)
- Does any of this belong in the CLI/TUI prompt as well as the desktop app?

## Non-goals

Auto-approving anything without a click, or changing existing permission
semantics for rules the user has explicitly configured.

---

[← Back to the index](README.md)
