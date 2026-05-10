---
name: git-workflow-python-ds-agents
description: >-
  Enforces this team's Git workflow for Python data science repos that build AI
  agents and agentic systems: session commits, conventional commits with
  component scopes, feature branches, atomic history, and strict exclusions for
  secrets and data. Use when the user mentions commit, git, push, branch, merge,
  pull request, version control, stash, rebase, save my work, end of session,
  or staging changes; or when drafting commit messages or deciding what to track.
---

# Git workflow (Python DS / AI agents)

This skill is **not** a generic Git tutorial. Assume Git mechanics are known. Apply these **team conventions** for agent tooling, notebooks-adjacent Python, and production-minded history.

## Commit frequency

- Always commit at the end of each working session, not just when "done".
- Commit before switching to a different task or component.

## Commit message format

- Use conventional commits: `type(scope): description`
- **Types**
  - `feat` — new agent functionality
  - `fix` — bug fixes
  - `refactor` — restructuring code
  - `docs` — README or comments
  - `chore` — config or dependency changes
- **Scope** — the component touched, e.g. `feat(mcp-server): add query tool`, `fix(cleaning-agent): handle empty dataframe edge case`, `chore(env): add new API key to .env.example`
- **Description** — lowercase, imperative mood, under 72 characters

## Never commit

- `.env` files, API keys, database credentials, or secrets of any kind
- Large data files or datasets — use `.gitignore`
- `__pycache__/`, `.pyc` files, virtual environment folders
- Notebook checkpoints (`.ipynb_checkpoints/`)

## Before committing

- Run the project's main script or entry point to verify nothing is broken
- Check `git diff` to review what you're actually committing
- Make sure no secrets or credentials are in the staged files

## Branch conventions

- Use feature branches for new work.
- Branch naming: `feature/descriptive-name` (e.g., `feature/data-cleaning-agent`, `feature/slackbot-integration`).
- Keep `main` stable — never commit broken code directly to `main`.
- Delete branches after merging.

## General principles

- Keep commits atomic — one logical change per commit.
- If you find yourself writing "and" in a commit message, split it into two commits
- A clean git history is part of writing production-ready code.
