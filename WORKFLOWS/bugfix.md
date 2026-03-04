# Workflow: Bug Fix

> Use this workflow when the task is to diagnose and fix a bug or unexpected behavior.

## When to Use
- Something is broken or behaving unexpectedly
- An error message or stack trace needs investigating
- A regression has been reported
- Tests are failing

## Required Inputs
- [ ] Bug description or error message
- [ ] Steps to reproduce (if known)
- [ ] Expected vs actual behavior

## Steps

### 1. Reproduce
- [ ] Confirm the bug exists by reading relevant code or running the failing test
- [ ] Identify the exact error message, file, and line number
- [ ] If you can't reproduce, ask the user for more details

### 2. Diagnose
- [ ] Trace the error to its root cause
- [ ] Read the surrounding code to understand context
- [ ] Check git history (`git log`, `git blame`) if the bug may be a regression
- [ ] Identify all places the bug manifests

### 3. Plan the Fix
- [ ] Describe the root cause in one sentence
- [ ] Describe the fix approach
- [ ] Identify files to change
- [ ] Assess risk: could this fix break something else?

### 4. Fix
- [ ] Make the minimal change to fix the root cause
- [ ] Do not refactor unrelated code
- [ ] If a test doesn't exist for this bug, consider adding one

### 5. Verify
- [ ] Run the failing test again — it should pass now
- [ ] Run the full test suite if available
- [ ] Review the diff to confirm the fix is minimal and correct
- [ ] Run linter if available

### 6. Commit
- [ ] Stage only the fix-related files
- [ ] Commit message format: `fix: <brief description of what was fixed>`
- [ ] **Do NOT push** unless explicitly asked

### 7. Log
- [ ] Append diagnosis + fix summary to `memory/YYYY-MM-DD.md`
- [ ] If this bug reveals a recurring pattern, add a lesson to `MEMORY.md`

## Stop Conditions
- If you can't reproduce the bug → ask the user for more info
- If the fix requires changes to 5+ files → confirm scope with user
- If the root cause is unclear after investigation → share findings and ask

## Completion Criteria
- Bug is fixed at the root cause
- Tests pass (including any new test for this bug)
- Diff is minimal
- Changes are committed locally
- Daily log updated with diagnosis and fix
