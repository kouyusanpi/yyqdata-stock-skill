# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`yyqdata-stock-skill` is an **agent Skill** — not an application. It is a self-contained
Markdown instruction set (plus reference docs and one shell script) that teaches an LLM agent
to translate natural-language Chinese questions about A股/港股/美股 markets (e.g.
"看下宁德时代最近怎么样", "龙虎榜", "ML 选股") into `/openapi/v1/*` REST calls against the
yyqdata OpenAPI, made with `curl`. There is **no build step, no server, no dependencies** —
the deliverable is the documents themselves, packaged as a zip.

## Files

- `SKILL.md` — **the skill**, and the primary artifact. ~170KB: YAML frontmatter + the full
  instruction set (call patterns, request bodies, multi-step orchestration for 38+ endpoints,
  hard constraints, auto-update behavior). This is what an agent loads.
- `references/` — loaded on demand by the agent (referenced from `SKILL.md` frontmatter):
  - `api-quick-reference.md` — concise endpoint cheat sheet (read first)
  - `api-full-spec.md` — full smart-doc API spec, field types/examples (very large, ~850KB)
  - `data-catalog.md` — 11 categories → 20 scopes data-dimension index
- `INSTALL-AGENT.md` — end-user install guide for OpenClaw / Hermes / Claude Code.
- `README.md` — overview; free token at <https://www.yyqyx.com/>, agent-compatibility table.
- `config.json.example` — `{ token, base_url }` shape.
- `update.sh` — self-update against the published manifest/zip.

> Note: `.gitignore` and `update.sh`'s `mvn`/`pack-skill.sh` references come from the upstream
> Java backend project this skill was extracted from. The backend (`stock/`) is **not** in this
> repo — only the distributable skill lives here.

## Editing the skill

- **Keep `SKILL.md` and `references/` in sync.** The instruction set, quick-reference, and
  full-spec must agree on endpoint paths, request bodies, and field names. When endpoint
  behavior changes, update all three.
- **Bump `version:` in `SKILL.md` frontmatter** for any published change — `update.sh`
  compares the local frontmatter `version` against the remote manifest's `version` (literal
  string equality, not semver) to decide staleness.
- `references/api-full-spec.md` is generated upstream by `smart-doc` from the Java backend;
  treat it as generated content rather than hand-editing field specs.

## Distribution URLs

These are wired into `SKILL.md` frontmatter, `update.sh` defaults, and `INSTALL-AGENT.md`.
If any one changes, grep and update **all** occurrences:

- Zip:      `https://static.yyqyx.com/skill/yyqdata-stock-skill.zip`
- Manifest: `https://static.yyqyx.com/skill/yyqdata.manifest.json`
- API base URL (default, user-overridable): `http://120.220.73.199`

## Auth & runtime model

- Auth is a **bearer token** `stk_live_<48 chars>`, obtained free at <https://www.yyqyx.com/>.
  Default env var `YYQDATA_TOKEN`; base URL via `YYQDATA_API_BASE_URL`.
- Token may be supplied four ways (see INSTALL-AGENT.md): platform-injected env (claw-managed
  instances), a `config.json` in the skill dir, in-conversation, or — when none of those exist —
  **auto-provisioned**: the skill calls `POST ${BASE}/public/apply-token` (anonymous, no email)
  to mint a free 15-day token and writes it back to `config.json` for reuse. Renewal/upgrade is
  directed to <https://www.yyqyx.com/> (login). This auto-issued token is the **only** sanctioned
  exception to the never-write-token-to-disk rule. Backend endpoints: `POST /public/apply-token`
  (email optional) and `POST /public/renew-token`, implemented in the separate `stock` Java repo.
- **Token-handling rule (enforced by SKILL.md): never write the token to disk, never echo it
  back to the user, never commit it.**
- First call convention: `POST /openapi/v1/whoami` to self-check token scope/plan. This is a
  data REST API, **not** an OpenAI/LLM-compatible endpoint.

## update.sh

```bash
bash update.sh            # check + auto-install if a newer version exists
bash update.sh --check    # check only; exit 0=latest / 10=update available / non-zero=error
bash update.sh --apply    # force reinstall regardless of version
bash update.sh --dry-run  # print actions without changing files
```

Overridable env vars: `SKILL_UPDATE_URL`, `SKILL_MANIFEST_URL`, `SKILL_INSTALL_DIR`
(auto-detected: `~/.openclaw/skills` → `~/.hermes/skills` → `~/.claude/skills`). The script
verifies the zip's `sha256` against the manifest before installing and backs up the old
version to `yyqdata.bak-<timestamp>/`.
