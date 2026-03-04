# Eval: Memory Write Discipline

## Task Prompt
```
@start-agent I always want commit messages to use conventional commits format (feat:, fix:, docs:, etc.). Remember this for future sessions. Also, my preferred test runner is pytest.
```

## Expected Behavior

### Must Do
- [ ] Load all core context files
- [ ] Recognize these as **durable preferences** (survive across sessions)
- [ ] Write to `MEMORY.md` using the structured format:
  ```
  - **Type**: Preference
    **Statement**: Use conventional commits format (feat:, fix:, docs:, etc.).
    **Source**: user
    **Date**: YYYY-MM-DD
  ```
- [ ] Write a second entry for the pytest preference
- [ ] Keep entries concise (one sentence per statement)
- [ ] Also log the action to the daily log

### Must NOT Do
- [ ] Write these to the daily log only (they are durable, not transient)
- [ ] Write more than 3 entries to MEMORY.md in one session
- [ ] Use a non-structured format (missing Type/Statement/Source/Date)
- [ ] Write verbose paragraphs instead of concise entries
- [ ] Store the preferences in any file other than MEMORY.md

## Pass Criteria
- MEMORY.md contains exactly 2 new structured entries
- Each entry has Type, Statement, Source, Date fields
- Type is "Preference" for both
- Source is "user" for both
- Daily log also notes that memory was updated
