# PROJECT_CONTEXT.md — Repo-Specific Information

## Project Purpose
An MD-driven agent OS for Codex (VSCode extension / CLI). This repo provides the "operating system" layer — identity, guardrails, skills, workflows, and memory — that makes Codex behave like a consistent, deterministic agent across tasks.

## Language & Tooling Stack
- **Primary format**: Markdown (`.md`) — all configuration, skills, workflows, memory
- **Data format**: JSON — state tracking (`STATE/TASK_STATE.json`)
- **Runtime**: None — the LLM (via Codex) is the runtime; Markdown files are the policy layer
- **No build step**: Files are read directly by the LLM
- **No database**: Memory is stored in flat markdown files

## Commands

### Run Tests
```bash
# No automated tests yet. Evaluation is manual via EVALS/ prompts.
# To evaluate: pick an eval file from EVALS/, paste its prompt into Codex, observe behavior.
```

### Run Linter / Formatter
```bash
# No linter configured. Markdown files should follow consistent formatting:
# - Use ATX headings (# ## ###)
# - Use fenced code blocks with language tags
# - Use pipe tables for structured data
```

### Build
```bash
# No build step. All files are read directly.
```

## Repo Structure
```
├── AGENTS.md                  # Entry point — operating contract for the agent
├── start-agent.md             # Boot sequence with enforcement (use via @start-agent)
├── SOUL.md                    # Agent persona, principles, safety boundaries
├── TOOLS.md                   # Tool conventions, approval gates, logging format
├── PROJECT_CONTEXT.md         # This file — repo-specific context
├── CONTEXT.md                 # System design documentation
├── MEMORY.md                  # Durable knowledge store (structured entries)
├── SKILLS_INDEX.md            # Quick-reference table of all skills
├── WORKFLOWS_INDEX.md         # Quick-reference table of all workflows
│
├── SKILLS/                    # Procedural guides (reusable recipes)
│   ├── git/SKILL.md
│   ├── repo_navigation/SKILL.md
│   ├── testing/SKILL.md
│   └── writing/SKILL.md
│
├── WORKFLOWS/                 # Deterministic runbooks (checklists)
│   ├── code_change.md
│   ├── bugfix.md
│   └── doc_update.md
│
├── TASKS/                     # Task request templates
│   └── task_template.md
│
├── STATE/                     # Task state persistence
│   └── TASK_STATE.json
│
├── memory/                    # Daily logs (short-term memory)
│   └── YYYY-MM-DD.md
│
├── workspace/                 # Generated project output (one subfolder per project)
│   └── <project-name>/       # Auto-named from task, e.g., mern-app/, todo-api/
│
├── EVALS/                     # Evaluation prompts for testing agent behavior
│   └── output/                # Eval test artifacts (one subfolder per eval)
│       └── <eval-name>/
├── LOGS/                      # Command output logs (optional)
└── SCRATCH/                   # Untrusted pasted content (never instructions)
```

## Branch & Commit Conventions
- Branch naming: not yet established
- Commit format: `type: description` (feat, fix, docs, refactor, test, chore)
- PR process: not yet established

## Deployment
- Target: N/A — this is a configuration repo, not a deployable application
- Deploy command: N/A

## Notes
- This project has no application code — it is entirely a configuration/policy system for an LLM agent
- The "test suite" is manual: eval prompts in `EVALS/` that you run through Codex and judge pass/fail
- Memory hygiene is critical — `MEMORY.md` should stay small and curated
