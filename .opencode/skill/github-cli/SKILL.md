---
name: github-cli
description: Use the GitHub CLI (gh) to manage issues, PRs, releases, and repo data for the current repo with non-interactive, JSON-friendly commands
license: MIT
compatibility: opencode
metadata:
  tools: gh
  workflow: github
---

# GitHub CLI (gh)

Use the `gh` command-line tool for GitHub operations.

## What I do

- Manage issues, PRs, releases, and repo metadata from the terminal
- Prefer non-interactive commands and structured JSON output
- Default to the current repo; use `--repo OWNER/REPO` (or `-R`) when needed

## Quick start

- Confirm auth and repo context:
  - `gh auth status`
  - `gh repo view`
- List items:
  - `gh issue list`
  - `gh pr list`

## Common tasks

### Issues
- Create: `gh issue create --title "..." --body "..." --label ... --assignee ...`
- View: `gh issue view <number> --comments`
- Comment/close: `gh issue comment <number> --body "..."`, `gh issue close <number>`

### Pull requests
- Create (non-interactive): `gh pr create --title "..." --body "..." --base <branch> --head <branch>`
- View: `gh pr view <number> --comments --checks`
- Review: `gh pr review <number> --approve|--request-changes --body "..."`
- Merge: `gh pr merge <number> --merge|--squash|--rebase`

### Releases
- List/view: `gh release list`, `gh release view <tag>`
- Create: `gh release create <tag> --title "..." --notes "..."`

### GitHub API
- REST: `gh api <endpoint>`
- Prefer JSON for scripts: `gh api <endpoint> --jq '<jq>'`

## Output and filtering

- Prefer JSON output: `--json <fields>`
- Filter with `--jq` (or pipe to `jq`) for stable parsing

## Best practices

- Use a HEREDOC for long bodies to avoid quoting issues:
  ```bash
  gh pr create --title "Title" --body "$(cat <<'EOF'
  ## Summary
  - Point 1
  - Point 2
  EOF
  )"
  ```
- Avoid interactive prompts by supplying required flags up front

## When to use

Use this skill when the user asks to handle GitHub issues, PRs, releases, or repo data without the web UI.

## Ask when unclear

- Target repo is ambiguous
- Base/head branches for PRs
- Merge strategy or release tag/versioning
