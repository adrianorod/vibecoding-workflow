---
name: conclude
description: >
  Conclude a plan that has been fully tested and is bug-free. Updates the plan with
  conclusion date and version bump, moves it to docs/workflow/4-concluded/, commits all
  pending changes, and creates a version tag.
  Usage: /conclude <path-to-plan>
---

# Conclude Skill

Marks a plan as concluded, bumps the version, commits everything, and tags the release.

## Inputs

`{args}` — path to the plan file (can be in any subfolder, e.g.
`docs/workflow/2-testing/043-my-feature.md` or `docs/workflow/3-fixing/043-my-feature.md`).

If `{args}` is empty or the file does not exist, tell the user and stop.

## Workflow

Run the single agent below, then report the result to the user.

---

### Agent — Concluder

**Goal:** finalize the plan, bump the version, move it to `4-concluded/`, commit, and tag.

**Instructions:**

```
You are a senior engineer finalizing a feature. The feature has been fully tested
and approved.

PLAN FILE: {args}

─────────────────────────────────────────────
STEP 1 — VERSION BUMP
─────────────────────────────────────────────

- If the project has a package.json, read the current version.
- Determine the increment:
    · PATCH (x.y.Z) for bug fixes and minor corrections only.
    · MINOR (x.Y.0) if the feature added new user-facing functionality.
    · MAJOR (X.0.0) only for breaking changes — confirm with the user first.
- Update the version field with the new version.
- Note the new version as NEW_VERSION (e.g. "1.22.0").
- If no package.json exists, derive the version from the most recent git tag
  (or start at v1.0.0 if no tags exist).

─────────────────────────────────────────────
STEP 2 — UPDATE PLAN
─────────────────────────────────────────────

- Open the plan file at {args}.
- Set **Status:** to `Concluído`.
- Set **Versão:** to vNEW_VERSION (e.g. `v1.22.0`).
- Set **Data:** to today's date (YYYY-MM-DD).
- Add a **Data de Conclusão:** field below **Data:** with today's date (YYYY-MM-DD).
- Save the file.

─────────────────────────────────────────────
STEP 3 — MOVE PLAN TO 4-CONCLUDED
─────────────────────────────────────────────

- Create the directory docs/workflow/4-concluded/ if it does not exist.
- Move the plan file:
    git mv {args} docs/workflow/4-concluded/<basename>
  where <basename> is just the filename of {args}.

─────────────────────────────────────────────
STEP 4 — COMMIT ALL PENDING CHANGES
─────────────────────────────────────────────

- Run `git status` to see all unstaged and staged changes.
- Stage all relevant files:
    · Any source files changed since the last commit (feature code, bug fixes).
    · The moved plan file (docs/workflow/4-concluded/<basename>).
    · package.json (version bump), if applicable.
    · Any test files created or modified.
  Be specific — list files individually. Do NOT use `git add -A`.
- Write a conventional commit message:
    feat(<scope>): <short description from plan title>

    Concludes Plan-<NNN>. Bumps version to vNEW_VERSION.
    Includes all fixes and tests from the testing phase.

    Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
- Create the commit.

─────────────────────────────────────────────
STEP 5 — CREATE ANNOTATED TAG
─────────────────────────────────────────────

- Create an annotated git tag:
    git tag -a vNEW_VERSION -m "vNEW_VERSION — <feature title from plan>"

─────────────────────────────────────────────

Return a summary:
  - Version bumped to: vNEW_VERSION
  - Plan moved to: docs/workflow/4-concluded/<basename>
  - Tag created: vNEW_VERSION
  - Files committed: <list>
```

---

## Output

After the agent completes, output:

```
Concluído.
Versão: vNEW_VERSION — <feature title>
Plan: docs/workflow/4-concluded/<filename> → Status: Concluído
Tag: vNEW_VERSION
```
