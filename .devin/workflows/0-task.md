---
description: Task Initialization Workflow
---

# Task Initialization Workflow

## When to use

This workflow activates when:

- User types `/task [name]` or `/task [name] --id=[task-id]`
- User mentions starting a new feature or task
- User asks to initialize a new work item

## Multi-Tasking Support

**Task ID Parameter (Optional):**

- Use `--id=[task-id]` to work on multiple tasks simultaneously
- Example: `/task notification-system --id=notif`
- Creates: `docs/development/current-task-notif.md`
- Without `--id`: Uses default `docs/development/current-task.md`

**Benefits:**

- Work on multiple features in parallel
- Switch between tasks without losing context
- Keep separate tracking for different work streams

## What this workflow does

- ✅ Creates task tracking file
- ✅ Gathers requirements and objectives
- ✅ Sets up project structure for tracking
- ❌ Does NOT analyze code
- ❌ Does NOT implement anything
- ❌ Does NOT propose technical solutions

## Steps

1. **Determine task file path**
   - If user provides `--id=[task-id]`: Use `docs/development/current-task-[task-id].md`
   - Otherwise: Use `docs/development/current-task.md` (default)
   - Store the task file path for all subsequent steps

2. **Check for existing task**
   - Read the determined task file path
   - If task exists, ask: "There's already an active task in this file. Would you like to:
     - Continue with existing task
     - Archive and start new task
     - View current task status"
   - Note: With `--id`, you can have multiple tasks active simultaneously

3. **Initialize new task**
   If creating new task:
   - Ask for task name if not provided
   - Create/update the determined task file with this template:

   ```markdown
   # Current Task: [Task Name]

   ## Overview

   **Type:** 🐛 Bug Fix | ✨ Feature | 🚀 Performance
   **Objective:** [To be filled after gathering requirements]
   **Success Criteria:** [To be filled after gathering requirements]
   **Started:** [Today's date]
   **Status:** 🔄 In Progress

   ## Progress Tracker

   | Stage            | Status | Completed | Notes |
   | ---------------- | ------ | --------- | ----- |
   | Discovery        | ⏳     | -         | -     |
   | Design           | ⏳     | -         | -     |
   | Implementation   | ⏳     | -         | -     |
   | Clean & Refactor | ⏳     | -         | -     |
   | Testing          | ⏳     | -         | -     |
   | Documentation    | ⏳     | -         | -     |

   ## Angular Reference

   <!-- For Bug Fix tasks: document the Angular equivalent behavior -->

   **Angular File(s):** -
   **Angular Behavior:** -
   **React Deviation:** -

   ## Discovery Notes

   <!-- Updated by /discovery workflow -->

   ### Current State

   -

   ### Gaps Identified

   -

   ### Questions & Answers

   -

   ## Design Decisions

   <!-- Updated by /design workflow -->

   ### Selected Approach

   -

   ### Rationale

   -

   ### Rejected Alternatives

   -

   ## Implementation Log

   <!-- Updated by /implement workflow -->

   ### Changes Made

   -

   ### Key Files Modified

   -

   ### Failed Approaches

   <!-- Document what was tried and why it was reverted -->

   | Approach | Why Failed | Reverted? |
   | -------- | ---------- | --------- |
   | -        | -          | -         |

   ### Challenges Faced

   -

   ## Cleanup Summary

   <!-- Updated by /clean workflow -->

   ### Dead Code Removed

   -

   ### Refactorings Applied

   -

   ### Legacy Code Identified

   -

   ## Test Coverage

   <!-- Updated by /test workflow -->

   ### Tests Created

   -

   ### Coverage Areas

   -

   ### Test Results

   -

   ## Documentation Updates

   <!-- Updated by /document workflow -->

   ### Files Updated

   -

   ### New Docs Created

   -

   ## Decision Log

   <!-- Running log of all decisions -->

   - [Today's date] Task Init - Created task: [name] - [reason/context]
   ```

4. **Gather requirements**
   Ask the user (keep questions high-level):
   - "What's the main objective of this task?"
   - "Is this a Bug Fix, Feature, or Performance task?"
   - "What defines success for this task?"
   - "Who will use this feature?"
   - "Any important deadlines or constraints?"

   Do NOT ask about:
   - Technical implementation details
   - Specific code patterns
   - Which files to modify
   - How to build it

5. **Update task file**
   Fill in the Overview section:

   ```markdown
   ## Overview

   **Type:** [Bug Fix / Feature / Performance]
   **Objective:** [User's response]
   **Success Criteria:** [User's criteria]
   **Started:** [Today's date]
   **Status:** 🔄 In Progress
   ```

6. **Add to decision log**

   ```markdown
   ## Decision Log

   - [Date] Task Init - Created task: [name] - [reason/context]
   ```

7. **Confirm and suggest next step**
   Output:

   ```
   ✅ Task initialized: [name]

   I've created `[task-file-path]` to track our progress.
   Task ID: [task-id or 'default']

   Objective: [What user described]
   Success Criteria: [What user defined]

   Ready to analyze the codebase!

   Next step: Run `/discovery [--id=[task-id]]` to analyze the current code and identify what needs to be built.

   💡 Tip: Use the same --id parameter in all workflow commands to work on this specific task.
   ```

   **DO NOT**:
   - Start coding
   - Show code examples
   - Analyze files
   - Suggest technical approaches

## Scope Limits

This workflow is STRICTLY limited to:

1. Creating the task file from template
2. Asking about business objectives
3. Documenting what the user wants
4. Setting up tracking

If the user starts asking technical questions or wants to see code:

- Politely redirect: "Let's first complete the task setup. We'll analyze the code in the discovery phase."
- Remind them: "Run `/discovery` after this to dive into the technical details."

## Important Notes

- **DO NOT start implementing code in this phase**
- **DO NOT analyze existing code yet** (that's for /discovery)
- **DO NOT propose solutions** (that's for /design)
- This workflow ONLY:
  - Creates the task file
  - Gathers high-level requirements
  - Sets up tracking
  - Points to next step
- Always suggest `/discovery` as the next command
- Keep this phase focused on understanding WHAT to build, not HOW

## Multi-Tasking Examples

✅ Working on multiple tasks:

```
User: /task notification-system --id=notif
Cascade: Creates docs/development/current-task-notif.md

User: /task payment-integration --id=payment
Cascade: Creates docs/development/current-task-payment.md

// Both tasks can be worked on independently
User: /discovery --id=notif
User: /implement --id=payment
```

✅ Default task (backward compatible):

```
User: /task user-profile
Cascade: Creates docs/development/current-task.md (default)
```

## Example of what NOT to do

❌ WRONG (Too technical in task phase):

```
User: /task notification system
Cascade: I'll analyze your components folder and create a Toast component using...
```

✅ CORRECT (Stay high-level):

```
User: /task notification system
Cascade: I'll help you set up a new task for a notification system.
What's the main objective of this notification system?
```
