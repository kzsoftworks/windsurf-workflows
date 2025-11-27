---
description: List Active Tasks
---

# Tasks Workflow

## When to use
This workflow activates when:
- User types `/tasks`
- Need to see all active tasks
- Switching between features
- Starting work and want to see what's in progress

## Steps

1. **Scan development directory**
   Look for all task files matching pattern:
   ```
   docs/development/current-task-*.md
   ```

2. **Parse each task file**
   For each file found:
   - Extract feature name from filename (after `current-task-`)
   - Read Progress Tracker table
   - Identify current stage and status
   - Get last update date from Decision Log

3. **Display active tasks**
   Show formatted list:
   ```
   📋 Active Tasks
   
   1. **[feature-name]** 
      Stage: [Scan ✅ | Design 🔄 | Ship ⏳]
      Last update: YYYY-MM-DD
      File: docs/development/current-task-[feature-name].md
   
   2. **[another-feature]**
      Stage: [Scan ✅ | Design ✅ | Ship 🔄]
      Last update: YYYY-MM-DD
      File: docs/development/current-task-[another-feature].md
   ```

4. **Provide quick actions**
   ```
   Quick actions:
   - Continue task: /scan [feature-name] | /design [feature-name] | /ship [feature-name]
   - Start new task: /scan [new-feature-name]
   - Complete task: /done [feature-name]
   ```

## Output Format

### When tasks exist
```
📋 Active Tasks (3)

1. **auth-system** 
   📍 Scan ✅ → Design ⏳ → Ship ⏳
   Last update: 2025-10-26
   
2. **spend-projection**
   📍 Scan ✅ → Design ✅ → Ship 🔄
   Last update: 2025-10-25
   
3. **audit-log**
   📍 Scan ✅ → Design ✅ → Ship ✅
   Last update: 2025-10-24
   Ready for /done

---
Continue: /design auth-system | /ship spend-projection | /done audit-log
Start new: /scan [feature-name]
```

### When no tasks exist
```
📋 No Active Tasks

No task files found in docs/development/

Start a new task:
/scan [feature-name]

Example: /scan user-authentication
```

## Principles
- **Quick overview**: See all work at a glance
- **Status clarity**: Clear visual indicators
- **Easy navigation**: Suggest next actions
- **No clutter**: Only show active tasks

## What NOT to do
- Don't show completed/archived tasks
- Don't include too much detail (keep it scannable)
- Don't require user interaction (just display)

## Example Usage
```
User: /tasks

AI: 
📋 Active Tasks (2)

1. **cloudflare-auth** 
   📍 Scan ✅ → Design ⏳ → Ship ⏳
   Last update: 2025-10-26
   
2. **payment-integration**
   📍 Scan ✅ → Design ✅ → Ship 🔄
   Last update: 2025-10-25

Continue: /design cloudflare-auth | /ship payment-integration
```
