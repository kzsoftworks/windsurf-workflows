---
description: PR Workflow — build a concise PR description from the actual changes
---

# PR Workflow

## When to use

This workflow activates when:

- User types `/pr` or `/pr --id=[task-id]`
- Work is ready to open (or update) a Pull Request
- User wants a clean, concise PR description built from the real changes

Replaces the manual `/commit` flow for describing work — this focuses on the **PR body**.

## Communication Style

- **Interact in Spanish** (español) while gathering info and asking questions.
- **The PR body itself is written in English** (that's how the team's PRs are written).
- **Be concise, not verbose.** Say what needs to be said, nothing more. No filler, no marketing language.

## Multi-Tasking Support

**Task ID Parameter (Optional):**

- Use `--id=[task-id]` to work on a specific task
- Example: `/pr --id=notif`
- Reads: `docs/development/current-task-notif.md`
- Without `--id`: Uses default `docs/development/current-task.md`

## Prerequisites

- Implementation (and any `/4-refine` fixes) should be done
- Changes should be committed on a feature branch
- If no task file exists, still proceed by inspecting the diff directly

## Steps

1. **Determine task file path**
   - If `--id=[task-id]`: Use `docs/development/current-task-[task-id].md`
   - Otherwise: Use `docs/development/current-task.md` (default)

2. **Inspect the actual changes** (source of truth = the diff, not assumptions)
   - Identify the base branch (default `dev`; confirm if unsure).
   - Run:
     - `git diff [base]...HEAD --stat` → files touched + size
     - `git log [base]..HEAD --oneline` → commits
     - `git diff [base]...HEAD` → real changes (skim; focus on what's meaningful)
   - Read the task file (Objective, Implementation Log, Refinement Log, Design decision) to understand *intent*.

3. **Classify the change** (drives the template)
   - **Presentation / re-skin** (UI only, logic intact) → note the scope guard.
   - **Behavior / logic change** → prepare a **Before / Now** block.
   - **New feature**, **bug fix**, **refactor**, etc.
   - Note constraints worth stating: "Storybook only for now", "behind [flag]", "presentation only — data logic stays intact".

4. **Ask only what the diff can't tell you** (keep it to 1-3 questions, in Spanish)
   - PR title / ticket ID (e.g. `LGEN-XXX`)?
   - Base branch, if not `dev`?
   - Anything reviewers must know that isn't obvious from the code?
   Don't ask what you can already read from the diff or task file.

5. **Write the PR body** (English, concise) using the style template below.

6. **Present it copy-paste ready**
   - Output the PR body inside a single fenced ```markdown block so it can be copied directly.
   - Then ask (in Spanish) if they want to tweak anything.

7. **Optional — open the PR**
   - If the user wants, and `gh` is available, offer:
     `gh pr create --base [base] --title "[title]" --body "[body]"`
   - Do not run it without confirmation.

8. **Log it**
   - Add to the task file Decision Log:
     `- [Date] PR - Drafted PR "[title]" - [branch]`

## PR Style Template

Pick the shape that fits the change. Keep every bullet to one concrete line (component, flag, hook, behavior). No fluff.

**Shape A — Re-skin / presentation:**

```markdown
[Short Title]

[One sentence: what it is] ([scope guard, e.g. "presentation only — data logic stays intact: fetch, delete, navigation"]).

What was done:

- [Concrete change — component/file names]
- [Concrete change — what was swapped, to what]
- [Responsive / spacing / flag detail]
- [Story / test infra added]
```

**Shape B — Feature / re-skin wired to new widgets:**

```markdown
Description

[One sentence: what it is]. Same logic as the original, just [what changed]. [Constraint, e.g. "Storybook only for now"].

- [Change — e.g. "Swapped the N selects to the V2 Combobox, kept the X → Y cascade intact"]
- [Change — moved / replaced X with Y]
- [Change — new component / hook, "so the component is UI-only"]
- [Story added]
```

**Shape C — Behavior / logic change (use Before/Now):**

```markdown
Description

PR Summary
[One sentence: what the change guarantees].

Before:
[Old flow]
                         ⚠️ [What could go wrong]

Now:
[New flow]
                         ✅ [What is now guaranteed]

[One line on what this prevents.]
```

## Important Notes

- **The diff is the source of truth.** Describe what actually changed, not what the task file hoped to change.
- **Concise > complete.** A reviewer should grasp the PR in seconds.
- **PR body in English; talk to the user in Spanish.**
- Use **Before / Now with ⚠️/✅ only** when behavior/logic changed — not for pure re-skins.
- Always state scope guards ("presentation only", "behind [flag]", "Storybook only") when they apply.
- Don't invent changes. If something in the diff is unclear, ask.
