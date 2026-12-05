# FB-013 issue — POSTED as anomalyco/opencode-mobile#10

Posted 2026-12-05: https://github.com/anomalyco/opencode-mobile/issues/10
The folded entry includes the former FB-014 slider.

---

**Title:** `[FEATURE]: Label each rule's risk and let the person choose how broad "Always Allow" saves it`

### Problem

The **Always Allow** sheet decides two things for the user and shows neither as a choice.

**Width.** It saves one rule, generated before the sheet appears. The generator errs in both
directions: `rm -f /Users/…/tmp.txt` is saved as `rm *` (anomalyco/opencode#64627), while
`gh api repos/OWNER/REPO/pulls/21 *`, `…/pulls/22 *`, `…/pulls/24 *` accumulate as separate
rules that never cover the next PR (anomalyco/opencode#66159). The person can accept or refuse
that one rule; they cannot narrow it to this repository, or widen it to the family they
actually trust.

**Risk.** The offered rules carry no risk information. `python3 *` (arbitrary code),
`rm *` (destructive) and `grep *` (read-only) look the same, and the colours are not a
signal — `rm` red, `python3` yellow, `echo`/`grep` teal, with duplicate rows shaded
differently. On a phone, the filled primary button is one thumb-tap from persisting arbitrary
code execution.

### Proposal

**A. Tier every offered rule** — read-only · writes · network · runs code · destructive ·
privileged — with an icon, a text label and a colour (never colour alone), a one-line
consequence ("runs arbitrary code as you", "can delete data you can write"), highest risk
first, duplicates collapsed into one row with a count. A grant containing runs-code,
destructive, privileged or a bare `*` asks a second time, naming the capability rather than
the command. When the grant includes one of those, Always Allow should not be the filled
primary action.

**B. Add a `Broad ←→ Specific` slider** over the real candidate rules for this request, with
the rule string live above it:

| Broad → Specific | Saved rule |
| --- | --- |
| 1 | `gh *` |
| 2 | `gh api *` |
| 3 | `gh api repos/anomalyco/opencode/*` |
| 4 | `gh api repos/anomalyco/opencode/issues/57176 *` |
| 5 | exactly this command (anomalyco/opencode#49165) |

- Every stop is a pattern the matcher accepts — no dead stops, and no bare `*` stop.
- The default is never the broadest stop.
- Each stop shows its blast radius ("already covers 3 saved rules", "would cover 40 commands
  from this month") and its risk tier from A.
- What is on screen at tap time is exactly what is saved — no re-widening on save.
- Two lines reserved so the sheet does not jump as the rule wraps to a second line.
- VoiceOver adjustable, announcing "stop 3 of 5" plus the rule; overshooting the track cannot
  land on Always Allow.
- Both A and B state whether the rule is project or global before saving.

The candidate ladder should come from the server with the permission request, so the TUI,
desktop and mobile all show the same stops.

### Acceptance

- [ ] Every offered rule has a tier label and icon that survives greyscale.
- [ ] The sheet offers N stops from command name to exact invocation, each a rule the matcher accepts.
- [ ] The rule string updates on every stop and the sheet height does not change as it wraps.
- [ ] The default stop is not the broadest, and no stop is a bare `*`.
- [ ] Re-running the same command does not prompt; a sibling command outside the chosen stop does.
- [ ] A dangerous grant requires a second, capability-named confirmation.
- [ ] The sheet states project vs global before saving.

### Duplicate check

`opencode-mobile`: nothing on rule scope or rule risk (only #3 focus stealing, #5 Android
design). Core: #66159 (open) asks for narrow/widen before saving, #49165 (open) asks for
exact-command grants, #47369 (merged) previews the saved pattern in the TUI without letting
the width change, #64627 is the widening bug. This is the mobile interaction plus the risk
layer, not a restatement of those.

### Related

- anomalyco/opencode-mobile#3 — permission sheet steals focus; Always Allow sits under the composer.
- anomalyco/opencode#66159 — improve generated pattern granularity; narrow/widen before saving.
- anomalyco/opencode#49165 — exact-command grants as an alternative to widening.
- anomalyco/opencode#47369 — TUI previews the saved patterns on highlight (merged).
- anomalyco/opencode#64627 — `rm -f <path>` saved as `rm *`.
- anomalyco/opencode#65467 — PR: never save a bare escalation wildcard.

Feedback log: https://github.com/jakedowns/feedback/blob/main/opencode/fb-013-always-allow-risk-levels.md
