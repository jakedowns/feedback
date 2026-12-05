# OpenCode feedback

Feedback and feature requests for [OpenCode](https://opencode.ai), kept here as a
durable record rather than scattered across session history.

Each entry has its own page. This file is the index: one row per entry, the live
upstream state, and a link to the detail page. Click an **ID** to open it.

Before adding an entry, search both upstream repos for duplicates — including
closed and `not planned` items — and record the links here. See [`AGENTS.md`](../AGENTS.md).

Every entry names its package (`opencode` or `opencode (Rune)`) and the version
that exhibited the behaviour, and carries an `<entry>.env.json` sidecar with the
machine (macOS build, hardware) and the Settings › Experimental switches that
were on. See [`env.schema.json`](env.schema.json).

## Contents

| ID | Area | Type | Title | Status | Upstream | Verdict | Screenshot |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [FB-001](fb-001-permission-prompts-remember-the-answer.md) | opencode 2.4.2 | feature request | Permission prompts should offer to remember the answer once you keep giving it | filed | [![#59623][b1]][l1] [![#61465][b2]][l2] [![#49165][b3]][l3] [![#68055][b19]][l19] | [verdict](research/fb-upstream-links.md#fb-001) | — |
| [FB-002](fb-002-scrollable-permission-panel.md) | opencode 2.4.2 | bug | Permission request panel needs to be scrollable when a large script is posted | commented | [![#15497][b4]][l4] [![#15499][b5]][l5] [comment](https://github.com/anomalyco/opencode/issues/15497#issuecomment-7389851382) | [verdict](research/fb-upstream-links.md#fb-002) | <img src="images/fb-002-permission-panel-scroll.jpg" width="240" alt="permission requested panel needs to be scrollable when a large script is posted e.g. blender mcp python script in screenshot"> |
| [FB-003](fb-003-permission-modal-fifo.md) | opencode (Rune) 0.0.0-dev-528 | bug | Desktop app: permission required modals must display in FIFO order, never superseding the open one | filed | [![#63838][b6]][l6] [![#64010][b7]][l7] [![#2322][b21]][l21] | [verdict](research/fb-upstream-links.md#fb-003) | — |
| [FB-004](fb-004-capability-recipe-tools.md) | opencode 2.4.2 | feature request | Capability-scoped recipe tools + argument-aware rules instead of approving a whole interpreter | draft | [![#48411][b8]][l8] [![#54008][b9]][l9] [![#64093][b10]][l10] | [verdict](research/fb-upstream-links.md#fb-004) | — |
| [FB-005](fb-005-find-does-not-scroll-to-match.md) | opencode (Rune) 0.0.0-dev-528 | bug | Cmd+F find bar does not scroll the view to the active match | draft | [![#627][b11]][l11] [![#656][b12]][l12] | — | <img src="images/fb-005-find-not-scrolling.png" width="240" alt="find bar showing 1/2 for approve while the viewport stays on unrelated content"> |
| [FB-006](fb-006-pinned-sessions-not-in-needs-attention.md) | opencode (Rune) 0.0.0-dev-528 | bug | Pinned sessions never appear in the Needs attention group | draft | [![#982][b13]][l13] [![#1189][b14]][l14] [![#65961][b15]][l15] | — | <img src="images/fb-006-pinned-sessions.png" width="240" alt="sidebar Recent list with pinned sessions and no Needs attention section"> |
| [FB-007](fb-007-hard-deny-malformed-permission-requests.md) | opencode 2.4.2 | feature request | Hard-deny malformed permission requests, especially `*` read escalations | commented | [![#65467][b16]][l16] [![#67371][b22]][l22] [![#47902][b17]][l17] [![#63075][b18]][l18] | — | <img src="images/fb-007-bare-star-read-prompt.png" width="240" alt="Read request for one .env.json path offering a single asterisk as the only Won't ask again for rule, with Always Allow as the primary button"> |
| [FB-008](fb-008-always-allow-widens-rm-to-star.md) | opencode 2.4.2 | bug | `Always Allow` widens one specific `rm` into `rm *` and fans a compound line into six rules | commented | [![#64627][b23]][l23] [![#65467][b16]][l16] [![#61441][b24]][l24] | — | — |
| [FB-009](fb-009-mobile-attachment-has-no-path.md) | opencode (iOS) | bug | A phone-attached image has no path, so it cannot be used by tools | filed | [![mobile#4][b26]][l26] [![#67340][b25]][l25] | — | — |
| [FB-010](fb-010-permission-sheet-steals-focus.md) | opencode (iOS) 1.0.178 | bug | Interrupting sheets (permission and question) must not steal focus from the composer | filed | [![mobile#3][b27]][l27] [![#52767][b34]][l34] [![#53957][b31]][l31] [![#68316][b35]][l35] [![#45304][b36]][l36] | [verdict](research/fb-010-upstream-links.md) | — |
| [FB-011](fb-011-question-answers-cannot-carry-media.md) | opencode 2.4.2 | feature request | A question answer cannot carry an image | commented | [![#49404][b28]][l28] | — | — |
| [FB-012](fb-012-time-boxed-questions.md) | opencode 2.4.2 | feature request | Time-boxed questions: proceed with a default, or fork the alternatives | filed | [![#68470][b30]][l30] [![#53957][b31]][l31] [![#57450][b32]][l32] [![#59655][b33]][l33] [comment](https://github.com/anomalyco/opencode/issues/53957#issuecomment-7437795065) | — | — |
| [FB-013](fb-013-always-allow-risk-levels.md) | opencode (mobile) | feature request | `Always Allow` should label each rule's risk and let you choose how broad it is | filed | [![mobile#10][b40]][l40] [comment](https://github.com/anomalyco/opencode/issues/66159#issuecomment-7442316800) [![mobile#3][b27]][l27] [![#66159][b37]][l37] [![#49165][b38]][l38] [![#47369][b39]][l39] [![#64627][b23]][l23] [![#65467][b16]][l16] | — | <img src="images/fb-013-always-allow-slider.jpg" width="240" alt="Four mock panels of the Always Allow sheet with a Broad-Specific slider, saving gh *, gh api *, a repository-scoped pattern, or the issue-scoped pattern"> |
| [FB-014](fb-014-always-allow-granularity-slider.md) | opencode (mobile) | feature request | *Merged into FB-013* — Broad↔Specific slider over the rule `Always Allow` is about to save | merged | — | — | — |

Upstream chips are [shields.io](https://shields.io) badges: the number is the issue/PR,
the colour and text are its **live** GitHub state. Tokens seen here:

| Token | Meaning |
| --- | --- |
| `open` | issue or PR is open |
| `draft` | PR is a draft |
| `closed` | issue closed as completed, or PR closed without merging |
| `merged` | PR merged |
| `not planned` | issue closed as won't-fix — check before filing a duplicate |
| `rejected` | PR closed without merging |

`[b1]`-style definitions (image + target) live below this note.

<!-- upstream: badge image + issue/PR target, per link -->
[b1]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/59623?style=flat-square&label=%2359623&logo=github
[l1]: https://github.com/anomalyco/opencode/issues/59623
[b2]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/61465?style=flat-square&label=%2361465&logo=github
[l2]: https://github.com/anomalyco/opencode/issues/61465
[b3]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/49165?style=flat-square&label=%2349165&logo=github
[l3]: https://github.com/anomalyco/opencode/issues/49165
[b4]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/15497?style=flat-square&label=%2315497&logo=github
[l4]: https://github.com/anomalyco/opencode/issues/15497
[b5]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/15499?style=flat-square&label=%2315499&logo=git-pull-request
[l5]: https://github.com/anomalyco/opencode/pull/15499
[b6]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/63838?style=flat-square&label=%2363838&logo=github
[l6]: https://github.com/anomalyco/opencode/issues/63838
[b7]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/64010?style=flat-square&label=%2364010&logo=git-pull-request
[l7]: https://github.com/anomalyco/opencode/pull/64010
[b8]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/48411?style=flat-square&label=%2348411&logo=github
[l8]: https://github.com/anomalyco/opencode/issues/48411
[b9]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/54008?style=flat-square&label=%2354008&logo=github
[l9]: https://github.com/anomalyco/opencode/issues/54008
[b10]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/64093?style=flat-square&label=%2364093&logo=git-pull-request
[l10]: https://github.com/anomalyco/opencode/pull/64093
[b11]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode-rune/627?style=flat-square&label=%23627&logo=git-pull-request
[l11]: https://github.com/anomalyco/opencode-rune/pull/627
[b12]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode-rune/656?style=flat-square&label=%23656&logo=git-pull-request
[l12]: https://github.com/anomalyco/opencode-rune/pull/656
[b13]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode-rune/982?style=flat-square&label=%23982&logo=git-pull-request
[l13]: https://github.com/anomalyco/opencode-rune/pull/982
[b14]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode-rune/1189?style=flat-square&label=%231189&logo=git-pull-request
[l14]: https://github.com/anomalyco/opencode-rune/pull/1189
[b15]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/65961?style=flat-square&label=%2365961&logo=git-pull-request
[l15]: https://github.com/anomalyco/opencode/pull/65961
[b16]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/65467?style=flat-square&label=%2365467&logo=git-pull-request
[l16]: https://github.com/anomalyco/opencode/pull/65467
[b17]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/47902?style=flat-square&label=%2347902&logo=github
[l17]: https://github.com/anomalyco/opencode/issues/47902
[b18]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/63075?style=flat-square&label=%2363075&logo=github
[l18]: https://github.com/anomalyco/opencode/issues/63075
[b19]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/68055?style=flat-square&label=%2368055&logo=github
[l19]: https://github.com/anomalyco/opencode/issues/68055
[b20]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/68056?style=flat-square&label=%2368056&logo=github
[l20]: https://github.com/anomalyco/opencode/issues/68056
[b21]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode-rune/2322?style=flat-square&label=%232322&logo=github
[l21]: https://github.com/anomalyco/opencode-rune/issues/2322
[b22]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/67371?style=flat-square&label=%2367371&logo=github
[l22]: https://github.com/anomalyco/opencode/issues/67371
[b23]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/64627?style=flat-square&label=%2364627&logo=github
[l23]: https://github.com/anomalyco/opencode/issues/64627
[b24]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/61441?style=flat-square&label=%2361441&logo=github
[l24]: https://github.com/anomalyco/opencode/issues/61441
[b25]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/67340?style=flat-square&label=%2367340&logo=git-pull-request
[l25]: https://github.com/anomalyco/opencode/pull/67340
[b26]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode-mobile/4?style=flat-square&label=%234&logo=github
[l26]: https://github.com/anomalyco/opencode-mobile/issues/4
[b27]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode-mobile/3?style=flat-square&label=%233&logo=github
[l27]: https://github.com/anomalyco/opencode-mobile/issues/3
[b28]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/49404?style=flat-square&label=%2349404&logo=github
[l28]: https://github.com/anomalyco/opencode/issues/49404
[b29]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/51967?style=flat-square&label=%2351967&logo=git-pull-request
[l29]: https://github.com/anomalyco/opencode/pull/51967
[b30]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/68470?style=flat-square&label=%2368470&logo=github
[l30]: https://github.com/anomalyco/opencode/issues/68470
[b31]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/53957?style=flat-square&label=%2353957&logo=github
[l31]: https://github.com/anomalyco/opencode/issues/53957
[b32]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/57450?style=flat-square&label=%2357450&logo=github
[l32]: https://github.com/anomalyco/opencode/issues/57450
[b33]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/59655?style=flat-square&label=%2359655&logo=git-pull-request
[l33]: https://github.com/anomalyco/opencode/pull/59655
[b34]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/52767?style=flat-square&label=%2352767&logo=github
[l34]: https://github.com/anomalyco/opencode/issues/52767
[b35]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/68316?style=flat-square&label=%2368316&logo=git-pull-request
[l35]: https://github.com/anomalyco/opencode/pull/68316
[b36]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/45304?style=flat-square&label=%2345304&logo=github
[l36]: https://github.com/anomalyco/opencode/issues/45304
[b37]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/66159?style=flat-square&label=%2366159&logo=github
[l37]: https://github.com/anomalyco/opencode/issues/66159
[b38]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/49165?style=flat-square&label=%2349165&logo=github
[l38]: https://github.com/anomalyco/opencode/issues/49165
[b39]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode/47369?style=flat-square&label=%2347369&logo=git-pull-request
[l39]: https://github.com/anomalyco/opencode/pull/47369
[b40]: https://img.shields.io/github/issues/detail/state/anomalyco/opencode-mobile/10?style=flat-square&label=mobile%2310&logo=github
[l40]: https://github.com/anomalyco/opencode-mobile/issues/10

Status values: `draft` → `filed` (issue linked) → `accepted` / `declined` / `shipped`, plus `commented` (a re-open request on an existing issue, no new issue).

---

Detail pages: [FB-001](fb-001-permission-prompts-remember-the-answer.md) · [FB-002](fb-002-scrollable-permission-panel.md) · [FB-003](fb-003-permission-modal-fifo.md) · [FB-004](fb-004-capability-recipe-tools.md) · [FB-005](fb-005-find-does-not-scroll-to-match.md) · [FB-006](fb-006-pinned-sessions-not-in-needs-attention.md) · [FB-007](fb-007-hard-deny-malformed-permission-requests.md) · [FB-008](fb-008-always-allow-widens-rm-to-star.md) · [FB-009](fb-009-mobile-attachment-has-no-path.md) · [FB-010](fb-010-permission-sheet-steals-focus.md) · [FB-011](fb-011-question-answers-cannot-carry-media.md) · [FB-012](fb-012-time-boxed-questions.md) · [FB-013](fb-013-always-allow-risk-levels.md) · [FB-014](fb-014-always-allow-granularity-slider.md).
Supporting notes live in [`research/`](research/).
