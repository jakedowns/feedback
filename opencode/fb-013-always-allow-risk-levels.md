# FB-013 · `Always Allow` should label each rule's risk and let you choose how broad it is

[← Back to the index](README.md)

| Field | Value |
| --- | --- |
| **Package** | opencode (mobile) |
| **Version** | not recorded |
| **Build** | not recorded |
| **Area** | opencode (mobile) · permissions / approvals |
| **Type** | feature request |
| **Status** | `filed` |
| **Environment** | [`fb-013-always-allow-risk-levels.env.json`](fb-013-always-allow-risk-levels.env.json) |

**Upstream:** [![mobile#10](https://img.shields.io/github/issues/detail/state/anomalyco/opencode-mobile/10?style=flat-square&label=mobile%2310&logo=github)](https://github.com/anomalyco/opencode-mobile/issues/10) [![mobile#3](https://img.shields.io/github/issues/detail/state/anomalyco/opencode-mobile/3?style=flat-square&label=mobile%233&logo=github)](https://github.com/anomalyco/opencode-mobile/issues/3) [![#64627](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/64627?style=flat-square&label=%2364627&logo=github)](https://github.com/anomalyco/opencode/issues/64627) [![#65467](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/65467?style=flat-square&label=%2365467&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/65467) [![#66159](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/66159?style=flat-square&label=%2366159&logo=github)](https://github.com/anomalyco/opencode/issues/66159) [![#49165](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/49165?style=flat-square&label=%2349165&logo=github)](https://github.com/anomalyco/opencode/issues/49165) [![#47369](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/47369?style=flat-square&label=%2347369&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/47369)

**Filing:** filed as [mobile#10](https://github.com/anomalyco/opencode-mobile/issues/10) on
2026-12-05; the narrow/widen half was also raised as a
[comment on opencode#66159](https://github.com/anomalyco/opencode/issues/66159#issuecomment-7442316800).
Related local entries: [FB-008](fb-008-always-allow-widens-rm-to-star.md) (the widening bug)
and [FB-010](fb-010-permission-sheet-steals-focus.md) (the sheet stealing focus).

**Absorbed:** FB-014 (the Broad↔Specific slider draft, written 2026-12-05) is folded in
here as *Proposal B* — it is the same sheet, the same decision, and splitting the "what
gets saved" question across two entries made both weaker.

---

## Problem

The **Always Allow** sheet decides two things for the person and shows neither as a choice.

**1. Which rule gets saved.** It lists the rules it is about to persist under
"Won't ask again for" as flat chips — or, in the newer sheet, as a single rule string.
Either way, the scope was settled before the sheet appeared. The person can accept it or
refuse it, but cannot say "yes, and only for this repository".

The generator does not reliably err in the same direction:

- **Too broad:** `rm -f <a specific path>` is offered as `rm *`
  ([#64627](https://github.com/anomalyco/opencode/issues/64627), [FB-008](fb-008-always-allow-widens-rm-to-star.md)).
- **Too specific:** ten separate saved rules of the form `gh api repos/OWNER/REPO/pulls/<n> *`
  for consecutive PR numbers, none of which covers the next one
  ([#66159](https://github.com/anomalyco/opencode/issues/66159)).

**2. What that rule can do.** The chips carry no risk information. `python3 *` (arbitrary
code execution), `rm *` (destructive) and `grep *` (read-only) are presented the same
way, at the same size, in the same list. The colours are not a signal either: `rm *` is
red, `python3 *` yellow, `echo *`/`grep *` teal, and the list repeats `python3`,
`echo` and `grep` with different shading.

On a phone the chips are large tap targets and the composer sits directly under the
primary button, so the gap between "this looks like one grant" and "this permits arbitrary
Python forever" is the whole safety margin.

This is the presentation and choice half of the problem. The widening itself
(`rm -f <specific path>` offered as `rm *`) is FB-008 /
[#64627](https://github.com/anomalyco/opencode/issues/64627); the missing risk signal and
the missing width control are what make that widening invisible and unfixable by hand.

## Screenshots

![Always Allow sheet listing python3 *, echo *, grep *, head *, rm *, with duplicates and inconsistent highlight colours](images/fb-008-always-allow-risk.jpg)

Today: four tiers of capability in one undifferentiated list, with duplicate rows and no
label that says which of them is destructive or runs arbitrary code.

![Four mock panels: the same gh api request with a Broad–Specific slider at four positions, saving gh *, gh api *, gh api repos/anomalyco/opencode/*, or gh api repos/anomalyco/opencode/issues/57176 *](images/fb-013-always-allow-slider.jpg)

Proposal B, drawn as Concepts 1/4–4/4: one request, four possible saved rules, a
`Broad ←→ Specific` slider choosing between them, and the rule string above it updating
as the thumb moves.

## Proposal A — make the saved rule legible

1. **Tier every offered rule.** Each chip carries an icon, a text label and a colour, not
   colour alone:

   | Tier | Examples | Consequence shown |
   | --- | --- | --- |
   | Read-only | `grep *`, `head *`, `tail *`, `cat *`, `ls *` | "reads files" |
   | Writes | `cp *`, `mv *`, `mkdir *`, `touch *` | "changes files in this project" |
   | Network | `curl *`, `wget *`, `ssh *`, `nc *` | "can send and fetch data" |
   | Runs code | `python3 *`, `node *`, `sh *`, `sh -c *`, `ruby -e *` | "runs arbitrary code as you" |
   | Destructive | `rm *`, `chmod -R *`, `dd *`, `git reset --hard *` | "can delete data you can write" |
   | Privileged | `sudo *`, `su *` | "can act as root" |

2. **Order by risk, highest first**, and collapse duplicates. In the screenshot
   `python3 *` and `rm *` should lead, `grep *`/`head *` should trail, and the
   repeated rows should be one row with a count.
3. **Name the scope.** "applies to every project on this machine" vs "this
   project only", and which config file the rule lands in.
4. **Second confirmation for the top tiers.** A grant that includes *runs code*,
   *destructive* or *privileged* asks once more, naming the consequence
   ("this allows arbitrary Python, not just this script"). Broad bare wildcards
   (`*`, `sudo *`) get the same treatment.
5. **Do not make a dangerous grant the primary blue action.** "Always Allow" is
   the filled button today; when the list contains a destructive or code-running
   rule, the safe default should be "Allow once" and the broad grant should be
   secondary.
6. **Path-aware risk** where the prompt has a path: outside the workspace,
   dotfiles/credentials (`~/.ssh`, `.env`, keychains), and system directories
   raise the tier.

## Proposal B — let the person choose the width, with a live preview

1. **A discrete `Broad ←→ Specific` slider over real stops.** Enumerate the prefixes of
   the tokenised command that the matcher can actually express, and add *exactly this
   command* as the last stop ([#49165](https://github.com/anomalyco/opencode/issues/49165)).
   For `gh api repos/anomalyco/opencode/issues/57176 --jq …`:

   | Stop | Saved rule | What it covers |
   | --- | --- | --- |
   | 1 | `gh *` | every `gh` subcommand, including `gh repo delete` |
   | 2 | `gh api *` | every REST call this `gh` can make |
   | 3 | `gh api repos/anomalyco/opencode/*` | every endpoint in this repository |
   | 4 | `gh api repos/anomalyco/opencode/issues/57176 *` | this issue's endpoints only |
   | 5 | the exact command string | this one invocation |

   Every stop must be a string that would match something later; a stop that matches
   nothing is worse than no stop.
2. **Snapping, with haptics, in two reserved lines.** The rule string above updates live
   and wraps to two lines at stops 3–5, so the sheet must reserve that height rather than
   resize under the thumb.
3. **Default is never the broadest stop.** Open at the narrowest stop that still covers the
   family of the current call — stop 3 in the table, not `gh *`. Remember the last stop per
   command family for the session and offer to remember it across sessions; a slider that
   resets to "safe but useless" teaches people to drag to the far left.
4. **Show the blast radius at the current stop, measured, not guessed.** From the saved
   permission table and session history: "already covered by 3 saved rules", "would cover
   40 commands you ran this month", "this is 1 of 121 duplicate rules across 7 projects"
   (#66159's numbers). That is what earns the slider its sheet space.
5. **Clamp the broad stop.** A bare `*` is never a stop; the widest stop is the command
   name, plus the subcommand where that is the meaningful boundary
   ([FB-007](fb-007-hard-deny-malformed-permission-requests.md)).
6. **The selected stop carries its tier** from Proposal A, so widening from stop 3 to stop 1
   visibly crosses into "every `gh` subcommand" territory.
7. **What you see is what is saved.** The rule written must be the string on screen at tap
   time — no re-derivation on save. If the server re-widens after selection, the slider is a
   lie and FB-008 becomes a bug the person was told could not happen.
8. **Reachable without dragging.** VoiceOver exposes the slider as adjustable and announces
   "stop 3 of 5: `gh api repos/anomalyco/opencode/*`"; the track is inset so a thumb that
   overshoots the end cannot land on `Always Allow`
   ([FB-010](fb-010-permission-sheet-steals-focus.md)).

## Acceptance criteria

**Risk (A)**

- Every rule in "Won't ask again for" has a visible tier label and icon that
  survives greyscale.
- The highest-risk rule is first and called out; duplicates are collapsed.
- A grant containing `rm *`, `sudo *`, `python3 *` or a bare `*` requires a second
  confirmation that names the capability, not the command.
- Read-only rules do not use the same visual weight as destructive ones.

**Width (B)**

- The sheet offers *n* stops from the command name to the exact invocation, each a rule the
  matcher accepts.
- Moving the slider updates the rule string on every stop and never resizes the sheet.
- The default stop is not the broadest, and no stop is a bare `*`.
- The saved rule equals the string displayed at tap time — re-running the same command does
  not prompt; a sibling outside the chosen stop does.
- A compound command (`&&`, `|`) has one coherent stop choice, not per-segment surprises.
- VoiceOver can change the stop and read it; a drag past the end grants nothing.

**Both**

- The sheet states whether the rule is project or global before it is saved.

## Duplicate check

Searched `anomalyco/opencode-mobile` (all issues and PRs, open and closed) for
`"always allow"`, `"permission"`, `"permission prompt rule"`, `"slider granularity"`.
Only [#3](https://github.com/anomalyco/opencode-mobile/issues/3) (focus stealing) and
[#5](https://github.com/anomalyco/opencode-mobile/pull/5) (Android design option) are
permission-adjacent; nothing about rule scope or rule risk.

Core has the same asks in two open issues and one merged precedent:

| Thread | State | What it covers | Relation |
| --- | --- | --- | --- |
| [#66159](https://github.com/anomalyco/opencode/issues/66159) | open | Improve generated shell patterns; explicitly "allow users to narrow or widen the proposed pattern before saving it", with the `gh api …/pulls/<n>` explosion as evidence | Proposal B's problem statement, no UI proposed, no mobile surface |
| [#49165](https://github.com/anomalyco/opencode/issues/49165) | open | Add "exact command" as an alternative to pattern widening; leaves the UI shape to maintainers | supplies stop 5 |
| [#47369](https://github.com/anomalyco/opencode/pull/47369) | merged (2026-09-04) | TUI: highlighting `Always allow` shows the saved patterns and scope; Enter submits | prior art that the rule is previewable — desktop only, no width choice |
| [#64627](https://github.com/anomalyco/opencode/issues/64627) | open | `rm -f <path>` saved as `rm *` | the widening both proposals make visible |
| [#59623](https://github.com/anomalyco/opencode/issues/59623) | open | session / project / global persistence | the orthogonal axis |

So neither proposal is a new problem at the core level: B is the mobile interaction for
#66159 and #49165, and A is a presentation layer nobody has filed. **Action taken:** the
combined ask is [mobile#10](https://github.com/anomalyco/opencode-mobile/issues/10), and the
ladder-from-the-server point is a
[comment on #66159](https://github.com/anomalyco/opencode/issues/66159#issuecomment-7442316800),
so the stops can be shared by TUI, desktop and mobile rather than reinvented per client.

## Open questions

- Compute the tier from argv semantics, or from a static command table shipped by
  core? A table is simpler to audit but goes stale; semantics catch wrappers.
- Should both taxonomies live in core (shared by TUI, desktop, mobile) so all
  clients label and ladder the same rule the same way?
- Should an all-read-only grant skip the sheet entirely (auto-allow) to reduce
  prompt fatigue, or does that train people to ignore the sheet?
- How should compound commands be tiered and laddered — by the maximum of their segments?
- Slider versus 3–4 stacked chips on a phone: chips give larger, namable tap targets and no
  drag-past-the-end; a slider communicates order and distance better. Which wins on a
  390 pt-wide sheet with a two-line rule string?
- Blast-radius counts: from history (what would have been covered) or from the saved rule
  table (what is already covered)? Both, in that order, is probably right.

## Non-goals

Changing how rules are derived (FB-008), auto-denying commands, masking or sandboxing what
an approved rule can do (#48411), editing or revoking a saved rule after the fact, and the
focus bug (FB-010).

## Related

- [FB-008](fb-008-always-allow-widens-rm-to-star.md) — the widening that makes an unchosen scope the default.
- [FB-010](fb-010-permission-sheet-steals-focus.md) — a drag that ends on `Always Allow` is the same mis-tap.
- [FB-001](fb-001-permission-prompts-remember-the-answer.md) — the widening-after-N-approvals half.
- [FB-007](fb-007-hard-deny-malformed-permission-requests.md) — why a bare `*` stop is not allowed.
