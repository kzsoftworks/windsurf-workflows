# DevSuite - Development Guidelines & Workflows

This repository contains development guidelines, rules, and workflows to maintain code quality and consistency across projects.

## 🚀 Quick Start: Setting Up Multi-Workspace in Windsurf

When working on a project outside of the devsuite, you can configure Windsurf to use both your project workspace AND the devsuite workspace simultaneously. This gives you access to all the development rules and workflows while working on your project.

### Step 1: Open Your Project in Windsurf

1. Open Windsurf
2. Open your project folder (the one you're actively working on)

### Step 2: Add DevSuite as Additional Workspace

1. In Windsurf, go to **File** → **Add Folder to Workspace**
2. Navigate to and select this devsuite folder
3. Click **Add**

### Step 3: Verify Multi-Workspace Setup

You should now see both folders in your sidebar:

- Your project folder
- The devsuite folder

### Step 4: Access Rules and Workflows

You can now:

#### Use Development Rules

The AI assistant will automatically apply the rules from `.windsurf/rules/` when working on your project:

- `global.md` - Core development guidelines
- `devsuite-workspace-paths.md` - Devsuite base rules

#### Use Workflows

Access predefined workflows with slash commands:

**Task Initialization:**

- `/0-task [name] [--id=task-id]` - Initialize a new task
- `/0-perf-task [name] [--id=task-id]` - Initialize a performance optimization task

**Development Phases:**

- `/1-discovery [--id=task-id]` - Discovery phase workflow
- `/2-design [--id=task-id]` - Design phase workflow
- `/3-implement [--id=task-id]` - Implementation workflow
- `/4-refine [--id=task-id]` - Iterative fix loop for issues found while testing
- `/5-pr [--id=task-id]` - Build a concise PR description from the actual changes
- `/6-test [--id=task-id]` - Testing workflow
- `/7-document [--id=task-id]` - Documentation workflow
- `/8-clean [--id=task-id]` - Clean & refactor workflow

**Task Management:**

- `/status [--id=task-id]` - Check current progress
- `/tasks` - List and manage all active tasks

**🆕 Multi-Tasking Support:** All workflows now support the optional `--id` parameter to work on multiple tasks simultaneously. See [MULTI-TASKING.md](MULTI-TASKING.md) for details.

## 📁 What's in DevSuite

### `.windsurf/rules/`

Development rules that guide code quality and consistency:

- **global.md** - Core architecture principles, TypeScript standards, component patterns

### `.windsurf/workflows/`

Step-by-step workflows for common development tasks:

- **Task Initialization**: `/0-task`, `/0-perf-task`
- **Development Phases**: `/1-discovery`, `/2-design`, `/3-implement`, `/4-refine`, `/5-pr`
- **Quality Assurance**: `/6-test`, `/7-document`, `/8-clean`
- **Task Management**: `/status`, `/tasks`

**🆕 Multi-Tasking:** Work on multiple tasks simultaneously using the `--id` parameter!

## 🎯 Benefits of Multi-Workspace Setup

1. **Consistent Code Quality**: Rules are automatically applied to your project
2. **Standardized Workflows**: Use proven development processes
3. **Multi-Tasking Support**: Work on multiple features/tasks simultaneously
4. **Easy Access**: All guidelines available without switching contexts
5. **Team Alignment**: Everyone follows the same standards
6. **Productivity**: Pre-built workflows speed up development

## 💡 Tips for Effective Usage

### When Starting a New Task

```bash
# Single task (default)
/0-task feature-name

# Multiple tasks (with ID)
/0-task authentication --id=auth
/0-task notifications --id=notif
```

This initializes proper task tracking and sets up the development context.

### For Performance Issues

```bash
# Single optimization
/0-perf-task form-lag

# Multiple optimizations
/0-perf-task api-calls --id=perf-api
/0-perf-task rendering --id=perf-render
```

Specialized workflow for performance optimization tasks.

### Check Progress Anytime

```bash
# Check specific task
/status --id=auth

# List all tasks
/tasks

# Task summary dashboard
/tasks summary
```

Get current progress and next steps for your active task(s).

### Working on Multiple Tasks

```bash
# Start multiple tasks
/0-task feature-a --id=feat-a
/0-task feature-b --id=feat-b

# Work on feature A
/discovery --id=feat-a
/implement --id=feat-a

# Switch to feature B
/discovery --id=feat-b
/implement --id=feat-b

# Check all tasks
/tasks list
```

See [MULTI-TASKING.md](MULTI-TASKING.md) for complete guide.

### Follow the Development Flow

For each task (add `--id=[task-id]` if working on multiple tasks):

1. `/1-discovery` - Understand requirements and current state
2. `/2-design` - Plan the implementation approach
3. `/3-implement` - Write the code following guidelines
4. `/4-refine` - Fix issues found while testing (loop, one at a time)
5. `/5-pr` - Build a concise PR description from the actual changes
6. `/6-test` - Ensure quality and reliability
7. `/7-document` - Update documentation
8. `/8-clean` - Refactor and optimize

Example with task ID:

```bash
/1-discovery --id=auth
/2-design --id=auth
/3-implement --id=auth
/4-refine --id=auth
/5-pr --id=auth
/6-test --id=auth
/7-document --id=auth
/8-clean --id=auth
```

## 🔧 Troubleshooting

### Rules Not Being Applied?

- Ensure both workspaces are visible in Windsurf sidebar
- Restart Windsurf if needed
- Check that `.windsurf/rules/` folder is accessible

### Workflows Not Working?

- Verify `.windsurf/workflows/` folder is present
- Use exact slash command syntax (e.g., `/0-task`)
- Check workflow files are properly formatted

### Need to Update Rules?

- Edit files in `.windsurf/rules/` within the devsuite workspace
- Changes apply immediately to all projects using this setup

## 📚 Additional Resources

- **[MULTI-TASKING.md](MULTI-TASKING.md)** - Complete guide to working on multiple tasks
- Review individual rule files for specific technology guidelines
- Check workflow files for detailed step-by-step instructions
- Refer to `global.md` for overarching development principles

## 🆕 What's New: Multi-Tasking System

The workflows now support working on multiple tasks simultaneously:

- **Task IDs**: Use `--id=[task-id]` to work on specific tasks
- **Parallel Development**: Work on multiple features without losing context
- **Task Management**: New `/tasks` command to list, switch, and archive tasks
- **Backward Compatible**: Existing workflows work exactly as before

**Quick Example:**

```bash
# Start two tasks
/task auth-system --id=auth
/task notification-feature --id=notif

# Work on both independently
/discovery --id=auth
/discovery --id=notif

# Check progress
/tasks list
```

Read the [Multi-Tasking Guide](MULTI-TASKING.md) for complete documentation.

---

**Happy Coding!** 🚀

_This setup ensures consistent, high-quality development across all your projects while maintaining access to proven workflows and guidelines._
