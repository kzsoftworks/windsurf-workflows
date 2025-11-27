---
description: Design Workflow - Evaluate Options & Choose Approach
---

# Design Workflow

## When to use
This workflow activates when:
- User types `/design [feature-name]` or just `/design`
- Multiple implementation approaches exist
- Need to document and evaluate alternatives
- After `/scan` for complex tasks

## Feature Name Parameter
- **With feature name**: `/design auth-system` - Works on `current-task-auth-system.md`
- **Without feature name**: `/design` - Shows active tasks and prompts for feature name
- **Feature naming**: Use kebab-case matching the task file name

## Prerequisites
- Task must have completed SCAN phase
- Task file `docs/development/current-task-[feature-name].md` must exist with SCAN section

## Steps

1. **Determine feature name**
   - If feature name provided: use it (e.g., `/design auth-system`)
   - If not provided:
     a. List active tasks from `docs/development/current-task-*.md`
     b. Filter to tasks with SCAN complete
     c. Ask: "Which feature to design? [list tasks with scan complete]"
     d. Wait for user response
   - Validate task file exists

2. **Load task context**
   - Read `docs/development/current-task-[feature-name].md`
   - Verify SCAN is complete (error if not)
   - Review objective and constraints from SCAN

3. **Generate implementation options**
   Create 2-3 distinct approaches:
   - Different architectural patterns
   - Different complexity levels
   - Different trade-offs

4. **Document each option**
   For each approach provide:
   - Descriptive name
   - Code example (5-10 lines max)
   - Pros list (2-3 items)
   - Cons list (2-3 items)
   - Effort estimate (Simple/Medium/Complex)

5. **Evaluate and recommend**
   - Compare options objectively
   - Consider task constraints from SCAN
   - Make clear recommendation with rationale

6. **Create implementation plan**
   For chosen option, list:
   - Ordered steps (3-6 items)
   - Each step as checkbox
   - Keep steps actionable and clear

7. **Update task file**
   Add DESIGN section after SCAN:
   ```markdown
   ## 🔄 DESIGN (YYYY-MM-DD HH:MM)
   
   ### Alternatives
   
   #### Option A: [Descriptive Name]
   ```typescript
   // Example code showing approach
   ```
   **Pros**: 
   - [Advantage 1]
   - [Advantage 2]
   
   **Cons**: 
   - [Disadvantage 1]
   - [Disadvantage 2]
   
   **Effort**: [Simple/Medium/Complex]
   
   #### Option B: [Descriptive Name]
   ```typescript
   // Example code showing approach
   ```
   **Pros**: 
   - [Advantage 1]
   - [Advantage 2]
   
   **Cons**: 
   - [Disadvantage 1]
   - [Disadvantage 2]
   
   **Effort**: [Simple/Medium/Complex]
   
   ### ✅ Decision: [Chosen Option]
   **Reason**: [Clear explanation why this option wins]
   
   ### 📝 Implementation Plan
   1. [ ] [Step 1]
   2. [ ] [Step 2]
   3. [ ] [Step 3]
   4. [ ] [Step 4]
   ```
   
   Update Progress Tracker:
   ```markdown
   | Design | ✅ | YYYY-MM-DD | Option [X] selected |
   ```
   
   Add to Decision Log:
   ```markdown
   - [YYYY-MM-DD HH:MM] Design - Selected [Option Name] because [key reason]
   ```

8. **Suggest next action**
   ```
   ✅ Design Phase Complete
   
   Selected approach: [Option name]
   Key reason: [One line summary]
   
   Implementation plan created with [N] steps.
   
   Next: Run `/ship` to implement the solution.
   ```

## Principles
- **Quality over quantity**: 2-3 well-thought options better than many
- **Real code examples**: Show actual implementation differences
- **Balanced evaluation**: Every option has pros and cons
- **Clear winner**: Make definitive choice with reasoning
- **Actionable plan**: Steps should be clear checkboxes

## What NOT to do
- Don't create more than 3 options
- Don't write long code examples (10 lines max)
- Don't be wishy-washy - pick a clear winner
- Don't create vague implementation steps
- Don't skip the "why" in your decision

## Example Output Format
```
🎨 DESIGN Complete: [Task Name]

Evaluated 3 approaches:
- Option A: [Name] (Simple)
- Option B: [Name] (Medium) ✅
- Option C: [Name] (Complex)

Selected: [Option B] - [One line reason]

Ready to implement with 4-step plan.

Next: `/ship` to start implementation
```