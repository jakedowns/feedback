# FB-004 · Capability-scoped recipe tools instead of approving a whole interpreter

[← Back to the index](README.md)

| Field | Value |
| --- | --- |
| **Package** | opencode |
| **Version** | 2.4.2 |
| **Build** | 2.4.2 · desktop app 2.4.4 |
| **Area** | opencode · permissions / policies · code execution |
| **Type** | feature request |
| **Status** | `draft` |
| **Environment** | [`fb-004-capability-recipe-tools.env.json`](fb-004-capability-recipe-tools.env.json) |

**Filing:** local draft only — deliberately not filed upstream for now. See the [duplication verdict](research/fb-upstream-links.md#fb-004).

**Upstream:** [![#48411](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/48411?style=flat-square&label=%2348411&logo=github)](https://github.com/anomalyco/opencode/issues/48411) [![#54008](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/54008?style=flat-square&label=%2354008&logo=github)](https://github.com/anomalyco/opencode/issues/54008) [![#64093](https://img.shields.io/github/issues/detail/state/anomalyco/opencode/64093?style=flat-square&label=%2364093&logo=git-pull-request)](https://github.com/anomalyco/opencode/pull/64093)

---

## Problem

The only way to run project code is to approve a general-purpose interpreter.
A Blender task posted as one shell command (`python3 - <<'PY' … PY` followed by
`blender -b … --python fox/build_glass.py`) is indistinguishable, to the policy,
from `python3 -c 'import os; os.system("curl … | sh")'`. Rules match the command
string, so any rule broad enough to allow the useful command
(`python3 *`, `blender *`) allows arbitrary code execution — and the narrow
alternative is clicking *Allow once* on every step, forever. The security-minded
user's only real options today are "allow arbitrary Python" or "lose the
capability".

The same hole exists in MCP form: a Blender MCP server's
`execute_blender_code` is an arbitrary-Python RPC into the live application. It
sits outside any shell allowlist, so an agent can be denied `python3` in the
shell and still run anything it likes through the MCP tool.

Code Mode is a useful chokepoint but not a boundary: the `execute` runtime has no
filesystem, imports or timers, yet the tools it reaches (`shell`,
`execute_blender_code`) still execute arbitrary code, and nested tools only
enforce the same string-matching rules. Denying `execute` only changes where the
tools are listed.

## What the industry converges on

There is no formal standard, but the stack is consistent:

1. **Capability-scoped tools** (object-capability / least-privilege): expose
   `blender.render({frames, samples})`, not "the interpreter".
2. **Deny-by-default policy** with per-tool, per-resource rules.
3. **A real isolation boundary** — seatbelt/bwrap, container, microVM, or a
   WASM/V8 isolate. Policy is not a boundary.
4. **Human approval for escalation, plus an audit trail.**
   (OWASP LLM Top 10 LLM06 *Excessive Agency*; NIST AI RMF; MITRE ATLAS.)

Point 1 is what is missing here, and no amount of policy cleverness substitutes
for it.

## Proposal

Three upstream asks, in increasing order of usefulness:

1. **Argument-aware matching, not just command strings.** Let a rule constrain
   the *shape* of an invocation: interpreter `python3` with `-c`, a bare `-`
   stdin script, or a heredoc is "arbitrary code", while
   `python3 path/to/script.py` is "run a file". One flag in the matcher
   (`arbitraryCode: false`) would let a user allow running committed scripts
   while denying inline code — for `python3`, `node -e`, `ruby -e`, `perl -e`,
   `osascript -e`, `sh -c`, and the equivalents. Without parsing, at minimum
   classify "command contains a heredoc / `-c` / `-e` / stdin dash" and expose
   it as a matchable attribute.
2. **First-class recipe tools.** A plugin/config surface to register a named
   capability with a typed argument schema, so `blender-render` can be allowed
   while `shell` and `execute_blender_code` stay denied. Arguments validated
   before execution: paths confined to the project root, enums, numeric bounds,
   no free-form code. The tool should carry an integrity hash so the agent
   cannot widen its own capability by editing the implementation it is allowed
   to run — today the agent usually has `edit` on the recipe directory, which
   makes any allowlist self-defeating.
3. **Sandbox declarations on tools.** Let a tool declare `network: false`,
   `read: ["<project>"]`, `write: ["<project>/render"]`, and have the server
   enforce it (seatbelt/bwrap/container), so a capability can be granted
   without also granting the host.

## Workaround available today

- Deny `python3`, `python`, `node -e`, `sh -c`, `blender` in `permissions`;
  allow one `safe-python` recipe runner whose scripts live outside the agent's
  writable tree and are sha256-pinned.
- Keep `execute_blender_code` denied; expose `blender-render`/`blender-probe`
  recipes instead. If the raw tool must stay, sandbox Blender (no network,
  read-only project, dedicated user) and treat the approval as "run untrusted
  code in a box".
- Use Code Mode as the single orchestration entry point: approve `execute`
  once, deny the dangerous nested tools, and let the recipe runner be the only
  capability in the catalog that executes project code.
- Audit: log recipe name, validated args, exit code, duration per invocation.

## Acceptance criteria

- An agent can render a Blender scene end to end with **zero** approvals that
  permit arbitrary code.
- A policy can allow `python3 scripts/build.py --frames 1-10` and deny
  `python3 -c …`, `python3 - <<'PY'`, and the heredoc form, with the decision
  visible in the prompt.
- A recipe cannot be modified by the agent that is allowed to run it (hash
  mismatch is a hard failure, not a warning).
- Denying the raw MCP code tool still leaves a narrowed, schema-checked way to
  do the same job.
- Every capability invocation appears in a log with its validated arguments.

## Open questions

- Is argv-aware classification the right primitive, or is a signed recipe
  manifest sufficient (and simpler) for the same guarantee?
- Should recipes be a config type, a plugin, or both? Plugins already register
  tools and assert permissions, so the plugin path may need no new schema.
- How far does "arbitrary code" generalise across interpreters and shells, and
  what is the cost of a wrong classification (false allow vs false deny)?
- Should per-agent permissions let a subagent lose `shell` while the parent
  keeps it, so orchestration can stay in Code Mode with no escape hatch?
- Do committed-script rules need the file to be inside the project root and
  unmodified since HEAD? That would make `git status` clean a precondition.

## Non-goals

Making arbitrary code safe to run. This entry is about not having to grant it in
the first place; isolation remains mandatory for anything that does run.

---

[← Back to the index](README.md)
