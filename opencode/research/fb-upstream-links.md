# Upstream links for OpenCode feedback entries

Repo: [anomalyco/opencode](https://github.com/anomalyco/opencode) (sst/opencode redirects here).
Method: `gh search issues --repo anomalyco/opencode --include-prs` (default state = open + closed), then `gh issue view` / `gh pr view` on the best hits.
Captured: 2026-12-03.

## Summary table

| ID | Upstream | Notes |
| --- | --- | --- |
| FB-001 | [#59623](https://github.com/anomalyco/opencode/issues/59623) `open` · [#61465](https://github.com/anomalyco/opencode/issues/61465) `open` · [#49165](https://github.com/anomalyco/opencode/issues/49165) `open` | #59623 is the closest: asks for allow-once / allow-in-session / always-in-project / always-globally, i.e. the same scope+lifetime matrix. #61465 adds time-limited approvals (30m/1h/3h/5h/1d/1w). #49165 adds the scope axis (exact command vs pattern) at the moment of granting. None of them has the missing piece: counting repeat approvals and *proposing* the widening after N identical answers. |
| FB-002 | [#15497](https://github.com/anomalyco/opencode/issues/15497) `closed` (same desktop bug, closed not planned) · [#15499](https://github.com/anomalyco/opencode/pull/15499) `closed` (unmerged fix: constrain height + scroll body) | #15497 is the same failure with the same repro (a `python - <<'PY'` heredoc): the modal grows and pushes Deny/Allow always/Allow once out of view. Closed as NOT_PLANNED on 2026-04-30, and the accompanying PR #15499 was closed unmerged, so the desktop behaviour described in FB-002 can still reproduce. #28191 (open) is adjacent: TUI prompt height/expanded-state config, not the desktop scroll region. |
| FB-003 | [#63838](https://github.com/anomalyco/opencode/issues/63838) `closed` (replacement bug, subagent variant) · [#64010](https://github.com/anomalyco/opencode/pull/64010) `open` (in-flight fix, no FIFO counter) | #63838 reports exactly the symptom (a new request replaces the unanswered one on screen; Enter answers the wrong request) but for a main-session request superseding a *child-session* one, and it explicitly notes that two requests in the same session already preserve the first prompt. #64010 fixes that case by pinning the displayed request. No issue found for the same-session desktop queue/FIFO counter described in FB-003. |
| FB-004 | [#48411](https://github.com/anomalyco/opencode/issues/48411) `open` (sandbox+permissions, no argv rules) · [#54008](https://github.com/anomalyco/opencode/issues/54008) `closed` (interpreter/wrapper bypass) · [#64093](https://github.com/anomalyco/opencode/pull/64093) `open` (draft MXC sandbox) | #48411 is the broad parent ask: sandboxed execution limiting filesystem/network/process even when approved; it does not ask for argument-aware matching or capability/recipe tools. #54008 documents the matching gap FB-004 targets (`bash -c`, `sh -c`, `node -e`, `python -c` and other wrappers slip past rules written for the inner command) and was closed NOT_PLANNED. #64093 is a draft PR adding an opt-in OS sandbox (Seatbelt/bubblewrap) for the shell tool; #67011 (open PR) is the related sandbox-core architecture. Nothing found for typed recipe tools / integrity hashes / per-tool capability declarations. |

Paste-ready "Upstream" cells:

```text
FB-001  [#59623](https://github.com/anomalyco/opencode/issues/59623) `open` · [#61465](https://github.com/anomalyco/opencode/issues/61465) `open` · [#49165](https://github.com/anomalyco/opencode/issues/49165) `open`
FB-002  [#15497](https://github.com/anomalyco/opencode/issues/15497) `closed` · [#15499](https://github.com/anomalyco/opencode/pull/15499) `closed` (unmerged scroll/footer fix)
FB-003  [#63838](https://github.com/anomalyco/opencode/issues/63838) `closed` · [#64010](https://github.com/anomalyco/opencode/pull/64010) `open` (in-flight fix, no queue counter)
FB-004  [#48411](https://github.com/anomalyco/opencode/issues/48411) `open` · [#54008](https://github.com/anomalyco/opencode/issues/54008) `closed` · [#64093](https://github.com/anomalyco/opencode/pull/64093) `open` (draft)
```

## Duplication verdicts

### FB-001

**Not a duplicate.** #59623 already asks for session / project / global
persistence, so filing that much again would be noise; the approval-count
trigger, the "10/10 accepted" hint, and the proposed-widening UX are not covered
anywhere. **Action:** file as an extension that references #59623, #61465 and
#49165.

### FB-002

**Effectively a duplicate of #15497.** Same modal, same overflow, same heredoc
repro; it was closed NOT_PLANNED with an unmerged fix (#15499). **Action:**
comment on #15497 with the current screenshot and version to request a re-open,
rather than filing a new issue.

### FB-003

**Partially covered; file narrowly.** #63838 + #64010 cover "a new request must
not replace the one being answered" for the subagent case and are essentially
the same contract. FB-003's distinct, still-unfiled parts are the same-session
FIFO ordering guarantee, the `Request 1 of 3` counter, and the
no-focus/scroll-reset requirement on desktop. **Action:** file it as the
remaining slice, not as a re-report.

### FB-004

**Not a duplicate.** #48411 owns "add a sandbox"; #54008 is a bypass bug report
that was closed without action. Argument-aware classification (`-c` / `-e` /
heredoc / stdin vs `script.py`), capability-scoped recipe tools with typed
schemas and hashes, and per-tool network/read/write declarations are all
unfiled. **Action:** keep the local draft only; no upstream filing at this
time.

## Actions taken (2026-12-03)

| Entry | Verdict | Action | Artifact |
| --- | --- | --- | --- |
| FB-001 | file (extension, not duplicate) | New issue in `anomalyco/opencode` | [#68055](https://github.com/anomalyco/opencode/issues/68055) |
| FB-002 | duplicate of #15497 | Re-open request as a comment on the closed issue | [#15497 comment](https://github.com/anomalyco/opencode/issues/15497#issuecomment-7389851382) |
| FB-003 | file narrowly (remaining slice) | New issue in `anomalyco/opencode-rune` (refiled after the client was confirmed) | [#2322](https://github.com/anomalyco/opencode-rune/issues/2322) |
| FB-004 | not a duplicate | Kept as a local draft only; deliberately not filed | — |

## JSON evidence

```json
[
  {"entry":"FB-001","number":59623,"type":"issue","state":"OPEN","title":"[FEATURE]:  Add more granular command approval options for project and global persistence","url":"https://github.com/anomalyco/opencode/issues/59623","createdAt":"2026-10-27T13:16:37Z","closedAt":null},
  {"entry":"FB-001","number":61465,"type":"issue","state":"OPEN","title":"permissions: add time-limited approvals (30m/1h/3h/5h/1d/1w) between once and always","url":"https://github.com/anomalyco/opencode/issues/61465","createdAt":"2026-11-03T18:01:12Z","closedAt":null},
  {"entry":"FB-001","number":49165,"type":"issue","state":"OPEN","title":"[FEATURE]: Add a way to choose \"exact command\" vs. \"pattern\" when granting always-allow","url":"https://github.com/anomalyco/opencode/issues/49165","createdAt":"2026-09-15T12:33:58Z","closedAt":null},
  {"entry":"FB-001","number":25720,"type":"issue","state":"CLOSED","stateReason":"NOT_PLANNED","title":"[FEATURE]: \"Allow for prompt\" when permission request","url":"https://github.com/anomalyco/opencode/issues/25720","createdAt":"2026-05-04T14:47:52Z","closedAt":"2026-07-05T03:09:53Z"},
  {"entry":"FB-001","number":10754,"type":"pr","state":"CLOSED","merged":false,"title":"feat(permission): persist 'always' approvals to disk","url":"https://github.com/anomalyco/opencode/pull/10754","createdAt":"2026-01-27T00:29:12Z","closedAt":"2026-05-15T03:14:09Z"},

  {"entry":"FB-002","number":15497,"type":"issue","state":"CLOSED","stateReason":"NOT_PLANNED","title":"Permission modal hides action buttons when tool description wraps (desktop)","url":"https://github.com/anomalyco/opencode/issues/15497","createdAt":"2026-02-28T22:45:13Z","closedAt":"2026-04-30T03:05:16Z"},
  {"entry":"FB-002","number":15499,"type":"pr","state":"CLOSED","merged":false,"title":"fix(desktop): keep permission actions visible with long copy","url":"https://github.com/anomalyco/opencode/pull/15499","createdAt":"2026-02-28T23:06:06Z","closedAt":"2026-04-30T06:48:06Z"},
  {"entry":"FB-002","number":28191,"type":"issue","state":"OPEN","title":"FEATURE: TUI permission prompt - configurable default height and expanded state","url":"https://github.com/anomalyco/opencode/issues/28191","createdAt":"2026-05-18T16:23:01Z","closedAt":null},
  {"entry":"FB-002","number":58671,"type":"pr","state":"CLOSED","merged":false,"title":"feat(tui): scroll permission diff with pageup and pagedown","url":"https://github.com/anomalyco/opencode/pull/58671","createdAt":"2026-10-24T09:46:11Z","closedAt":"2026-11-24T22:15:13Z"},

  {"entry":"FB-003","number":63838,"type":"issue","state":"CLOSED","stateReason":"COMPLETED","title":"tui: new main-session permission replaces an unanswered child request","url":"https://github.com/anomalyco/opencode/issues/63838","createdAt":"2026-11-13T19:53:33Z","closedAt":"2026-11-27T12:18:18Z"},
  {"entry":"FB-003","number":64010,"type":"pr","state":"OPEN","merged":false,"draft":false,"title":"fix(tui): keep the shown permission when another arrives","url":"https://github.com/anomalyco/opencode/pull/64010","createdAt":"2026-11-15T02:30:40Z"},
  {"entry":"FB-003","number":3976,"type":"pr","state":"CLOSED","merged":false,"title":"Fix permission modal scroll issue when permissions stack","url":"https://github.com/anomalyco/opencode/pull/3976","createdAt":"2025-11-06T05:47:22Z","closedAt":"2025-11-11T07:05:00Z"},

  {"entry":"FB-004","number":48411,"type":"issue","state":"OPEN","title":"[FEATURE]: Better execution permissions and sandboxing","url":"https://github.com/anomalyco/opencode/issues/48411","createdAt":"2026-09-11T01:26:04Z","closedAt":null},
  {"entry":"FB-004","number":54008,"type":"issue","state":"CLOSED","stateReason":"NOT_PLANNED","title":"bash permission patterns match only each command's own text, so a wrapper passes a deny rule written for the inner command","url":"https://github.com/anomalyco/opencode/issues/54008","createdAt":null,"closedAt":"2026-10-09T19:49:51Z"},
  {"entry":"FB-004","number":64093,"type":"pr","state":"OPEN","merged":false,"draft":true,"title":"feat(core): sandbox agent shell commands with MXC","url":"https://github.com/anomalyco/opencode/pull/64093","createdAt":"2026-11-15T15:47:49Z"},
  {"entry":"FB-004","number":67011,"type":"pr","state":"OPEN","merged":false,"draft":false,"title":"feat(core): add experimental agent sandbox core architecture for Linux & macOS","url":"https://github.com/anomalyco/opencode/pull/67011"},
  {"entry":"FB-004","number":53434,"type":"issue","state":"CLOSED","title":"Add an `mcp` permission key (allow / ask / deny per MCP server and tool pattern)","url":"https://github.com/anomalyco/opencode/issues/53434","createdAt":"2026-10-05T20:32:38Z","closedAt":"2026-10-08T20:40:32Z"},
  {"entry":"FB-004","number":60350,"type":"issue","state":"OPEN","title":"TUI permission prompt for MCP tools doesn't show the call arguments","url":"https://github.com/anomalyco/opencode/issues/60350","createdAt":"2026-10-29T19:39:50Z"}
]
```

## Search queries run

Queries that returned hits (repo: anomalyco/opencode, issues + PRs, open + closed):

- FB-001: `always allow`, `permission persist`, `permission allowlist`, `permission rule`, `approval count`, `approve every time`
- FB-002: `permission scroll`, `permission panel`, `permission truncated`, `permission required modal`
- FB-003: `permission queue`, `multiple permission requests`, `permission modal`, `permission replaced`, `second permission request`
- FB-004: `arbitrary code execution`, `sandbox`, `capability permission`, `mcp permission`, `bash permission pattern`, `deny python`, `tool arguments schema`

Queries that returned **no** results (so they are not missing evidence):

- FB-001: `permission remember`, `permission granularity shell`, `save permission rule prompt`, `prompt remember choice`, `repeatedly approve same command`, `remember this command`, `too many permission prompts`
- FB-002: `long command permission`, `permission overflow`, `permission dialog long`, `command body scroll`, `permission details scroll desktop`, `desktop permission long script`, `scroll permission prompt`, `permission content not scrollable`, `permission prompt cut off`, `view full command`
- FB-003: `permission prompt overwritten`, `permission dialog stacking`, `queue approvals`, `permission dialog replaced`, `permission prompt focus steal`, `permission prompt replaced while reading`, `permission requests stack`, `same session permission queue order`
- FB-004: `capability permissions`, `shell command pattern granularity`, `command allowlist granularity`, `sandbox tool permissions`, `heredoc permission`, `interpreter arbitrary code`, `tool capability`

Note on the `--state` flag: `gh search issues` does not accept `all` (only `open`/`closed`); omitting it searches both, which is what was done here.
