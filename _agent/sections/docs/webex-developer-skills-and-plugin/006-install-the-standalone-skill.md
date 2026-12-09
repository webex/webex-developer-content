---
type: Excerpt
canonical_url: https://developer.webex.com/docs/webex-developer-skills-and-plugin
lane: production
source_revision: cms-sha256:46efec2a583b9c707ed2e44b806b6e867aefec742a17833d968f4ce174e858a6
publication_state: verified_published_snapshot
heading_hierarchy:
- Install the standalone skill
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/webex-developer-skills-and-plugin). [Full Markdown](../../../../docs/webex-developer-skills-and-plugin.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](002-before-you-begin.md) [Authentication and data handling](008-authentication-and-data-handling.md)

## Article introduction

Install and use Webex Developer to give AI coding agents grounded Webex Public API knowledge while they explain concepts or build integrations in your project.

## Selected section

## Install the standalone skill

The installer downloads a release package from the Webex Skills repository. Review the package source before you run the command. When you run the command in an interactive terminal, `npx` asks you to confirm before it downloads and runs the package. In non-interactive environments, such as CI or a command run by an AI agent, `npx` proceeds without asking.

The examples below install the latest release. To install a specific version, replace `latest` in the package URL with a version listed in the [release folder](https://github.com/webex/webex-skills/tree/main/skills/webex-developer-knowledge/release), for example `webex-developer-knowledge-1.0.0.tgz`.

`npx` does not verify a checksum or signature for the package. To control exactly what you install, pin a version and compare it with the matching tagged release in the repository, for example `webex-developer-knowledge@1.0.0`.

Install the skill at user scope to make it available across projects:

```bash
npx \
  --package https://raw.githubusercontent.com/webex/webex-skills/main/skills/webex-developer-knowledge/release/webex-developer-knowledge-latest.tgz \
  webex-developer-knowledge install \
  --client all \
  --scope user
```

To limit the skill to one project, run the installer from that project and use project scope:

```bash
cd /path/to/project

npx \
  --package https://raw.githubusercontent.com/webex/webex-skills/main/skills/webex-developer-knowledge/release/webex-developer-knowledge-latest.tgz \
  webex-developer-knowledge install \
  --client all \
  --scope project
```

The `--client` option accepts `codex`, `copilot`, `claude`, or `all`. Restart the AI coding client or start a new session after installation.
