# Create PR Plugin

Open a GitHub pull request for the current branch, formatted to your team's PR
convention.

## Overview

The Create PR Plugin removes the two tedious parts of opening a pull request:
remembering how your team writes them, and copying details out of the ticket.

The convention isn't configured — it's read from your own recent merged PRs at
invocation time. Jira details are pulled from the issue key in your branch name.
Neither requires any setup.

Scope is deliberately narrow: **just open the PR.** The plugin assumes your work
is already committed. It won't commit, run tests, bump versions, or write a
changelog.

## Commands

### `/create-pr:create-pr`

Opens a pull request for the current branch.

**What it does:**

1. Reads the current branch, default branch, working tree, and commit list
2. Samples your five most recent merged PRs to learn the team's convention
3. Extracts a Jira key from the branch name, if one is present
4. Fetches the issue summary, priority, and labels via `jira issue view`
5. Pushes the branch if it has no upstream
6. Drafts the title and body, and shows them to you
7. Opens the PR with `gh pr create` — **only after you approve**

**Usage:**

```bash
/create-pr:create-pr              # targets the repository's default branch
/create-pr:create-pr develop      # targets develop
```

**Example workflow:**

```bash
# Finish and commit your work on feature/PROJ-123-fix-login
# Then run:
/create-pr:create-pr

# Claude will:
# - Learn the convention from your recent merged PRs
# - Pull PROJ-123's summary, priority, and labels from Jira
# - Push the branch
# - Show you the drafted title and body
# - Wait for your approval, then open the PR
```

**Features:**

- Infers your team's PR convention from PRs you actually merged
- Samples *your own* PRs, not the repository's — a repo's merged-PR list is full
  of release plumbing that would teach the wrong style
- Jira integration turns itself on when the branch carries an issue key
- Detects an existing PR for the branch and stops rather than opening a second
- Never opens a PR without showing you the draft first

**Requirements:** GitHub CLI (`gh`), authenticated. `jira` only for Jira mode.

## Installation

```
/plugin marketplace add artemdev/claude-skills
/plugin install create-pr@claude-skills
```

Restart Claude Code afterwards — skills are discovered at startup.

## Best Practices

### Using `/create-pr:create-pr`

- Commit your work first. This command does not commit
- Name branches with the issue key (`feature/PROJ-123-fix-login`) to get Jira
  enrichment for free
- Review the drafted body before approving — the convention is inferred, and a
  thin sample of past PRs produces a thin guess
- Pass an explicit base branch when the repository default isn't your target

## Workflow Integration

### Ticket-driven workflow:

```bash
git checkout -b feature/PROJ-123-fix-login
# Write code, commit
/create-pr:create-pr
```

### Non-ticket workflow:

```bash
git checkout -b chore/bump-deps
# Write code, commit
/create-pr:create-pr
# Jira is skipped automatically — no key in the branch name
```

## Requirements

- Git must be installed and configured
- Repository must be a git repository with a GitHub remote
- GitHub CLI (`gh`) must be installed and authenticated
- Work must already be committed on the current branch
- *Jira mode only*: [`jira-cli`](https://github.com/ankitpokhrel/jira-cli) must be
  installed and authenticated

## Troubleshooting

### `gh pr create` fails

**Issue**: GitHub CLI missing, unauthenticated, or no GitHub remote.

**Solution**:

- Install GitHub CLI: `brew install gh` (macOS) or see
  [GitHub CLI installation](https://cli.github.com/)
- Authenticate: `gh auth login`
- Ensure the repository has a GitHub remote

### The PR body doesn't match how my team writes them

**Issue**: The convention is inferred from your five most recent merged PRs. If
you have few or none, there's little to learn from.

**Solution**: Edit the draft before approving. The next run samples the merged
result, so the convention improves as you merge PRs.

### Jira fields come back empty

**Issue**: No issue key in the branch name, or `jira` unavailable.

**Solution**:

- Ensure the branch name contains an `ABC-123`-shaped token
- Ensure `jira` is on your PATH and authenticated
- Jira is best-effort — a missing key or failed lookup never blocks the PR

## Tips

- **Claude cannot invoke this on its own.** The skill sets
  `disable-model-invocation: true`, so nothing opens a pull request unless you
  type the command. Claude won't decide your branch looks ready and act on it
- Nothing to configure. No config files, no environment variables
- Pair with `/commit` from Anthropic's `commit-commands` plugin, which handles the
  commit step this plugin deliberately skips

## Author

Artem Zymovets

## Version

1.0.0
