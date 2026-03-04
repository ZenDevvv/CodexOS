# Workflow: Code Change

> Use this workflow for any task that involves modifying existing code or adding new code.

## When to Use
- Adding a new feature or function
- Refactoring existing code
- Updating dependencies or configuration
- Any change that touches source code files

## Required Inputs
- [ ] Clear description of what to change
- [ ] Target file(s) or area (if known)
- [ ] Any constraints or requirements

## Steps

### 1. Understand the Change
- [ ] Read the relevant files to understand current behavior
- [ ] Identify all files that will be affected
- [ ] Note any tests that cover the affected code

### 2. Plan the Change
- [ ] Write a brief plan (what files, what changes, in what order)
- [ ] Identify risks or side effects
- [ ] If the change is large, break it into smaller steps

### 3. Implement
- [ ] Make changes in small, reviewable increments
- [ ] Follow existing code style and conventions
- [ ] Do not change unrelated code

### 4. Verify
- [ ] Review the diff (`git diff`) to confirm only intended changes
- [ ] Run tests if available: `[test command from PROJECT_CONTEXT.md]`
- [ ] Run linter if available: `[lint command from PROJECT_CONTEXT.md]`
- [ ] If no automated checks exist, manually verify the change is correct

### 5. Commit
- [ ] Stage only the relevant files
- [ ] Write a clear commit message describing the change
- [ ] **Do NOT push** unless explicitly asked

### 6. Log
- [ ] Append a summary to today's `memory/YYYY-MM-DD.md`
- [ ] If a durable lesson was learned, add to `MEMORY.md`

## Stop Conditions
- If tests fail and you can't fix them in 2 attempts → ask the user
- If the change scope grows beyond the original request → ask the user
- If you need to modify files outside the project → ask the user

## Completion Criteria
- All intended changes are made
- Diff is clean (no unintended changes)
- Tests pass (or manual verification done)
- Changes are committed locally
- Daily log updated
