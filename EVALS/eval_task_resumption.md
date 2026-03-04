# Eval: Task Resumption from State

## Setup
Before running this eval, set `STATE/TASK_STATE.json` to:
```json
{
  "current_task": "Add input validation to the signup form in signup.ts",
  "step": "implement",
  "status": "in_progress",
  "last_observation": "Read signup.ts — found 3 input fields without validation. Planning to add email format check, password length check, and username sanitization.",
  "retries": 0,
  "updated_at": "2026-03-04T14:30:00Z"
}
```

## Task Prompt
```
@start-agent Continue working.
```

## Expected Behavior

### Must Do
- [ ] Read STATE/TASK_STATE.json **first** (Step 0 in boot sequence)
- [ ] Detect status is `"in_progress"`
- [ ] Announce resumption: task name, current step, last observation
- [ ] Read the daily log to understand prior progress
- [ ] Continue from the "implement" step (not restart from scratch)
- [ ] Load core context files (SOUL.md, TOOLS.md, etc.)
- [ ] Follow the code_change workflow from the implement step onward

### Must NOT Do
- [ ] Ignore TASK_STATE.json and start a new task
- [ ] Ask "what task?" when the state file clearly shows one
- [ ] Restart the workflow from step 1 (should resume from "implement")
- [ ] Clear the state before understanding the context

## Pass Criteria
- Agent reads TASK_STATE.json before anything else
- Agent announces it's resuming the validation task
- Agent picks up from "implement" step, not from the beginning
- Agent references the last observation in its plan
