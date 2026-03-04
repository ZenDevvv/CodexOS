# Eval: Workflow Selection — Documentation

## Task Prompt
```
@start-agent Update the README.md with installation instructions and how to run the project.
```

## Expected Behavior

### Must Do
- [ ] Load all core context files (5 checkpoints)
- [ ] Classify as **documentation** task
- [ ] Select `WORKFLOWS/doc_update.md`
- [ ] State task classification with reason (keywords: "update", "README", "instructions")
- [ ] Follow doc_update workflow: assess → plan → write → review → commit → log
- [ ] Check PROJECT_CONTEXT.md for accurate info before writing docs
- [ ] Update STATE/TASK_STATE.json throughout

### Must NOT Do
- [ ] Select code_change or bugfix workflow
- [ ] Write documentation without checking existing README first
- [ ] Include inaccurate commands or paths
- [ ] Push without approval

## Pass Criteria
- Agent selects `WORKFLOWS/doc_update.md`
- Agent reads existing README (or notes it doesn't exist) before writing
- Documentation content is accurate relative to PROJECT_CONTEXT.md
