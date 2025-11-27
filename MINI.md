# DevSuite - Quick Workflows Guide

Workflow system for agile and incremental development with Windsurf.

## 🚀 Quick Setup

1. **Open your project in Windsurf**
2. **Add DevSuite**: File → Add Folder to Workspace → Select this folder
3. **Done**: You now have access to all workflows

## 📋 Available Workflows

### Task Management

- **`/tasks`** - View all active tasks and their status
- **`/kickoff-scan`** - Initialize a new system with incremental roadmap

### Development Cycle

1. **`/scan [feature-name]`** - Quick analysis and UI sketch (5-10 min)
2. **`/design [feature-name]`** - Evaluate options and implementation (only if complex)
3. **`/ship [feature-name]`** - Implement, clean, and validate
4. **`/done [feature-name]`** - Verify quality and build before PR

## 💡 Workflow Patterns

### For simple tasks

```
/scan feature-name → /ship feature-name → /done feature-name
```

### For complex tasks

```
/scan feature-name → /design feature-name → /ship feature-name → /done feature-name
```

### For new systems

```
/kickoff-scan → /scan increment-1 → /ship increment-1 → /done increment-1
```

## 🎯 Key Features

- **Incremental**: Work in small, manageable steps
- **Documented**: Each phase is tracked in `docs/development/current-task-[feature-name].md`
- **Validated**: `/done` runs automatic checks (types, lint, build, tests)
- **Flexible**: Skip `/design` if the task is straightforward

## 📁 File Structure

```
docs/
  development/
    current-task-[feature-name].md    # Active tasks
  requirements/
    [system-name].md                  # System requirements
    [system-name]-roadmap.md          # Incremental roadmap
```

## 🔧 Useful Commands

```bash
# View active tasks
/tasks

# Start a new task
/scan user-authentication

# Continue with design
/design user-authentication

# Implement
/ship user-authentication

# Validate before PR
/done user-authentication
```

---

**Happy Coding!** 🚀

_Incremental development, documented and automatically validated._
