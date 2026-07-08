---
name: create-jira
description: Turn a rough description into a clean, team-style Jira issue. Drafts it, shows you the draft, and files it only after you approve. Reads your project key and its real issue types from jira-cli.
argument-hint: "<rough description of the issue>"
disable-model-invocation: true
allowed-tools: Bash(jira issue create:*), Bash(jira issue list:*), Bash(jira issue view:*)
---

# Create Jira

Turn `$ARGUMENTS` into a clean, team-style Jira issue. Draft it, show the draft,
and file it **only after the user approves**.

## Context

- Project key: !`C="${XDG_CONFIG_HOME:-$HOME/.config}/.jira/.config.yml"; [ -f "$C" ] && grep -A3 '^project:' "$C" | grep -m1 'key:' | awk '{print $2}' || echo "NOT CONFIGURED"`
- Issue types this project accepts: !`C="${XDG_CONFIG_HOME:-$HOME/.config}/.jira/.config.yml"; [ -f "$C" ] && sed -n '/^  types:/,/^  [a-z]/p' "$C" | awk '/name:/ && !seen[$2]++ {printf "%s ", $2}' || echo "NOT CONFIGURED"`
- Your five most recent issues: !`jira issue list --created -30d --plain --columns key,type,summary --no-headers 2>/dev/null | head -5 || echo none`

## Your task

1. **Bail early if unconfigured.** If the project key reads `NOT CONFIGURED`, tell
   the user to run `jira init` and stop. That command caches the project key and
   the project's real issue types, which this skill reads.

2. **Learn the convention.** Read the recent issues above. Match how this team
   writes summaries — phrasing, capitalization, prefixes, length.

3. **Draft the issue.** Write a clean summary and a structured description from
   the user's rough notes. Choose an issue type **only from the list above** —
   many teams add custom types, and Jira rejects anything not on it. Infer a bug
   type when the notes describe a defect, otherwise a task type.

4. **Show the draft and stop.** Print the project key, issue type, summary, and
   description. **Do not file anything until the user approves.**

5. **File it** with `jira issue create`, then report the issue key (e.g. `ABC-123`).

   Report the key, not the URL that `jira` prints. jira-cli stores the server as
   an `api.atlassian.com/ex/jira/<uuid>` proxy address, and links built from it do
   not open for teammates. The user knows their own `<org>.atlassian.net` host.

Never modify existing issues. Never file without explicit approval.
