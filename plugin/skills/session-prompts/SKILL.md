---
name: session-prompts
description: Canonical Kimi Code CLI session-prompt template (sections 0–11), parallel-execution policy, and the evidence-zip transfer rule. Use when the user says "write a CLI session prompt", "Kimi Code prompt", "session template", "run parallel CLI tasks", "PARALLEL_PLAN", "hand off to the CLI", "manager prompt for Kimi Code", or needs files zipped back from CLI work.
---

# Session Prompts — canonical CLI template, parallel policy, evidence zip

The manager (Chat/Desktop/Web) prepares the prompt; the CLI executes only its
authorized scope. Every Kimi Code CLI implementation prompt follows the
canonical 0–11 structure below — never improvise a shorter one for real work.

## Parallel execution policy

- Create multiple parallel CLI tasks whenever workstreams are independent. A
  sequential prompt must identify the concrete dependency, shared-state
  contention, or integrated-gate reason; convenience alone is not a reason.
- Every parallel task needs a stable task ID, objective, base commit, dependency
  list, explicit file/path ownership, forbidden paths, test contract, evidence
  contract, and commit/push authorization.
- Concurrent writers use separate branches/worktrees or equally isolated
  checkouts. Never run two implementation writers in the same working tree.
- Freeze shared API/schema/contracts before parallel downstream work. Ordered
  migrations, shared generated files/lockfiles, integration, release, and final
  DoD/evidence closeout remain sequential unless a verified design proves
  otherwise.
- Read-only audits may run concurrently against one immutable base. They must
  not edit, format, generate, commit, or push.
- Use worker IDs such as `S029A`, `S029B`, and one integration owner `S029Z`.
  Parallelism never expands scope or weakens ADMR/DoD gates.
- Integration runs only after all required workers finish or are explicitly
  marked `BLOCKED`; reconcile their diffs, then run the full
  build/lint/typecheck/test/coverage/security/evidence gates on the integrated
  state.

## Canonical prompt structure

### 0. Skill, rules, and delegate confirmation

```text
Before any repository action, load and confirm the owner's stack in this order:
1) senior-implementation-rules / ADMR (BINDING);
2) pro-skills-master-orchestrator and every relevant SKILL-01..14, including SKILL-11 Parallel Execution when parallel work is planned;
3) delegate-skills master-entry-orchestrator and relevant specialists, especially parallel-multi-agent-implementation-orchestrator for parallel work.
Use $HOME/.agent/ on owner Windows/WSL and /home/kimi/.agent/ on the Kimi server, plus the IDE environment's equivalent configuration when applicable.
Report the resolved paths, versions, and selected skills. Never silently substitute, downgrade, or skip the stack. If it is unavailable, restore it only through the authorized canonical source or report BLOCKED with evidence.
Confirm precedence: SEC > DOD > GEN-03 > IMP > DOC/AUD. Never fake completion; raw output and exit codes are required.
```

### 1. Session title

```text
{{PROJECT}} — Manager {{MANAGER_SESSION}} / CLI {{CLI_SESSION}} — {{CONCISE_OBJECTIVE}}
```

Use suffixes for parallel workers and integration, e.g. `CLI S029A/S029B/S029Z`.

### 2. Header

```text
Project: {{PROJECT}}
Repository/branch: {{REPOSITORY}} / {{BRANCH}}
Canonical base commit: {{FULL_BASE_SHA}}
Manager session: {{MANAGER_SESSION}}
CLI target: {{NEW_OR_EXISTING_SESSION_AND_ID}}
Execution mode: {{PARALLEL | SEQUENTIAL | READ_ONLY_PARALLEL}}
Workers/integration: {{TASK_IDS}}
Environment: {{OWNER_WINDOWS_WSL_OR_SERVER}}
Date: {{YYYY-MM-DD}}
Authorized outcome: {{IMPLEMENT | AUDIT | REMEDIATE | EVIDENCE_CLOSEOUT}}
Hard boundaries: {{NO_GO_LIST}}
```

### 3. Current rule

```text
Perform a 200% trace before changing anything. Follow ADMR precedence and the current project memory, session_track, RULES_HINTS, latest reconciliation, and canonical specification.
Do not modify protected goals/future-option files, rewrite merged migrations/history, force-push, weaken gates, hide failed attempts, expand scope, or claim unverified results.
Every DB change requires migration + rollback evidence. Docs/governance required by the project ship with the same authorized change. BLOCKED with evidence is valid.
```

Add project-specific rules and current acceptance state; identify superseded
instructions explicitly.

### 4. Pre-session

```text
1. Read the required memory/rules/specification and previous CLI report/original artifacts.
2. Reconcile canonical remote HEAD, local base, worktree cleanliness, existing branches, migrations, governance, and outstanding tasks.
3. Verify the expected base and environment with raw commands. Stop on any material mismatch; do not reconcile by assumption.
4. Establish the dependency graph, path-ownership matrix, parallelizability, and integration order.
5. State Done / Remaining / Next using VERIFIED_REMOTE, VERIFIED_SERVER, REPORTED_CLI, BLOCKED, or MISSING as applicable.
```

### 5. Post-session contract

```text
Return one report per worker plus one integration report when applicable. Include:
- Done / Remaining / Next and any BLOCKED/MISSING item;
- exact base/final commit, branch/worktree, changed-path list, and per-file hashes;
- raw command output and exit codes for every claimed gate, preserving failed runs;
- test/coverage/security/migration-rollback evidence and original artifact paths;
- deviations, unresolved risks, and exact recommended next action;
- no fabricated artifacts or completion claims.
The manager independently reconciles the report, updates server governance and project/shared memory, and only then issues the next CLI prompt.
```

### 6. Actual prompt

```text
Objective: {{ONE_ACCEPTANCE_ORIENTED_OBJECTIVE}}
Scope: {{IN_SCOPE}}
Out of scope: {{OUT_OF_SCOPE}}
Dependency graph: {{A_NONE_B_DEPENDS_A_ETC}}
Execution decision: {{PARALLEL_WHY | SEQUENTIAL_TECHNICAL_REASON}}

TASK {{CLI_SESSION}}A — {{TITLE}}
- Depends on: {{DEPENDENCIES_OR_NONE}}
- Base/branch/worktree: {{VALUES}}
- Owned paths: {{EXCLUSIVE_ALLOWLIST}}
- Forbidden paths: {{LIST}}
- Steps: {{TRACE_THEN bounded implementation/audit steps}}
- Gates: {{TASK_TESTS_AND_RAW_EVIDENCE}}
- Commit/push: {{AUTHORIZED_OR_FORBIDDEN; MESSAGE_IF_AUTHORIZED}}
- Output: {{WORKER_REPORT_AND_ARTIFACTS}}

TASK {{CLI_SESSION}}B — {{TITLE}}
[Repeat the same contract. Add C…N as needed.]

INTEGRATION {{CLI_SESSION}}Z — sequential after required workers
- Reconcile worker base/final diffs and path ownership; resolve only authorized conflicts.
- Run the complete project DoD gate on the integrated state from a clean environment.
- Perform only the explicitly authorized governance update/commit/push and verify remote HEAD plus per-file blobs.
- Produce the integrated evidence/handoff package.
```

If no parallel split is safe, provide one bounded sequential task and name the
exact shared file, dependency, migration order, or integrated-gate cause.

### 7. Required plugins, skills, rules, and environment loading

```text
Required local stack:
- $HOME/.agent/senior-implementation-rules/ (or /home/kimi/.agent/... on server): ENTRY, RULES, applicable core/adapters/validators.
- $HOME/.agent/pro-skills-senior-full-stack-software-engineer/: master orchestrator + {{SELECTED_SKILLS}}.
- $HOME/.agent/delegate-skills/: master orchestrator + {{SELECTED_SPECIALISTS}}.
- IDE environment rules/plugins: {{IDE_PATHS_AND_ITEMS}}.
Required task plugins/tools: {{GITHUB_MCP | SEC | TEST | DESIGN | OTHER_OR_NONE}}.
Load/confirmation evidence: {{COMMANDS_OR_REPORTED_PATHS_VERSIONS}}.
Do not list irrelevant plugins. Do not assume an installed plugin is loaded; confirm availability and report failures distinctly from empty results.
```

Use the actual repository directory name if it differs; do not silently rename
the owner's stack.

### 8. Proposed session output

```text
Primary deliverable: {{CODE | AUDIT | REMEDIATION | EVIDENCE_PACKAGE}}
Worker outputs: {{PER_TASK_FILES_LOGS_REPORTS}}
Integrated outputs: {{COMMIT_PUSH_VERIFICATION_CI_GOVERNANCE_HANDOFF}}
Acceptance evidence: {{EXPLICIT_GATE_LIST}}
Manager outputs after receipt: reconciliation, server governance/memory update, and next bounded prompt.
```

### 9. Target session

```text
Target: {{NEW_KIMI_CODE_CLI_SESSION | EXISTING_SESSION_ID}}
Execution owner: {{WINDOWS_WSL_CLI | SERVER_CLI}}
Parallel sessions: {{A_B_N_OR_NONE}}
Integration session: {{Z_OR_NONE}}
Context rollover: when near the context limit, write a complete handoff with verified state, raw evidence pointers, remaining tasks, and exact resume anchor; start a new session without losing failed-run history.
```

### 10. Link with coming session

```text
Next session ID/title: {{NEXT_SESSION}}
Entry condition: {{ONLY_AFTER_ACCEPTANCE_OR_EXPLICIT_OWNER_AUTHORIZATION}}
Handoff path: {{CANONICAL_HANDOFF_PATH}}
Carry forward: {{COMMITS_ARTIFACTS_BLOCKERS_DECISIONS}}
Prohibited next actions: {{UNAUTHORIZED_PHASE_OR_SCOPE}}
Next prompt is issued only after manager reconciliation; do not auto-start the next phase.
```

### 11. Quick session control

```text
Start: Start {{CLI_SESSION}}: execute {{PROMPT_PATH}} exactly.
Parallel start: Run {{CLI_SESSION}}A–{{CLI_SESSION}}N concurrently under section 6; then run {{CLI_SESSION}}Z integration.
Continue: Continue {{CLI_SESSION}} from {{HANDOFF_PATH}}; reconcile first.
Manager receipt: Reconcile {{CLI_SESSION}}; report and originals attached.
Next: Issue {{NEXT_SESSION}} prompt only.
```

End the visible handoff with one copy-paste starter and one short continuation
phrase. Keep session IDs stable across reports, artifacts, memory, and
follow-up prompts.

## Evidence transfer rule — complete zip command (binding)

Whenever the manager or a CLI prompt needs files produced by CLI work, give the
owner a **complete, copiable shell command** that makes the CLI zip them — never
just a file list. The command must:

- `cd` to the correct absolute base with a WSL/Git-Bash path fallback
  (`/mnt/d/...` then `/d/...`), failing loudly if the folder is missing;
- zip the exact required file set (flat, `zip -9 -j`) into a clearly named
  archive outside the repo tree, e.g. `session-0NN-owner-upload.zip`;
- print the archive's SHA-256 companion (`tee <name>.zip.sha256`) and an
  `unzip -l` verification listing with exit codes;
- **never** include secrets, `.env*`, or any forbidden resume/credential files.

The owner uploads the resulting zip; the manager then reconciles CRC / exact
file set / per-file hashes from the uploaded archive (VERIFIED_SERVER).
