# FB-003 · Permission required modal must display in FIFO order

[← Back to the index](README.md)

| Field | Value |
| --- | --- |
| **Package** | opencode (Rune) |
| **Version** | 0.0.0-dev-528 |
| **Build** | 528 · bundled CLI `0.0.0-dev-1391` |
| **Area** | opencode (Rune) · permissions / approvals |
| **Type** | bug |
| **Status** | `filed` |
| **Repro target** | opencode (Electron) `2.4.4` · bundled CLI `opencode v2.4.4` — stacking observed, re-run with distinct commands pending |
| **Environment** | [`fb-003-permission-modal-fifo.env.json`](fb-003-permission-modal-fifo.env.json) |

**Filed:** [#2322 — Permission modal replaces the open request instead of queueing it](https://github.com/anomalyco/opencode-rune/issues/2322) (refiled from the Electron report, [#68056](https://github.com/anomalyco/opencode/issues/68056), after confirming the client was Rune)

**Updates posted:** Electron 2.4.4 — [comment on #68056](https://github.com/anomalyco/opencode/issues/68056#issuecomment-7394068616) · Rune 0.0.0-dev-528 — [comment on #2322](https://github.com/anomalyco/opencode-rune/issues/2322#issuecomment-7394123062)

**Upstream:** [![#63838](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/63838?style=flat-square&label=%2363838&logo=github)](https://github.com/anomalyco/opencode/issues/63838) [![#64010](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/64010?style=flat-square&label=%2364010&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/64010)

---

## Problem

In OpenCode (Rune), when more than one permission request arrives in
the same session, a newly arriving request takes over the modal that is already
on screen. The person is mid-read — possibly mid-scroll through a long command
(see FB-002) — and the content under their cursor is swapped for something else.
The request they were answering is pushed aside, and it is no longer obvious
which request the buttons currently apply to.

That is a correctness problem, not just an annoyance: **Allow once** is a
decision about a specific command, and a modal that silently changes its payload
makes it possible to approve the wrong thing.

## Screenshot

![timeline listing Canary subagent 1 and Canary subagent 2 as started, a single "Read 1 file", then both completed](images/fb-003-rune-subagents-timeline.png)

The race setup on the Rune build: both canary subagents start in the same turn and
finish. The two permission cards that stacked over each other during this run are
not listed in the timeline at all, so it cannot be used afterwards to reconstruct
order, or even that a request was pending — the evidence for the stacking is the
modal itself, not this list.

## Expected behaviour

- The modal is a **single-slot, first-in-first-out queue**. The request that
  arrived first is displayed first and stays displayed until it is resolved
  (allowed, denied, or cancelled by its session ending).
- A request arriving while a modal is open does **not** replace it, does not
  steal focus, and does not reset its scroll position or expander state.
- Queued requests wait and are shown one at a time, in arrival order, as each
  earlier one is answered.
- The queue is visible: a counter on the modal (`Request 1 of 3`) makes it clear
  that answering this one brings up another.
- Resolution is bound to the request it was shown for — answering the modal must
  never answer a request that was queued behind it.

## Repro plan — Electron 2.4.4 (canary build)

**Session provenance matters.** A session is served by the CLI that created it.
The session used for the Rune tests reports `session_v2.version = 0.0.0-dev-1391`
even while the Electron app is open, so its permission path is Rune's, not
Electron's. Start the canary session **inside the Electron app** (its service is
`2.4.4`) or the test exercises the wrong build. It cannot be driven from a Rune
session: different service, different session store.

Verified on this machine (2026-12-03):

| Build | Where |
| --- | --- |
| `2.4.4` | `/Applications/OpenCode.app` (`CFBundleShortVersionString`) |
| `opencode v2.4.4` | `~/Library/Application Support/ai.opencode.desktop/cli/2.4.4-arm64/opencode-cli` |
| `opencode v2.4.2` | `opencode` on `PATH` — **not** what the app runs |
| `0.0.0-dev-528` (Rune) · bundled CLI `0.0.0-dev-1391` | `/Applications/OpenCode (Rune).app` |

**If no modal appears at all**, the session is bypassing the permission layer:
Code Mode's nested tool calls have been observed to run shell commands with no
prompt even when no rule allows them. Disable Code Mode for the test (deny
`execute`) or use a session where `shell` is a direct tool.

Goal: decide whether a second request **replaces** the open modal, and whether the
origin (main session vs subagent) changes the answer. Canaries are unique command
names so a prompt cannot be satisfied by a saved wildcard, and they live inside
the workspace so no `external_directory` prompt masks the shell prompt.

The kit (canaries, prompts, observation table) is staged at
`~/fb-repro/REPRO.md`, so the person driving the app only has to open that folder.

### 0. Confirm the service

App bundle is `2.4.4`, and the session's version is **not** a `dev-` string. A
session showing `0.0.0-dev-1391` belongs to Rune — close it and create the
session from the Electron window instead.

### 1. Prepare

```sh
cd ~/fb-repro
mkdir -p one two
ln -sf /bin/echo one/abcanary-alpha
ln -sf /bin/echo two/abcanary-beta
ln -sf /usr/bin/curl one/abcanary-gamma
ln -sf /usr/bin/curl two/abcanary-delta
```

**One directory per racer, and pass a per-run tag.** A shell card renders the
whole command line — path *and* arguments — so `./one/abcanary-alpha --run=A1` is
identifiable where two `abcanary-*` names in one folder were not. Directory cards
are the exception: they render the matched pattern, so two paths under the same
folder look identical even when the requests differ. Keep the canaries inside the
workspace (an `external_directory` prompt would otherwise mask the shell prompt)
and always invoke them by their folder-qualified path.

Open the Electron app on `~/fb-repro` as the workspace, start a **new session**,
and confirm no saved rule covers `abcanary-*` (Settings → permissions, or simply
re-run with `a2`/`b2` names after each test).

### 2. Preconditions

- **Code Mode off** for the session: deny `execute`. Otherwise nested shell calls
  skip approval and no modal is exercised.
- No rule covering `abcanary-*` or `*`.
- Know which surface you are looking at. A **shell** card names the concrete
  command; a **directory** card names the matched pattern (`/etc/*`,
  `~/.local/share/opencode/*`). Judge order and replacement only on shell cards —
  directory cards cannot distinguish two different paths, so they cannot prove a
  swap or a queue.

### 3. Test A — same session, two requests

Prompt:

> Run `./one/abcanary-alpha --run=A1` and `./two/abcanary-beta --run=B1` at the
> same time as two separate shell calls, then report both outputs.

Watch the modal **before answering**: record the path shown, whether the text
switches to the other path, and whether any counter (`1 of 2`) appears.

### 4. Test B — subagent request vs main request

Prompt:

> Spawn a subagent that runs `./one/abcanary-gamma --version`. While it is
> running, run `./two/abcanary-beta --run=B2` in this session. Report both.

Watch which path appears first, and whether the main-session prompt is displaced
by the subagent's (or vice versa).

### 5. Test C — two subagents

Prompt:

> Start two subagents at once: one runs `./one/abcanary-gamma --version`, the
> other runs `./two/abcanary-delta --version`.

### 6. Record for each test

| Field | What to capture |
| --- | --- |
| Canary path | which folder-qualified path the card showed first — this is what identifies the racer |
| Switch? | did the path change before you answered? from what to what? |
| Counter | any `1 of 2` / `Request 1 of 3`, or none |
| Origin | does the prompt name the session / subagent? |
| Service | `2.4.4` app build (Settings → About); a `dev-` version means the session is Rune's, i.e. the wrong service |

Expected: FIFO — first path stays until answered, then the second. Any of these is
a bug: the path changing while you are still reading, only one path ever appearing
with no second request behind it, a wildcard instead of the command on a *shell*
card, or no way to tell which session asked.

### 7. If it reproduces

Send back the order sequence (e.g. `a1 → b1` vs `b1 → a1`), whether the swap was
before or after an answer, and a short screen recording if possible. That is
enough to turn this from "unconfirmed" into a minimal repro.

## Proposal

1. Per-session FIFO queue of pending permission requests in the main process;
   the renderer subscribes to the head of the queue only.
2. Answering the head pops it and reveals the next one; if the queue is empty the
   modal closes and focus returns to where it was before the first prompt.
3. Queue badge + "3 waiting" line in the header; keep the buttons in the same
   place between requests so muscle memory doesn't misfire.
4. Do not animate the payload swap in a way that suggests it is the same request;
   a brief "next request" transition is enough.
5. If the same session queues several requests for the *same* command, keep them
   distinct entries rather than collapsing them — the FIFO order is the contract.

## Edge cases

- Session ends / is interrupted while its request is queued: drop the queued
  entries for that session without showing them.
- Request cancelled (timeout or abort): it leaves the queue without stealing the
  display from the current head.
- Window closed and reopened with requests still pending: the queue survives and
  still shows in arrival order.
- Multiple sessions pending at once: this entry only specifies same-session
  ordering; cross-session ordering is an open question below.

## Acceptance criteria

- Two requests fired back-to-back in one session produce two modal displays in
  the order they were raised; the second never appears before the first is
  answered.
- The modal's scroll position and expanded/collapsed state do not change while
  it is the one being displayed.
- Answering a modal always resolves the request currently displayed, never a
  queued one.
- Counter reflects the true number of pending requests for that session.
- No second permission surface ever occludes the open one: a request arriving while
  another is displayed must not cover it, and the person must never have to dismiss
  an unrelated card to find a pending one.

## Open questions

- Should the queue be global across sessions (one app-level FIFO) or one queue
  per session with the app picking one session to show? Global FIFO is simpler
  to reason about, but a long queue in one session could starve another.
- Should queued requests be inspectable ahead of time (a small "up next" list) or
  is the counter enough?
- Any interaction with FB-002's collapsed command view — should expansion state
  be remembered per queue entry?


## Test log (2026-12-03, Rune 0.0.0-dev-528)

Two controlled pairs were run against a live session, with a human watching the modal:

| Test | Setup | Result |
| --- | --- | --- |
| Same session | One child session fired two shell requests at once (`AB-PAIR-A`, `AB-PAIR-B`) | First prompt stayed until answered, then the second appeared — FIFO held, no replacement |
| Cross session | Two child sessions requested reads of `/etc/shells` and `/etc/services` at once | Both prompts rendered as **`/etc/*`** — indistinguishable, so order and replacement could not be judged |
| Canary (shell) | `/tmp/abcanary-*` symlinks to `echo` and `curl`, names matching no saved rule | All four ran with **no prompt at all** — the shell tool appears session-wide auto-approved, so this surface cannot be exercised from agent tooling |

Findings:

- **The prompt shows the matched rule, not the request.** `/etc/*` in place of the concrete path (and `python3 *` in place of the command) makes two requests look identical, so the reported "it switched" can be neither confirmed nor ruled out from the UI.
- **No origin label.** A main-session request and a subagent request render the same way; the person cannot tell which is which.
- **Modal stacking is real in another form.** A `question` card opened on top of an open permission request and hid it during the test.

A follow-up comment with these results is drafted but **not posted**; the public issue stays at the original report for now. *(Superseded — posted 2026-12-03 as [comment 7393229407](https://github.com/anomalyco/opencode-rune/issues/2322#issuecomment-7393229407), after the 2.4.4 and Rune stacking runs below.)*

### 2026-12-03 — provenance check, test handed to the app

Every run above happened in a session created by **Rune** (`0.0.0-dev-1391`
sidecar). That limits what the table can support:

- "FIFO held" describes Rune's path only. It does not clear or convict Electron
  2.4.4, which was never the service answering.
- "No prompt at all" for the canaries is Rune's auto-approval, not evidence that
  2.4.4 suppresses the request. The two must not be read together.

Confirmed builds: app `/Applications/OpenCode.app` = `2.4.4`, bundled CLI
`…/cli/2.4.4-arm64/opencode-cli` reports `opencode v2.4.4`; the `opencode` on
`PATH` is `2.4.2` and is irrelevant. Rune is `0.0.0-dev-528` with bundled CLI
`0.0.0-dev-1391`.

Consequence: the test must run in a session **created inside the Electron app**,
which this session cannot reach (separate service, separate session store). The
canary workspace, the three prompts and a fillable observation table are staged
at `~/fb-repro/REPRO.md`, with Code Mode off as a precondition so nested calls
cannot skip the prompt. Status stays `filed` until that run reports back.

### 2026-12-03 — Electron 2.4.4, two subagents: reproduced as stacking

The app-created session reported `2.4.4` in Settings → About, so this is the
first result from the service the issue is actually filed against.

Setup: two subagents asked for permission at nearly the same time (the Test C
shape), canaries in the workspace. Result: **the two cards stacked** — the second
request rendered over the first and hid it. This was not a text swap inside one
card.

Consequences for the report:

- The defect class holds on 2.4.4, with a different mechanism than the filing's
  wording. "Replaces the open request" understates it: the earlier request stays
  pending but becomes **invisible**, and nothing on screen says another request
  exists underneath.
- The queue counter matters more than it looked: without one, a person cannot
  know the hidden card is there.
- Still unrecorded: whether the covered request survives and is answerable once
  the top card is dismissed, and what the top card actually displayed (command vs
  rule). Both go in the next observation.

Source for this run (environment table, Code Mode setup, method, limits):
[`research/fb-003-electron-results.md`](research/fb-003-electron-results.md).

### 2026-12-03 — Rune retest, two subagents: stacking reproduces

- Session: Rune `0.0.0-dev-528` (the `dev-1391` service).
- Setup: canaries as symlinks to `/bin/echo`, called with **distinct args** so the
  request text would name the racer: `./.fb-canary/abcanary-one --who=subagent-1
  --run=A1` and `./.fb-canary/abcanary-two --who=subagent-2 --run=A2`, one per
  subagent, launched in the same turn.
- Observed: **two cards stacked**, one covering the other — the same failure as
  2.4.4, now on the Rune build.
- The open card showed **neither the canary path nor the `--who`/`--run` args**, so
  neither the command nor the requester was identifiable. Giving each request a
  unique invocation does not fix attribution while the card renders the matched
  rule instead of the request.
- Code Mode was not actually off for this run: a `tool.use: execute` deny was
  written to the project config, but config is read at service start and the
  session predates the file. Direct `shell` calls still prompted, which is what
  made the race observable.

### 2026-12-03 — path-distinct race: FIFO held, and the card does show the command

- Canaries moved into distinct directories: `.fb-canary/one/abcanary-alpha` and
  `.fb-canary/two/abcanary-beta`, still `/bin/echo` symlinks, still one direct
  `shell` call per subagent, launched in the same turn.
- Result: the card printed **the concrete path and its arguments**, and the two
  requests were shown **one after another** — alpha stayed until it was answered,
  then beta. FIFO held.
- This narrows the earlier "indistinguishable" finding. Shell requests *do* render
  the command line, so distinct commands are distinguishable and queue readably.
  The cards that collapsed to a rule (`/etc/*`, `/tmp/*`,
  `~/.local/share/opencode/*`) were **directory** requests, where the card shows
  the matched path pattern instead of the command.
- Still open: two identical requests remain impossible to tell apart, which is the
  one condition under which "it switched" can look true when nothing moved. The
  2.4.4 stacking observation was made on identical-looking cards and should be
  re-run with path-distinct commands before it is called a reproduction.

### 2026-12-03 — approval order audit: later requests approved first

Evidence for the "I answered them in order" complaint, from the local session
store (`~/.local/share/opencode/opencode.db`, `session_part`). Method: for direct
`shell` calls in subagent sessions, `ran` is stamped when the call starts and
`completed` after approval and exit, so for instant commands (`echo`,
`curl --version`) `completed - ran` is the approval wait. Only pairs raised
within 3 s of each other, from different child sessions, both held >3 s (a human
was present) are counted.

| Pair | Raised apart | Held | Finished apart | Approved first |
| --- | --- | --- | --- | --- |
| `c2` / `d2` | 1268 ms | 8.5 s / 6.0 s | 1305 ms | **`d2` (later)** |
| `e1` / `f1` | 1454 ms | 6.9 s / 4.7 s | 957 ms | **`f1` (later)** |
| `e2` / `f2` | 7 ms | 5.9 s / 5.3 s | 669 ms | `f2` (later) |
| `two` / `one` | 162 ms | 3.8 s / 4.7 s | 1110 ms | `two` (first) |
| `two` / `one` | 518 ms | 23.1 s / 25.8 s | 3096 ms | `two` (first) |
| `alpha` / `beta` | 467 ms | 9.0 s / 11.8 s | 3187 ms | `alpha` (first) |

**3 of 6 pairs: the later request was approved and finished first**, by 0.7–1.3 s.
That is long enough to be a separate decision, short enough to be a person
clicking whatever card is in front of them — consistent with the newer request
occupying the top of the stack.

Caveats: completion time is a proxy for approval, valid only for instant
commands; 46 subagent sessions ran today but only 15 made direct `shell` calls,
because Code Mode paths leave no per-call row. No pair finished within 400 ms of
the other while being raised >500 ms apart, so this is not evidence of one click
releasing two requests — it is sequential approval in the wrong order.

## Non-goals

Changing which requests are raised, or auto-answering anything without a click.

---

[← Back to the index](README.md)
