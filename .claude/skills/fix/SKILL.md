---
name: fix
description: >
  Fix bugs reported after testing a plan. Optionally moves an existing plan to
  docs/workflow/3-fixing/ (or creates a new one if no plan is provided), writes a
  failing test per bug, fixes the code until tests pass, runs quality gates,
  and documents bugs in the plan.
  Usage: /fix [path-to-plan] <bug description 1> | <bug description 2> | ...
---

# Fix Skill

Fixes reported bugs using a test-first approach. Works with or without an existing plan.

## Inputs

`{args}` — optionally a plan file path, followed by bug descriptions separated by `|`.

Examples:
- `/fix docs/workflow/2-testing/043-my-feature.md O botão de confirmação não aparece no mobile`
- `/fix docs/workflow/2-testing/043-my-feature.md Bug 1 description | Bug 2 description`
- `/fix O menu fecha sozinho ao clicar em qualquer área`
- `/fix Bug 1 description | Bug 2 description`

Parse `{args}` as:
- If the first token looks like a file path (starts with `docs/` or ends with `.md`),
  treat it as the plan path. Everything after it is bug descriptions separated by `|`.
- Otherwise, treat the entire `{args}` as bug descriptions separated by `|` — no plan
  is involved.

If no bug descriptions are provided, ask the user to list the bugs before proceeding.

## Workflow

Run the two agents below **sequentially**.
After both complete, report a summary to the user.

---

### Agent 1 — Bug Fixer

**Goal:** prepare the plan (move existing or create new), write failing tests for each
reported bug, fix the bugs, confirm tests pass.

**Instructions for Agent 1:**

```
You are a senior software engineer.

PLAN FILE (may be empty if no plan was provided): <first token of {args} if it looks like a file path, otherwise empty>
BUGS REPORTED:
<bug descriptions, one per bullet>

STEPS:

1. PREPARE PLAN IN 3-FIXING

   CASE A — An existing plan file was provided:
   - Create the directory docs/workflow/3-fixing/ if it does not exist.
   - Move the plan file:
       git mv <plan-path> docs/workflow/3-fixing/<basename>
   - Open the moved plan and set **Status:** to `Em correção`.
   - Set **Data:** to today's date (YYYY-MM-DD).
   - Save the file.

   CASE B — No plan was provided:
   - Read docs/workflow/.counter to get the next sequential number N
     (zero-padded to 3 digits). Increment the counter and save it.
   - Create the directory docs/workflow/3-fixing/ if it does not exist.
   - Create a new file at docs/workflow/3-fixing/<NNN>-bugfix-<slug>.md
     where <slug> is a short kebab-case description of the first bug.
   - Populate the file with:

     # Bug Fix — <short title>

     **Status:** Em correção
     **Data:** <today YYYY-MM-DD>
     **Versão:** 1.0.0

     ## Contexto

     Bugs identificados durante testes ou uso em produção, sem plan de origem associado.

     ## Bugs Reportados

     <for each bug: numbered list with description and expected correct behavior>

   - Save the file.

2. READ CONTEXT
   - Read the full plan (now at docs/workflow/3-fixing/<basename>).
   - Read README.md, docs/coding-standards.md, and docs/architecture.md (if they exist).
   - Read the source files most likely related to each reported bug.
   - Check where existing tests live to follow project conventions.

3. FOR EACH BUG — write a failing test FIRST, then fix:

   a) WRITE FAILING TEST
      - Create (or add to an existing) test file following project conventions.
      - The test must describe the exact scenario that triggers the bug.
      - Run ONLY this test to confirm it fails.
      - If the test does not fail, re-read the bug description and adjust the test
        until it correctly captures the broken behavior.

   b) FIX THE BUG
      - Read every file you are about to edit before editing it.
      - Make the minimal change that fixes the root cause. Do not refactor unrelated code.
      - After fixing, run ONLY the tests created in step 3a to confirm they pass.
      - Iterate until the targeted tests pass.

4. Return a short summary: which bugs were fixed, which test files were created/modified.
```

---

### Agent 2 — Quality Gate & Plan Documenter

**Goal:** run quality gates, fix all errors/warnings, and document bugs in the plan.

**Instructions for Agent 2:**

```
You are a senior engineer doing a post-fix quality review.

PLAN FILE: docs/workflow/3-fixing/<basename derived from {args}>
BUGS REPORTED:
<bug descriptions, one per bullet>

─────────────────────────────────────────────
QUALITY GATE — run and fix until all pass
─────────────────────────────────────────────

Check package.json for available scripts, then run the following in order.
Fix every error and warning before proceeding to the next. Do not skip or suppress.

Common commands (adapt to what the project actually uses):
  npm run lint    (or equivalent)
  npm run type-check  (if the project uses TypeScript)
  npm test        (or: pnpm test / yarn test / bun test)

For React/Next.js projects, also run:
  npx -y react-doctor@latest . --verbose --diff

If any command exits with errors or warnings:
  - Read the output carefully.
  - Fix the root cause in the source files.
  - Re-run the command to confirm it passes.
  - Never use suppression shortcuts unless there is a documented reason in the plan.

─────────────────────────────────────────────
DOCUMENT BUGS IN THE PLAN
─────────────────────────────────────────────

Open docs/workflow/3-fixing/<basename> and add (or update) a section titled:

## Bugs Encontrados

For each reported bug, add a numbered entry:

### Bug N — <short title>

**Descrição:** <what the user reported>
**Causa raiz:** <what in the code was wrong>
**Correção aplicada:** <what was changed and in which file(s)>
**Teste criado:** `<path to the test file>`

─────────────────────────────────────────────
UPDATE QA CHECKLIST
─────────────────────────────────────────────

Review the existing `## Checklist de Testes Manuais` section in the plan.
If any of the bugs point to scenarios not yet covered by the checklist, add new
items following the same style (visual, step-by-step, non-developer language).
Only add items that are genuinely new — do not duplicate existing ones.

─────────────────────────────────────────────

Return a summary:
  - Quality gates: passed / failed (list what needed fixing)
  - Bugs documented: <count>
  - New QA checklist items added: <count>
```

---

## Output

After both agents complete, output:

```
Correção concluída.
Plan: docs/workflow/3-fixing/<filename> → Status: Em correção  [criado | movido de <origin>]
Bugs corrigidos: <count>
Novos itens no checklist de QA: <count>
```
