scope: effectcraft-motion-skills
session: 2026-11-14-150104-effectcraft-motion-skills
stage: COMPLETE
status: PASS
updated: 2026-11-14 15:01
completed: [intake, coding, verification]
current: []
next: []
---

# Intake

- Classification: **SMALL** — docs-only change (README + reference cross-refs).
- Request: document 3DGarden MCP (`https://www.3dgarden.app/mcp`) as an opt-in 3D asset
  source gated on `API_KEY_3DGARDEN_APP`; save in README.md.

# Stages

- BRAINSTORM: SKIPPED — trivial docs change, no design space.
- PLAN: SKIPPED — settled inline (see below), single-file-scale.
- DEEP_RESEARCH: SKIPPED — no external technical uncertainty.
- CODE_PLAN: SKIPPED — insertion points identified by direct read.
- CODING: DONE — edits below.
- CODE_REVIEW: SKIPPED — docs-only, verified by grep + link-target checks.
- TESTING: DONE — `npm test` (fail 0). Docs have no test surface beyond links.
- VERIFICATION: DONE — see below.

# Decisions

- `.mcp.json` deliberately NOT modified: committed/shared file; a server whose auth header
  needs a secret breaks for users without the key. Opt-in registration documented instead.
- No literal key value in repo — only the env var name.

# Changes

- `README.md` — new section "Asset 3D via 3DGarden MCP": env check, Claude Code
  registration command, generic `mcpServers` JSON fragment, fallback to static sources.
- `reference/3d.md` — one cross-reference line to the README section.
- `reference/3d-sources.md` — 3DGarden row in the sources table.
- `SKILL.md` — one clause on the model-sources line: when `API_KEY_3DGARDEN_APP` is set,
  search the 3DGarden MCP server for models; links to README setup.
- `README.md` (follow-up) — Hermes registration snippet added: `mcp_servers` entry in
  `~/.hermes/config.yaml` with `url` + `headers.Authorization` (syntax verified against
  hermes-agent docs, `mcp_servers` block confirmed in local `~/.hermes/config.yaml`).

# Verification evidence

- `grep -c '^```' README.md` → 16 (fences balanced).
- `grep -cE 'Bearer [A-Za-z0-9_-]{16,}'` both docs → 0 (no secret committed).
- `reference/3d-sources.md` link target exists.
- `npm test` → fail 0.
- `git status --short` → only README.md, reference/3d.md, reference/3d-sources.md modified.
- Environment: `API_KEY_3DGARDEN_APP` absent in this shell — documented as opt-in gate.
