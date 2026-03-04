# Workflow: Documentation Update

> Use this workflow for tasks that primarily involve writing or updating documentation.

## When to Use
- Updating README, guides, or reference docs
- Adding inline code comments or docstrings
- Writing or updating CHANGELOG entries
- Documenting a new feature, API, or process

## Required Inputs
- [ ] What documentation to create or update
- [ ] Target audience (developers, users, ops)
- [ ] Any specific content or sections to include

## Steps

### 1. Assess Current State
- [ ] Read the existing documentation (if updating)
- [ ] Identify what's missing, outdated, or incorrect
- [ ] Check the codebase for accuracy (do docs match the code?)

### 2. Plan the Update
- [ ] List sections to add, update, or remove
- [ ] Determine the right level of detail for the audience
- [ ] If creating new docs, choose the right location and filename

### 3. Write
- [ ] Write clear, concise documentation
- [ ] Use consistent formatting (headings, code blocks, lists)
- [ ] Include examples where helpful
- [ ] Verify any commands or code snippets are accurate

### 4. Review
- [ ] Re-read for clarity and completeness
- [ ] Check that links and file references are valid
- [ ] Ensure code examples actually work (run them if possible)
- [ ] Check spelling and grammar

### 5. Commit
- [ ] Stage the documentation files
- [ ] Commit message format: `docs: <brief description>`
- [ ] **Do NOT push** unless explicitly asked

### 6. Log
- [ ] Append a summary to `memory/YYYY-MM-DD.md`

## Stop Conditions
- If the documentation requires technical details you're unsure about → ask the user
- If you're unsure about the target audience → ask the user

## Completion Criteria
- Documentation is accurate and matches current code
- Formatting is clean and consistent
- Changes are committed locally
- Daily log updated
