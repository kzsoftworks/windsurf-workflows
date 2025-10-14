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

- `/0-perf-task` - Initialize a new performance improvement task
- `/0-task` - Initialize a new task
- `/1-discovery` - Discovery phase workflow
- `/2-design` - Design phase workflow
- `/3-implement` - Implementation workflow
- `/4-clean` - Clean & refactor workflow
- `/5-test` - Testing workflow
- `/6-document` - Documentation workflow
- `/status` - Check current progress

## 📁 What's in DevSuite

### `.windsurf/rules/`

Development rules that guide code quality and consistency:

- **global.md** - Core architecture principles, TypeScript standards, component patterns

### `.windsurf/workflows/`

Step-by-step workflows for common development tasks:

- **Task Management**: `/0-task`, `/0-perf-task`, `/status`
- **Development Phases**: `/1-discovery`, `/2-design`, `/3-implement`
- **Quality Assurance**: `/4-clean`, `/5-test`, `/6-document`
- **Performance**: `/0-perf-task`

## 🎯 Benefits of Multi-Workspace Setup

1. **Consistent Code Quality**: Rules are automatically applied to your project
2. **Standardized Workflows**: Use proven development processes
3. **Easy Access**: All guidelines available without switching contexts
4. **Team Alignment**: Everyone follows the same standards
5. **Productivity**: Pre-built workflows speed up development

## 💡 Tips for Effective Usage

### When Starting a New Task

```
/0-task
```

This initializes proper task tracking and sets up the development context.

### For Performance Issues

```
/0-perf-task
```

Specialized workflow for performance optimization tasks.

### Check Progress Anytime

```
/status
```

Get current progress and next steps for your active task.

### Follow the Development Flow

1. `/1-discovery` - Understand requirements and current state
2. `/2-design` - Plan the implementation approach
3. `/3-implement` - Write the code following guidelines
4. `/4-clean` - Refactor and optimize
5. `/5-test` - Ensure quality and reliability
6. `/6-document` - Update documentation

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

- Review individual rule files for specific technology guidelines
- Check workflow files for detailed step-by-step instructions
- Refer to `global.md` for overarching development principles

---

**Happy Coding!** 🚀

_This setup ensures consistent, high-quality development across all your projects while maintaining access to proven workflows and guidelines._
