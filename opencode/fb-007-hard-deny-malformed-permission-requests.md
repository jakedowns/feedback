# FB-007 · Hard-deny malformed permission requests, especially `*` read escalations

[← Back to the index](README.md)

| Field | Value |
| --- | --- |
| **Package** | opencode |
| **Version** | 2.4.2 |
| **Build** | 2.4.2 · desktop app 2.4.4 |
| **Area** | opencode · permissions |
| **Type** | feature request |
| **Status** | `commented` |
| **Environment** | [`fb-007-hard-deny-malformed-permission-requests.env.json`](fb-007-hard-deny-malformed-permission-requests.env.json) |

**Commented:** [#67371](https://github.com/anomalyco/opencode/issues/67371#issuecomment-7398999699) — the `Read` counterexample, that a literal path needs no scanner fallback.

**Upstream:** [![#65467](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/65467?style=flat-square&label=%2365467&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/65467) [![#67371](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/67371?style=flat-square&label=%2367371&logo=github)](https://github.com/anomalyco/opencode/issues/67371) [![#47902](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/47902?style=flat-square&label=%2347902&logo=github)](https://github.com/anomalyco/opencode/issues/47902) [![#63075](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/63075?style=flat-square&label=%2363075&logo=github)](https://github.com/anomalyco/opencode/issues/63075)

## What happens

Every so often a permission request arrives **malformed** — no usable `resource`, an
action with nothing behind it, a truncated script, or a rule whose only content is a
bare wildcard — and the last one in the sequence asks to read `*`.

Because the prompt renders anyway, the answer is always the same: deny. Nothing about
the request is legitimate; a model that wants to read `*` is not expressing an
intent a human can approve.

## Screenshot

<img src="images/fb-007-bare-star-read-prompt.png" width="240" alt="mobile session at 9:16 showing a Read request for one .env.json path, with a Won't ask again for popover containing only a single asterisk above an Always Allow button">

A `Read` of **one file** — `/Users/jakedowns/Documents/GitHub/jakedowns-feedback/opencode/fb-007-hard-deny-malformed-permission-requests.env.json`
— with `Won't ask again for` containing exactly one row: `*`. `Always Allow` is the
filled, primary button. Approving the obvious button grants read access to every
path on the machine, which is neither what the request says nor what the person
read before tapping.

## Repro

1. In a mobile session whose working directory is not the target folder, ask the
   agent to read a single file outside it.
2. The permission sheet shows the exact path, and `Won't ask again for` shows `*`.
3. `Allow Once` behaves correctly; `Always Allow` is offered anyway, with no
   narrower option.

This matters because [#67371](https://github.com/anomalyco/opencode/issues/67371)
attributes the bare `*` to the *shell-scanner fallback* — a request the scanner
cannot analyze, where no `save` pattern exists. A `Read` of one literal path is not
that case: the request is fully analyzable and a path-scoped rule is trivially
expressible. So the fallback is firing on requests that do not need it, and the
prompt then presents the fallback as if it were the remembered rule.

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
- **a `save` pattern of `*` on a request that named one literal path** — the
  fallback is being used where a path-scoped rule is expressible (#67371)

Show it only in a "denied automatically" list, never as a blocking prompt.

## What this is not

`#63075` (deny rules carrying a message to the model) is the **mechanism** — letting a
deny say *why*. This entry is the **policy**: a class of request we deny by default,
before anyone is asked. They compose, but neither replaces the other.

## Upstream

| Link | State | Why it's relevant |
| --- | --- | --- |
| [#65467](https://github.com/anomalyco/opencode/pull/65467) | open (PR) | "never save a bare escalation wildcard from Always allow" — same class of bug, at the save step rather than the prompt |
| [#67371](https://github.com/anomalyco/opencode/issues/67371) | open (issue) | Attributes the bare `*` to the shell-scanner fallback and asks for the prompt to explain it. The screenshot above is a counterexample: a `Read` of one literal path, where no scanner is involved. |
| [#47902](https://github.com/anomalyco/opencode/issues/47902) | open (issue) | tool-call arguments corrupt across calls / schema-invalid calls — the source of malformed requests |
| [#63075](https://github.com/anomalyco/opencode/issues/63075) | open (issue) | deny rules carrying a message to the model — the mechanism this policy would use |

## Acceptance

- A `*`-only read request never produces a modal; it is denied and logged in one line.
- The log line says which shape matched (empty resource / bare wildcard / truncated script).
- A legitimate narrow read (`~/project/src/**`) still prompts exactly as before.
- The count of auto-denied requests is visible somewhere (`#/dev` or the session's permission panel), so a model that keeps trying is diagnosable rather than invisible.
