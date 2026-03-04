# Skill: Repo Navigation

## When to Use
- You need to understand the structure of a codebase
- You're looking for a specific file, function, or class
- You need to map out dependencies or imports
- You're orienting yourself in an unfamiliar project

## Inputs Required
- The repo root path (usually the current working directory)
- Optionally: a target file name, function name, or keyword to find

## Recipes

### Get repo overview
```bash
# List top-level structure
ls -la
# Or tree view (if available)
tree -L 2 -I 'node_modules|.git|__pycache__|dist|build'
```

### Find a file by name
```bash
find . -name "filename.ext" -not -path '*/node_modules/*' -not -path '*/.git/*'
```

### Find a function or class definition
```bash
grep -rn "def function_name\|class ClassName\|function functionName" --include="*.py" --include="*.js" --include="*.ts"
```

### Understand a file's imports/dependencies
```bash
# For JS/TS
grep -n "^import\|^const.*require" filename.ts

# For Python
grep -n "^import\|^from" filename.py
```

### List recently modified files
```bash
git log --oneline --name-only -10
```

## Common Failure Modes
- **Repo too large**: Use targeted searches instead of broad `tree` or `find` commands
- **Monorepo confusion**: Identify the relevant sub-package first
- **Compiled/generated files**: Exclude `dist/`, `build/`, `node_modules/`, etc.

## Stop Conditions
- If the repo has more than 500 files and you can't narrow down → ask the user which area to focus on
- If you can't find the target after 3 search attempts → ask the user for hints
