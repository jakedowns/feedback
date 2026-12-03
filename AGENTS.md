# This repo: OpenCode feedback

A durable log of feedback, bug reports and feature requests for OpenCode and
OpenCode (Rune), kept as one page per entry instead of scattered session history.

## Layout

```
AGENTS.md                      ← this file (rules for every contributor)
opencode/
  opencode-feedback.md         ← index: one row per entry + live upstream chips
  fb-###-<slug>.md             ← one page per entry, self-contained
  fb-###-<slug>.env.json       ← environment sidecar for that entry
  env.schema.json              ← schema every sidecar is validated against
  images/                      ← screenshots, referenced by relative path
  research/                    ← supporting research (upstream links, feasibility)
```

## Adding an entry

1. **Check upstream first — this is mandatory, not optional.** Before writing a
   new entry or opening an issue, search GitHub for the same issue or feature,
   **including closed, merged, rejected and `not planned` items**. A closed
   "won't fix" is a fact the entry must record, not a reason to skip the check.
   - Repos: [`anomalyco/opencode`](https://github.com/anomalyco/opencode) for
     core, CLI/TUI, permissions, shell, MCP, Code Mode;
     [`anomalyco/opencode-rune`](https://github.com/anomalyco/opencode-rune) for
     the Rune desktop client (find bar, timeline, modals, panes, settings).
     Check both when the symptom could live in either layer.
   - `gh search issues --repo <repo> --include-prs --limit 20 -- "<query>"`
     searches titles **and bodies**, open and closed by default.
   - Search at least three phrasings: the **symptom** ("doesn't scroll"), the
     **component** ("find bar", "permission modal"), and the **feature framing**
     ("remember allow rule"). Add `--state open` for a triage view; never use
     `--state all` (the flag rejects it).
   - Read the best 1–3 candidates before trusting a title:
     `gh issue view <n> --json title,state,state_reason,body,url`.
   - Record the outcome in the index **Upstream** cell and in the entry itself.
     If it is a duplicate, say so explicitly and link it; prefer commenting or
     reopening over filing again. If nothing matches, write "none found" plus
     the queries you ran, so the check is reproducible.
2. **Pick the next ID** (`FB-###`), and a slug that names the problem, not the
   solution: `fb-005-find-does-not-scroll-to-match.md`.
3. **Write the page** with the standard shape: metadata row (Area / Type /
   Status), Upstream line, then `## Problem`, `## Screenshot` (if any),
   `## Expected behaviour` or `## Repro`, `## Proposal`, `## Acceptance criteria`,
   `## Open questions`, `## Non-goals`. Headings start at `##`; the page title is
   `# FB-### · <title>`. Add a backlink to the index at the top and bottom.
4. **Add the index row** to `opencode/opencode-feedback.md` with the ID linked to
   the page, and append its badge/link definitions (`[bN]`/`[lN]`) there.
5. **Name the package and the version, always.** Every entry says which package
   it is about — `opencode` or `opencode (Rune)` — and the version/build that
   exhibited the behaviour. Never leave it implicit in prose; it goes in the
   page metadata and in the sidecar below.
6. **Add the environment sidecar** (see below). Every entry has one, including
   entries written before the convention: backfill with `null` version/build and
   a note rather than inventing a value.
7. **Screenshots** go in `opencode/images/` with a descriptive name, and get a
   caption that states what is wrong in the picture.

### Environment sidecar (mandatory)

Every page has a sibling `<page-slug>.env.json`, validated against
`opencode/env.schema.json`, so a report carries the machine it happened on
without bloating the prose. Fill it from the machine at capture time — never
guess or copy an old value.

Required fields:

| Field | Where it comes from |
| --- | --- |
| `package` | `opencode` or `opencode (Rune)` — same value as the page's Package row |
| `version` / `build` | the app that showed the bug: Rune `0.0.0-dev-528` / `528`; opencode CLI `2.4.2` / `2.4.2` |
| `bundledCli` | when the desktop app bundles its own CLI (`~/Library/Application Support/rune-opencode/cli/<version>-arm64/opencode-cli --version`), otherwise `null` |
| `os` | `sw_vers`: `ProductVersion`, `BuildVersion` |
| `hardware` | `sysctl -n hw.model hw.memsize` plus the chip: e.g. `MacBookAir10,1`, `Apple M1`, `16 GB unified` |
| `experimental` | Settings › Experimental, keyed by the switch's stored name (see `features/settings/src/pages/experimental.rs`): `newNavigation`, `tabGroups`, `sidebarSections`, `sidebarOrganize`, `questionComposer`, `newCodeModeTimeline`, `smoothTimeline`, `readability` |
| `developer` | Settings › Developer switches, e.g. `{ "rewind": true }` |

Rules:

- `null` is a valid value and is better than a plausible one. Add a `notes`
  entry saying why it is unknown.
- The page's metadata table links the sidecar; the sidecar names the `entry` id.
- The sidecar records the environment, not the report: keep the report itself in
  the page.

### Upstream chips

Chips are [shields.io](https://shields.io) badges whose value is the **live**
GitHub state, so the index ages without maintenance:

```
[![#123](https://img.shields.io/github/issues/detail/state/<owner>/<repo>/123?style=flat-square&label=%23123&logo=github)](https://github.com/<owner>/<repo>/issues/123)
```

Use `logo=git-pull-request` for PRs. Tokens you will see: `open`, `draft`,
`closed`, `merged`, `not planned`, `rejected`. The index keeps definitions in
`[bN]`/`[lN]` form; pages inline the URLs because markdown definitions do not
cross files.

## Status values

`draft` → `filed` (issue linked) → `accepted` / `declined` / `shipped`.

Never mark an entry `filed` without the issue/PR URL in its Upstream line.
Keep `draft` while the upstream check is incomplete or the write-up is still
being shaped.

## Style

- One problem per entry; split unrelated asks.
- Lead with the failure the person experiences, then the fix. The evidence
  (screenshot, repro, upstream link) comes before the proposal.
- Quote real UI labels in code spans (`Allow once`, `1/2`, `Request 1 of 3`).
- Preserve prior entries: correct facts by appending, don't rewrite history
  silently. Research notes belong in `opencode/research/`.
- Relative links only, so the log renders on GitHub and offline.
