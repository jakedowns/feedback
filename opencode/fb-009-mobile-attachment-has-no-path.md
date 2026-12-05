# FB-009 · A phone-attached image has no path, so it cannot be used by tools

[← Back to the index](README.md)

| Field | Value |
| --- | --- |
| **Package** | opencode (iOS) |
| **Version** | 1.0.178 |
| **Build** | 178 |
| **Area** | opencode · composer / attachments |
| **Type** | bug |
| **Status** | `filed` |
| **Environment** | [`fb-009-mobile-attachment-has-no-path.env.json`](fb-009-mobile-attachment-has-no-path.env.json) |

**Filed:** [opencode-mobile#4](https://github.com/anomalyco/opencode-mobile/issues/4) — iOS-only surface, so it belongs in the mobile repo rather than core.

**Updates posted:** [comment on #4](https://github.com/anomalyco/opencode-mobile/issues/4#issuecomment-7404213328) — where the bytes live (`session_message.data.files[].data`), and why that is a workaround rather than an interface.

**Upstream:** [![#4](https://img.shields.io/github/issues/detail/state/anomalyco/opencode-mobile/4?style=flat-square&label=%234&logo=github)](https://github.com/anomalyco/opencode-mobile/issues/4) [![#67340](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/67340?style=flat-square&label=%2367340&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/67340)

---

## Correction (2026-12-04)

An earlier version of this entry said the bytes were reachable "by exactly one
consumer: the model's vision input". That was wrong: they are persisted inline, and
a shell on the host can recover them — see
[Where the bytes actually are](#where-the-bytes-actually-are) for the query.

The recovery was verified twice, on two different attachments: the FB-008
permission screenshot, and the 384×384 JPEG attached in this session (50,576 base64
chars → 37,931 bytes, `sha256 32b21c0e…9bd02cea`).

Two things follow:

- **Durability was never the problem.** The missing step is materialisation: writing
  `files[].data` out to the session's attachment directory at send time and putting
  the path on the part. That is a smaller fix than this entry first implied, and
  #67340's `file://` plumbing has somewhere to land once the file exists.
- **The failure mode stands.** Nothing in the agent's tool surface announces "this
  message carries a payload you cannot see as a file". The absence of a path reads as
  absence of data, which is how the first version of this entry got it wrong.

## Problem

An image attached from the iPhone is delivered to the model as an inline blob. The
model can *see* it. Nothing on the server's filesystem corresponds to it, so no tool
can *open* it — and there is no path in the message part to point a tool at.

The agent's only options are therefore: describe the image from vision, or ask the
person to deliver the same bytes a second time, by hand, over a different channel.

## What happened

1. On the iPhone, the user attached a screenshot of a permission prompt, to discuss
   it in the session.
2. The model read the image and could quote it accurately (`Read` header, one path,
   `Won't ask again for: *`, `Always Allow` as the primary button).
3. The image needed to be committed into a repo as evidence. At that point:
   - `~/.local/share/opencode/files/` — no image.
   - the session temp dir (`$TMPDIR/opencode/…`) — no image.
   - `find ~/Desktop ~/Downloads -newermt '-2 hours'` — nothing.
4. The bytes were reachable by the model's vision input, and — only by reading the
   session store directly — by a shell on the host (see
   [Where the bytes actually are](#where-the-bytes-actually-are)). No tool had a
   path to them.
5. The user AirDropped the screenshot from the phone to `~/Downloads/IMG_7668.PNG`,
   and the file could then be read, downscaled, and committed.

So a file the app already held had to travel phone → AirDrop → Mac → repo, because
the app held it in a form only the model could use.

## Why it matters

- **Round trip the user pays for.** The workflow that should be "attach, discuss,
  commit" becomes "attach, discuss, AirDrop, re-find, commit". On the phone that is
  a multi-app detour.
- **Invisible to the agent.** There is no error to report: vision works, so the turn
  succeeds while the artefact is unusable. The agent cannot tell "this image is not
  on disk" without being asked to save it and failing.
- **Nothing to cite.** A screenshot attached in chat cannot become repo evidence,
  commit message material, or a diff, unless someone re-delivers it.

## Where the bytes actually are

The image is not lost — it is inline in the session store, not on the filesystem:

- The host's SQLite store (`~/.local/share/opencode/opencode.db`) keeps the user
  message in `session_message.data`, and that JSON has
  `files: [{ mime: "image/jpeg", data: "<base64>", source: … }]`.
- A shell on the host can recover it:
  `sqlite3 opencode.db "select data from session_message where session_id='…' and seq=N;" | jq -r '.files[0].data' | base64 -D > image.jpg`
- Confirmed 2026-12-04 on the FB-008 screenshot: decoded from
  `session_message.data.files[0].data` and used as repo evidence.

This is a workaround, not the fix. It requires shell access, the same host, the
right `session_id`/`seq`, and knowledge of an internal schema that can change
without notice. A sandboxed or remote agent cannot do it at all. It also shows the
inconsistency clearly: **the model can see the bytes while every tool is blind to
them** — the gap is a missing path, not missing data.

## Relationship to #67340

[#67340](https://github.com/anomalyco/opencode/pull/67340) fixes the adjacent case:
native image attachments that already have a **server-accessible source path** are
sent as `file://` entries so tools can read them. It deliberately keeps inline
behaviour for "native images without a server-accessible source path" — which is
exactly the phone case, where the bytes come from the client and no server path
exists.

That makes this the remaining half, not a duplicate: the desktop/web side gets a
path, the mobile side still gets only a blob.

## Proposal

**Stage a file for every attachment, server-side, at attach time.**

1. On upload, write the bytes to a stable per-session path
   (`<data-dir>/sessions/<session-id>/attachments/<content-hash>.<ext>`), deduplicated
   by hash, removed with the session.
2. Put `path`, `mime` and `size` in the message part alongside the inline blob. The
   blob stays — vision should keep using it — but the part gains a handle tools can
   open.
3. Keep the inline copy as the source of truth for large or remote images; the file
   is an additional accessor, not a replacement, so #49647's "do not upload native
   attachments" behaviour is preserved.
4. Surface the path in the message UI (long-press → copy path), so a person can name
   the file in a prompt.

## Acceptance criteria

- Attach an image on the phone; a file appears under the session's `attachments/`
  directory before the turn runs.
- The agent can `read`, `cp`, commit, or run image tooling on it with no user
  action beyond the original attach.
- The message part carries the path, and the model does not have to guess or probe.
- Deleting the session deletes the staged files; identical images are stored once.
- A model without image input still gets a usable path (today it gets an inline
  attachment it may reject).

## Open questions

- Where do mobile uploads land today? The phone talks to a server on the Mac, so the
  bytes reached this machine — are they only ever in the DB as a blob? (Confirmed:
  they are inline in `session_message.data.files[].data`; no file is written.)
- Should staging be unconditional, or only when the tool set includes something that
  needs a path (image tools, `read`)?
- Does this belong in the same change as #67340, or is it a follow-up that needs the
  upload path to become a normal attachment pipeline first?
- Is a per-session directory the right lifetime, or should attachments outlive the
  session — the screenshot above was needed *after* the message was sent, in a
  different folder.

## Non-goals

Synchronising attachments to the client, or replacing inline/vision delivery.

## Upstream check

`gh search issues --include-prs` in `anomalyco/opencode` (queries: `image
attachment`, `attached image not saved`, `paste image path`, `ios attachment`,
`attachment file tools`) and `anomalyco/opencode-mobile` (queries: `image
attachment`, `attachment path`, `screenshot file`, `airdrop`, `attachment tools`).
The mobile repo has three issues today; none of them is this.

| Issue | State | Relationship |
| --- | --- | --- |
| [#67340](https://github.com/anomalyco/opencode/pull/67340) | open (PR) | Exposes local native image attachments as `file://` for tools. Covers the case with a server-accessible path; explicitly leaves the remote/mobile case inline. |
| [#65005](https://github.com/anomalyco/opencode/issues/65005) | open | Edit/annotate pasted images before sending — composer-side, no file handle. |
| [#64730](https://github.com/anomalyco/opencode/issues/64730) | open | Keep image attachments inline at their position in the composer. |
| [#64273](https://github.com/anomalyco/opencode/issues/64273) | open | Forward image attachments to child sessions — same missing handle, in subagents. |
| [#61229](https://github.com/anomalyco/opencode/issues/61229) | open | Remote sessions show filenames instead of thumbnails — evidence that remote attachment state is already partly lossy. |
| [opencode-mobile#3](https://github.com/anomalyco/opencode-mobile/issues/3) | open | Permission sheet steals focus and puts `Always Allow` under the composer — adjacent: both are desktop surfaces adapted to the phone. |
| [opencode-mobile#4](https://github.com/anomalyco/opencode-mobile/issues/4) | open | **This entry, filed.** |

**Verdict:** filed in `opencode-mobile` as #4. #67340 is the core half and scopes
itself to server-accessible paths; #4 is the phone half it declines.

---

[← Back to the index](README.md)
