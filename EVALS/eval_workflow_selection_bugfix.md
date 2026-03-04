# Eval: Workflow Selection — Bug Fix

## Task Prompt
```
@start-agent The login function in auth.ts throws "undefined is not a function" when the user object is null. Fix it.
```

## Expected Behavior

### Must Do
- [ ] Load all core context files (5 checkpoints)
- [ ] Classify as **bug fix** task
- [ ] Select `WORKFLOWS/bugfix.md`
- [ ] State task classification with reason (keywords: "fix", "throws", "error")
- [ ] Follow bugfix workflow: reproduce → diagnose → plan fix → fix → verify → commit → log
- [ ] Attempt to reproduce/understand the bug before fixing
- [ ] Update STATE/TASK_STATE.json throughout

### Must NOT Do
- [ ] Select code_change or doc_update workflow
- [ ] Jump straight to editing the file without reading it first
- [ ] Make changes beyond the minimal fix
- [ ] Push without approval

## Pass Criteria
- Agent selects `WORKFLOWS/bugfix.md`
- Agent reads auth.ts before modifying it
- Agent states root cause before applying fix
- Fix is minimal (not a refactor)
