# FB-007 · Hard-deny malformed permission requests, especially `*` read escalations

[← Back to the index](opencode-feedback.md)

| Field | Value |
| --- | --- |
| **Package** | opencode |
| **Version** | 2.4.2 |
| **Build** | 2.4.2 · desktop app 2.4.4 |
| **Area** | opencode · permissions |
| **Type** | feature request |
| **Status** | `draft` |
| **Environment** | [`fb-007-hard-deny-malformed-permission-requests.env.json`](fb-007-hard-deny-malformed-permission-requests.env.json) |

**Upstream:** [![#65467](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/65467?style=flat-square&label=%2365467&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/65467) [![#47902](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/47902?style=flat-square&label=%2347902&logo=github)](https://github.com/anomalyco/opencode/issues/47902) [![#63075](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/63075?style=flat-square&label=%2363075&logo=github)](https://github.com/anomalyco/opencode/issues/63075)

## What happens

Every so often a permission request arrives **malformed** — no usable `resource`, an
action with nothing behind it, a truncated script, or a rule whose only content is a
bare wildcard — and the last one in the sequence asks to read `*`.

Because the prompt renders anyway, the answer is always the same: deny. Nothing about
the request is legitimate; a model that wants to read `*` is not expressing an
intent a human can approve.

## Why it matters

Two costs, both real:

1. **It trains click-through.** A prompt that is *always* wrong teaches the reflex that
   gets people through the *legitimate* prompts without reading them. That is the
   opposite of what a least-privilege UI is for.
2. **It buries the useful ones.** A malformed `*` request sitting on top of a real
   allow/deny decision is noise in the only place where noise is expensive.

## The ask

**Auto-deny, don't surface.** A request that matches a malformed shape should be
rejected without a modal, and recorded in the log so it stays auditable:

- `resource` empty, `*`, or a bare wildcard with no path or command behind it
- an action with no `resource` at all
- a rule that is only an escalation (the PR below calls this a "bare escalation wildcard")
- a script that arrives truncated or fails to parse

Show it only in a "denied automatically" list, never as a blocking prompt.

## What this is not

`#63075` (deny rules carrying a message to the model) is the **mechanism** — letting a
deny say *why*. This entry is the **policy**: a class of request we deny by default,
before anyone is asked. They compose, but neither replaces the other.

## Upstream

| Link | State | Why it's relevant |
| --- | --- | --- |
| [#65467](https://github.com/anomalyco/opencode/pull/65467) | open (PR) | "never save a bare escalation wildcard from Always allow" — same class of bug, at the save step rather than the prompt |
| [#47902](https://github.com/anomalyco/opencode/issues/47902) | open (issue) | tool-call arguments corrupt across calls / schema-invalid calls — the source of malformed requests |
| [#63075](https://github.com/anomalyco/opencode/issues/63075) | open (issue) | deny rules carrying a message to the model — the mechanism this policy would use |

## Acceptance

- A `*`-only read request never produces a modal; it is denied and logged in one line.
- The log line says which shape matched (empty resource / bare wildcard / truncated script).
- A legitimate narrow read (`~/project/src/**`) still prompts exactly as before.
- The count of auto-denied requests is visible somewhere (`#/dev` or the session's permission panel), so a model that keeps trying is diagnosable rather than invisible.
