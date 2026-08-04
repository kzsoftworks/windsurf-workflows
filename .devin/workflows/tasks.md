---
description: Task Management Workflow
---

# Task Management Workflow

## When to use

This workflow activates when:

- User types `/tasks`
- User wants to list all active tasks
- User wants to switch between tasks
- User wants to archive or delete tasks
- User needs to manage multiple concurrent tasks

## What this workflow does

- ✅ Lists all active tasks
- ✅ Switches between tasks
- ✅ Archives completed tasks
- ✅ Deletes tasks
- ✅ Shows task summaries
- ❌ Does NOT create new tasks (use `/task` or `/perf-task`)

## Commands

### `/tasks` or `/tasks list`

Lists all active tasks with their status.

### `/tasks switch [task-id]`

Switches focus to a specific task (informational only - you still need to use `--id` in commands).

### `/tasks archive [task-id]`

Archives a completed task to `docs/development/archive/`.

### `/tasks delete [task-id]`

Deletes a task file (with confirmation).

### `/tasks summary`

Shows a summary of all tasks with key metrics.

## Steps

### For `/tasks list`

1. **Scan for task files**

   - Look for all files matching `docs/development/current-task*.md`
   - Parse each file to extract:
     - Task name
     - Task ID (from filename)
     - Current stage
     - Progress percentage
     - Last update date

2. **Display task list**
   Format as:

   ```
   ## 📋 Active Tasks

   ### 1. default (current-task.md)
   **Task:** User Authentication System
   **Progress:** ▓▓▓▓▓▓░░░░ 60% Complete
   **Stage:** Implementation (🔄 In Progress)
   **Started:** 2024-01-15
   **Last Updated:** 2 hours ago

   ### 2. notif (current-task-notif.md)
   **Task:** Notification System
   **Progress:** ▓▓░░░░░░░░ 20% Complete
   **Stage:** Design (✅ Complete)
   **Started:** 2024-01-16
   **Last Updated:** 1 day ago

   ### 3. perf-form (current-task-perf-form.md)
   **Task:** Form Performance Optimization
   **Progress:** ▓▓▓▓░░░░░░ 40% Complete
   **Stage:** Discovery (🔄 In Progress)
   **Started:** 2024-01-17
   **Last Updated:** 3 hours ago

   ---

   **Total Active Tasks:** 3

   💡 Commands:
   - View details: `/status --id=[task-id]`
   - Work on task: Use `--id=[task-id]` with any workflow command
   - Archive task: `/tasks archive [task-id]`
   ```

### For `/tasks switch [task-id]`

1. **Validate task exists**

   - Check if `docs/development/current-task-[task-id].md` exists
   - If not found, show available tasks

2. **Show task context**

   ```
   ## 🔄 Switching to Task: [task-id]

   **Task:** [Task Name]
   **Current Stage:** [Stage]
   **Progress:** [X]% Complete

   ### Quick Context
   **Objective:** [Task objective]
   **Last Activity:** [Recent decision or update]

   ### Next Steps
   Based on current progress, you can:
   - Continue: `/[current-stage] --id=[task-id]`
   - Check status: `/status --id=[task-id]`

   💡 Remember to use `--id=[task-id]` in all workflow commands to work on this task.
   ```

### For `/tasks archive [task-id]`

1. **Validate task completion**

   - Read task file
   - Check if all stages are complete (✅)
   - If not complete, ask for confirmation:

     ```
     ⚠️ Task is not complete yet ([X]% done)

     Are you sure you want to archive this task?
     - Yes, archive anyway
     - No, let me finish it first
     ```

2. **Create archive directory**

   - Ensure `docs/development/archive/` exists
   - Create if needed

3. **Archive the task**

   - Move file to `docs/development/archive/[task-id]-[date].md`
   - Add archive metadata:
     ```markdown
     ---
     archived: [date]
     completion: [percentage]
     duration: [days]
     ---
     ```

4. **Confirm archival**

   ```
   ✅ Task Archived

   Task "[Task Name]" has been archived to:
   docs/development/archive/[task-id]-[date].md

   Summary:
   - Completion: [X]%
   - Duration: [Y] days
   - Stages completed: [Z]/6

   Active tasks remaining: [N]
   ```

### For `/tasks delete [task-id]`

1. **Confirm deletion**

   ```
   ⚠️ Delete Task Confirmation

   You're about to delete:
   **Task:** [Task Name]
   **Progress:** [X]% Complete
   **File:** docs/development/current-task-[task-id].md

   This action cannot be undone.

   Type 'DELETE' to confirm, or anything else to cancel.
   ```

2. **Delete if confirmed**
   - Remove the task file
   - Show confirmation:

     ```
     ✅ Task Deleted

     Task "[Task Name]" has been permanently deleted.

     Active tasks remaining: [N]
     ```

### For `/tasks summary`

1. **Gather all task metrics**

   - Total active tasks
   - Average completion percentage
   - Tasks by stage
   - Total time invested

2. **Display summary**

   ```
   ## 📊 Task Summary Dashboard

   ### Overview
   - **Total Active Tasks:** 3
   - **Average Progress:** 40%
   - **Total Time Invested:** 12 days

   ### By Stage
   - 🔍 Discovery: 1 task
   - 🎨 Design: 0 tasks
   - 💻 Implementation: 1 task
   - 🧹 Clean: 0 tasks
   - 🧪 Testing: 0 tasks
   - 📚 Documentation: 1 task

   ### By Type
   - 🚀 Performance: 1 task
   - ⚙️ Feature: 2 tasks

   ### Recent Activity
   - Most recent: [task-id] - [X] hours ago
   - Least recent: [task-id] - [Y] days ago

   ### Recommendations
   - 🎯 Focus on: [task-id] (furthest along)
   - ⚠️ Attention needed: [task-id] (stale)
   ```

## Task File Naming Convention

- **Default task:** `docs/development/current-task.md`
- **Named tasks:** `docs/development/current-task-[task-id].md`
- **Archived tasks:** `docs/development/archive/[task-id]-[YYYY-MM-DD].md`

## Best Practices

1. **Use descriptive task IDs**

   - Good: `notif`, `auth`, `perf-form`
   - Bad: `task1`, `x`, `temp`

2. **Archive completed tasks**

   - Keep workspace clean
   - Preserve history for reference

3. **Regular status checks**

   - Use `/tasks summary` weekly
   - Identify stale tasks

4. **Consistent ID usage**
   - Always use the same `--id` for a task
   - Don't switch IDs mid-task

## Examples

### Working with multiple tasks

```bash
# Start first task
/task user-authentication --id=auth

# Start second task while first is in progress
/task notification-system --id=notif

# Check all tasks
/tasks list

# Work on auth task
/discovery --id=auth
/design --id=auth
/implement --id=auth

# Switch context to notif task
/tasks switch notif
/discovery --id=notif

# Check status of specific task
/status --id=auth

# Archive completed task
/tasks archive auth
```

### Managing task lifecycle

```bash
# List all active tasks
/tasks

# Get detailed summary
/tasks summary

# Archive completed task
/tasks archive auth

# Delete abandoned task
/tasks delete old-experiment
```

## Important Notes

- **Task IDs are persistent** - Use the same ID throughout the task lifecycle
- **Default task** - Commands without `--id` use `current-task.md`
- **Archive vs Delete** - Archive preserves history, delete removes permanently
- **No automatic switching** - You must use `--id` in each command
- **File-based system** - All tasks are stored as markdown files
