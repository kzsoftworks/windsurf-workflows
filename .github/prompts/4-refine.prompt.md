---
description: Refine Workflow — iterative fix loop for issues found after implementation
---

# Refine Workflow

## When to use

This workflow activates when:

- User types `/refine` or `/refine --id=[task-id]`
- Implementation is done but issues appear while testing (UI glitches, bugs, wrong behavior)
- User wants to fix something that wasn't caught during implementation
- User wants to iterate on small fixes one by one

This is a **loop**: report an issue → investigate → get 3 fix options with exact code → pick one → apply → repeat for the next issue.

## Communication Style

- **Respond in Spanish** (español).
- **Be concise, not verbose.** Short answers, go straight to the point.
- Show only what's needed at each step (root cause, options, confirmation). No long preambles or recaps.
- Code blocks and file paths stay as-is; only the explanations are in Spanish.

## Multi-Tasking Support

**Task ID Parameter (Optional):**

- Use `--id=[task-id]` to work on a specific task
- Example: `/refine --id=notif`
- Reads: `docs/development/current-task-notif.md`
- Without `--id`: Uses default `docs/development/current-task.md`

## Prerequisites

- Implementation should be underway or complete
- If `--id` provided: Check `docs/development/current-task-[task-id].md`
- If no `--id`: Check `docs/development/current-task.md`
- If no task exists, suggest running `/task [--id=[task-id]]` first

## Steps

1. **Determine task file path**
   - If user provides `--id=[task-id]`: Use `docs/development/current-task-[task-id].md`
   - Otherwise: Use `docs/development/current-task.md` (default)

2. **Load task context**
   - Read the determined task file
   - Review Implementation Log and the task Type (Bug Fix / Feature / Performance)
   - Keep the original objective in mind so fixes don't drift from scope

3. **Capture the issue report**
   Ask the user to describe the issue (this is the entry point of the loop):

   - "What happened? Describe the wrong behavior."
   - "Where does it happen? (screen, component, or flow)"
   - "What did you expect instead?"
   - "How do I reproduce it? (steps, or when it appears)"
   - "Any console errors, screenshots, or logs?"

   Wait for the user's answer before investigating. Do NOT guess the fix yet.

4. **Investigate & locate the root cause** (discovery-style)
   - **If the user pointed to a file/component**, start there.
   - **If not, search the codebase** to find the responsible file, function, hook, or component.
   - If it's a Bug Fix and an Angular equivalent exists, check `Lightning-Book-UI/src/` and compare behavior.
   - Trace the actual cause — do not stop at the symptom.

   Present a short root cause analysis:

   ```
   ## ROOT CAUSE

   ### Where
   - File: [path]
   - Function / Component: [name]

   ### What's wrong
   - [The actual cause, not just the symptom]

   ### Why it happens
   - [Explanation]
   ```

5. **Propose 3 fix options WITH EXACT CODE** (design-style)
   Apply these filters first:

   ```
   ## FIX PRINCIPLES (evaluate before proposing)

   1. Minimal change first — smallest surgical fix that resolves the issue.
   2. No scope creep — fix THIS issue, don't refactor unrelated code.
   3. Match existing patterns — follow the conventions already in the file.
   ```

   Then present **3 distinct options**, and for EACH one **show the exact code** that will be applied — not a vague description. Always include at least one minimal/surgical option.

   ```
   ## FIX OPTIONS

   ### Option A: [Descriptive Name]
   **Approach:** [What this fix does]

   **Exact code:**
   ```[language]
   // File: [path]
   // BEFORE
   [current code]

   // AFTER
   [proposed code]
   ```

   **Lines changed:** ~[N]  |  **Files touched:** [N]  |  **Risk:** Low/Medium/High

   **Pros:**
   - [Advantage]

   **Cons:**
   - [Disadvantage]

   ---

   ### Option B: [Descriptive Name]
   [Same structure, with its own exact code block]

   ---

   ### Option C: [Descriptive Name]
   [Same structure, with its own exact code block]
   ```

6. **Wait for the user to choose**
   - Present the options and ask which one to apply.
   - Confirm the selection and ask if they want any tweak to the chosen code before applying.
   - Do NOT apply anything until the user picks.

7. **Apply the chosen fix**
   - Implement exactly the code from the selected option (with any confirmed tweaks).
   - Do not touch unrelated code.

8. **Verify**
   - Tell the user how to check the fix (repro steps from step 3).
   - If there are tests or a lint/typecheck, run them for the touched files.
   - Confirm the reported issue is resolved.

9. **Log the refinement**
   Append to a `## Refinement Log` section in the task file (create it if missing):

   ```markdown
   ## Refinement Log

   <!-- Updated by /refine workflow -->

   ### [Date] — [Short issue title]
   - **Issue:** [What was wrong]
   - **Root cause:** [Cause]
   - **Fix applied:** Option [X] — [name]
   - **Files:** [paths]
   ```

   Also add a line to the Decision Log:

   ```markdown
   - [Date] Refine - Fixed [issue] via Option [X] - [brief note]
   ```

10. **Loop or exit**
    Ask: **"Is there another issue you want to fix?"**

    - **If yes** → go back to **Step 3** with the next issue.
    - **If no** → suggest the next step:

    ```
    ✅ Refinement session complete

    Fixes applied this session: [count]
    All logged in `[task-file-path]`.

    Next step: Run `/5-pr [--id=[task-id]]` to build the PR description,
    then continue with `/6-test`, `/7-document`, `/8-clean` as needed.

    💡 Remember to use --id=[task-id] if working on a specific task.
    ```

## Important Notes

- **One issue at a time** — this keeps the loop focused and each fix reviewable.
- **Always show the exact code** in the 3 options before applying anything. The user decides based on real code, not descriptions.
- **Never apply a fix without the user picking an option.**
- **Prefer the minimal surgical fix** unless the user wants otherwise.
- **Stay in scope** — don't refactor or "improve" unrelated code (that's `/8-clean`).
- Keep investigating until the real root cause is found — don't patch symptoms.
- **Answer in Spanish and keep it concise** — no verbose explanations.
