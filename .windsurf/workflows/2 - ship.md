---
description: Ship Workflow - Implement, Clean & Validate
---

# Ship Workflow

## When to use
This workflow activates when:
- User types `/ship [feature-name]` or just `/ship`
- Ready to implement the solution
- After `/design` for complex tasks
- After `/scan` for simple tasks

## Feature Name Parameter
- **With feature name**: `/ship auth-system` - Works on `current-task-auth-system.md`
- **Without feature name**: `/ship` - Shows active tasks and prompts for feature name
- **Feature naming**: Use kebab-case matching the task file name

## Prerequisites
- Task must have at least SCAN phase complete
- For complex tasks, DESIGN phase should be complete
- Task file `docs/development/current-task-[feature-name].md` must exist

## Steps

1. **Determine feature name**
   - If feature name provided: use it (e.g., `/ship auth-system`)
   - If not provided:
     a. List active tasks from `docs/development/current-task-*.md`
     b. Filter to tasks with SCAN complete (or DESIGN complete)
     c. Ask: "Which feature to ship? [list ready tasks]"
     d. Wait for user response
   - Validate task file exists

2. **Load task context**
   - Read `docs/development/current-task-[feature-name].md`
   - If DESIGN exists, load implementation plan
   - If only SCAN exists, work from those notes

3. **Implement solution**
   Based on plan or SCAN notes:
   - Write/modify code files
   - Follow project patterns from README
   - Use shadcn/ui components where applicable
   - Add necessary types/interfaces

4. **Track implementation progress**
   As you work:
   - Check off steps from implementation plan (if exists)
   - Note each file created/modified
   - Document any deviations from plan

5. **Clean code**
   Before finalizing:
   - Remove console.logs and debug code
   - Ensure descriptive variable/function names
   - Add TypeScript types where missing
   - Check imports are organized
   - Verify no unused code

6. **Validate implementation**
   Quick checks:
   - Code compiles without errors
   - Basic functionality works
   - Follows project conventions
   - No obvious bugs

7. **Update task file**
   Add SHIP section after DESIGN (or SCAN):
   ```markdown
   ## ✅ SHIP (YYYY-MM-DD HH:MM)
   
   ### Implementation
   - [x] `path/to/file1.tsx` - [What was changed]
   - [x] `path/to/file2.ts` - [What was changed]
   - [x] `path/to/new-file.tsx` - [Created for X purpose]
   
   ### 🧹 Cleanup
   - [x] Removed debug console.logs
   - [x] Added missing TypeScript types
   - [x] Renamed variables for clarity
   - [x] Organized imports
   
   ### 📦 Final Status
   - **Tests**: [Status - e.g., "Need to add" or "3 added"]
   - **Docs**: [Status - e.g., "README updated" or "Pending"]
   - **Known Issues**: [Any pending items or none]
   
   ### 🎯 Task Complete!
   [Optional summary of what was accomplished]
   ```
   
   Update Progress Tracker:
   ```markdown
   | Ship | ✅ | YYYY-MM-DD | Implementation complete |
   ```
   
   Add to Decision Log:
   ```markdown
   - [YYYY-MM-DD HH:MM] Ship - Implemented [brief description]
   - [YYYY-MM-DD HH:MM] Ship - [Any significant deviation from plan]
   ```

8. **Provide summary**
   ```
   🚀 SHIP Complete: [Task Name]
   
   ✅ Implemented:
   - [Key feature 1]
   - [Key feature 2]
   
   📝 Files changed: [N files]
   
   🧹 Code cleaned and validated
   
   Next steps:
   - [ ] Add tests (if not done)
   - [ ] Update documentation (if needed)
   - [ ] Create PR for review
   ```

## Principles
- **Do the work**: This is where code gets written
- **Track everything**: Document what you actually did
- **Clean as you go**: Don't leave messy code
- **Be honest**: Note what's not done yet
- **Celebrate completion**: Mark the achievement

## What NOT to do
- Don't skip the cleanup phase
- Don't leave TODOs without documenting them
- Don't implement differently without noting why
- Don't mark complete if tests are broken
- Don't forget to update Progress Tracker

## Special Cases

### Simple task (only SCAN)
If going directly from SCAN to SHIP:
- Implementation is straightforward
- No alternatives needed
- Still do cleanup and validation

### Complex task (with DESIGN)
- Follow the implementation plan
- Check off each step
- Document any plan deviations

### Incomplete ship
If can't complete everything:
```markdown
### ⚠️ Partially Complete
**Implemented**: [What's done]
**Pending**: [What's left]
**Blockers**: [Why it's not complete]
```

## Example Output
```
🚀 SHIP Complete: Add status filter to PlansList

✅ Implemented:
- Status dropdown filter
- URL parameter persistence
- Integration with existing search

📝 Files changed: 4 files
- PlansList.tsx
- usePlans.ts
- constants.ts
- PlansList.test.tsx

🧹 All code cleaned and types added

Component is working! Ready for PR.
```