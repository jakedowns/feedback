# FB-008 · `Always Allow` widens one specific `rm` into `rm *`

[← Back to the index](README.md)

| Field | Value |
| --- | --- |
| **Package** | opencode |
| **Version** | 2.4.2 |
| **Build** | 2.4.2 · desktop app 2.4.4 |
| **Area** | opencode · permissions |
| **Type** | bug (security) |
| **Status** | `commented` |
| **Environment** | [`fb-008-always-allow-widens-rm-to-star.env.json`](fb-008-always-allow-widens-rm-to-star.env.json) |

**Filing:** local record; commented on [#64627](https://github.com/anomalyco/opencode/issues/64627#issuecomment-7399000163) rather than filed again. This is the `rm` repro of #64627, which [#65467](https://github.com/anomalyco/opencode/pull/65467) closes; the shape-mismatch half is [#61441](https://github.com/anomalyco/opencode/issues/61441). See [Upstream check](#upstream-check).

**Upstream:** [![#64627](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/64627?style=flat-square&label=%2364627&logo=github)](https://github.com/anomalyco/opencode/issues/64627) [![#65467](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/65467?style=flat-square&label=%2365467&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/65467) [![#61441](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/61441?style=flat-square&label=%2361441&logo=github)](https://github.com/anomalyco/opencode/issues/61441) [![#66159](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/66159?style=flat-square&label=%2366159&logo=github)](https://github.com/anomalyco/opencode/issues/66159)

---

## Problem

A "Won't ask again for" list is generated from `argv[0]` of each command segment,
with every argument replaced by `*`. For a destructive command the argument *is*
the whole safety story, so the list offers a capability strictly larger than the
one the user is looking at — and the user is told it is "this".

### What the prompt offered

Transcribed from the modal (`Screenshot` below):

```
python3 *
echo *
grep *
head *
rm *
python3 *     ← duplicate
echo *        ← duplicate
grep *        ← duplicate
tail *
```

Six distinct commands, nine rows.

### What actually ran

One compound shell line, from the BLENDER session's own tool part:

```sh
rm -f "/Users/jakedowns/Library/Application Support/Blender/5.3/scripts/startup/00_latch_probe.py"; \
cd "/Users/jakedowns/Desktop/JUNK DRAWER/runcycle" && \
/Applications/Blender.app/Contents/MacOS/Blender -b -noaudio --python-expr "…"
```

The only destructive act was `rm -f` on **one named file**, and the path was the
entire reason it was safe.

### Four defects in one dialog

1. **Arguments are discarded.** `rm -f /Users/…/00_latch_probe.py` is offered as
   `rm *`. Accepting grants `rm` on any argument, anywhere.
2. **A compound line fans out.** `cd`, the Blender invocation and the interpreter
   fragments inside `--python-expr` each contribute their own name-level rule, so
   one decision becomes six capabilities.
3. **The list is built per occurrence, not per distinct name.** Hence `python3 *`,
   `echo *` and `grep *` twice — the duplicates are the visible symptom of (2).
4. **The saved rule cannot match the next shape.** Approval is matched against the
   command string, but the next request is `cd … && rm …`, where `rm` is not the
   leading token, or the same work wrapped in `bash -lc "…"`. The rule the user
   just created never fires, so the prompt returns and offers the same list.

The loop: grant `rm *` → next call has a different shape → prompt again → identical
list. The duplicates make it read as if the app forgot the answer.

### Why it matters

Pressing `Always allow` on `rm -f /tmp/scratch.py` grants `rm` with **any**
arguments, anywhere. The next call can be `rm -rf ~/Documents` with no prompt, and
the UI will have said it remembered *this* permission. The consent dialog performs
the escalation: intent (one file) and stored capability (all files) diverge, and
nothing in the dialog says so.

The remembers-nothing loop is the second cost. A control that both over-grants and
under-remembers teaches the only rational response — click through — which is what
a least-privilege prompt exists to prevent.

## Screenshot

![Always Allow sheet listing python3 *, echo *, grep *, head *, rm *, with duplicates and inconsistent highlight colours](images/fb-008-always-allow-risk.jpg)

The offered-rule list quoted above, transcribed from the BLENDER session's mobile
screenshot: `python3 *` and `rm *` sit in the same flat list as `echo *` and
`grep *`, the list repeats `python3`/`echo`/`grep`, and the colouring is not a
risk signal. The `*`-only `Read` prompt in
[FB-007](fb-007-hard-deny-malformed-permission-requests.md) is the read-side
variant of the same display.

## Expected behaviour

The rule offered should be no larger than the command approved:

- `rm -f /Users/…/00_latch_probe.py` → offer that path (or the exact argv), never
  `rm *`. If nothing narrower is expressible, offer no persistent rule and keep
  `Allow once` as the only option.
- One rule per distinct command shape, deduplicated — a compound line is one
  decision, not six.
- The row states what is covered ("this file" vs "any `rm`").
- A granted capability matches the same command at a different position in the
  line (`cd … && <cmd>`), or says why it does not.

## Repro

- opencode 2.4.2 (desktop 2.4.4), session `ses_de3269053ffeBDxCpFzgJHHUUL`,
  working directory `/Users/jakedowns/JUNK DRAWER/runcycle`.
- Run the compound line above from the agent; the Shell prompt lists nine rows,
  six distinct, with `rm *` for the single-file delete.
- Accept `Always allow`, then re-run with `rm` preceded by `cd … &&`: prompted
  again, same list.

## Proposal

Minimum, at the prompt:

1. **Never derive a persistent rule for a destructive verb by wildcarding its
   arguments.** Destructive verbs (`rm`, `mv`, `dd`, `chmod`, `git push`,
   `truncate`, package managers) either get an exact-argv rule or no rule.
2. **Deduplicate and bound the fan-out.** One row per distinct command shape; if a
   compound line cannot be expressed as one rule, say so instead of offering
   pieces.
3. **Label the scope in the row**, not implicitly through a `*`.

The structural fix is argument-aware, capability-scoped matching — see
[FB-004](fb-004-capability-recipe-tools.md); #65467 is the narrow patch at the save
step, and it only unwraps escalation prefixes (`sudo`, `doas`, `su`), leaving a bare
`rm` unchanged.

## Acceptance criteria

- `rm -f /Users/…/00_latch_probe.py` never produces `rm *` as an option.
- A compound line produces at most one rule per distinct command shape, with no
  duplicate rows.
- The prompt says which arguments a rule covers.
- After `Always allow`, the same command in a different segment position
  (`cd … && <cmd>`) is not re-prompted for the same capability.
- `Allow once` never mutates into a wildcard, and is always available.

## Open questions

1. Should a compound command ever produce more than one rule?
2. Should a rule ever be offered for a command whose only safety came from its
   arguments?
3. Why are duplicates not collapsed before display? (#63319 reports the same list
   as incomplete for long compound commands, so the display logic is already
   known-bad — are these the same bug?)
4. Is a per-verb policy (destructive → exact argv only) acceptable, or does it need
   to be per-argument-shape, e.g. `rm -f <one path>` narrow but `rm -rf <dir>` not?

## Non-goals

Auto-denying the request. The command here is legitimate; the defect is in how it
is rendered into a durable rule.

## Upstream check

Searched `anomalyco/opencode` with `gh search issues --include-prs` — queries
`always allow`, `wildcard`, `compound command`, `granular permission`,
`exact command`, plus `rm wildcard permission`, `permission rule argument path`,
`rm -rf permission`. Best candidates read in full via `gh issue view`.

| Issue | State | Relationship |
| --- | --- | --- |
| [#64627](https://github.com/anomalyco/opencode/issues/64627) | open | *"one `Always allow` on a compound command can grant a bare privileged prefix (`sudo *`) that outlives the session"* — **same class**. `sudo` wrapper rather than a bare `rm`; #65467 closes it. |
| [#65467](https://github.com/anomalyco/opencode/pull/65467) | open (PR) | Unwraps escalation prefixes so `sudo dumpsys service` saves `sudo dumpsys *`. Does **not** change argument wildcarding for an unwrapped `rm`. |
| [#61441](https://github.com/anomalyco/opencode/issues/61441) | open, reproduced | *"`Always allow` never matches shell commands that start with an env assignment or a redirect"* — causes of defect 4 above. |
| [#66159](https://github.com/anomalyco/opencode/issues/66159) | open | Feature: improve granularity of auto-generated shell permission patterns; asks for the same "excessive broad / excessively specific" correction. |
| [#63319](https://github.com/anomalyco/opencode/issues/63319) | open, reproduced | The list shown is incomplete for long compound commands — display-side sibling of defect 2/3. |
| [#57515](https://github.com/anomalyco/opencode/issues/57515) | open, reproduced | Phantom `external_directory` prompt when a compound command uses a relative `cd` — same segment-splitting machinery. |
| [#47902](https://github.com/anomalyco/opencode/issues/47902) | open | Tool-call arguments corrupt across calls; the malformed-request source in [FB-007](fb-007-hard-deny-malformed-permission-requests.md). |

**Verdict:** not a new issue. This is a concrete `rm` repro of #64627 (saved-rule
escalation) plus #61441 (rule does not match the approved shape), with #66159 as
the feature framing. Recorded here because #64627 is written around `sudo` on
Android, and the `rm` variant is the one that reaches every project.

---

[← Back to the index](README.md)
