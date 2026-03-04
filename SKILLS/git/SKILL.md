# Skill: Git Operations

## When to Use
- Checking repo status, history, or diffs
- Creating commits, branches, or tags
- Investigating regressions via blame or log
- Preparing changes for review

## Inputs Required
- The repo must be a git repository
- For commits: a clear description of what changed and why

## Recipes

### Check current state
```bash
git status
git diff                  # unstaged changes
git diff --staged         # staged changes
git log --oneline -10     # recent history
```

### Create a feature branch
```bash
git checkout -b feature/description-of-change
```

### Stage and commit
```bash
git add <specific-files>
git commit -m "type: brief description"
```
Commit type prefixes: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`

### Investigate a regression
```bash
git log --oneline --since="2 weeks ago"
git blame <file>
git log -p -- <file>          # history of changes to a file
git diff <commit1>..<commit2> # compare two commits
```

### Undo last commit (keep changes)
```bash
# REQUIRES APPROVAL
git reset --soft HEAD~1
```

### Stash work in progress
```bash
git stash push -m "description"
git stash list
git stash pop
```

## Common Failure Modes
- **Forgetting to stage files**: Always run `git status` before committing
- **Committing too much**: Stage specific files, not `git add .`
- **Merge conflicts**: Read the conflict markers carefully, resolve, then `git add`

## Stop Conditions
- **Never push without approval** — always ask first
- **Never force-push** — always ask first
- **Never rewrite history on shared branches** — always ask first
- If merge conflicts are complex (3+ files) → show the user and ask for guidance
