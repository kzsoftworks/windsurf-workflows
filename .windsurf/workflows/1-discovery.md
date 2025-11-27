---
description: Discovery Workflow
---

# Discovery Workflow

## When to use

This workflow activates when:

- User types `/discovery` or `/discovery --id=[task-id]`
- User asks to analyze current code
- User wants to understand what needs to be built

## Multi-Tasking Support

**Task ID Parameter (Optional):**

- Use `--id=[task-id]` to work on a specific task
- Example: `/discovery --id=notif`
- Reads: `docs/development/current-task-notif.md`
- Without `--id`: Uses default `docs/development/current-task.md`

## Prerequisites

- Task must be initialized
- If `--id` provided: Check `docs/development/current-task-[task-id].md`
- If no `--id`: Check `docs/development/current-task.md`
- If no task exists, suggest running `/task [--id=[task-id]]` first

## Steps

1. **Determine task file path**

   - If user provides `--id=[task-id]`: Use `docs/development/current-task-[task-id].md`
   - Otherwise: Use `docs/development/current-task.md` (default)

2. **Load task context**

   - Read the determined task file
   - Identify the objective and affected areas
   - Verify Discovery stage is not already complete

3. **Analyze current codebase**
   Based on task objective, examine:

   - Directory structure in mentioned areas
   - Existing components and patterns
   - Current implementations that might be reused
   - Dependencies and integrations
   - Database schema if relevant

4. **Present current state analysis**
   Format findings as:

   ```
   ## CURRENT STATE ANALYSIS

   ### Existing Components
   - [Component/File]: [What it does]
   - [Component/File]: [What it does]

   ### Relevant Patterns
   - [Pattern name]: [Where it's used]
   - [Pattern name]: [Where it's used]

   ### Dependencies
   - [Package]: [How it's relevant]
   - [Package]: [How it's relevant]

   ### Database/API
   - [Model/Endpoint]: [Current structure]
   ```

5. **Identify gaps**
   Present what's missing:

   ```
   ## GAP ANALYSIS

   ### Components to Create
   - [Component]: [Why needed]
   - [Component]: [Why needed]

   ### Modifications Required
   - [File/Component]: [What needs changing]
   - [File/Component]: [What needs changing]

   ### New Integrations
   - [Integration]: [Purpose]

   ### Technical Challenges
   - [Challenge]: [Why it's complex]
   ```

6. **Ask clarifying questions**
   Always ask:

   - "Are there any existing implementations I should be aware of?"
   - "Any specific patterns or conventions to follow beyond what's in the codebase?"
   - "Are there performance or scale requirements?"
   - "Any third-party services or APIs to integrate?"

7. **Update task file**
   Update the Discovery Notes section in `docs/development/current-task.md`:

   ```markdown
   ## Discovery Notes

   <!-- Updated by /discovery workflow -->

   ### Current State

   - [Summary of what exists]

   ### Gaps Identified

   - [What needs to be built]

   ### Questions & Answers

   - Q: [Question asked]
     A: [User's response]
   ```

8. **Update progress tracker**
   Mark Discovery as complete:

   ```markdown
   | Discovery | ✅ | [Date] | Initial analysis complete |
   ```

9. **Add to decision log**

   ```markdown
   - [Date] Discovery - Completed analysis - [Key findings summary]
   ```

10. **Suggest next step**
    Output:

    ```
    ✅ Discovery Phase Complete

    I've analyzed the current codebase and identified what needs to be built.
    The findings have been documented in `docs/development/current-task.md`.

    Key gaps identified: [Brief summary]

    Next step: Run `/design [--id=[task-id]]` to propose technical solutions based on this discovery.

    💡 Remember to use --id=[task-id] if working on a specific task.
    ```

## Important Notes

- Be thorough in analysis but concise in presentation
- Focus on areas relevant to the task objective
- Always update the task file with findings
- Don't make assumptions - ask when uncertain
- Reference specific files and patterns found
- Do not begin implementation.
