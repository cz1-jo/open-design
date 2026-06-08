---
name: open-design-plugin-author
description: >
  Author a complete, locally-validated Open Design plugin from a single
  natural-language workflow description. Use this whenever someone asks to
  "build / scaffold / generate an Open Design plugin", "make an od plugin",
  "turn this workflow into an OD plugin", or wants a reusable SKILL.md +
  open-design.json produced and validated end to end. Trigger even when the
  request is phrased loosely (e.g. "wrap this flow as a plugin") — this skill
  owns the full scaffold → manifest → local-validate → pack → install loop and
  the plugin.repo auth gating that keeps placeholder owners out of the manifest.
---

# Open Design Plugin Author

Runs the agent-assisted plugin authoring flow end to end and produces a
`generated-plugin/` folder that passes local validation. Authoritative spec is
`docs/plugins-spec.md` in the consuming repo — **read it first** and let it
override any field shape, enum value, or `specVersion` assumed below.

## What you produce

A folder named `generated-plugin/` containing:

- **`SKILL.md`** — the agent behavior + workflow for the plugin being authored.
- **`open-design.json`** — valid manifest (schema in
  `references/manifest-schema.md`).
- **`examples/`** and **`assets/`** — optional, include when they add value.

## Workflow

1. **Read the spec.** Open `docs/plugins-spec.md`. It is the source of truth for
   `specVersion`, allowed `mode` values, the `task.kind` vocabulary, the input
   schema, and the `plugin.repo` shape. If a value here conflicts with the spec,
   the spec wins.
2. **Capture the workflow.** Extract the reusable workflow from the user's
   prompt: what it does, its inputs, its outputs, the tools/pipeline it needs.
   If the workflow is underspecified, ask once, then proceed.
3. **Scaffold.** Create `generated-plugin/` with `SKILL.md` and
   `open-design.json`. Add `examples/` / `assets/` only when useful.
4. **Write `SKILL.md`.** Describe the agent behavior and the workflow steps —
   not this authoring meta-process. Frontmatter `name` + `description` are the
   triggering surface; make the description specific and slightly pushy.
5. **Write `open-design.json`.** Populate every required field
   (`specVersion`, `name`, `version`, `description`, `mode`, `task.kind`,
   `inputs`) plus any `pipeline` / `context` references the workflow needs.
   Resolve `plugin.repo` per the rules below.
6. **Validate locally** (see "Local validation").
7. **Summarize and stop** (see "Reporting contract").

## Resolving `plugin.repo`

`plugin.repo` is optional during scaffolding, but never silently omit it without
checking. Run, in order:

```bash
gh --version
gh auth status
```

Prefer the **local account login printed by `gh auth status`**. Only fall back
to `gh api user --jq .login` when auth status does not expose a login. (`gh`
ships its own embedded JSON library, so `gh ... --jq` is fine even though the
standalone `jq` binary is not installed.)

**Omit `plugin.repo` — do not invent it —** when `gh` is missing, not logged in,
rate-limited, or otherwise cannot resolve a real owner. In that case, report the
auth problem and offer these recovery commands:

```bash
gh auth refresh -h github.com -s repo,workflow
gh auth login   -h github.com -s repo,workflow
od plugin publish-repo generated-plugin --owner <github-login-or-org>
```

**Never** write placeholder owners into the final manifest — not
`open-design-user`, `<vendor>`, `example-user`, `your-org`, `your-username`, or
any other guessed value. A missing `plugin.repo` is correct; a fabricated one is
a bug.

## Avoiding `jq`

Do **not** assume the standalone `jq` binary exists — it is not part of the OD
agent runtime baseline and is absent from default macOS / Windows shells. To
read the manifest, in order of preference:

1. Your built-in file-reading tool.
2. `cat generated-plugin/open-design.json` + manual JSON parsing.
3. `node -e 'console.log(JSON.parse(require("fs").readFileSync("generated-plugin/open-design.json","utf8")))'`

(`gh ... --jq` remains fine — that flag uses gh's embedded library, not `jq`.)

## Local validation

Before reporting, validate against the folder's absolute path:

```bash
od plugin validate generated-plugin
od plugin pack     generated-plugin
od plugin install  --source <absolute-folder-path>
```

If `od` is not the Open Design CLI in the current shell (e.g. it resolves to GNU
coreutils octal-dump), say so plainly and do not fabricate validate/pack/install
output. JSON-validate the manifest with node as a stand-in and hand the real
commands to the user to run in their OD environment.

## Reporting contract

When the work is done, write **one** summary turn covering:

- files created,
- `od plugin validate` status,
- local install / run status,
- `od plugin pack` output.

Then **STOP.**

**Do not** suggest follow-up CLI such as `od plugin publish`,
`od plugin publish --to open-design`, `gh repo create`, `git init` /
`git remote add` / `git push`, or any other publish / repo-wiring command. The
plugin-folder card under **Design Files** exposes three buttons whose prompts
drive those flows with the right auth gates, fallbacks, and retry rules baked in:

- **Add to My plugins** — already satisfied by the `od plugin install --source`
  step in this turn.
- **Publish repo** — creates / updates the author's `plugin.repo` GitHub repo via
  a gh + git sequence the agent is told exactly how to run.
- **Open Design PR** — opens a draft PR against `nexu-io/open-design` for the
  community catalog.

Point the user at whichever button they want next. Recreating these as freeform
shell suggestions drifts from the buttons' guarantees and reintroduces the bug
that closed issue #2332.

## References

- `references/manifest-schema.md` — field-by-field `open-design.json` schema and
  the assumptions to reconcile against `docs/plugins-spec.md`.
- `references/open-design.template.json` — a copy-and-edit manifest skeleton.
