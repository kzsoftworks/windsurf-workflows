---
description: Scan Workflow - Quick Analysis & UI Sketching
auto_execution_mode: 1
---

# Scan Workflow

## When to use
This workflow activates when:
- User types `/scan [feature-name]` or just `/scan`
- User wants a quick analysis before starting work
- User needs to understand context and sketch UI changes
- Starting any new feature or fix

## Feature Name Parameter
- **With feature name**: `/scan auth-system` - Creates/updates `current-task-auth-system.md`
- **Without feature name**: `/scan` - Shows active tasks and prompts for feature name
- **Feature naming**: Use kebab-case (e.g., `user-auth`, `payment-flow`, `audit-log`)

## Steps

1. **Determine feature name**
   - If feature name provided: use it (e.g., `/scan auth-system`)
   - If not provided:
     a. List active tasks from `docs/development/current-task-*.md`
     b. Ask: "Which feature? [list active tasks] or [new feature name]"
     c. Wait for user response
   - Validate feature name is kebab-case

2. **Initialize or load task**
   - Task file: `docs/development/current-task-[feature-name].md`
   - If exists and SHIP is complete, ask: "Task appears complete. Start fresh? (y/n)"
   - If not exists, create it with full structure:
   ```markdown
   # Current Task: [Task Name]
   
   ## Progress Tracker
   | Stage | Status | Date | Notes |
   |-------|--------|------|-------|
   | Scan | 🔄 | YYYY-MM-DD | Starting analysis |
   | Design | ⏳ | - | - |
   | Ship | ⏳ | - | - |
   
   ## Decision Log
   - [YYYY-MM-DD HH:MM] Task initialized
   
   ---
   ```
   - If exists, append SCAN section to current content

3. **Quick context analysis**
   Rapidly identify:
   - Main objective (one clear line)
   - 3-5 key files that will be affected
   - Direct dependencies only
   - Skip deep analysis (that's for /design)
   - Docummentation that needs to be updated if needed

4. **UI sketch (if applicable)**
   If task involves UI changes:
   - Create simple ASCII diagram
   - List shadcn/ui components needed
   - Keep it minimal and clear
   ```
   ┌─────────────────┐
   │   Component     │
   │   [sketch]      │
   └─────────────────┘
   ```

5. **Capture quick notes**
   List only critical items:
   - Hard constraints
   - Obvious risks
   - Must-answer questions
   - Current blockers

6. **Optional: Current state snippet**
   If helpful, show ONE relevant code snippet:
   ```typescript
   // Current implementation that matters
   ```

7. **Update task file**
   Add SCAN section after the tracker:
   ```markdown
   ## 📍 SCAN (YYYY-MM-DD HH:MM)
   
   ### Context
   - **Objective**: [Clear one-liner]
   - **Current files**: 
     - `path/to/file1.tsx`
     - `path/to/file2.ts`
   - **Dependencies**: [What it connects to]
   - **Documentation**:[What need to be created or modified]

   
   ### 🎨 UI Changes
   [ASCII sketch if applicable]
   
   ### ⚡ Quick Notes
   - [Only critical items]
   ```
   
   Also update Progress Tracker:
   ```markdown
   | Scan | ✅ | YYYY-MM-DD | Analysis complete |
   ```
   
   And add to Decision Log:
   ```markdown
   - [YYYY-MM-DD HH:MM] Scan - [Key finding or decision]
   ```

8. **Suggest next action**
   Based on complexity:
   - Simple task: "Ready for `/ship` - this is straightforward"
   - Complex task: "Multiple approaches possible - suggest `/design` next"
   - UI heavy: "UI sketch done - can proceed to `/ship` or refine with `/design`"

## Principles
- **Speed over depth**: 5-10 minute analysis max
- **Clarity over completeness**: Better to be clear on basics than thorough
- **Visual when needed**: Only sketch UI if it changes
- **Action-oriented**: Always suggest next step

## Output Format
```
🔍 SCAN Complete: [Task Name]

📍 Context captured:
- Objective: [one line]
- Files to modify: [count]
- [UI sketch included] (if applicable)

⚡ Key consideration: [most important thing to know]

Next: [/ship for simple tasks | /design for complex ones]
```

## What NOT to do
- Don't analyze every file in detail
- Don't list all possible approaches (save for /design)
- Don't implement anything
- Don't create complex diagrams
- Don't document obvious things

## Example Usage

### With feature name
```
User: /scan user-search
AI: Starting scan for 'user-search'...
```

### Without feature name (interactive)
```
User: /scan
AI: 
📋 Active tasks:
1. auth-system (Design phase)
2. payment-flow (Ship phase)

Which feature? [1, 2, or new feature name]

User: user-search
AI: Starting scan for 'user-search'...
```

### Legacy example
```
User: /scan add search to users page