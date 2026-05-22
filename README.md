# knowledge-work-plugins-overlay

**Role:** overlay marketplace — forks of `anthropics/claude-plugins-official` with subagentceo modifications.

**Upstream:** [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official)
**Companion read-only mirror:** [`subagentceo/knowledge-work-plugins`](https://github.com/subagentceo/knowledge-work-plugins) (separate repo, separate policy)
**Marketplace consumer:** [`subagentceo/knowledge-engineering`](https://github.com/subagentceo/knowledge-engineering) via `.claude/plugins.json`

## Why this repo exists

`subagentceo/knowledge-work-plugins` is a read-only mirror of `anthropics/knowledge-work-plugins` (per its repo description: `policy:read-only,no-direct-edits,sync-only`). It cannot host our modifications.

This repo (`knowledge-work-plugins-overlay`) is the *modifiable* counterpart:

- Forks plugins we use from `anthropics/claude-plugins-official` into `plugins/`
- Tracks upstream drift via `.github/workflows/sync-upstream.yml` (daily; opens PRs)
- Each plugin records its upstream commit SHA in `plugins/<name>/.upstream-sha` for audit
- Consumers (e.g. `subagentceo/knowledge-engineering`) bind to this marketplace by adding it to their `.claude/plugins.json` `marketplaces` array

## Layout

```
.claude-plugin/marketplace.json     # marketplace manifest
plugins/
  code-review/
    .claude-plugin/plugin.json
    .upstream-sha                    # commit SHA from anthropics/claude-plugins-official at import time
    ...                              # plugin content
  pr-review-toolkit/
  code-simplifier/
  commit-commands/
  feature-dev/
  github/
  plugin-dev/
  mcp-server-dev/
  skill-creator/
  session-report/
.github/workflows/
  sync-upstream.yml                  # daily diff against upstream; opens PRs
```

## Adding a new plugin

1. Copy from `anthropics/claude-plugins-official/plugins/<name>/` into `plugins/<name>/`
2. Record upstream SHA in `plugins/<name>/.upstream-sha`
3. Apply any subagentceo modifications in a follow-up commit (so the import + modify steps are separable in `git log`)
4. Update consumer manifests if needed

## Authoring discipline

- Every plugin authored here uses the [`plugin-dev` skill](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/plugin-dev) for scaffolding
- Every MCP server uses [`mcp-server-dev`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/mcp-server-dev)
- Every skill uses [`skill-creator`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator)
- See [`subagentceo/knowledge-engineering` `docs/decisions/2026-05-22-plugin-strategy.md`](https://github.com/subagentceo/knowledge-engineering/blob/main/docs/decisions/2026-05-22-plugin-strategy.md) for the operational categorization

## Sync policy

The `sync-upstream.yml` workflow compares each `plugins/<name>/.upstream-sha` against the live upstream tree. When upstream changes a plugin we've imported, the workflow opens a PR with the diff for review. We do NOT auto-merge upstream changes — every sync is a graded review opportunity.

## Multi-PR scaffolding plan (issue #259, w3_revised_plan)

| Stage | O-tag | What |
|---|---|---|
| 1 | `OPLUG3.scaffold` (this PR) | LICENSE + README + `.claude-plugin/marketplace.json` + `.github/workflows/sync-upstream.yml` skeleton + `plugins/.gitkeep` |
| 2 | `OPLUG3.import` | Copy 9 plugins from `anthropics/claude-plugins-official` into `plugins/` |
| 3 | `OPLUG3.sync` | Implement `sync-upstream.yml` drift-detection logic |
| 4 | `OPLUG3.rebind` | In `subagentceo/knowledge-engineering` `.claude/plugins.json`: add this as a marketplace; switch 9 plugin `package` fields to point here |

## License

Apache-2.0 (matches upstream). Per-plugin LICENSE files preserved when copied from upstream.

## Citations

- `anthropics/claude-plugins-official` — upstream source
- `anthropics/knowledge-work-plugins` — sibling Anthropic effort (different scope; knowledge-worker plugins, not plugin-of-plugins)
- [`subagentceo/knowledge-engineering` `.claude/plugins.json`](https://github.com/subagentceo/knowledge-engineering/blob/main/.claude/plugins.json) — first consumer
- [`subagentceo/knowledge-engineering` issue #259](https://github.com/subagentceo/knowledge-engineering/issues/259) — parent outcome and W3 discovery
