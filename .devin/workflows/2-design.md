---
description: Design Workflow
---

# Design Workflow

## When to use

This workflow activates when:

- User types `/design` or `/design --id=[task-id]`
- User asks for implementation options
- User wants to explore different approaches

## Multi-Tasking Support

**Task ID Parameter (Optional):**

- Use `--id=[task-id]` to work on a specific task
- Example: `/design --id=notif`
- Reads: `docs/development/current-task-notif.md`
- Without `--id`: Uses default `docs/development/current-task.md`

## Prerequisites

- Discovery must be complete
- If `--id` provided: Check `docs/development/current-task-[task-id].md`
- If no `--id`: Check `docs/development/current-task.md`
- If Discovery not done, suggest running `/discovery [--id=[task-id]]` first

## Steps

1. **Determine task file path**
   - If user provides `--id=[task-id]`: Use `docs/development/current-task-[task-id].md`
   - Otherwise: Use `docs/development/current-task.md` (default)

2. **Load context**
   - Read the determined task file
   - Review Discovery findings (current state and gaps)
   - Verify Design stage is not already complete

3. **Generate design alternatives**
   Before proposing alternatives, apply these filters to guide the options:

   ```
   ## DESIGN PRINCIPLES (evaluate before proposing)

   1. Minimal change first — Can this be fixed in <20 lines in 1-2 files?
   2. Angular replication — Does Angular already have a working solution to replicate or adapt?
   3. Risk vs. scope — Prefer surgical fixes over architectural changes for Bug Fix tasks.
      Reserve architectural changes for Feature or Performance tasks.
   ```

   Based on gaps identified, create 2-3 distinct approaches. **Always include at least one minimal/surgical option:**

   ```
   ## DESIGN OPTIONS

   ### Option A: [Descriptive Name]
   **Approach:** [High-level description]

   **Implementation Details:**
   - [Key implementation point]
   - [Key implementation point]

   **Does it replicate Angular behavior?** Yes / No / Adapted
   **Estimated lines changed:** ~[N]
   **Files touched:** [N]
   **Effort:** (1-5 scale)
   **Risk:** Low/Medium/High

   **Pros:**
   - [Advantage]

   **Cons:**
   - [Disadvantage]

   ---

   ### Option B: [Descriptive Name]
   [Same structure]

   ---

   ### Option C: [Descriptive Name] (if needed)
   [Same structure]
   ```

4. **Present options to user**
   - Present the generated design alternatives
   - Ask for user input on the options

5. **Discuss and select decision**
   Once user selects an approach:
   - Confirm the choice
   - Ask for any modifications to the selected approach
   - Document reasons for selection

6. **Document decision**
   Update the Design Decisions section in the task file:

   ```markdown
   ## Design Decisions

   <!-- Updated by /design workflow -->

   ### Selected Approach

   - **Option:** [Selected option name]
   - **Key Points:** [Main implementation details]

   ### Rationale

   - [Why this option was chosen]
   - [Key benefits expected]

   ### Rejected Alternatives

   - Option [X]: [Why rejected]
   - Option [Y]: [Why rejected]
   ```

7. **Update progress tracker**
   Mark Design as complete:

   ```markdown
   | Design | | [Date] | Selected: [approach name] |
   ```

8. **Add to decision log**

   ```markdown
   - [Date] Design - Selected [approach name] - [Brief rationale]
   ```

9. **Create implementation plan**
   Break down the selected approach:

   ```
   ## IMPLEMENTATION PLAN

   1. [First component/task]
      - Create [file/component]
      - Implement [functionality]

   2. [Second component/task]
      - Modify [existing file]
      - Add [new feature]

   3. [Continue...]
   ```

10. **Suggest next step**
    Output:

    ```
    Design Phase Complete

    Selected approach: [Name]

    I've documented the decision and created an implementation plan in the task file.

    Next step: Run `/implement [--id=[task-id]]` to start building the solution.

    💡 Remember to use --id=[task-id] if working on a specific task.

    Would you prefer incremental implementation (with checkpoints) or continuous?
    ```

## Important Notes

- Always provide meaningful alternatives, not just variations
- Consider existing code and patterns from discovery
- Be realistic about effort and complexity estimates
- Document why alternatives were rejected
- Break down implementation into clear steps
