# Comment on anomalyco/opencode#66159 — POSTED

Posted 2026-12-05: https://github.com/anomalyco/opencode/issues/66159#issuecomment-7442316800

---

Coming at this from the mobile side, since this is exactly what walks into the permission
sheet there. For one `gh api repos/anomalyco/opencode/issues/57176 --jq …` request I mocked
the four stops this ask implies — `gh *`, `gh api *`, `gh api repos/anomalyco/opencode/*`,
`gh api repos/anomalyco/opencode/issues/57176 *` — with a Broad↔Specific slider and the rule
string live above it, plus the blast radius of the current stop ("already covers 3 saved
rules", "would cover 40 commands from this month"). Narrowing and widening then become one
control instead of two features.

Two things I would add to the request:

1. The candidate ladder should come from the server with the permission request, so the TUI,
   desktop and mobile show the same stops rather than each client inventing its own.
2. The rule saved must be exactly the string on screen at the moment of the tap. #65467 shows
   how easily a save path can widen after the fact, which would make a chooser meaningless.

Write-up and the four panels:
https://github.com/jakedowns/feedback/blob/main/opencode/fb-013-always-allow-risk-levels.md
