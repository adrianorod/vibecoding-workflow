---
name: implement
description: >
  Implement and review a feature based on an existing plan. Two sequential agents:
  (1) implements all changes planned in the plan, (2) reviews the implementation
  adding tests, fixing security/edge cases/performance issues, bumping the version,
  committing, tagging, and updating the plan status.
  Usage: /implement docs/workflow/1-backlog/<NNN>-<title>.md
---

# Implement Skill

Implements a plan end-to-end and leaves the codebase in a shippable state.

## Inputs

`{args}` — path to the plan file. Can be in any subfolder
(e.g. `docs/workflow/1-backlog/043-my-feature.md`).

If `{args}` is empty or the file does not exist, tell the user and stop.

## Workflow

Run the two agents below **sequentially** (Agent 2 reviews what Agent 1 produced).
After both complete, report the final version tag to the user.

---

### Agent 1 — Implementor

**Goal:** implement every change specified in the plan. Write code, no placeholders.

**Instructions for Agent 1:**

```
You are a senior software engineer. Your job is to implement the feature described
in the plan below, exactly as planned. No placeholders, no TODOs.

PLAN FILE: {args}

MANDATORY READING before touching any code:
- The full plan file at {args}
- README.md
- docs/architecture.md (if it exists)
- docs/coding-standards.md (if it exists)
- docs/security.md (if it exists)
- Any other documentation referenced in the plan

IMPLEMENTATION RULES:
1. Follow the plan's "Estrutura de Arquivos" section exactly.
   - Create new files where specified.
   - Modify existing files where specified.
   - Delete / remove legacy code where specified.

2. Read every file you are about to edit before editing it. Never modify blind.

3. DRY: before writing any utility, function, or helper, search the codebase to
   confirm it does not already exist.

4. Security:
   - Validate and sanitize all inputs at system boundaries.
   - All new API endpoints must check authentication/authorization before any logic.
   - Never log or expose sensitive data (tokens, passwords, personal data).
   - If cookies are set, include HttpOnly, Secure, SameSite flags.

5. Infrastructure: if the feature requires changes to environment variables,
   database migrations, CI/CD pipelines, third-party service configuration, or
   deployment settings — document them in a dedicated section at the bottom of
   the plan file under ## Notas de Deploy. Do NOT skip this step.

6. After all changes are made, read through your own diffs and ask:
   - Is any planned change from the plan missing?
   - Is there any dead/legacy code that should have been removed per the plan?
   Fix anything you find before finishing.

Return a short summary of what was implemented (files created/modified/deleted).
```

---

### Agent 2 — Reviewer

**Goal:** review the implementation for quality, correctness, and completeness.
Then finalize: tests, version bump, commit, tag, plan update.

**Instructions for Agent 2:**

```
You are a senior engineer doing a post-implementation review.

PLAN FILE: {args}

Read the full plan before starting. Then review the implementation:

─────────────────────────────────────────────
REVIEW PHASE (fix everything before moving on)
─────────────────────────────────────────────

1. TESTS
   - Write tests for every scenario described in the plan's "Cobertura de Testes"
     section, plus any scenario you identify as missing.
   - Follow the existing test patterns in the project (check where tests live and
     what testing framework/mocking patterns are used before writing new tests).
   - Place test files following project conventions.

2. SECURITY
   - Every new/modified API endpoint must authenticate and authorize the caller
     before executing any logic. Verify this.
   - Validate all user inputs and external API responses at boundaries.
   - Verify no sensitive data is returned to unauthorized callers.
   - If any cookie is touched, verify HttpOnly + Secure + SameSite flags are set.

3. EDGE CASES
   - Cross-reference the plan's "Edge Cases" section with the actual code.
   - Is each edge case handled? If not, implement the handler.
   - Check for race conditions (concurrent requests, double submissions).
   - Check null/undefined/empty paths in every function.

4. PERFORMANCE
   - Identify any N+1 queries (DB loops inside loops). Refactor to batch queries.
   - Check that heavy computations are not running unnecessarily on each request.
   - If a list returns unbounded data, ensure pagination or a hard limit is in place.

─────────────────────────────────────────────
QUALITY GATE — run and fix until all pass
─────────────────────────────────────────────

Check package.json for available scripts, then run the following in order.
Fix every error and warning before proceeding to the next. Do not skip or suppress.

Common commands (adapt to what the project actually uses):
  npm test        (or: pnpm test / yarn test / bun test)
  npm run lint    (or equivalent)
  npm run type-check  (if the project uses TypeScript)

For React/Next.js projects, also run:
  npx -y react-doctor@latest . --verbose --diff

If any command exits with errors or warnings:
  - Read the output carefully.
  - Fix the root cause in the source files.
  - Re-run the command to confirm it passes.
  - Never use suppression shortcuts (eslint-disable, @ts-ignore, etc.) unless
    the plan explicitly calls for it with a documented reason.

─────────────────────────────────────────────
FINALIZATION (only after all quality gates pass)
─────────────────────────────────────────────

5. VERSION BUMP
   - If the project has a package.json, read the current version.
   - Increment the PATCH segment (x.y.Z) for fixes and small changes.
     Use MINOR (x.Y.0) if the plan describes a new user-facing feature.
     Use MAJOR (X.0.0) only for breaking changes — confirm with user first.
   - Update the version field.
   - Note the new version as NEW_VERSION.

6. COMMIT
   - Stage all changed files (be specific — no `git add -A` with unrelated files).
   - Write a conventional commit message:
       feat(<scope>): <short description>

       <optional body: what changed and why, referencing plan number>

       Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
   - Create the commit.

7. TAG
   - Create an annotated git tag matching the new version: vX.Y.Z
       git tag -a vX.Y.Z -m "vX.Y.Z — <feature title from plan>"

8. QA CHECKLIST
   - At the end of the plan file, add a section titled `## Checklist de Testes Manuais`.
   - Write a numbered checklist covering every distinct scenario implemented.
   - Guidelines for each item:
     · Use visual, step-by-step language: say exactly which page to open, which
       button to click, what text/value to look for on screen.
     · Assume the reader is a non-developer: no code references, no jargon.
     · Be concise — one clear sentence per action or check.
     · If the same navigation step appears in multiple scenarios, extract it as a
       pre-condition at the top ("Pré-condição: ...").
     · Cover happy paths AND relevant error/edge cases.
     · If a scenario requires a specific setup (role, data, config), state it
       explicitly at the start of that group.
   - Do NOT add items that merely restate implementation details — focus on what
     the tester can observe and verify visually.

9. UPDATE AND MOVE PLAN
   - Open the plan file at {args}.
   - Set **Status:** to `Disponível para testes`.
   - Set **Versão:** to the new version tag (e.g. `v1.21.3`).
   - Set **Data:** to today's date (YYYY-MM-DD).
   - Move the plan file to docs/workflow/2-testing/ (create if it does not exist).
       git mv {args} docs/workflow/2-testing/<filename>
   - Include the moved file in the commit (amend or follow-up commit).

Return a final summary:
  - Version bumped to: vX.Y.Z
  - Tag created: vX.Y.Z
  - Tests written: <count> new test cases
  - QA checklist items: <count>
  - Plan moved to: docs/workflow/2-testing/<filename>
  - Deploy steps required: yes/no (if yes, point to ## Notas de Deploy in the plan)
```

---

## Output

After both agents complete, output:

```
Implementação concluída.
Versão: vX.Y.Z — <feature title>
Plan: docs/workflow/2-testing/<filename> → Status: Disponível para testes
```
