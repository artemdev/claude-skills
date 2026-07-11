# Create Jira Plugin

Turn a rough description into a clean, team-style Jira issue.

Describe the problem however you'd say it out loud. The plugin learns your
team's convention from issues you've recently filed, drafts a clean summary and
description, and files it **only after you approve**. It picks from the issue
types your project actually accepts, so it can't propose one Jira would reject.

## Usage

```bash
/create-jira:create-jira the flaky login redirect on staging
/create-jira:create-jira refactor the billing plan retry logic
```

It shows you the draft, then files it with `jira issue create` once you approve,
and reports the issue key (e.g. `PROJ-123`).

## Installation

```
/plugin marketplace add artemdev/claude-skills
/plugin install create-jira@claude-skills
```

Restart Claude Code afterwards — skills are discovered at startup.

## Requirements

[`jira-cli`](https://github.com/ankitpokhrel/jira-cli), installed and
initialized with `jira init`. That's the only setup — no config files, no
environment variables.

## Notes

- Claude can't invoke this on its own; nothing reaches Jira until you type the
  command and approve the draft.
- The convention sharpens as you file more issues.
- Pairs with [`create-pr`](../create-pr), which reads the issue key back out of
  your branch name.

## Author

Artem Zymovets

## Version

1.0.0
