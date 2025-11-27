---
description: Done Workflow - Code Quality & Build Checks
auto_execution_mode: 3
---

# Done Workflow

## When to use
This workflow activates when:
- User types `/done [feature-name]` or just `/done`
- After completing implementation (post `/ship`)
- Before creating a PR or committing code
- When you need to ensure code quality standards

## Feature Name Parameter
- **With feature name**: `/done auth-system` - Validates `current-task-auth-system.md`
- **Without feature name**: `/done` - Shows shipped tasks and prompts for feature name
- **Feature naming**: Use kebab-case matching the task file name

## Prerequisites
- Code implementation should be complete
- All files should be saved
- No pending syntax errors in IDE

## Steps

1. **Determine feature name**
   - If feature name provided: use it (e.g., `/done auth-system`)
   - If not provided:
     a. List active tasks from `docs/development/current-task-*.md`
     b. Filter to tasks with SHIP complete
     c. Ask: "Which feature to validate? [list shipped tasks]"
     d. Wait for user response
   - Validate task file exists and SHIP is complete

2. **Type checking**
   Run TypeScript compiler in check mode:
   ```bash
   npx tsc --noEmit
   ```
   - Verifies all TypeScript types are correct
   - Catches type errors before runtime
   - No output files generated (--noEmit)

3. **Linting**
   Run ESLint to check code quality:
   // turbo
   ```bash
   npm run lint
   ```
   - Checks code style and patterns
   - Identifies potential bugs
   - Enforces project conventions

4. **Code formatting**
   Run Prettier to format code:
   // turbo
   ```bash
   npm run format
   ```
   - Ensures consistent code style
   - Auto-fixes formatting issues
   - Applies project formatting rules

5. **Build verification**
   Verify the project builds successfully:
   ```bash
   npm run build
   ```
   - Compiles the entire project
   - Catches build-time errors
   - Validates all dependencies resolve

6. **Run tests**
   Execute test suite (if tests exist):
   ```bash
   npm test
   ```
   - Runs all unit and integration tests
   - Validates functionality works as expected
   - Catches regressions

7. **Documentation check**
   Analyze modified files from `docs/development/current-task-[feature-name].md` SHIP section:
   
   **For new features or components:**
   - Check if technical doc exists in `docs/technical/[feature-name].md`
   - Check if user manual exists in `docs/user_manuals/[feature-name].md`
   
   **Suggest documentation:**
   ```
   📚 Documentation suggestions:
   
   Technical doc needed:
   - `docs/technical/[feature-name].md` - [Brief description]
     Example: Similar to docs/technical/error-logging-usage.md
   
   User manual needed:
   - `docs/user_manuals/[feature-name].md` - [Brief description]
     Example: Similar to docs/user_manuals/expiring-plans.md
   
   Should I create these docs? (y/n)
   ```
   
   **If user confirms (y):**
   - Create technical doc following `docs/technical/error-logging-usage.md` format
   - Create user manual following `docs/user_manuals/expiring-plans.md` format
   - Include code examples, usage patterns, and troubleshooting
   
   **If user declines (n):**
   - Note in task file that docs are pending
   - Continue with verification

8. **Report results**
   Summarize verification status:
   ```markdown
   ## ✅ DONE Results (YYYY-MM-DD HH:MM)
   
   ### Type Checking
   - [x] TypeScript compilation: ✅ No errors
   
   ### Code Quality
   - [x] Linting: ✅ Passed
   - [x] Formatting: ✅ Applied
   
   ### Build
   - [x] Production build: ✅ Success
   
   ### Tests
   - [x] Test suite: ✅ All passing (N tests)
   
   ### Documentation
   - [x] Docs: [Created/Pending/Up to date]
   
   ### Status
   **Code is ready for commit/PR** ✨
   ```

9. **Update task file**
   Add verification section to `docs/development/current-task-[feature-name].md`:
   ```markdown
   ## 🔍 DONE (YYYY-MM-DD HH:MM)
   
   ### Quality Checks
   - [x] Type checking passed
   - [x] Linting passed
   - [x] Code formatted
   - [x] Build successful
   - [x] Tests passing
   
   ### Ready for
   - [ ] Code review
   - [ ] PR creation
   - [ ] Deployment
   ```

## Principles
- **Automated validation**: Let tools catch issues
- **Fast feedback**: Run checks in logical order
- **Clear reporting**: Show what passed/failed
- **No manual fixes**: Tools should auto-fix when possible

## Output Format
```
🔍 DONE Complete

✅ All checks passed:
- TypeScript: No type errors
- Linting: Clean
- Formatting: Applied
- Build: Success
- Tests: N passing
- Documentation: [Created/Pending/Up to date]

Code is ready for commit! 🚀
```

## Handling Failures

### If type checking fails
```
❌ TypeScript errors found:
[List specific errors]

Fix these type issues and run /done again.
```

### If linting fails
```
❌ Linting issues found:
[List specific issues]

Run `npm run lint -- --fix` to auto-fix, then /done again.
```

### If build fails
```
❌ Build failed:
[Show build error]

Fix the build error and run /done again.
```

### If tests fail
```
❌ Tests failing:
[List failing tests]

Fix failing tests and run /done again.
```

## What NOT to do
- Don't skip any check step
- Don't proceed if checks fail
- Don't manually fix formatting (let tools do it)
- Don't ignore warnings (treat them seriously)

## Special Cases

### First time setup
If scripts don't exist in package.json:
```
⚠️ Missing scripts detected

Please add to package.json:
- "lint": "next lint"
- "format": "prettier --write ."
- "test": "jest" (or your test runner)
```

### No tests
If no tests exist:
```
⚠️ No tests found

Consider adding tests before shipping to production.
Verification will continue with other checks.
```

## Example Usage
```
User: /done

AI: Running verification checks...

✅ Type checking: Passed
✅ Linting: Passed  
✅ Formatting: Applied
✅ Build: Success (2.3s)
✅ Tests: 24 passing

All checks passed! Code is ready for PR. 🚀
```

## Integration with other workflows

### After /ship
```
User: /ship
AI: [completes implementation]
User: /done
AI: [runs all checks to validate]
```

### Before PR
```
User: Implementation done, ready for review
AI: Let me run /done to ensure everything is ready...
```

## Quick Reference
```bash
# Full verification sequence
npx tsc --noEmit          # Type check
npm run lint              # Lint code
npm run format            # Format code
npm run build             # Build project
npm test                  # Run tests
```