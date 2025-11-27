# Multi-Tasking System Guide

## Overview

The DevSuite workflows now support **multi-tasking**, allowing you to work on multiple features, optimizations, or tasks simultaneously without losing context.

## Key Concept: Task IDs

Every workflow command now accepts an optional `--id=[task-id]` parameter:

```bash
/task feature-name --id=my-feature
/discovery --id=my-feature
/implement --id=my-feature
```

### Task File Mapping

- **Without `--id`**: Uses `docs/development/current-task.md` (default)
- **With `--id=notif`**: Uses `docs/development/current-task-notif.md`
- **With `--id=perf-api`**: Uses `docs/development/current-task-perf-api.md`

## Quick Start

### Starting Multiple Tasks

```bash
# Start first task (default)
/task user-authentication

# Start second task with ID
/task notification-system --id=notif

# Start performance optimization with ID
/perf-task api-optimization --id=perf-api
```

### Working on Specific Tasks

Always use the same `--id` parameter throughout the workflow:

```bash
# Work on notification system
/discovery --id=notif
/design --id=notif
/implement --id=notif
/clean --id=notif
/test --id=notif
/document --id=notif

# Work on API optimization
/discovery --id=perf-api
/design --id=perf-api
/implement --id=perf-api
```

### Managing Tasks

```bash
# List all active tasks
/tasks

# Check status of specific task
/status --id=notif

# Check all tasks
/status --all

# Switch context (informational)
/tasks switch notif

# Archive completed task
/tasks archive notif
```

## Workflow Commands with Multi-Tasking

All workflow commands support the `--id` parameter:

| Command                    | With Task ID                | Default (no ID)            |
| -------------------------- | --------------------------- | -------------------------- |
| `/task [name] --id=X`      | Creates `current-task-X.md` | Creates `current-task.md`  |
| `/perf-task [name] --id=X` | Creates `current-task-X.md` | Creates `current-task.md`  |
| `/discovery --id=X`        | Reads `current-task-X.md`   | Reads `current-task.md`    |
| `/design --id=X`           | Reads `current-task-X.md`   | Reads `current-task.md`    |
| `/implement --id=X`        | Reads `current-task-X.md`   | Reads `current-task.md`    |
| `/clean --id=X`            | Reads `current-task-X.md`   | Reads `current-task.md`    |
| `/test --id=X`             | Reads `current-task-X.md`   | Reads `current-task.md`    |
| `/document --id=X`         | Reads `current-task-X.md`   | Reads `current-task.md`    |
| `/status --id=X`           | Shows status of task X      | Shows all tasks or default |

## Task Management Commands

### `/tasks` - List all active tasks

Shows all tasks with their progress, stage, and last update:

```
📋 Active Tasks

1. default (current-task.md)
   Task: User Authentication System
   Progress: ▓▓▓▓▓▓░░░░ 60%
   Stage: Implementation (🔄 In Progress)

2. notif (current-task-notif.md)
   Task: Notification System
   Progress: ▓▓░░░░░░░░ 20%
   Stage: Design (✅ Complete)
```

### `/tasks switch [task-id]` - Switch context

Provides context for a specific task:

```bash
/tasks switch notif
```

Shows task details and suggests next steps with the correct `--id` parameter.

### `/tasks archive [task-id]` - Archive completed task

Moves completed task to archive:

```bash
/tasks archive notif
```

Creates: `docs/development/archive/notif-2024-01-15.md`

### `/tasks delete [task-id]` - Delete task

Permanently deletes a task (with confirmation):

```bash
/tasks delete old-experiment
```

### `/tasks summary` - Dashboard view

Shows overview of all tasks with metrics and recommendations.

## Best Practices

### 1. Use Descriptive Task IDs

✅ **Good:**

- `auth` - Authentication system
- `notif` - Notification feature
- `perf-form` - Form performance optimization
- `api-v2` - API version 2

❌ **Bad:**

- `task1`, `task2` - Not descriptive
- `x`, `temp` - Too vague
- `my-super-long-task-name-that-is-hard-to-type` - Too long

### 2. Consistent ID Usage

Always use the same `--id` throughout the task lifecycle:

```bash
# ✅ Correct
/task notification-system --id=notif
/discovery --id=notif
/design --id=notif
/implement --id=notif

# ❌ Wrong - inconsistent IDs
/task notification-system --id=notif
/discovery --id=notifications  # Different ID!
```

### 3. Archive Completed Tasks

Keep your workspace clean:

```bash
# When task is complete
/tasks archive notif

# This moves the file to archive and keeps history
```

### 4. Regular Status Checks

Monitor all tasks:

```bash
# Weekly check
/tasks summary

# Identify stale tasks
# Focus on high-priority items
```

## Use Cases

### Scenario 1: Feature Development + Bug Fix

```bash
# Start feature development
/task payment-integration --id=payment
/discovery --id=payment

# Urgent bug comes in - start new task
/task fix-login-bug --id=bugfix
/discovery --id=bugfix
/implement --id=bugfix
/test --id=bugfix

# Bug fixed, back to feature
/design --id=payment
/implement --id=payment
```

### Scenario 2: Multiple Performance Optimizations

```bash
# Start multiple performance tasks
/perf-task form-rendering --id=perf-form
/perf-task api-calls --id=perf-api
/perf-task image-loading --id=perf-img

# Work on each independently
/discovery --id=perf-form
/discovery --id=perf-api

# Check progress
/tasks summary
```

### Scenario 3: Team Collaboration

```bash
# Developer A works on auth
/task authentication --id=auth
/discovery --id=auth
/design --id=auth

# Developer B works on notifications
/task notifications --id=notif
/discovery --id=notif
/design --id=notif

# Both can work simultaneously without conflicts
```

## File Structure

```
docs/development/
├── current-task.md                    # Default task
├── current-task-notif.md             # Notification task
├── current-task-perf-api.md          # API performance task
└── archive/
    ├── auth-2024-01-15.md            # Archived auth task
    └── bugfix-2024-01-14.md          # Archived bugfix
```

## Migration from Single Task

If you have an existing `current-task.md`:

1. **Continue using it** - It works as the default task
2. **Or rename it** - Add an ID for better organization:

   ```bash
   # Manually rename
   mv docs/development/current-task.md docs/development/current-task-myfeature.md

   # Then use
   /discovery --id=myfeature
   ```

## Backward Compatibility

The system is **100% backward compatible**:

- Commands without `--id` work exactly as before
- Existing `current-task.md` files continue to work
- No breaking changes to existing workflows

## Tips & Tricks

### 1. Quick Task Switching

Use shell aliases for frequent tasks:

```bash
# In your shell config
alias task-auth="echo 'Working on auth task - use --id=auth'"
alias task-notif="echo 'Working on notif task - use --id=notif'"
```

### 2. Task Naming Convention

Use prefixes for organization:

- `feat-*` - New features (feat-auth, feat-notif)
- `perf-*` - Performance optimizations (perf-api, perf-form)
- `fix-*` - Bug fixes (fix-login, fix-crash)
- `refactor-*` - Refactoring tasks (refactor-api, refactor-ui)

### 3. Archive Regularly

Keep only active tasks in the main directory:

```bash
# Weekly cleanup
/tasks summary
/tasks archive completed-task-1
/tasks archive completed-task-2
```

### 4. Use Status for Context Switching

Before switching tasks, check status:

```bash
# What was I doing on this task?
/status --id=notif

# Shows current stage and next steps
```

## Troubleshooting

### Problem: Forgot which task ID I used

**Solution:**

```bash
/tasks list
# Shows all active tasks with their IDs
```

### Problem: Used wrong task ID in a command

**Solution:**

- The command will create/read the wrong file
- Check with `/tasks list` to see what happened
- Manually rename the file if needed
- Use correct ID going forward

### Problem: Too many active tasks

**Solution:**

```bash
/tasks summary
# Identify stale or low-priority tasks
/tasks archive old-task
/tasks delete abandoned-task
```

### Problem: Lost track of task progress

**Solution:**

```bash
/status --id=my-task
# Shows complete status and next steps
```

## FAQ

**Q: Can I work on multiple tasks at the same time?**
A: Yes! That's the whole point of the multi-tasking system.

**Q: Do I need to use `--id` for every command?**
A: Only if you want to work on a specific task. Without `--id`, commands use the default task file.

**Q: Can I rename a task ID?**
A: Yes, but you need to manually rename the file in `docs/development/`.

**Q: What happens if I forget the `--id` parameter?**
A: The command will work on the default task (`current-task.md`).

**Q: Can I have different types of tasks active simultaneously?**
A: Yes! You can have regular tasks (`/task`) and performance tasks (`/perf-task`) active at the same time.

**Q: How do I know which task I'm currently working on?**
A: Use `/tasks list` or `/status` to see all active tasks. The system doesn't track a "current" task - you specify it with `--id` in each command.

**Q: Is there a limit to how many tasks I can have?**
A: No hard limit, but for practical purposes, keep it manageable (3-5 active tasks recommended).

## Summary

The multi-tasking system allows you to:

✅ Work on multiple features simultaneously
✅ Switch between tasks without losing context
✅ Keep separate tracking for different work streams
✅ Archive completed tasks for history
✅ Maintain backward compatibility with existing workflows

Remember: **Always use the same `--id` parameter throughout a task's lifecycle!**
