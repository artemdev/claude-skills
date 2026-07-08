---
name: create-pr
description: Open a GitHub pull request for the current branch, matching the style of your team's recent PRs. Pulls Jira details when the branch name carries an issue key. Assumes the work is already committed.
argument-hint: "[base-branch]"
disable-model-invocation: true
allowed-tools: Bash(git branch:*), Bash(git status:*), Bash(git log:*), Bash(git push:*), Bash(gh repo view:*), Bash(gh pr view:*), Bash(gh pr list:*), Bash(gh pr create:*), Bash(jira issue view:*)
---

# Create PR

Open a pull request for the current branch. Scope is narrow: **just the PR.**
Assume the work is already committed — do not commit, run tests, bump versions,
or write a changelog.

## Context

- Current branch: !`git branch --show-current`
- Default branch: !`gh repo view --json defaultBranchRef -q .defaultBranchRef.name 2>/dev/null || echo unknown`
- Working tree: !`git status --short --branch`
- Commits on this branch: !`git log --oneline origin/HEAD..HEAD 2>/dev/null || git log --oneline -10 2>/dev/null || echo none`
- Existing PR for this branch: !`gh pr view --json url -q .url 2>/dev/null || echo none`
- Jira key in branch name: !`k=$(git branch --show-current | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -1); echo "${k:-none}"`
- Your five most recent merged PRs: !`gh pr list --author @me --state merged --limit 5 --json title,body --template '{{range .}}--- PR ---{{"\n"}}TITLE: {{.title}}{{"\n"}}BODY:{{"\n"}}{{.body}}{{"\n"}}{{end}}' 2>/dev/null || echo none`

## Your task

1. **Learn the convention.** Read the merged PRs above and match how this team
   writes titles and bodies — prefix style, body sections, level of detail. They
   are the user's own merged PRs, so they reflect the convention the user is
   expected to follow. If there are none, write a concise title and a short body
   covering what changed and why.

2. **Enrich from Jira**, only if a key was found above. Run
   `jira issue view <KEY> --plain` and fold its summary, priority, and labels into
   the PR. If the `jira` CLI is missing or the call fails, carry on without it —
   Jira is optional, never a blocker.

3. **Push** the branch if it has no upstream or is ahead of its remote.

4. **Draft, then stop.** Show the title and body and wait. **Do not create the
   pull request until the user approves it.**

5. **Create it** with `gh pr create`, targeting `$1` when given, otherwise the
   default branch reported above.

If an existing PR was found for this branch, say so and stop. Do not open a
second one.
