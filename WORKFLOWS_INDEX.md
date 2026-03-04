# WORKFLOWS_INDEX.md — Quick Reference

> Use this to find the right workflow for a task.
> If a workflow matches, follow it **exactly** — do not add steps or skip checks.

| Workflow | When to Use | Tags | Required Inputs | File |
|----------|-------------|------|-----------------|------|
| **code_change** | Modifying, adding, or refactoring source code | code, feature, refactor, add, update, config | Description of change, target files (if known), constraints | `WORKFLOWS/code_change.md` |
| **bugfix** | Fixing a bug, error, regression, or failing test | bug, error, fix, failing, broken, regression | Bug description, steps to reproduce, expected vs actual | `WORKFLOWS/bugfix.md` |
| **doc_update** | Writing or updating documentation, README, guides, comments | docs, readme, documentation, comments, changelog | What to document, target audience, content to include | `WORKFLOWS/doc_update.md` |

## Matching Rules
A workflow **matches** if:
1. The task intent aligns with the workflow's "When to Use" description
2. The task keywords overlap with the workflow's tags
3. Required inputs are available or can be requested from the user

## Priority
- **Workflow > Skill** — always prefer a workflow if one matches
- If the task spans multiple workflows (e.g., code change + docs), pick the primary one and note the secondary in your plan
- If no workflow matches → fall back to `SKILLS_INDEX.md`

## Adding New Workflows
When adding a workflow, create `WORKFLOWS/<name>.md` with these sections:
- When to Use
- Required Inputs (checklist)
- Steps (numbered, with sub-checklists)
- Stop Conditions
- Completion Criteria

Then add a row to this index table.
