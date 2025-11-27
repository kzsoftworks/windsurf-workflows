---
description: Get current progress
---

# Status Workflow

## When to use

This workflow activates when:

- User types `/status` or `/status --id=[task-id]`
- User asks about current progress
- User wants to see task overview
- User asks "where are we?" or similar

## Multi-Tasking Support

**Task ID Parameter (Optional):**

- Use `--id=[task-id]` to check a specific task
- Example: `/status --id=notif`
- Without `--id`: Shows default task or lists all active tasks

## Prerequisites

- None - can be run at any time
- If no active task exists, inform user

## Steps

1. **Determine which task(s) to show**

   - If `--id=[task-id]` provided: Check `docs/development/current-task-[task-id].md`
   - If no `--id`: Check for all task files matching `docs/development/current-task*.md`
   - If no tasks found, output:

     ```
     ❌ No Active Tasks

     There are no tasks currently in progress.
     To start a new task, run: /task [name] [--id=[task-id]]
     ```

2. **Show task list (if multiple tasks and no --id)**
   If multiple tasks exist and no specific ID:

   ```
   ## 📋 Active Tasks

   1. **default** - [Task Name] - [X]% complete
      Status: [Current stage]
      File: docs/development/current-task.md

   2. **notif** - [Task Name] - [Y]% complete
      Status: [Current stage]
      File: docs/development/current-task-notif.md

   Use `/status --id=[task-id]` to see details for a specific task.
   Use `/tasks` to manage multiple tasks.
   ```

   Then ask: "Which task would you like to see details for?"

3. **Load task information**
   Extract from current task file:

   - Task name and objective
   - Current stage
   - Completed stages
   - Recent decisions
   - Any blockers

4. **Calculate progress**
   Count completed stages:

   - Total stages: 6 (Discovery, Design, Implementation, Clean, Test, Document)
   - Completed: Count ✅ marks
   - Progress percentage: (completed/total) \* 100

5. **Generate status report**
   Format as:

   ```
   ## 📊 Task Status Report

   **Task:** [Task Name]
   **Task ID:** [task-id or 'default']
   **Started:** [Date]
   **Progress:** ▓▓▓▓▓░░░░░ [X]% Complete

   ### 📈 Stage Progress
   | Stage | Status | Completed | Last Update |
   |-------|--------|-----------|-------------|
   | Discovery | ✅ | [Date] | Initial analysis complete |
   | Design | ✅ | [Date] | Selected: [approach] |
   | Implementation | 🔄 | - | In progress |
   | Clean & Refactor | ⏳ | - | Pending |
   | Testing | ⏳ | - | Pending |
   | Documentation | ⏳ | - | Pending |

   ### 🎯 Current Focus
   **Active Stage:** Implementation
   **Status:** [Current status from notes]
   **Next Step:** [Suggested command based on current stage]

   ### 📝 Recent Decisions
   - [Most recent 3-5 decisions from log]

   ### 🚧 Blockers (if any)
   - [Any noted blockers]
   ```

6. **Provide actionable next steps**
   Based on current stage:

   ```
   ### 💡 Recommended Actions

   Based on your current progress:
   - Continue with: `/[current stage command] [--id=[task-id]]`
   - Or skip to: `/[next stage] [--id=[task-id]]` (if current is optional)
   - Review details in: [task file path]
   - Switch tasks: `/tasks switch [task-id]`
   ```

7. **Show quick stats**
   If implementation or beyond:
   ```
   ### 📊 Quick Stats
   - Files created: [Count from implementation log]
   - Files modified: [Count]
   - Tests written: [Count from test log]
   - Documentation updated: [Count]
   ```

## Status Report Variations

### If task is complete:

```
## ✅ Task Complete!

**Task:** [Task Name]
**Completed:** [Date]
**Duration:** [Days/Hours]

All stages successfully completed.
Ready to start a new task with: /task [name]
```

### If task is blocked:

```
## ⚠️ Task Blocked

**Blocker:** [Description]
**Stage:** [Where blocked]

Action needed: [What needs to be resolved]
```

### If task is stale (no updates in 7+ days):

```
## 💤 Task Inactive

Last update was [X] days ago.
Would you like to:
- Continue where you left off
- Archive and start fresh
- Review what was done
```

## Advanced Status Options

If user asks for more detail:

- `/status detailed [--id=[task-id]]` - Show full notes from each stage
- `/status summary [--id=[task-id]]` - Just the progress bar and next step
- `/status timeline [--id=[task-id]]` - Show chronological decision log
- `/status --all` - Show status of all active tasks

## Important Notes

- Always show actionable next steps
- Keep status concise but informative
- Highlight any blockers prominently
- Use visual indicators (emojis, progress bars)
- Suggest appropriate commands based on current state
