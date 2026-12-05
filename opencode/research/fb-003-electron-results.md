# FB-003 — Electron 2.4.4 results

> Imported verbatim from `~/fb-repro/results-electron.md` on 2026-12-03, as the
> durable copy for the feedback log. Caveat from the entry: the Test C swap was
> observed on near-identical cards (`c1`/`d1`); re-run with path-distinct canaries
> before treating it as a clean reproduction.

Reproduction of [#2322](https://github.com/anomalyco/opencode-rune/issues/2322):
the permission request card is replaced in place instead of queued.

**Verdict:** reproduced. When two subagents request permission at the same time, one
subagent's request can replace the card that is already on screen and unanswered.
Because the buttons stay put and only the payload changes, a click intended for one
command can approve a different one.

## Environment

| Item | Value |
| --- | --- |
| App bundle | `/Applications/OpenCode.app` = `2.4.4` |
| Service | `session_v2.version = 2.4.4` |
| Agent | `build` (not `elevated`) |
| Workspace | `~/fb-repro` |
| Code Mode | off |

**Provenance, checked rather than assumed.** `session_v2` in
`~/.local/share/opencode/opencode.db` reports `version = 2.4.4` for the driving
session and every subagent session. No `0.0.0-dev-1391` string appears, so the
requests were raised by the Electron service and not by Rune's sidecar — the two
must not be conflated, since a Rune session can never exercise Electron's
permission path.

`agent = build` matters too: it means the prompts came from the global
`{ "action": "shell", "resource": "*", "effect": "ask" }` rule, not from the
`elevated` agent, which allows shell outright.

## How Code Mode was disabled

No boolean config flag turns Code Mode off. `experimental.full_codemode` only
enables the work-in-progress variant; `codemode_vm` and `codemode_agents` gate
behaviour inside it. The documented way is a permission deny, which removes
`execute` and re-lists its nested tools directly:

```jsonc
// ~/fb-repro/opencode.json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "execute", "resource": "*", "effect": "deny" }
  ]
}
```

It applied live — no restart. This file is still in the folder; delete it to
restore normal behaviour.

Without this, nested shell calls under Code Mode can run with no prompt at all,
which silently skips the surface under test and produces a false pass.

## Method

- Canaries are symlinks to `/bin/echo` and `/usr/bin/curl`, placed inside the
  workspace so an `external_directory` prompt cannot mask the shell prompt, and
  named so no saved rule can satisfy them.
- Fresh canary names for every round, so an "Allow always" from a previous round
  could not pre-approve the next one.
- Approvals: **Allow once** only.

## Results

| Test | First card | Swapped before answer? | Counter | Origin |
| --- | --- | --- | --- | --- |
| A · same session, two requests | `./abcanary-a1` | no | none | none |
| B · subagent vs main session | `./abcanary-b1` | no | none | not visible |
| C · two subagents | `./abcanary-c1` / `d1` | **yes** | none | **none** |

## Findings

1. **Two subagent requests replace each other before an answer.** With two
   subagents asking concurrently, the card on screen was swapped for the other
   request while it was still unanswered. The other subagent's request effectively
   blows away the one being read.
2. **No queue counter.** No `1 of 2`-style indicator appeared, including when two
   requests were provably pending.
3. **No origin.** The card never identified the asking session or subagent, so a
   subagent request is indistinguishable from a main-session one.
4. **Same-session and main-vs-subagent orderings held.** Tests A and B behaved
   correctly every time. The defect needs two *subagents* asking at once.

## Why it survives casual testing

- A single requester always looks right, so one request at a time never shows it.
- It is not deterministic: identical setup has also queued correctly, so it depends
  on arrival timing. A single pass can therefore look clean.
- The swapped payloads can differ by one character (`abcanary-c1` vs
  `abcanary-d1`), which is close to invisible unless the reader compares text
  rather than recognising it.

## Limits of this run

- The literal card text and a screen recording were not captured here; the driver
  observed the swap directly.
- Whether the origin line is omitted entirely, or present but too vague to
  attribute, is unresolved.
- Electron only. The Rune path is untested with Code Mode off — see
  `RUNE-VARIANT.md`.

## Related files

| File | Purpose |
| --- | --- |
| `REPRO.md` | the original canary kit and prompts |
| `RESULTS.md` | combined log, including the replication detail |
| `RUNE-VARIANT.md` | Test C retargeted at Rune |
| `COMMENT-2322.md` | holding draft for the issue comment, not posted |
