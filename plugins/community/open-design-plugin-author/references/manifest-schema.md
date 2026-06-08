# open-design.json — field reference

> Values for `specVersion`, `mode`, and `task.kind` below are **assumptions**
> made without `docs/plugins-spec.md` on disk. Reconcile them against the real
> spec before publishing; the spec wins.

| Field          | Required | Notes |
|----------------|----------|-------|
| `specVersion`  | yes      | Assumed `"1.0"`. Confirm against the spec. |
| `name`         | yes      | Plugin identifier; matches the SKILL.md `name`. |
| `version`      | yes      | SemVer. |
| `description`  | yes      | What the plugin does; the triggering surface. |
| `mode`         | yes      | Assumed `"agent"`. Other likely value: `"pipeline"`. |
| `task.kind`    | yes      | Assumed `"authoring"`. Confirm the vocabulary. |
| `inputs[]`     | yes      | `name`, `type`, `required`, optional `default`/`description`. |
| `context[]`    | as needed| References the workflow reads (skill, docs). |
| `pipeline[]`   | as needed| Ordered steps when `mode` is pipeline-like. |
| `plugin.repo`  | optional | GitHub `owner/name`. **Omit if unresolved — never a placeholder.** |

## plugin.repo rules
Resolve from `gh auth status` (preferred) → `gh api user --jq .login` (fallback).
Omit when gh is missing / logged out / rate-limited / cannot resolve a real
owner. Forbidden placeholders: `open-design-user`, `<vendor>`, `example-user`,
`your-org`, `your-username`.
