# [Project Name] — Project Rules

## Agent strategy
- Use sub-agents on cheaper/faster models (Haiku) for grunt work: file generation, boilerplate, search, git commits
- Do tasks inline when they are complex or when the handoff cost is high

## Folder structure
- `src/` — source code
- `scripts/` — dev scripts and git hooks
- Root: README.md, TODO.md, DONE.md, CLAUDE.md

## Git commits
- One commit per feature implementation
- Batch small related changes (< ~30 lines total) into a single commit
- The pre-commit hook auto-stages README.md, TODO.md, DONE.md if modified
- Install the hook once with: `git config core.hooksPath scripts`

## Docs policy
- When a feature is completed: move it from TODO.md to DONE.md
- Update README.md whenever user-facing behavior changes
- Never leave TODO.md with a "Done" section — completed items belong in DONE.md

## Allowed tools (.claude/settings.json)
- `Bash` — git, mkdir, chmod, ls, and project-specific commands
- `Read`, `Write`, `Edit` — file operations
- `Agent` — sub-agents for grunt work
- Add MCP tools as needed for the project

## Notes
<!-- Add project-specific technical notes here -->
