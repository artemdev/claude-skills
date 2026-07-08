# Create Jira Plugin

Turn a rough description into a clean, team-style Jira issue.

## Overview

The Create Jira Plugin closes the gap between noticing a problem and filing a
ticket for it. Describe the problem however you'd say it out loud; the plugin
writes the issue the way your team writes issues.

It drafts, shows you the draft, and files it **only after you approve**. Nothing
reaches Jira without your say-so.

The issue convention is read from issues you've recently filed. Your project key
and the project's real issue types come from `jira-cli`'s own config — which means
the plugin can't propose a type your project would reject.

## Commands

### `/create-jira:create-jira`

Drafts and files a Jira issue.

**What it does:**

1. Reads your project key and the project's accepted issue types from jira-cli
2. Samples your five most recent issues to learn the team's convention
3. Turns your rough notes into a clean summary and structured description
4. Picks an issue type from the list your project actually accepts
5. Shows you the draft
6. Files it with `jira issue create` — **only after you approve**

**Usage:**

```bash
/create-jira:create-jira the flaky login redirect on staging
/create-jira:create-jira refactor the billing plan retry logic
```

**Example workflow:**

```bash
# You hit a bug mid-review and want it tracked
/create-jira:create-jira alerts page 500s when the date filter is empty

# Claude will:
# - Read your project key and its real issue types
# - Learn your team's summary style from recent issues
# - Draft a clean summary and description, typed as a bug
# - Show you the draft
# - Wait for your approval, then file it and report the key
```

**Features:**

- Infers your team's issue convention from issues you actually filed
- Reads the project's **real** issue types, custom ones included — many teams add
  types like `Backend Task` or `Frontend Bug`, and Jira rejects anything else
- Infers a bug type when the notes describe a defect, a task type otherwise
- Never touches existing issues
- Never files without explicit approval

**Requirements:** [`jira-cli`](https://github.com/ankitpokhrel/jira-cli),
initialized with `jira init`.

## Installation

```
/plugin marketplace add artemdev/claude-skills
/plugin install create-jira@claude-skills
```

Restart Claude Code afterwards — skills are discovered at startup.

## Best Practices

### Using `/create-jira:create-jira`

- Write the notes the way you'd say them out loud. Cleaning them up is the
  plugin's job, not yours
- Include the symptom and where you saw it. "500 on the alerts page with an empty
  date filter" produces a better issue than "alerts broken"
- Read the draft. The issue type and priority are inferred, and inference is a
  guess
- Say "bug" or describe a defect when it is one — that's what drives the type

## Workflow Integration

### Capture a bug without losing your place:

```bash
# Mid-review, you spot something
/create-jira:create-jira export button does nothing on the statements page
# Approve the draft, get the key, keep working
```

### Turn a TODO into tracked work:

```bash
/create-jira:create-jira refactor BillingPlanTask retry to use exponential backoff
```

## Requirements

- [`jira-cli`](https://github.com/ankitpokhrel/jira-cli) must be installed and
  authenticated. That's the only binary this plugin needs
- `jira init` must have been run — see below

## Troubleshooting

### The plugin says `NOT CONFIGURED` and stops

**Issue**: `jira init` hasn't run.

`jira init` does more than authenticate: it caches your project key and the
project's real issue types. The plugin reads that cache, so it doesn't have to ask
you, and so it can't propose a type your project would reject.

**Solution**:

- Install jira-cli: `brew install ankitpokhrel/jira-cli/jira-cli` (macOS) or see
  [jira-cli installation](https://github.com/ankitpokhrel/jira-cli#installation)
- Run `jira init`
- If your project gained new issue types since, run `jira init` again

### The draft doesn't match how my team writes issues

**Issue**: The convention is inferred from your recent issues. If you've filed few,
there's little to learn from.

**Solution**: Edit the draft before approving. The next run samples the filed
result, so the convention sharpens as you file issues.

### I get an issue key but no clickable link

**Issue**: This is deliberate. jira-cli stores the server as an
`api.atlassian.com/ex/jira/<uuid>` proxy address, and links built from it don't
open for teammates.

**Solution**: The plugin reports the key (e.g. `PROJ-123`). Reach it at
`https://<your-org>.atlassian.net/browse/PROJ-123`.

## Tips

- **Claude cannot invoke this on its own.** The skill sets
  `disable-model-invocation: true`, so nothing reaches Jira unless you type the
  command — and even then, not until you approve the draft
- Nothing to configure. No config files, no environment variables. `jira init` is
  jira-cli's setup, not this plugin's
- Pair with [`create-pr`](../create-pr), which reads the issue key back out of your
  branch name and folds the ticket's details into the pull request

## Author

Artem Zymovets

## Version

1.0.0
