---
description: Clean & Refactor Workflow
---

# Clean & Refactor Workflow

## When to use

This workflow activates when:

- User types `/clean` or `/clean --id=[task-id]`
- Implementation is complete and needs cleanup
- User wants to remove dead code or refactor

## Multi-Tasking Support

**Task ID Parameter (Optional):**

- Use `--id=[task-id]` to work on a specific task
- Example: `/clean --id=notif`
- Reads: `docs/development/current-task-notif.md`
- Without `--id`: Uses default `docs/development/current-task.md`

## Prerequisites

- Implementation must be complete
- If `--id` provided: Check `docs/development/current-task-[task-id].md`
- If no `--id`: Check `docs/development/current-task.md`
- Code should be functional before cleaning
- If Implementation not done, suggest running `/implement [--id=[task-id]]` first

## Steps

1. **Determine task file path**

   - If user provides `--id=[task-id]`: Use `docs/development/current-task-[task-id].md`
   - Otherwise: Use `docs/development/current-task.md` (default)

2. **Load context**

   - Read the determined task file
   - Review implementation changes
   - Identify files modified and created
   - Verify Clean stage is not already complete

3. **Analyze codebase for cleanup opportunities**
   Scan the project for:

   ```
   ## CLEANUP ANALYSIS

   ### Dead Code Detection
   - [ ] Unused imports
   - [ ] Unreachable code blocks
   - [ ] Commented-out code
   - [ ] Unused variables/functions
   - [ ] Unused components
   - [ ] Empty files

   ### Legacy Code
   - [ ] Old implementations replaced by new feature
   - [ ] Deprecated patterns
   - [ ] Outdated dependencies
   - [ ] TODO comments that are resolved

   ### Refactoring Opportunities
   - [ ] Duplicate code blocks
   - [ ] Complex functions that can be simplified
   - [ ] Inconsistent naming patterns
   - [ ] Missing TypeScript types
   - [ ] Components that can be broken down
   ```

4. **Present cleanup plan**
   Format as actionable items:

   ```
   ## CLEANUP FINDINGS

   ### 🗑️ Dead Code to Remove
   - `path/to/file.ts` - Unused function `oldHelper()` (lines 45-62)
   - `components/Legacy.tsx` - Entire component no longer used
   - Multiple files - Unused import of `old-package`

   ### 🔄 Refactoring Opportunities
   - `utils/helpers.ts` - Functions `formatX()` and `formatY()` can be combined
   - `components/Feature.tsx` - Extract complex logic into custom hook
   - Multiple files - Inconsistent naming: `userId` vs `user_id`

   ### 📦 Dependencies
   - `old-package` - No longer used, can be removed
   - `@types/legacy` - Dev dependency not needed
   ```

5. **Get approval for changes**
   Ask the user:

   - "Should I proceed with removing all dead code identified?"
   - "Which refactoring opportunities should I tackle?"
   - "Any of these changes you'd prefer to skip?"
   - "Is there legacy code you want to keep for reference?"

6. **Execute approved cleanups**
   For each approved item:

   - Remove dead code
   - Apply refactorings
   - Update imports
   - Ensure consistency
   - Maintain functionality

7. **Run verification**
   After cleanup:

   - Check build still works
   - Verify no TypeScript errors introduced
   - Ensure all tests still pass (if any)
   - Confirm no functionality broken

8. **Update task file**
   Update Cleanup Summary in `docs/development/current-task.md`:

   ```markdown
   ## Cleanup Summary

   <!-- Updated by /clean workflow -->

   ### Dead Code Removed

   - Removed `[file]` - [reason]
   - Deleted [X] unused functions
   - Cleaned [Y] unused imports

   ### Refactorings Applied

   - Combined [functions] into [new function]
   - Extracted [component] into smaller components
   - Standardized naming across [files]

   ### Legacy Code Identified

   - `[file]` - [status: removed/kept for reference]

   ### Stats

   - Lines removed: [number]
   - Files deleted: [number]
   - Components refactored: [number]
   ```

9. **Update progress tracker**
   Mark Clean & Refactor as complete:

   ```markdown
   | Clean & Refactor | ✅ | [Date] | Removed [X] lines of dead code |
   ```

10. **Add to decision log**

```markdown
- [Date] Clean - Removed dead code and refactored - [X files affected]
- [Date] Clean - Kept [legacy file] for reference per user request
```

11. **Present summary and suggest next step**
    Output:

    ```
    ✅ Clean & Refactor Phase Complete

    ## Cleanup Summary:
    - 🗑️ Removed: [X] files, [Y] unused functions, [Z] dead imports
    - 🔄 Refactored: [A] components for better maintainability
    - 📉 Code reduction: [N] lines removed
    - ✨ Improvements: [List key improvements]

    The codebase is now cleaner and more maintainable.

    Next step: Run `/test [--id=[task-id]]` to ensure everything still works and add test coverage.
    ```

💡 Remember to use --id=[task-id] if working on a specific task.
```

## Cleanup Principles

- Never remove code that might be in use
- Ask before removing anything unclear
- Maintain backward compatibility
- Keep refactorings focused and safe
- Preserve comments that provide valuable context
- Update documentation if removing documented features

## Important Notes

- Always verify build after cleanup
- Be conservative with removal - when in doubt, ask
- Group similar changes together
- Explain the benefit of each refactoring
- Keep a record of what was removed in case of rollback needs
