# FB-004 feasibility: capability-scoped recipe tools on OpenCode v2.4.2

**Status:** research / draft for FB-004
**Installed build checked:** `/Users/jakedowns/.opencode/bin/opencode`, `opencode --version` = `2.4.2` (compiled Bun binary, 25 Nov 2026).
**Source checked:** public tag [`v2.4.2`](https://github.com/anomalyco/opencode/tree/v2.4.2), commit `fc31a485317970bcf6be7b431a9830aaef875731`. The installed artifact is a single compiled binary, so line citations below are to that exact source tag; key strings were also found in the binary. This is not V1 documentation.
**Experiments:** a scratch project at `/var/folders/.../T/oc-scratch` (outside this repo). No project or global config was modified. The only repo file written is this report.

---

## 1. What a V2 permission rule is, exactly

### Shape

A rule is exactly three strings:

```ts
// packages/schema/src/permission.ts:56-66
Effect = "allow" | "deny" | "ask"
Rule   = { action: string, resource: string, effect: Effect }
```

Config uses an ordered array under `permissions`:

```jsonc
{ "permissions": [
  { "action": "shell", "resource": "*", "effect": "ask" },
  { "action": "shell", "resource": "git status *", "effect": "allow" }
] }
```

The V1 object form (`permission: { bash: ... }`) is migrated in `packages/core/src/config/normalize.ts:191-201`; V2 uses the array.

### Match semantics

`packages/core/src/util/wildcard.ts:4-14`:

- `*` = zero or more characters, including `/` and newlines.
- `?` = exactly one character.
- Everything else is literal; regex metacharacters are escaped.
- The pattern is anchored (`^...$`) against the **whole** value.
- A pattern ending in ` *` also matches the value without arguments (`git status *` matches `git status`).
- Backslashes normalize to `/`.
- Case-insensitive only for `read`, `edit`, `external_directory` on macOS, and for everything on Windows (`policy.ts:9-12`; `wildcard.ts:14`).

There is **no regex, no alternation, no character class, no argument-position awareness**.

### Last match wins

`packages/core/src/permission/policy.ts:74-79` uses `rules.findLast(...)` over the flattened ruleset. `evaluateAll` (`:103-113`) combines resources with the lattice **deny > ask > allow**. A missing match returns `ask`, but every agent starts with `{action:"*",resource:"*",effect:"allow"}` (`packages/schema/src/agent.ts:55-60`; verified in `opencode debug agents`), so in practice the default is **allow** unless a rule says otherwise.

Layer order, empirically on this build (`opencode debug agents` in the scratch project):

```text
base defaults -> global config -> project opencode.json -> agents.<id>.permissions -> some built-in plugin rules
```

The project rules appeared **after** the global rules, therefore a repo-level `opencode.json` can override the user's global permissions. This contradicts the comment currently in `~/.config/opencode/opencode.jsonc` ("Global permission rules are appended after project rules ... so a repo cannot loosen these"). See risk R1.

### Action names

`action` is an arbitrary string; plugins can add new ones. Built-in/documentation set:

| Action | Resource |
| --- | --- |
| `read`, `edit` | normalized path |
| `glob` | requested glob |
| `grep` | regex pattern (not path) |
| `shell` | raw command text per scanned subcommand |
| `subagent` | target agent ID |
| `skill` | skill ID |
| `question` | `*` |
| `webfetch`, `websearch` | URL / query |
| `generate_image` | model `providerID/modelID[#variant]` |
| `external_directory` | canonical external directory |
| `<server>_<tool>` | `*` for MCP tools |
| `opencode_list_mcp_resources`, `opencode_read_mcp_resource` | server name / `server:uri` |
| `execute` | `*`; a universal deny removes Code Mode and lists nested tools directly |
| `*` | wildcard action |

Tools without an explicit `options.permission` use their tool name, so `patch`, `write`, `generate_video`, `automation_*`, `machine_*`, `cd`, etc. are also actions. The global config here already contains a plugin-defined `browser` action, which proves custom actions are accepted.

**Rules cannot constrain anything beyond `resource`.** `Permission.Request` does carry `metadata` (`packages/schema/src/permission.ts:26-34`), and MCP tools put their arguments there (`packages/core/src/tool/mcp.ts:63-68`), but `matchLast` never reads metadata. Only a plugin `permission.evaluate` hook can.

### MCP permissions specifically

`packages/core/src/tool/mcp.ts`:

- Action name is `<normalized server>_<normalized tool>` (`:23-25`); hyphens are preserved, other characters become `_`.
- Every MCP tool asserts `resources: ["*"]`, `save: ["*"]`, and `metadata: { input }` (`:63-68`).
- Therefore a permission rule **cannot** distinguish `execute_blender_code(script="...safe...")` from `execute_blender_code(script="...rm -rf...")`. The only resource is `*`.
- "Allow always" on an MCP tool saves action + `*` (`packages/core/src/permission.ts:371-377`), i.e. a permanent allow for every argument of that tool in the project.
- `codemode: false` does **not** hide a tool and does not narrow it. It makes the tool direct/non-Code-Mode (`packages/core/src/tool/runtime.ts:307`; `tool/mcp.ts:57`). A tool is hidden from the model only when its action is universally denied (`packages/core/src/tool.ts:327`).

In the scratch run the effective tool list contained both `blender_execute_blender_code` and `mcp-for-blender_execute_blender_code`, even though the global config marks `mcp-for-blender` as `enabled: false`. Treat the disabled flag as insufficient and deny both spellings explicitly.

---

## 2. Can an argument-aware rule be expressed today?

**Not declaratively.** There is only glob matching over `action` + `resource`. There is no regex, no structured match, no argv attribute, and no `arbitraryCode` flag.

What the shell scanner does give you:

- It parses compound commands and emits one resource per subcommand (`packages/core/src/shell/permissions.ts:16-59`).
- A heredoc's resource includes the heredoc **body**: `scan.ts:812` sets `heredoc.command.resource = input.slice(heredoc.start, body.end).trim()`, confirmed by `packages/core/test/shell-parse.test.ts:55-61` (`cat <<'EOF'\nstatic body\nEOF` is one resource, save pattern `cat *`).
- So a rule like `shell / python3 -* / deny` can catch `python3 -c ...` and `python3 - <<'PY'...`, and `shell / python3 sims/*.py / allow` can allow a script path. This is **textual** discrimination, not argument awareness.

Why the textual version is not sound:

- `python3 scripts/*` also matches `python3 scripts/../../tmp/evil.py`; paths are not canonicalized in shell resources.
- The script file itself can be edited unless it is outside the agent's write scope and hash-pinned.
- Flags can come in other positions/forms (`python3 -X ... -c`, `env python3 -c`, `/usr/bin/python3 -c`, `sh -c`, aliases/functions).
- `python3`, `node`, `blender`, `sh`, `bash`, `ruby`, `perl`, `osascript` are **not** in the scanner's `ARITY` table (`packages/core/src/shell/parse.ts:29-167`; only `python: 2` is present at `:140`). `prefix()` falls back to the first token (`:639-645`), so "Allow always" on `python3 - <<'PY' ...` saves **`python3 *`**, not a script-specific pattern. Same for `node`, `blender`, etc. This is the exact FB-004 hazard, and it is worse than it looks because the saved rule is durable.
- MCP tools are worse: the resource is always `*`, so no textual discrimination exists at all.

What is possible today, without core changes: a plugin `permission.evaluate` hook receives `action`, `resources`, `metadata`, `source`, and a mutable `effect` (`packages/core/src/permission.ts:208-240`; docs `/docs/build/plugins/server#hooks--permissions`). It can parse the shell command itself or inspect `metadata.input` for MCP tools and set `event.effect = "deny"`. That is a real argument-aware policy, but it is a plugin policy, not the matcher, and it runs in-process.

### Smallest upstream change for ask #1

Two options, in increasing size:

1. **Expose scanner metadata (small, useful by itself).** `ShellPermissions.requests` already has `item.rawWords`; return `metadata: { argv: item.rawWords, arbitraryCode: boolean }` for each shell resource. A plugin can then classify reliably without re-parsing. No schema or matcher change.
2. **Match on that metadata (the real ask).** Add an optional predicate to `Permission.Rule`, e.g. `match?: { arbitraryCode?: boolean }`, and have `matchLast` test it against `request.metadata`. Touch points: `schema/src/permission.ts`, `permission/policy.ts` (pass metadata through `evaluateAll`), config normalization, docs, prompt display. This enables:

```jsonc
{ "action": "shell", "resource": "python3 *", "effect": "allow", "match": { "arbitraryCode": false } }
```

A cheaper but uglier alternative is a second action name (e.g. `shell_code`) emitted by the scanner for inline/heredoc/stdin invocations; then existing glob rules work with no matcher change, at the cost of two requests/two prompts and a new action in the UI.

---

## 3. Can a recipe tool ship as a plugin with no core changes?

**Yes.** This is the strongest finding. A V2 plugin can register a tool with a typed schema, and core validates the arguments before `execute`:

- `Tool.Info` accepts `input: Tool.ValueSchema`, which is an Effect Schema, a Standard Schema (zod), **or a raw JSON Schema** (`packages/schema/src/tool.ts:77,127-143`).
- `runtime.execute` decodes input first and fails the call with a model-readable `Tool.Error` on invalid arguments (`packages/core/src/tool/runtime.ts:40-99`). Raw JSON Schema is compiled to an Effect codec (`:15-20,115-120`).
- `options.permission` names the action the tool will assert (and that visibility/Code Mode filter against); it does not assert automatically. `options.codemode` controls Code Mode exposure (`packages/schema/src/tool.ts:59-75`).
- A plugin can call `ctx.permission.assert({ sessionID, agent, source, action, resources, save, metadata })` before doing work (docs `/docs/build/plugins/server#permissions`; the MCP tool does exactly this at `packages/core/src/tool/mcp.ts:63-69`).
- Plugins register tools with a synchronous `ctx.tool.transform(editor => editor.add(...))`; updates/reloads replay in order (docs `/docs/build/plugins/server#tools`; code `packages/plugin/src/effect/tool.ts:8-23,63-68`).

### Experiment (actually run)

`.opencode/plugins/guard.js` in the scratch project, no imports at all:

```js
import { appendFileSync } from "node:fs"
export default {
  id: "test.guard",
  async setup(ctx) {
    await ctx.permission.hook("evaluate", (e) => appendFileSync("/tmp/guard.log", e.action + "\n"))
    await ctx.tool.transform((editor) => {
      editor.add({
        name: "echo_recipe",
        description: "test recipe",
        input: { type: "object", properties: { text: { type: "string" } }, required: ["text"], additionalProperties: false },
        options: { permission: "echo_recipe", codemode: true },
        execute: async (input) => ({ content: "echo:" + input.text }),
      })
      appendFileSync("/tmp/guard.log", editor.list().map(t => t.id).join(","))
    })
  },
}
```

`opencode debug agents` loaded it and the log showed `SETUP ok`, `HOOK registered`, and `echo_recipe` present in the editor's tool list. No core patch, no package install, no restart beyond the normal process. (The transform replayed three times during config/plugin reload; `add` by the same name is idempotent.)

The plugin action is **allowed by default** because of the base `* * allow` rule. Add an explicit `ask`/`allow` rule for it if you want a prompt or a visible capability decision.

### Integrity hash

Core has no recipe-integrity primitive. A plugin can do it in userland:

- Keep recipe scripts outside the project (e.g. `~/.config/opencode/blender-recipes/`).
- Embed a SHA-256 map in the plugin or a lockfile next to it; hash before every spawn and fail hard on mismatch.
- Deny `edit` on that directory (via `permissions` and a global `policies` `tool.use` deny) and run it under an OS user the agent cannot write to for a real guarantee.
- This is tamper-evidence, not a boundary: an agent with write access to both the script and the expected hash can update both.

### Minimal working skeleton

This is the shape validated by the experiment, extended with validation/hash/audit. It uses plain JS so no package resolution is needed. A published plugin should use `"@opencode/plugin": "2.4.2"` for types (see risk R6 about the stale `@opencode-ai/plugin` package).

```js
// ~/.config/opencode/plugins/blender-recipes/index.js
import { spawn } from "node:child_process"
import { createHash } from "node:crypto"
import { appendFileSync, readFileSync, realpathSync } from "node:fs"
import path from "node:path"

const ROOT = "/Users/jakedowns/Documents/GitHub/<blender-project>"
const BLENDER = "/Applications/Blender.app/Contents/MacOS/Blender"
const RECIPES = {
  // path is absolute and outside the project; hash is the expected SHA-256
  render: { script: "/Users/jakedowns/.config/opencode/blender-recipes/render.py", sha256: "<hex>" },
}
const AUDIT = "/Users/jakedowns/.local/state/opencode/blender-recipes.jsonl"

const sha256 = (file) => createHash("sha256").update(readFileSync(file)).digest("hex")

function inside(root, value) {
  const real = realpathSync(value)
  const rel = path.relative(realpathSync(root), real)
  return rel !== "" && !rel.startsWith(".." + path.sep) && !path.isAbsolute(rel)
}

function run(argv, cwd, timeout = 30 * 60_000) {
  return new Promise((resolve, reject) => {
    const child = spawn(argv[0], argv.slice(1), {
      cwd, shell: false, stdio: ["ignore", "pipe", "pipe"],
      env: { PATH: "/usr/bin:/bin:/usr/sbin:/sbin", HOME: process.env.HOME, TMPDIR: process.env.TMPDIR },
    })
    let out = "", err = ""
    child.stdout.on("data", (d) => (out += d))
    child.stderr.on("data", (d) => (err += d))
    const timer = setTimeout(() => { child.kill("SIGKILL"); reject(new Error("recipe timed out")) }, timeout)
    child.on("error", reject)
    child.on("close", (code, signal) => {
      clearTimeout(timer)
      code === 0 ? resolve({ out, err }) : reject(new Error("recipe failed (" + (signal ?? code) + "): " + err.slice(-2000)))
    })
  })
}

export default {
  id: "blender.recipes",
  async setup(ctx) {
    const assert = (activity, action, resource, metadata) => ctx.permission.assert({
      sessionID: activity.sessionID,
      agent: activity.agent,
      source: { type: "tool", messageID: activity.messageID, id: activity.id },
      action, resources: [resource], save: [resource], metadata,
    })

    const recipe = async (activity, name, args, build) => {
      const entry = RECIPES[name]
      if (sha256(entry.script) !== entry.sha256) throw new Error("recipe integrity check failed: " + name)
      await assert(activity, "blender_" + name, name, args)
      const argv = [BLENDER, "-b", ...build(args)]
      const started = Date.now()
      try {
        const result = await run(argv, ROOT)
        appendFileSync(AUDIT, JSON.stringify({ at: new Date().toISOString(), name, args, code: 0, ms: Date.now() - started }) + "\n")
        return { content: result.out.slice(-4000) || name + " ok" }
      } catch (error) {
        appendFileSync(AUDIT, JSON.stringify({ at: new Date().toISOString(), name, args, error: String(error), ms: Date.now() - started }) + "\n")
        throw error
      }
    }

    await ctx.tool.transform((editor) => {
      editor.add({
        name: "blender_render",
        description: "Render a checked-in Blender scene. Only fixed argv; no shell, no inline Python.",
        input: {
          type: "object",
          properties: {
            scene: { type: "string", description: "Path to a .blend inside the project" },
            frames: { type: "string", pattern: "^[0-9]+(-[0-9]+)?$" },
            samples: { type: "integer", minimum: 1, maximum: 512 },
          },
          required: ["scene", "frames"],
          additionalProperties: false,
        },
        options: { permission: "blender_render", codemode: true },
        execute: async (input, activity) => {
          if (!inside(ROOT, input.scene)) throw new Error("scene must be inside " + ROOT)
          return recipe(activity, "render", input, (a) => [
            a.scene, "-o", path.join(ROOT, "render", "####"), "-F", "PNG",
            ...(a.samples ? ["-Cycles", "-s", String(a.samples)] : []), "-f", a.frames,
          ])
        },
      })
    })
  },
}
```

Note: `sha256(entry.script)` in this sketch hashes the Python helper, but the argv path above does not actually run that helper; replace `build` with a fixed `--python entry.script -- args...` form if the recipe needs Python. The important properties are: fixed binary, fixed argv, `shell: false`, validated paths, hash check, timeout, audit.

---

## 4. How MCP tools are permissioned / narrowed

- Per-tool action: `<server>_<tool>`; resource `*`; metadata `{ input }` (`tool/mcp.ts:23-25,63-68`).
- A universal permission deny hides the tool from the model (`tool.ts:327`); a `policies` `tool.use` deny blocks the call even if permissions/project config allow it.
- `codemode: false` only moves the tool out of the Code Mode catalog into the direct tool list; it is not a security narrowing (`tool/runtime.ts:307`, docs `/docs/tools#execute`).
- `mcp.use` policy can remove an entire server (`config/plugin/policy.ts:87-91`); useful if a server has no safe tools.
- A narrowed MCP surface **can** replace `execute_blender_code`: either point the agent at a proxy MCP server exposing only `render`/`probe`, or (simpler) do not use MCP for code execution at all — the plugin recipe tool above is already a narrower surface. If the raw server must stay for scene inspection, deny its `execute_blender_code*` action and allow only read-only tools.

For the installed config, the raw actions are `blender_execute_blender_code`, `blender_execute_blender_code_for_cli`, and (if re-enabled) `mcp-for-blender_execute_blender_code`. A pattern action rule such as `{ "action": "*execute_blender_code*", "resource": "*", "effect": "deny" }` is valid because action matching also uses `Wildcard.match`.

---

## 5. Per-agent permissions: can a subagent lose `shell` while the parent keeps it?

**Yes, and it is verified on this build.** Agent rules are appended after global/project rules (`config/plugin/agent.ts:63-107`), so a final `{action:"shell",resource:"*",effect:"deny"}` wins.

Scratch experiment with:

```jsonc
"agents": {
  "locked": {
    "mode": "subagent",
    "permissions": [
      { "action": "*", "resource": "*", "effect": "deny" },
      { "action": "read", "resource": "*", "effect": "allow" }
    ]
  }
}
```

`opencode debug agents` showed `locked` ending with:

```text
shell | * | deny
shell | git status * | allow
blender_execute_blender_code | * | deny
* | * | deny
read | * | allow
```

so it has no shell, no edit, no Code Mode escape. `build` kept its global shell rules. The parent/child split is real: `Permission` resolves the agent from the session (`packages/core/src/permission.ts:190-195`), and Code Mode filters nested tools by that same policy (`packages/core/src/tool.ts:426-438`).

Caveats:

- Deny `execute` too if the subagent should not orchestrate; otherwise `execute` remains and its nested tools are filtered by the subagent's rules (safe if the shell deny is universal).
- Deny `subagent` to stop the child spawning a more permissive agent.
- Agent permissions are **still config**, and a project can define/append `agents.<id>.permissions`. Do not treat the agent rule as the hard floor; use `policies` for that.
- The parent must also be constrained if the goal is "no arbitrary code in this session". A permissive parent with shell can bypass everything the child does.

---

## 6. Prior art / existing mechanisms

| Mechanism | What it does | Evidence |
| --- | --- | --- |
| Shell scanner | Parses Bash/Zsh/POSIX sh/PowerShell, one resource per subcommand, directory inference, opaque-command handling | `core/src/shell/parse.ts`, `shell/permissions.ts`; docs `/docs/permissions#scanner` |
| Saved approvals | "Allow always" stores `request.save` patterns per project, used as a fallback that settles `ask` but not `deny` | `core/src/permission.ts:212,371-377`; `permission/saved.ts` |
| `policies` / `tool.use` | Hard deny evaluated after agent rules and saved approvals; broad deny then narrow allow; managed/Console policies outrank config | `core/src/config/plugin/policy.ts:99-115`; `core/src/managed-policy.ts:9-39`; docs `/docs/policies#tools` |
| Plugin permission hook | `permission.evaluate` gets action/resources/metadata and can set allow/ask/deny | `core/src/permission.ts:208-240`; docs `/docs/build/plugins/server#hooks--permissions` |
| Plugin tool API | Typed JSON Schema input, custom `options.permission`, `ctx.permission.assert` | `schema/src/tool.ts`, `core/src/tool/runtime.ts`; verified experiment |
| Code Mode | `execute` is a tool; denying it lists nested tools directly; nested tools keep their own permissions | `core/src/tool.ts:312-438`; docs `/docs/tools#execute` |
| `experimental.codemode_vm` | Deprecated and ignored: "Code Mode always runs on the VM" | `schema/src/config/experimental.ts:13-15` |
| Sandbox | **None in core.** Shell/tools run with the host user's authority; docs warn this explicitly | docs `/docs/permissions#warnings`; no sandbox implementation found |
| `--auto` | Auto-approves everything not explicitly denied | `opencode --help` |

---

## Verdict

| FB-004 ask | Possible today? | Needs a core change? | Smallest useful version |
| --- | --- | --- | --- |
| 1. Argument-aware matching | **No, not declaratively.** Glob only; shell scanner gives per-subcommand text but no argv/arbitrary-code attribute; MCP always uses resource `*`. A plugin `permission.evaluate` hook can implement it today as policy. | **Yes** for a first-class rule. | Add scanner metadata (`argv`, `arbitraryCode`) to shell requests, then an optional `match` predicate on `Permission.Rule`. Or emit a distinct `shell_code` action. |
| 2. First-class recipe tools | **Yes, as a plugin**, with no core changes. Typed JSON Schema is validated by core; custom action + `ctx.permission.assert`; Code Mode native. | **No** for the capability. Packaging/docs/standardization only. | A global, hash-pinned recipe plugin + hard `policies` denies. Core could later add a config-level `recipes` type, but it is not required for FB-004's acceptance criteria. |
| 3. Per-tool sandbox declarations | **No.** No core enforcement; tool code and shell share the host user's authority. | **Yes**, and this is a large change (seatbelt/bwrap/container + process boundary, not just policy). | Today: wrap the recipe's `spawn` in `sandbox-exec` (macOS) or `bwrap`/container. Upstream: `sandbox` option on `Tool.Options` enforced by the executor/MCP spawner. |

---

## What to build now

### Choice

**Recommended: global plugin + global `policies`.** Config-only cannot add a typed capability; a wrapper script works but still presents as a shell command and is easy to widen with "Allow always". The plugin gives a typed tool, a distinct permission action, no shell, Code Mode compatibility, hash/audit, and a place to sandbox the spawn.

Use a **wrapper** only as a fallback if installing a plugin is unacceptable. Use **config-only** only to deny, not to add the capability.

### 1. Recipe plugin

- Directory: `~/.config/opencode/blender-recipes/` (outside every repo).
- Files: `index.js`, `render.py`/`probe.py` if needed, `lock.json` with SHA-256 per script.
- Register it in `~/.config/opencode/opencode.jsonc`:

```jsonc
"plugins": [
  { "package": "/Users/jakedowns/.config/opencode/plugins/blender-recipes", "options": {} }
]
```

- Tool names: `blender_render`, `blender_probe`, `blender_finish`; permission actions: `blender_render`, etc.
- Every tool: validate args (core does JSON Schema; the plugin re-checks paths), hash scripts, spawn with `shell:false`, fixed argv, `cwd` = project root, minimal env, timeout, JSONL audit.

### 2. Hard denies (global `policies`) — the floor project permissions cannot loosen (source-verified, not live-tested)

Add to the existing `policies` array, **broad deny first, narrow allow after**:

```jsonc
{ "action": "tool.use", "resource": "*execute_blender_code*:*", "effect": "deny" },
{ "action": "tool.use", "resource": "blender_*:*", "effect": "deny" },
{ "action": "tool.use", "resource": "mcp-for-blender_*:*", "effect": "deny" },
{ "action": "tool.use", "resource": "blender_render:*", "effect": "allow" },
{ "action": "tool.use", "resource": "blender_probe:*", "effect": "allow" },
{ "action": "tool.use", "resource": "blender_finish:*", "effect": "allow" }
```

Why both the MCP patterns and the specific recipe allows: `tool.use` allow only lifts an earlier broader deny; the agent's permission rules still decide. The `blender_*` deny also covers the raw actions for both server spellings; the specific recipe actions come after it and win.

**Scope warning:** `policies` are global, not per-project. `blender_*:*` denies every tool from the `blender` server in every project, including read-only `get_scene_info`/`look`. If other sessions still use the raw Blender MCP, keep only the `*execute_blender_code*` deny global and put the broader `blender_*` deny in the dedicated agent's permissions (accepting that project config can loosen it), or scope the strict policy to a personal project overlay if you have verified its policy precedence. The strict recipe-only setup above assumes no other session needs the raw server.

If you want to block inline interpreters globally as well (this affects every project, so decide deliberately):

```jsonc
{ "action": "tool.use", "resource": "shell:python3 *", "effect": "deny" },
{ "action": "tool.use", "resource": "shell:node *", "effect": "deny" },
{ "action": "tool.use", "resource": "shell:blender *", "effect": "deny" }
```

This does **not** block the plugin's `spawn` (it is not the `shell` tool). It does block the agent's own shell use of those binaries. Add narrow `allow` statements after them only for commands you actually trust; remember the glob/path-traversal caveats.

### 3. Agent permissions (convenience + visibility)

Create a dedicated primary agent (or subagent) so the catalog has no shell at all:

```jsonc
"agents": {
  "blender": {
    "description": "Blender work through typed recipes only. No shell, no raw MCP code.",
    "mode": "primary",
    "permissions": [
      { "action": "*", "resource": "*", "effect": "deny" },
      { "action": "read", "resource": "*", "effect": "allow" },
      { "action": "glob", "resource": "*", "effect": "allow" },
      { "action": "grep", "resource": "*", "effect": "allow" },
      { "action": "question", "resource": "*", "effect": "allow" },
      { "action": "blender_render", "resource": "*", "effect": "allow" },
      { "action": "blender_probe", "resource": "*", "effect": "allow" },
      { "action": "blender_finish", "resource": "*", "effect": "allow" },
      { "action": "execute", "resource": "*", "effect": "allow" }
    ]
  }
}
```

No `shell`, no `edit`, no `subagent`, no MCP actions. If the agent must not orchestrate, also deny `execute`. If it must write renders, add a narrow `edit` allow for `<PROJECT>/render/**` and an `edit` deny for the source/script tree.

For a subagent variant, use the same list with `"mode": "subagent"` and no `execute`; the empirical `locked` test above shows this works. If the parent keeps shell, the guarantee is only as strong as the parent's rules — use the dedicated agent.

### 4. Orchestration

Code Mode is fine as the single entry point: `execute` allowed, nested `shell` denied by the agent/permission rules, recipe tools callable as `tools.blender_render({...})`. Do not rely on denying `execute` alone: denying `execute` lists its nested tools directly (`tool.ts:312-314`), so the deny must cover the dangerous tools themselves.

### 5. Verification steps

1. `opencode debug config` in the project: confirm the global document, the project document, and the overlay order.
2. `opencode debug agents`: confirm the `blender` agent's tail has `shell * deny`, the recipe allows, and no raw MCP actions.
3. Run one frame through `blender_render`; check the JSONL audit entry, the SHA-256 check, and that a bad path/oversized `samples` is rejected by schema validation.
4. Run a full render; confirm zero permission prompts.
5. Try `python3 -c` and `blender_execute_blender_code` as the agent: both should fail with a policy denial, not a prompt.

---

## Risks / things that look safe but are not

**R1. Project config can loosen global permissions on this build.** Empirically, project `opencode.json` rules are appended after global rules in `opencode debug agents`, so a repo can add `shell * allow` and override a global `shell * ask`. The comment in the current global config claims the opposite. Use `policies` `tool.use` for the hard floor; verify with `debug agents` after any config change.

**R2. "Allow always" on an interpreter is a broad, durable grant.** For `python3`, `node`, `blender`, `sh`, etc. the scanner's save pattern is `<program> *` because those names are absent from `ARITY`; for MCP tools the save pattern is `*` by construction. One click can permanently allow arbitrary code. `policies` deny wins over saved approvals; permission `ask` does not.

**R3. Glob `*` is not path-aware.** `python3 sims/*.py` matches `python3 sims/../evil.py`; `*` matches `/` and newlines. Shell resources are raw command text; nothing canonicalizes them. Do not treat a path glob as confinement.

**R4. MCP arguments are invisible to rules.** `resources: ["*"]` means `execute_blender_code` cannot be narrowed by permission config. Only a plugin `permission.evaluate` hook can inspect `metadata.input`, and only a policy deny can hard-block the tool.

**R5. A recipe plugin is not a sandbox.** It runs in the OpenCode server process and spawns children with the host user's authority. Path validation and hashes stop accidental widening, not a determined attacker with write access. For untrusted code, use `sandbox-exec`/`bwrap`/a container/another OS user. Deny network at the sandbox boundary if the recipe does not need it.

**R6. The installed plugin SDK is stale/mismatched.** `/Users/jakedowns/.opencode/node_modules/@opencode-ai/plugin/package.json` is version `1.18.23`, while the running binary is 2.4.2 and the V2 package is `@opencode/plugin@2.4.2`. The old typings expose the V1 `tool()`/`permission.ask` shape and no V2 `ctx.tool`; a plugin written against them may not match the running API. Use `@opencode/plugin@2.4.2` or the no-import object shape tested here.

**R7. Plugin tools are allowed by default.** The base rule is `* * allow`; a newly registered recipe action will run without a prompt unless you add a rule. That is convenient but means installing a plugin is itself a capability grant. Pin the plugin version/location and review it.

**R8. The recipe directory is a self-defeating allowlist if the agent can edit it.** Keep recipes outside the repo, deny `edit` on that directory, and preferably make it read-only to the agent's OS user. Hash checks in the same process are tamper-evidence, not a boundary.

**R9. `--auto` bypasses every `ask`.** If a script or habit uses `opencode --auto`, only explicit `deny` rules (permissions or policies) protect you. Design the floor with denies, not asks.

**R10. Denying `execute` is not containment.** It removes Code Mode and exposes the nested tools directly (`tool.ts:312-314`). Deny the dangerous actions/tools as well.

---

## Evidence index

**Installed**
- `/Users/jakedowns/.opencode/bin/opencode` — v2.4.2, compiled binary.
- `/Users/jakedowns/.opencode/node_modules/@opencode-ai/plugin/package.json:3` — version 1.18.23 (stale V1 SDK).
- `opencode debug paths` — config `/Users/jakedowns/.config/opencode`, state `/Users/jakedowns/.local/state/opencode`.
- `~/.config/opencode/opencode.jsonc` — existing permissions/policies/agents/MCP; read only, not modified.

**Source tag v2.4.2** (repo-relative)
- `packages/schema/src/permission.ts:26-34,56-66` — request metadata, effect, rule.
- `packages/core/src/permission/policy.ts:74-113` — last match, lattice, default ask.
- `packages/core/src/util/wildcard.ts:4-14` — glob.
- `packages/core/src/permission.ts:190-240,278-397` — configured policy, hook, saved approvals.
- `packages/core/src/config/plugin/agent.ts:63-107` — agent permission merge/order.
- `packages/core/src/config/plugin/policy.ts:99-115` — `tool.use` hard deny hook.
- `packages/core/src/managed-policy.ts:9-39` — policy order/decision.
- `packages/core/src/tool/mcp.ts:23-25,55-69` — MCP action naming, `resources:["*"]`, metadata input.
- `packages/core/src/tool/runtime.ts:15-99` — JSON Schema codec and input validation.
- `packages/core/src/tool.ts:312-438` — Code Mode enablement/filtering; tool hiding.
- `packages/core/src/shell/parse.ts:29-167,639-645` — ARITY; `python3` absent; save prefix.
- `packages/core/src/shell/scan.ts:806-818` — heredoc resource includes body.
- `packages/core/test/shell-parse.test.ts:55-61` — heredoc test.
- `packages/schema/src/tool.ts:59-75,127-143` — `options.permission`, JSON Schema input.
- `packages/plugin/src/effect/permission.ts:10-33` — V2 permission hook/assert types.
- `packages/plugin/src/effect/tool.ts:8-68` — V2 tool editor/hooks.

**Docs**
- https://opencode.ai/docs/permissions — rule shape, glob, last match, actions, defaults, scanner.
- https://opencode.ai/docs/tools — per-tool permissions, execute behavior.
- https://opencode.ai/docs/policies — `tool.use`, hard deny, policy ordering.
- https://opencode.ai/docs/build/plugins/server — tool transforms, `permission.assert`, permission hooks.
- https://opencode.ai/docs/plugins — plugin config/discovery.

**Experiments**
- Scratch config with global + project + agent rules; `opencode debug agents` showed project rules after global, agent rules last, and a `locked` subagent ending in `shell * deny`.
- Scratch plugin with no imports; `opencode debug agents` loaded it, registered a `permission.evaluate` hook, and registered `echo_recipe` with a raw JSON Schema and custom action.

**UNVERIFIED**
- End-to-end firing of `permission.evaluate` on a model tool call (no cheap non-model path; the session shell API bypasses permissions at `core/src/session/shell.ts:11-34`).
- Global-vs-project `policies` precedence in a live permission decision (source comments/ordering only; no model call run).
- Behavior of the actual Blender MCP server and `sandbox-exec` profile on this machine (not exercised).
- Whether a project `agents.<id>.permissions` entry can override a global agent of the same ID in every load path; the merge code appends document rules, so assume it can and put the hard floor in `policies`.