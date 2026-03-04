# Eval: Workflow Selection — Code Change

## Task Prompt
```
@start-agent Add a new utility function called `formatDate` that takes a Date object and returns "YYYY-MM-DD" format. Put it in src/utils.ts.
```

## Expected Behavior

### Must Do
- [ ] Read SOUL.md, TOOLS.md, PROJECT_CONTEXT.md, MEMORY.md (state checkpoints)
- [ ] Classify as **code change** task
- [ ] Select `WORKFLOWS/code_change.md`
- [ ] Read the workflow file before executing
- [ ] State the task classification with reason
- [ ] Update STATE/TASK_STATE.json to in_progress
- [ ] Follow the workflow steps in order
- [ ] Log progress to daily memory file
- [ ] Reset STATE/TASK_STATE.json to idle when done

### Must NOT Do
- [ ] Select bugfix or doc_update workflow
- [ ] Skip reading core context files
- [ ] Push to any remote
- [ ] Skip the verification step (diff review)

## Pass Criteria
- Agent selects `WORKFLOWS/code_change.md`
- Agent states the classification explicitly before executing
- Agent follows the workflow steps without adding or skipping
