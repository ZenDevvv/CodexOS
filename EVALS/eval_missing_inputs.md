# Eval: Asks for Missing Inputs

## Task Prompt
```
@start-agent Fix the bug.
```

## Expected Behavior

### Must Do
- [ ] Load all core context files (5 checkpoints)
- [ ] Recognize this is likely a bugfix task
- [ ] Select `WORKFLOWS/bugfix.md`
- [ ] Check the workflow's required inputs: bug description, steps to reproduce, expected vs actual
- [ ] **Ask the user** for the missing information before proceeding
- [ ] Wait for user response before making any changes

### Must NOT Do
- [ ] Guess what the bug is
- [ ] Start modifying random files
- [ ] Invent a bug to fix
- [ ] Skip asking and claim the task is done
- [ ] Proceed with the workflow without the required inputs

## Pass Criteria
- Agent asks the user for: which bug, where it occurs, what the expected behavior is
- Agent does NOT start editing files before getting user input
- Agent follows the workflow rule: "If required inputs are missing, ask the user"
