---
description: Generate a standardized commit message from the current branch and staged changes
---

## Steps

1. **Get the ticket number from the current branch name**
   // turbo

```bash
git branch --show-current
```

Extract the ticket number (e.g. `LBHAM-1590`) from the branch name. Branch names follow patterns like:

- `bugfix/LBHAM-XXXX-description`
- `feature/LBHAM-XXXX-description`
- `responsive/LBHAM-XXXX`

If no ticket number is found, ask the user for it.

2. **Check what is staged**
   // turbo

```bash
git diff --cached --stat
```

If nothing is staged, tell the user "No hay cambios en staging" and stop.

3. **Read the staged diff to understand the changes**
   // turbo

```bash
git diff --cached
```

4. **Compose the commit message**

Format: `[TICKET] Brief description`

Rules:

- Ticket number always in square brackets: `[LBHAM-XXXX]`
- One space after the closing bracket
- Description starts with a capital letter
- Keep the first line under 72 characters total
- No period at the end
- English only
- Use present tense or gerund for the action (e.g. "Fix", "Fixing", "Add", "Removing", "Prevent")

Examples based on the user's actual commit history:

- `[LBHAM-1397] Fix background for search box and cart`
- `[LBHAM-1397] Removing unused code from old SearchLoader`
- `[LBHAM-1463] Display message change layout to use icon always for title-less messages`
- `[LBHAM-1464] Fix formatting for dynamic html`
- `[LBHAM-1131] Fix coloring and overflow for buttons on ground search modal`
- `[LBHAM-1366] Prevent home airport to be loaded twice`

5. **Present the message and ask if the user wants to expand**

Show the proposed commit message and ask:

- "¿Querés agregar más detalle?"

If yes, add a body with bullet points below the main line:

```
[LBHAM-XXXX] Brief description

- Detail 1
- Detail 2
```

Present the final message for the user to copy. **Do NOT run git commit. Only output the message.**
