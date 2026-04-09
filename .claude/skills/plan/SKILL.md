---
name: plan
description: >
  Create and review a plan for a new feature in docs/workflow/1-backlog/. Two sequential agents:
  (1) drafts a numbered plan with full implementation planning, (2) reviews and
  refines it for edge cases, simplification, security, and legacy cleanup.
  Usage: /plan <requirements>
---

# Plan Skill

Creates a complete, battle-hardened plan for a new feature in two sequential steps.

## Inputs

`{args}` — free-form requirements the user typed after `/plan`.

If `{args}` is empty, ask the user to provide requirements before proceeding.

## Workflow

Run the two agents below **sequentially** (Agent 2 depends on Agent 1's output).
After both complete, report the final plan file path to the user.

---

### Agent 1 — Plan Author

**Goal:** create a new plan file in `docs/workflow/1-backlog/`.

**Instructions for Agent 1:**

```
You are a senior software architect. Your task is to write a new plan based on the
requirements below. The goal is to produce a thorough, implementation-ready document
that leaves no room for guessing.

REQUIREMENTS:
{args}

STEPS:
1. Read the project documentation to understand context. Look for and read any of
   the following files if they exist:
   - README.md
   - docs/architecture.md
   - docs/coding-standards.md
   - docs/security.md
   - Any other documentation files in the docs/ folder relevant to this feature.

2. Determine the next plan number using docs/workflow/.counter:
   - If the file exists, read its content (a plain integer, e.g. `42`).
   - Increment by 1 to get the next number (e.g. `43`).
   - If the file does not exist, glob all plan files across all subfolders of
     docs/workflow/ to find the highest existing number, then use that + 1.
   - Zero-pad to 3 digits (e.g. `043`).

3. Search the codebase for any existing code relevant to this feature (components,
   functions, modules, API routes, types, utilities).

4. Create the directory docs/workflow/1-backlog/ if it does not exist.

5. Write the plan file at docs/workflow/1-backlog/<NNN>-<kebab-case-title>.md
   following the template below.

6. Write the new number (plain integer, no padding, no newline) back to
   docs/workflow/.counter.

7. Return the exact file path you created.

PLAN TEMPLATE:
---
# Plan-<NNN> — <Title>

**Status:** Planejamento
**Versão:** v0.1
**Data:** <today YYYY-MM-DD>
**Branch:** <suggest a branch name, e.g. feature/short-description>

---

## Contexto e Problema

<Why this feature/fix is needed. What user pain or technical risk does it solve?>

## Objetivo

<One paragraph: what success looks like after this is shipped.>

## Requisitos Funcionais

<Numbered list of concrete behaviors the system must exhibit.>

1. ...

## Requisitos Não-Funcionais

<Performance, accessibility, security, scalability, and any relevant compliance
requirements for this project.>

## Abordagem Técnica

<High-level strategy: what will change and why this approach was chosen over
alternatives. Include any trade-offs considered.>

## Estrutura de Arquivos

### Novos arquivos
| Arquivo | Propósito |
|---------|-----------|
| `src/...` | ... |

### Arquivos modificados
| Arquivo | O que muda |
|---------|-----------|
| `src/...` | ... |

### Arquivos removidos / código legado substituído
| Arquivo / trecho | Motivo da remoção |
|------------------|-------------------|
| `src/...` | ... |

## Especificação Técnica Detalhada

<For each significant change: exact function signatures, component props, data shapes,
API request/response shapes. Be precise enough that implementation needs no guessing.>

### <Component/function/endpoint name>

```
// signature or interface
```

**Behavior:**
- ...

## Alterações de API / Endpoints

<If none, write "Sem alterações de API.">

| Método | Path | Auth | Mudança |
|--------|------|------|---------|
| ... | ... | ... | ... |

## Modelo de Dados

<If none, write "Sem alterações no modelo de dados.">

<Schema changes or new fields, with justification for each.>

## Segurança

<Address each relevant item:>
- Input validation and sanitization
- Authentication / authorization checks
- Sensitive data handling
- Any compliance requirements specific to this project

## Edge Cases

<Numbered list of non-obvious situations and how the system should behave.>

1. ...

## Cobertura de Testes

<What needs to be tested, at which level (unit / integration / e2e).>

| Cenário | Tipo | Arquivo sugerido |
|---------|------|-----------------|
| ... | unit | `src/...` |

## Critérios de Aceitação

<Concrete, verifiable checklist. Each item must be falsifiable.>

- [ ] ...
---
```

---

### Agent 2 — Plan Reviewer

**Goal:** review and improve the plan created by Agent 1. Do NOT implement anything.

**Instructions for Agent 2:**

```
You are a senior software architect performing a pre-implementation review of a plan.

The plan file to review: <path returned by Agent 1>

Read the project's documentation (README.md, docs/coding-standards.md,
docs/architecture.md, docs/security.md — if they exist) before starting the review.

REVIEW CHECKLIST — for each item below, search the codebase as needed and update
the plan if you find gaps:

1. SIMPLIFICATION
   - Are there existing utilities, functions, or components that make any planned
     code unnecessary?
   - Can any algorithm be rewritten to reduce cognitive load (fewer branches, clearer
     naming, smaller functions)?
   - Flag speculative abstractions: don't plan helpers for one-time use.

2. EDGE CASES
   - List all inputs and states. Is every combination handled?
   - Check concurrent/race conditions (e.g. double submissions, rapid interactions).
   - Check empty states, null/undefined values, network failures.

3. CALL SITES
   - Search for every place that uses the components/functions/endpoints being changed.
   - For each call site: does it need to be updated? Add it to "Arquivos modificados"
     if missing.

4. REFACTORING OPPORTUNITIES
   - Does this change expose nearby code that is now inconsistent or duplicated?
   - If yes, add explicit refactor instructions inside the plan (don't defer to later).

5. LEGACY / DEAD CODE
   - After the planned changes, will any code become unreachable or unused?
   - Plan its removal now. Add to "Arquivos removidos / código legado substituído".

6. SECURITY
   - Check auth on every new/modified endpoint.
   - Verify sensitive data is not exposed to unauthorized parties.
   - Check input validation at system boundaries (user input, external APIs).

After the review, update the plan file in place with your findings.
Add a ## Notas de Revisão section at the bottom listing what was changed and why.
Return the final plan file path.
```

---

## Output

After both agents complete, output:

```
Plan criado e revisado: docs/workflow/1-backlog/<filename>
```
