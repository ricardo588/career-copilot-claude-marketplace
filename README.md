# Career Copilot — Claude Code marketplace artifact

This public repository is a generated, skill-only Claude Code marketplace artifact for [Career Copilot](https://github.com/ricardo588/career-copilot). The canonical implementation remains the upstream [`skills/career-copilot/`](https://github.com/ricardo588/career-copilot/tree/v0.19.1/skills/career-copilot) core; see [`SOURCE.json`](SOURCE.json) for the immutable tag and commit used here.

## Add and install from this repository

The verified local lifecycle used Claude Code `2.1.326`. From Claude Code, add this repository as a marketplace and install the plugin:

```bash
claude plugin marketplace add ricardo588/career-copilot-claude-marketplace
claude plugin install career-copilot@ricardo-career-copilot --scope user
```

Start a new Claude Code session after installation. Inspect or remove only the installed plugin copy with:

```bash
claude plugin details career-copilot@ricardo-career-copilot
claude plugin disable career-copilot@ricardo-career-copilot --scope user
claude plugin uninstall career-copilot@ricardo-career-copilot --scope user
claude plugin marketplace remove ricardo-career-copilot --scope user
```

## Safety and privacy

- This package contains one skill and declares no hooks, MCP servers, LSP servers, tools, service, cron job, credentials, provider configuration, telemetry or runtime.
- Career Copilot starts in `draft_only`: it does not send messages, apply, contact people, publish, mutate a real pipeline or make network calls by default.
- Candidate workspaces must be explicitly supplied by the user and remain private, outside this artifact and every Git repository.
- Review [`plugins/career-copilot/skills/career-copilot/SKILL.md`](plugins/career-copilot/skills/career-copilot/SKILL.md) and the upstream privacy documentation before use.

## Evidence boundary

The generated package has passed Claude plugin validation and a disposable local lifecycle: validate, add marketplace, install, discover, run a synthetic operation from the installed core, disable, uninstall, remove the marketplace, and preserve an external synthetic private workspace.

This repository is **not** evidence of admission, searchability, official listing or hosted installation in any Anthropic directory. Any submission or directory review is a separate external process and must be verified independently.

## License

Apache-2.0. See [LICENSE](LICENSE).
