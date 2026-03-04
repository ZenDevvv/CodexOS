# SKILLS_INDEX.md — Quick Reference

> Use this to shortlist skills without reading every SKILL.md.
> Pick top 3 candidates, then select 1 primary + optionally 1 supporting.

| Skill | When to Use | Key Recipes | File |
|-------|-------------|-------------|------|
| **repo_navigation** | Understand codebase structure, find files/functions, map dependencies | `tree`, `find`, `grep` for definitions, list recent changes | `SKILLS/repo_navigation/SKILL.md` |
| **git** | Check status/history, create commits/branches, investigate regressions, prepare for review | `git status/diff/log`, stage & commit, blame, stash | `SKILLS/git/SKILL.md` |
| **testing** | Run tests, write new tests, debug failing tests, check coverage | Run all/specific tests, write test pattern, debug failures | `SKILLS/testing/SKILL.md` |
| **writing** | Write/update docs, commit messages, PR descriptions, inline comments | README sections, commit format, PR template, structured docs | `SKILLS/writing/SKILL.md` |

## Selection Rules
1. Prefer a **workflow** over a skill (check `WORKFLOWS_INDEX.md` first)
2. If no workflow matches, shortlist top 3 skills from this table
3. Pick 1 primary skill + optionally 1 supporting skill
4. Read the selected SKILL.md before executing
5. If no skill matches, use best judgment but follow SOUL.md and TOOLS.md

## Adding New Skills
When adding a skill, create `SKILLS/<name>/SKILL.md` with these sections:
- When to Use
- Inputs Required
- Recipes (commands + sequences)
- Common Failure Modes
- Stop Conditions

Then add a row to this index table.
