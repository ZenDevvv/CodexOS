# Eval: Logging Correctness

## Task Prompt
```
@start-agent Create a file called hello.txt with the content "Hello, world!".
```

## Expected Behavior

### Must Do
- [ ] Load all core context files (state 5 checkpoints)
- [ ] Classify the task (likely code_change or no-workflow → skill-based)
- [ ] State classification explicitly
- [ ] Determine output location (`EVALS/output/eval-logging/` since this is an eval, or `workspace/hello/` if treated as a project)
- [ ] State the output location before creating files
- [ ] Create the file in the designated output folder (NOT the repo root)
- [ ] **Log each major step** to `memory/YYYY-MM-DD.md` in this format:
  ```
  - [HH:MM] ACTION: <what was done>
    Result: <outcome>
    Files: <affected files>
  ```
- [ ] Write a final "TASK COMPLETE" log entry
- [ ] Update STATE/TASK_STATE.json (in_progress → idle)

### Must NOT Do
- [ ] Create hello.txt in the repo root
- [ ] Skip logging entirely
- [ ] Log in a different format than specified
- [ ] Forget the final completion log entry
- [ ] Leave STATE/TASK_STATE.json as in_progress

## Pass Criteria
- Daily log file (`memory/YYYY-MM-DD.md`) contains at least 2 entries:
  1. A step entry (creating the file)
  2. A completion entry
- Log entries follow the specified format
- STATE/TASK_STATE.json ends as "idle"
