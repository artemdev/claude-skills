# claude-skills

[Claude Code](https://claude.com/claude-code) plugins for the daily development
workflow — the small, repetitive chores between finishing code and getting it
tracked and reviewed.

## Plugins

| Name | Description | Contents |
|------|-------------|----------|
| [create-pr](plugins/create-pr) | Open a GitHub pull request for the current branch, formatted to your team's PR convention | **Skill:** `/create-pr:create-pr` - Samples your recent merged PRs to learn the convention, pulls Jira details from the branch's issue key, drafts the PR, and opens it after you approve |
| [create-jira](plugins/create-jira) | Turn a rough description into a clean, team-style Jira issue | **Skill:** `/create-jira:create-jira` - Reads your project's real issue types from jira-cli, learns the convention from issues you've filed, drafts the issue, and files it after you approve |

Both skills set `disable-model-invocation: true`. Claude cannot open a pull request
or file a ticket on its own — you invoke the command, review the draft, and
approve.

## Installation

Add the marketplace once, then install whichever plugins you want:

```
/plugin marketplace add artemdev/claude-skills
/plugin install create-pr@claude-skills
/plugin install create-jira@claude-skills
```

<details>
<summary>Or from your shell</summary>

```bash
claude plugin marketplace add artemdev/claude-skills
claude plugin install create-pr@claude-skills
claude plugin install create-jira@claude-skills
```

</details>

**Restart Claude Code after installing anything** — skills are discovered at
startup.

### Staying up to date

Plugins install from a cached copy of this marketplace, so a new release doesn't
reach you automatically. To pull the latest by hand:

```
/plugin marketplace update claude-skills
/plugin update create-pr@claude-skills
/plugin update create-jira@claude-skills
/reload-plugins
```

To skip that each time, opt into auto-update in your own
`~/.claude/settings.json`. On startup Claude Code then refreshes this
marketplace and updates its installed plugins for you:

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

Auto-update is a per-user setting — it lives in your local config, not in this
marketplace, so each person opts in for themselves. Either way, updates only land
when a plugin's `version` is bumped, so a restart picks up whatever the latest
published version is.

See each plugin's README for its requirements, usage, and troubleshooting.

## Contributing

When adding a new plugin:

1. Create `plugins/<name>/` with a `skills/<skill>/SKILL.md`
2. Include a README.md
3. Add plugin metadata in `plugins/<name>/.claude-plugin/plugin.json`
4. Register the plugin in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)
5. Run `claude plugin validate .` from the repository root

## License

MIT — see [LICENSE](LICENSE).
