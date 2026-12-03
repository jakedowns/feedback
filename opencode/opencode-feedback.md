# OpenCode feedback

Feedback and feature requests for [OpenCode](https://opencode.ai), kept here as a
durable record rather than scattered across session history.

Each area has one file. The index below is the canonical list; details live under
**Entries**.

## Index

| ID | Area | Type | Title | Status | Screenshot |
| --- | --- | --- | --- | --- | --- |
| FB-001 | opencode | feature request | Permission prompts should offer to remember the answer once you keep giving it | draft | — |
| FB-002 | opencode | bug | Permission request panel needs to be scrollable when a large script is posted | draft | <img src="images/fb-002-permission-panel-scroll.jpg" width="240" alt="permission requested panel needs to be scrollable when a large script is posted e.g. blender mcp python script in screenshot"> |
| FB-003 | opencode | bug | Desktop app: permission required modals must display in FIFO order, never superseding the open one | draft | — |

Status values: `draft` → `filed` (issue linked) → `accepted` / `declined` / `shipped`.

## Entries

### FB-001 · Permission prompts should offer to remember the answer

**Area:** opencode · permissions / approvals
**Type:** feature request
**Status:** draft

#### Problem

Every tool call not already covered by a permission rule asks again — even when
the user has approved the exact same thing ten times in a row. The prompt is
binary (approve / deny) and forgets immediately, so a repetitive workflow
(`git status`, `npm test`, `ls`) costs ten identical clicks. OpenCode already
knows the acceptance rate for that command; it just doesn't use it.

Original sketch as submitted:

> "this shell command has been request 10x today. you have hit approve once 10x.
> that's a 100% acceptance rate. consider approving for 60m|1h|24w|permanently
> for session|permanently for workspace/project|permanently globally"

#### Proposal

When the same command keeps getting approved, the prompt should say so and offer
to widen the rule instead of asking the same question an eleventh time.

Suggested prompt copy:

> `git status --short` has been approved 10 times today (10 / 10).
> Keep answering this one by hand, or stop asking?

Buttons: **Allow once** (default) · **Allow for a while…** · **Allow in this
project** · **Allow everywhere** · **Deny**. The middle option expands into the
duration/scope grid below; nothing is written until the rule text is shown.

#### Option matrix

Two independent axes matter, and the original list mixed them: **scope** (what
the rule covers) and **lifetime + storage** (how long it applies, and which file
it lands in). Storage is the part people actually care about — a "permanent"
rule is either project-local or global, and that is a real decision.

| Choice | Scope | Lifetime | Stored in |
| --- | --- | --- | --- |
| Allow once | the exact command | this call | nothing |
| Allow for this session | the exact command | until OpenCode exits | session state |
| Allow for 1 hour | the exact command | 1 hour | session state |
| Allow for 24 hours | the exact command | 24 hours, survives restarts | project state (timestamped) |
| Allow in this project | a pattern the user picks | until the rule is removed | project config (`opencode.json`) |
| Allow everywhere | a pattern the user picks | until the rule is removed | global config (`~/.config/opencode`) |

Scope selector, shown only for the persistent options:

| Scope | Example rule | Fits |
| --- | --- | --- |
| Exactly this command | `git status --short` | one-off scripts |
| This program's subcommand | `git status *` | the common case |
| This program | `git *` | power users, risky |
| This tool, any argument | `bash` … | almost never; requires a second confirm |

Notes on the original phrasing, before it goes upstream:

- `60m` and `1h` are the same duration — collapse to one.
- `24w` is ambiguous (24 weeks? 24 hours, i.e. "a day"?). Split into an
  explicit `1 hour` / `24 hours` pair.
- "permanently for session" is contradictory: a session rule ends when the
  session ends. It should read "for this session".
- "permanently for workspace/project" and "permanently globally" are the good
  ones, and need a third column: *which file gets the rule*. A user who writes
  to the global config by accident has granted something everywhere, forever.

#### Behaviour

- Count approvals per **normalized** command (program + subcommand, arguments
  collapsed) rather than per raw string, so `git status` and `git status --short`
  feed the same counter.
- Threshold default 3 identical approvals, configurable; the hint appears above
  the normal prompt, never instead of it.
- Declining the hint does not reset the counter, but it silences the hint for
  that command for the rest of the session.
- After a rule is written, show a one-line confirmation naming the file
  (`added to opencode.json`) with an undo affordance.

#### Safety

- Never offer widening for commands flagged destructive: `rm -rf`,
  `sudo`, `git push --force`, `curl … | sh`, anything reading credentials.
- "Allow everywhere" needs an explicit second confirmation.
- Always display the literal rule text and destination path before writing.
- Prefer the narrowest pattern that still covers the observed approvals.

#### Open questions

- Should the counter be per session, or per project across sessions? (Per
  project is more useful; it also needs pruning so old counts don't linger.)
- Should the hint ever pre-select a non-default button? (Probably not — the
  default should stay "Allow once".)
- Does any of this belong in the CLI/TUI prompt as well as the desktop app?

#### Non-goals

Auto-approving anything without a click, or changing existing permission
semantics for rules the user has explicitly configured.

### FB-002 · Permission request panel needs to be scrollable when a large script is posted

**Area:** opencode · permissions / approvals
**Type:** bug
**Status:** draft

#### Problem

When a permission is requested for a long command — a multi-line shell script,
or a Blender MCP Python script pasted as one `python3 - <<'PY' … PY` heredoc —
the request panel grows to fit the whole command instead of staying inside the
window. The command body has no scroll container of its own, so on a normal
sized window:

- the tail of the command is cut off below the viewport;
- the last lines run *under* the **Deny · Allow always · Allow once** button row,
  so the person cannot read the part of the command nearest the decision;
- the panel itself doesn't scroll, so there is no way to reach the hidden text
  except resizing the window or making the app full-screen.

A permission prompt is exactly the place where the user is expected to read what
they are about to approve. Hiding the tail — which is where the destructive bit
usually lives (`| sh`, `rm -rf`, the last shell step in a chained script) — is a
correctness problem, not just a layout annoyance.

#### Screenshot

![permission requested panel needs to be scrollable when a large script is posted e.g. blender mcp python script in screenshot](images/fb-002-permission-panel-scroll.jpg)

A Blender render/finishing script posted as a single shell command. The panel
extends past the window, the bottom lines (`ffmpeg …`, `echo ok`) are covered by
the action buttons, and no scrollbar is offered.

#### Proposal

1. **Give the command body its own scroll region.** Cap it at a fraction of the
   viewport (e.g. `max-height: 50vh`, growing only while the window allows) and
   make it the scrollable element, with a visible scrollbar that appears on
   hover or when content overflows.
2. **Pin the action row as a footer outside that scroll region**, so Deny /
   Allow always / Allow once never move and never cover text. Add bottom padding
   equal to the footer height so the last line is reachable, and a soft gradient
   at the scroll boundary so it's obvious more content exists.
3. **Collapse the command by default when it is long.** Show the first ~10 lines
   plus a "… 74 more lines" expander, and keep the footer visible in both states.
   Truncation must show **head *and* tail** (first N and last N lines), never
   only the head, so the end of a chained script is still reviewable at a glance.
4. **Report the size** next to the title: `Run shell commands · 96 lines`, so the
   person knows how much there is before expanding.
5. **Keyboard and wrapping.** PageUp/PageDown and wheel/trackpad scroll the
   command body only; the dialog still closes on Esc. Long single lines wrap at
   the panel width rather than clipping horizontally.

#### Acceptance criteria

- A 200-line command never pushes the action row off-screen, at any window
  height down to the app's documented minimum.
- The command body scrolls independently and always shows a scrollbar when it
  overflows.
- The collapsed summary states the total line count and can be expanded without
  the footer jumping around.
- The final line of the command is readable while the buttons are visible.
- Deny is reachable by keyboard without scrolling the command body.

#### Open questions

- Should the collapsed view default to on for every long command, or only above
  a threshold (e.g. 15 lines / 1200 characters)?
- Does the same overflow happen in the CLI/TUI prompt and in the web app, or is
  this desktop-layout specific?
- Should very long *outputs* in the same panel (e.g. tool result previews) use
  the same scroll/footer treatment for consistency?

#### Non-goals

Changing what a command does, or making the prompt dismissible without a
decision.

### FB-003 · Permission required modal must display in FIFO order

**Area:** opencode · desktop app (Electron) · permissions / approvals
**Type:** bug
**Status:** draft

#### Problem

In the desktop (Electron) app, when more than one permission request arrives in
the same session, a newly arriving request takes over the modal that is already
on screen. The person is mid-read — possibly mid-scroll through a long command
(see FB-002) — and the content under their cursor is swapped for something else.
The request they were answering is pushed aside, and it is no longer obvious
which request the buttons currently apply to.

That is a correctness problem, not just an annoyance: **Allow once** is a
decision about a specific command, and a modal that silently changes its payload
makes it possible to approve the wrong thing.

#### Expected behaviour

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

#### Proposal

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

#### Edge cases

- Session ends / is interrupted while its request is queued: drop the queued
  entries for that session without showing them.
- Request cancelled (timeout or abort): it leaves the queue without stealing the
  display from the current head.
- Window closed and reopened with requests still pending: the queue survives and
  still shows in arrival order.
- Multiple sessions pending at once: this entry only specifies same-session
  ordering; cross-session ordering is an open question below.

#### Acceptance criteria

- Two requests fired back-to-back in one session produce two modal displays in
  the order they were raised; the second never appears before the first is
  answered.
- The modal's scroll position and expanded/collapsed state do not change while
  it is the one being displayed.
- Answering a modal always resolves the request currently displayed, never a
  queued one.
- Counter reflects the true number of pending requests for that session.

#### Open questions

- Should the queue be global across sessions (one app-level FIFO) or one queue
  per session with the app picking one session to show? Global FIFO is simpler
  to reason about, but a long queue in one session could starve another.
- Should queued requests be inspectable ahead of time (a small "up next" list) or
  is the counter enough?
- Any interaction with FB-002's collapsed command view — should expansion state
  be remembered per queue entry?

#### Non-goals

Changing which requests are raised, or auto-answering anything without a click.
