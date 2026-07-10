# claude-skills

[Claude Code](https://claude.com/claude-code) plugins.

## Plugins

- **[create-pr](plugins/create-pr)** — open a GitHub pull request for the current branch, in your team's style.
- **[create-jira](plugins/create-jira)** — turn a rough description into a clean, team-style Jira issue.

## Installation

```
/plugin marketplace add artemdev/claude-skills
/plugin install create-pr@claude-skills
/plugin install create-jira@claude-skills
```

Or browse via `/plugin > Discover`. See each plugin's README for requirements and usage.

## Staying up to date

Update installed plugins by hand:

```
/plugin marketplace update claude-skills
/plugin update create-pr@claude-skills
/plugin update create-jira@claude-skills
/reload-plugins
```

Or opt into auto-update in your own `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "claude-skills": {
      "source": { "source": "github", "repo": "artemdev/claude-skills" },
      "autoUpdate": true
    }
  }
}
```

## License

MIT — see [LICENSE](LICENSE).
