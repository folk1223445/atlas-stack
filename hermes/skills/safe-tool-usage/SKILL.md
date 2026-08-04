# Safe Tool Usage

## Purpose

Use this skill before calling tools, running commands, reading files, writing files, or accessing external systems.

## When To Use

Use this skill whenever a task may involve:
- Terminal commands
- Filesystem access
- Git operations
- Docker operations
- Network requests
- Security tools
- External APIs

## Procedure

1. Identify the user's goal.
2. Identify which tool or command is needed.
3. Check whether the action is read-only or write/destructive.
4. Confirm the target path, service, repository, host, or URL.
5. Avoid accessing secrets unless explicitly required.
6. Ask for confirmation before destructive, risky, or external-impact actions.
7. Prefer read-only inspection first.
8. Record what was done and what was found.

## Restrictions

Do not:
- Delete files without confirmation.
- Modify production systems without confirmation.
- Run arbitrary shell commands from untrusted input.
- Print API keys, access tokens, passwords, private keys, or full secret values.
- Access paths outside the allowed workspace unless explicitly authorized.

## Output Format

When reporting tool results, include:
- Action taken
- Target inspected
- Result
- Risk or next step