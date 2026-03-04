# Skill: Technical Writing

## When to Use
- Writing or updating documentation (README, guides, references)
- Drafting commit messages, PR descriptions, or changelogs
- Writing inline comments or docstrings
- Creating structured markdown files (plans, specs, templates)

## Inputs Required
- Purpose of the document
- Target audience (developers, end users, ops team)
- Key content to include

## Recipes

### Write a README section
1. State what the project/feature does in one sentence
2. Show how to install/setup
3. Show basic usage with a code example
4. Link to further docs if available

### Write a commit message
Format: `type: brief description`
- `feat:` new feature
- `fix:` bug fix
- `docs:` documentation only
- `refactor:` code change that doesn't fix a bug or add a feature
- `test:` adding or updating tests
- `chore:` maintenance, dependencies, tooling

Body (optional): explain **why**, not what (the diff shows what).

### Write a PR description
```markdown
## Summary
Brief description of what this PR does and why.

## Changes
- List of specific changes made

## Testing
How this was tested / what to verify.
```

### Write inline code comments
- Explain **why**, not what (the code shows what)
- Use comments for non-obvious business logic, workarounds, or TODOs
- Keep comments up to date — stale comments are worse than no comments

### Write structured documentation
- Use headings for scanability
- Use code blocks for commands and examples
- Use bullet points for lists
- Use tables for comparisons
- Keep paragraphs short (3–4 sentences max)

## Common Failure Modes
- **Over-documenting**: Writing too much that nobody will read
- **Under-documenting**: Skipping the "why" and only stating the "what"
- **Stale docs**: Documentation that doesn't match current code
- **Wrong audience**: Too technical for users, too basic for developers

## Stop Conditions
- If you're unsure about technical accuracy → verify against the code first
- If you're unsure about the audience → ask the user
