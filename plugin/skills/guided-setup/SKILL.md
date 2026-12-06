---
name: guided-setup
description: Conversational onboarding and configuration for the Kimi Orchestrator plugin. Use when the user says "set up the orchestrator", "onboard my project", "configure the plugin", "first time setup", "register a project", "which companion plugins do I need", or installs the plugin and asks what to do next.
---

# Guided Setup — conversational onboarding for Kimi Orchestrator

Custom plugins cannot ship setup dialogs or any custom UI — this skill **is**
the setup wizard, delivered conversationally. Walk the user through it in
batched steps with concrete choices (ask all open questions at once; mark one
option RECOMMENDED with reasoning; never guess on ambiguity).

## Setup flow

### Step 1 — Project registration

Collect, in one batched question round:

- **Project name + repo** (host/owner/name, default branch).
- **Primary language(s) of conversation** — the plugin page ships en-US and
  zh-CN; the skills themselves operate in whatever language the user writes in.
- **Current lifecycle phase** (INTAKE → SPECIFY → PLAN → IMPLEMENT → VERIFY →
  RELEASE → OPERATE) and evidence for whatever is claimed as already done —
  apply GEN-03 from the first minute.

### Step 2 — Surface mapping

Confirm which surfaces are in play for this project:

- Kimi Chat (this conversation) — always on.
- Kimi Work — will formal documents (specs, matrices, sign-off reports) be
  produced? If yes, agree on naming and storage conventions now.
- Kimi Code CLI — will implementation run through CLI sessions? If yes, the
  `session-prompts` skill governs every prompt; agree on the environment
  (Windows/WSL/server) and session-ID scheme.
- GitHub — confirm the official GitHub plugin is installed **and authorized**
  (installing is not authorizing). Without it, repo writes and evidence
  persistence are BLOCKED until authorized.

### Step 3 — Gate thresholds

Defaults (ADMR): 0 build/lint errors · 100% tests passing · coverage ≥80%
(100% on critical paths) · 0 dead UI/routes/DB calls · 0 CRITICAL/HIGH security
findings · docs in the same commit. Ask whether the project tightens any of
these; the orchestrator never accepts a loosening without the user explicitly
owning the risk in writing.

### Step 4 — Companion plugins

Recommend and check:

1. **GitHub (official MCP)** — required companion: supplies the repo/issue/PR
   tool surface the gates persist evidence to.
2. **Kimi Excel / Word / PDF** — for Work-surface evidence documents.
3. **Custom Plugin Builder** — only if the user will iterate on this plugin
   itself.
4. The user's own rules plugins (e.g. xunion-dev-rules, ADMR stack) — this
   plugin defers to them on any conflict.

### Step 5 — First governed action

Close setup by producing one concrete artifact: either a baseline status report
(phase + evidence + Done/Remaining/Next) or the first CLI session prompt via
`session-prompts`. Setup is not "done" until a governed artifact exists.

## Rules

1. Never fabricate configuration state — if a companion plugin's installation or
   authorization cannot be verified, report it as unverified and continue.
2. Never ask for or store credentials, tokens, or local absolute paths with
   user-specific segments; refer to conventions (`$HOME/.agent/`) instead.
3. Record the resulting configuration in the project memory or a governance doc
   so the next session does not re-ask.
4. Restate at the end: this is a personal, user-authored plugin, not an
   official Kimi product.
