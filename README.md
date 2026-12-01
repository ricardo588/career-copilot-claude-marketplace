# Career Copilot — Claude Code marketplace

This is the public, skill-only Claude Code marketplace artifact for [Career Copilot](https://github.com/ricardo588/career-copilot).

## Install

Requires Claude Code `2.1.275+`.

```bash
claude plugin marketplace add ricardo588/career-copilot-claude-marketplace
claude plugin install career-copilot@ricardo-career-copilot --scope user
```

Start a new Claude Code session after installation. To inspect or remove it:

```bash
claude plugin details career-copilot@ricardo-career-copilot
claude plugin disable career-copilot@ricardo-career-copilot --scope user
claude plugin uninstall career-copilot@ricardo-career-copilot --scope user
claude plugin marketplace remove ricardo-career-copilot --scope user
```

## Safety and privacy

- This package contains exactly one skill and no hooks, MCP servers, LSP servers, runtime service, cron job, credential, provider configuration, or telemetry.
- Career Copilot starts in `draft_only`: it does not send messages, apply, contact people, publish, mutate a real pipeline, or make network calls by default.
- Candidate workspaces must be explicitly supplied by the user and remain private, outside this repository and every Git repository.
- Review `plugins/career-copilot/SKILL.md` and the upstream privacy documentation before use.

## Provenance and updates

`SOURCE.json` records the immutable upstream source release and commit used for this artifact. The canonical source of truth remains [`skills/career-copilot/`](https://github.com/ricardo588/career-copilot/tree/v0.17.0/skills/career-copilot) in the upstream repository. This marketplace repository is a generated, reviewable distribution artifact; it does not introduce a second workflow implementation.

Updates are published only from a tagged, validated upstream Career Copilot release.

## License

Apache-2.0. See [LICENSE](LICENSE).
