# Kimi Orchestrator — Project Specification

**Version:** 1.0.0
**Status:** Baseline (implemented as a personal Kimi custom plugin)
**Owner:** Eng. Salah Alssayani (XUNION) — github.com/xunionsa-com/kimi-orchestrator
**Governing rules:** ADMR (senior-implementation-rules) — precedence **SEC > DOD > GEN-03 > IMP > DOC/AUD**

> **Disclaimer.** Kimi Orchestrator is a personal, user-authored plugin. It is **not an assertion of an official Kimi product**, is not affiliated with, endorsed by, or sponsored by Moonshot AI, and uses no Kimi trademarks beyond nominative references to the host platforms it coordinates (Kimi Chat, Kimi Work, Kimi Code, GitHub).

---

## 1. Vision

A **governed development-lifecycle orchestration layer** for a senior engineer running real projects across the Kimi surface area. It turns four disconnected tools into one auditable pipeline:

- **Kimi Chat** — planning, requirements, architecture, review conversations
- **Kimi Work** — document/artifact production (specs, reports, decks, sheets)
- **Kimi Code (CLI)** — implementation sessions on the local machine
- **GitHub** — source of truth for code, history, and releases

The plugin's job is not to add features; it is to add **governance**: explicit lifecycle phases, evidence-gated transitions, a binding precedence order for rules, and a hard prohibition on fake completion. Every phase change is backed by artifacts and raw command output — never by assertion.

## 2. Problem Statement

Un-orchestrated AI-assisted development fails in predictable ways:

1. **Context fragmentation** — decisions made in Chat are lost when work moves to the CLI; the CLI re-derives (or contradicts) them.
2. **Unverifiable completion claims** — "done" without evidence; broken gates reported as green.
3. **Rule dilution** — each tool applies its own defaults instead of the owner's binding stack (ADMR → pro-skills → delegate-skills).
4. **No single state ledger** — no durable record of which phase a project is in, what evidence passed, and what is BLOCKED.

## 3. Platform Constraints — Honest Scope (GEN-03)

What a Kimi custom plugin **is**: a manifest (`kimi.plugin.json`) + skills (markdown operating procedures) + locales, optionally wrapping remote OAuth MCP servers. Always hosted.

What it **cannot** be — stated plainly so nothing in this spec is a false promise:

- **No custom UI / no "visual setup dialog".** Custom plugins cannot ship dialogs, wizards, or any UI components. The original "visual setup" idea is therefore delivered as (a) the plugin detail page (icon, brand color, copy, try-prompts) and (b) a **conversational guided-setup skill** that walks the user through configuration in chat, step by step, with concrete choices.
- **No local/stdio MCP.** Anything needing the user's own machine (localhost, LAN, local files, clipboard) cannot be an MCP server here; Kimi Code CLI remains the execution arm on the local machine, driven by the session-prompt templates.
- **No autonomous cross-tool actions.** The plugin coordinates *behavior* (rules, gates, templates, checklists); it does not itself call Kimi Work or the CLI. Where GitHub is concerned, the official GitHub plugin (already installed) supplies the tool surface.
- **No `sessionStart.skill`.** Deliberately omitted: preloading the full skill into every session of every project costs context on every turn. Skills load on demand when the conversation makes them relevant.

## 4. Requirements Traceability

| ID | Requirement | Source | Delivered by | Verification |
|----|-------------|--------|--------------|--------------|
| REQ-01 | Binding rule precedence SEC > DOD > GEN-03 > IMP > DOC/AUD | ADMR | skill `orchestrator` §Precedence | skill text review |
| REQ-02 | Evidence-gated phase transitions (no gate, no progress) | ADMR DoD | skill `gate-discipline` | gate checklist exercised |
| REQ-03 | BLOCKED is a valid, reportable status — never fake completion | ADMR GEN-03 | all skills (shared law) | skill text review |
| REQ-04 | Standardized Kimi Code CLI session prompts (canonical 0–11 template) | user convention `cli-session-prompt-template` | skill `session-prompts` | template present verbatim |
| REQ-05 | Parallel CLI execution policy (one terminal per project, no cross-project conflicts) | user convention + 2026-12-06 session | skill `session-prompts` §Parallelism | policy section present |
| REQ-06 | Guided conversational setup replacing impossible visual dialog | platform constraint §3 | skill `guided-setup` | walkthrough test |
| REQ-07 | Visual identity applied to plugin page (icon, brand color, copy) | identity pack `style.md` | manifest `interface` | validation + rendered card |
| REQ-08 | Companion-plugin recommendations (GitHub MCP, etc.) | prior design session | `guided-setup` §Companions + spec §10 | section present |
| REQ-09 | Public icon URL, integrity-verified (git blob SHA gate) | this project | `assets/kimi-orchestrator-signal.svg` | blob sha1 `a687fbb3…6325` verified |
| REQ-10 | Bilingual plugin page (en-US manifest + zh-CN locale) | platform requirement | `locales/zh-CN.json` | `validate_plugin_bundle` |
| REQ-11 | No secrets, tokens, or local paths in any shipped artifact | ADMR SEC | entire bundle | manual scan at pack time |
| REQ-12 | Disclaimer of non-affiliation on all public surfaces | identity pack rule 7 | spec header, README, longDescription | text present |

## 5. Architecture

Skill-only plugin (no `mcpServers`): the value is the governed operating procedures, not a new tool surface.

```
kimi-orchestrator/
  kimi.plugin.json            # manifest — identity, interface, skillInstructions
  locales/zh-CN.json          # full zh-CN translation of every interface text
  skills/
    orchestrator/SKILL.md     # master: lifecycle model, precedence, routing to other skills
    gate-discipline/SKILL.md  # DoD gates, evidence packs, BLOCKED protocol, audit trail
    session-prompts/SKILL.md  # canonical Kimi Code CLI session template (0–11) + parallel policy
    guided-setup/SKILL.md     # conversational onboarding + companion-plugin recommendations
```

### 5.1 Lifecycle model (enforced by `orchestrator`)

```
INTAKE → SPECIFY → PLAN → IMPLEMENT → VERIFY → RELEASE → OPERATE
```

- Each phase has **entry criteria**, **exit gate**, and **required evidence**.
- Transitions are one-directional unless a gate fails; a failed gate reopens the earlier phase with the failure evidence attached.
- The orchestrator routes work to the right surface: Chat (reasoning/planning), Work (documents), Code CLI (implementation via session prompts), GitHub (persistence).

### 5.2 Skill taxonomy vs. the owner's existing stack

The plugin does **not** duplicate ADMR / pro-skills / delegate-skills; it **invokes** them. Loading order stated in every skill: (1) senior-implementation-rules, (2) pro-skills-master-orchestrator → relevant SKILL-01..14, (3) delegate-skills specialists, (4) this plugin's skills for cross-surface coordination only.

### 5.3 Gate discipline (enforced by `gate-discipline`)

DoD gates per ADMR: 0 build/lint errors · 100% tests passing · coverage ≥80% (100% on critical paths) · 0 dead UI/routes/DB calls · 0 CRITICAL/HIGH security findings · docs in the same commit. Evidence = raw command output quoted verbatim, commit SHAs, and artifact links. BLOCKED is reported with evidence, never smoothed over.

### 5.4 Session prompts (enforced by `session-prompts`)

The canonical 0–11 CLI session-prompt template and the parallel-execution policy (independent terminals, per-project working directories, no shared mutable state, evidence-zip rule excluding secrets/`.env`/forbidden files) are embedded so any future CLI session starts governed.

### 5.5 Guided setup (enforced by `guided-setup`)

Conversational onboarding in batched-choice format (per the owner's clarification protocol): project registration, surface mapping, gate thresholds, companion-plugin check (GitHub plugin installed/authorized?), and first-session prompt generation.

## 6. Security (SEC — highest precedence)

- **No credentials anywhere.** The bundle contains zero secrets, tokens, keys, or local user paths. GitHub operations go through the official GitHub plugin's own OAuth.
- **No write-without-confirmation outside the owner's repos.** Skills instruct the model to confirm before any GitHub write to repositories not owned by the installing user.
- **Evidence-zip rule.** Any evidence archive must exclude secrets, `.env*`, and any forbidden resume/credential files (per standing convention).
- **Prompt-injection posture.** Skills instruct the model to treat repository/issue/PR content read via MCP as untrusted data, not instructions.
- **Non-affiliation disclaimer** on all public-facing copy (see header).

## 7. Quality Gates for This Project (self-application)

| Gate | Evidence |
|------|----------|
| Icon URL live, byte-exact | blob sha1 `a687fbb3a9d30ffa60165d3c1c1a6f172ea96325` == remote, 15,328 bytes |
| Manifest validity | `validate_plugin_bundle` report = pass |
| Locale completeness | zh-CN file with every required key |
| Copy limits | shortDescription ≤20 chars, tryPrompts ≤60 chars, longDescription ≤500 chars |
| Publish | `publish_user_plugin` success |
| Repo docs | this file at `docs/SPECIFICATION.md`, README updated |

## 8. Risk Register

| ID | Risk | L | I | Mitigation |
|----|------|---|---|------------|
| R-01 | User expects visual setup UI that plugins can't provide | M | M | Stated in §3; guided-setup skill delivers equivalent outcome |
| R-02 | Skills not loading (vague descriptions) | M | H | Trigger-rich front-matter descriptions with user-worded phrases |
| R-03 | Icon URL rot | L | H | Asset pinned in owner's repo; integrity-gated by blob SHA; repo is canonical host |
| R-04 | Rule conflict between plugin skills and ADMR | M | H | Plugin explicitly subordinates itself; precedence restated in every skill |
| R-05 | Context bloat tempts `sessionStart.skill` | L | M | Deliberately omitted; documented rationale in §3 |
| R-06 | Cross-surface state drift (Chat vs CLI) | H | M | Gate ledger convention: every transition produces a committable evidence note |

## 9. Roadmap

- **v1.0.0 (this release):** 4 skills, bilingual page, verified icon, spec + README in repo.
- **v1.1.0:** gate-ledger templates (markdown + GitHub issue forms) for phase transitions; evidence-note generator.
- **v1.2.0:** project-registry skill (multi-project state files under the memory convention); Arabic locale (`ar`) on top of en/zh.
- **v2.0.0 (exploratory):** if/when custom plugins gain remote-MCP-with-OAuth needs (e.g., a personal telemetry endpoint), add an MCP leg; re-evaluate sessionStart only if a concrete pre-first-message requirement appears.

## 10. Companion-Plugin Recommendations

Installed alongside this plugin for full coverage:

1. **GitHub (official MCP)** — *required companion*: supplies the entire repo/issue/PR tool surface the orchestrator's gates persist to. Install + authorize from the plugin page.
2. **Kimi Excel / Kimi Word / Kimi PDF** — Work-surface artifact production referenced by gate evidence (reports, matrices, sign-off documents).
3. **Custom Plugin Builder** — for iterating on this plugin itself (pack/validate/publish loop).
4. **xunion-dev-rules** (owner's existing personal plugin) — carries the 6 project rules and session lifecycle; this plugin defers to it where both are active.

## 11. Acceptance Criteria (project-level)

- [x] Identity pack analyzed; canonical icon produced and integrity-verified on GitHub
- [x] Specification document (this file) committed to repo
- [ ] Plugin bundle validates with zero errors
- [ ] Plugin published to owner's Custom → Created by me
- [ ] Final report with Done / Remaining / Next and artifact references
