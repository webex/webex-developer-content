---
type: Guide
title: Webex Developer Skills and Plugin
display_title: Webex Developer Skills and Plugin
canonical_url: https://developer.webex.com/docs/webex-developer-skills-and-plugin
content_type: documentation
product_group:
- webex-suite
- webex-contact-center
categories:
- mcp
---

> Official Webex documentation: [View this page on Webex for Developers](https://developer.webex.com/docs/webex-developer-skills-and-plugin)

Install and use Webex Developer to give AI coding agents grounded Webex Public API knowledge while they explain concepts or build integrations in your project.

## Overview

Webex Developer helps AI coding agents retrieve current Webex developer documentation before explaining an API or writing integration code. It supports Webex REST APIs, OAuth integrations, webhooks, meetings, messaging, calling, contact center, and related developer questions.

The public [Webex Skills repository](https://github.com/webex/webex-skills) provides two installation options:

- **Webex Developer plugin:** Bundles the skill for Codex and Claude Code.
- **Webex Developer Knowledge skill:** Installs the portable `webex-developer-knowledge` skill for Codex, GitHub Copilot in Visual Studio Code, or Claude Code.

Both options use the same knowledge workflow. Webex Developer assists with development in your local project. It does not administer a live Webex organization or perform Control Hub administration.

## Before you begin

Make sure your environment meets these requirements:

- Node.js 20 or later.
- macOS or Windows. Linux token storage is not currently supported.
- Network access to `idbroker*.webex.com`, `u2c.wbx2.com`, and the discovered Webex knowledge service at `*.wbx2.com`.
- Local port `17177` available while signing in to Webex.
- Permission to install plugins or skills in your AI coding client.

## What the skill does

The `webex-developer-knowledge` skill grounds Webex development work in current documentation. When you ask a Webex development question, the skill:

1. Reviews your request and the relevant code in your local project.
2. Creates focused documentation searches for the Webex product, API resource, operation, language or SDK, authentication requirement, or error involved.
3. Signs you in to Webex when authentication is required.
4. Retrieves matching records from the Webex developer knowledge service.
5. Uses the retrieved API operations, fields, scopes, constraints, and source URLs to explain the answer or implement the requested code.
6. Validates code changes with the project's normal tests or an appropriate focused check.

The skill can help with:

| Area | Example tasks |
| --- | --- |
| REST APIs | Find the appropriate operation, request fields, response model, pagination behavior, and error handling. |
| OAuth integrations | Explain authorization flows, redirect URIs, scopes, and token handling, or add OAuth support to a project. |
| Webhooks | Identify event resources, create subscriptions, validate incoming events, and handle retries or failures. |
| Meetings | Build or troubleshoot meeting creation, retrieval, participants, recordings, or related workflows. |
| Messaging | Work with rooms, messages, memberships, attachments, and bot or integration authentication. |
| Calling | Find calling APIs and apply their documented authentication, resource, and operation requirements. |
| Contact Center | Retrieve relevant Webex Contact Center API guidance and adapt it to the project's implementation. |
| Troubleshooting | Investigate Webex API errors using the specific operation, authentication context, and returned documentation. |

The skill instructs the agent not to include source code, secrets, personal data, or complete logs in documentation search queries. The helper limits the number and length of queries but does not inspect their content, so avoid including secrets in your requests. If retrieved information is incomplete, it reports the limitation instead of presenting an unsupported answer as Webex documentation.

## Choose an installation

| Option | Supported clients | When to use it |
| --- | --- | --- |
| Webex Developer plugin | Codex and Claude Code | Install the bundled Webex Developer experience from the Codex or Claude Code plugin marketplace. Marketplace listings are in progress. |
| Webex Developer Knowledge skill | Codex, GitHub Copilot in Visual Studio Code, and Claude Code | Install the portable skill at user or project scope. |

## Install the Webex Developer plugin

> **Note:** The Webex Developer plugin is being submitted to the Codex and Claude Code plugin marketplaces. Until the marketplace listings are available, [install the standalone skill](#install-the-standalone-skill).

### Codex

Webex Developer will be available in the Codex plugin marketplace. The listing is in progress.

Start a new Codex session after installation.

### Claude Code

Webex Developer will be available in the Claude Code plugin marketplace. The listing is in progress.

Start a new Claude Code session after installation. Use `/plugin` to inspect installed plugins.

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

## Use the skill

Invoke the skill directly or describe a Webex development task:

- **Codex:** Use `$webex-developer-knowledge`.
- **Claude Code:** Use `/webex-developer-knowledge`.
- **GitHub Copilot:** Ask Copilot to use the `webex-developer-knowledge` skill, or allow Agent mode to select it from the skill description.

### Example requests

**Build an OAuth integration**

> Use Webex Developer Knowledge to explain the current Webex OAuth authorization flow and add it to this application.

**Add a webhook**

> Use Webex Developer Knowledge to find the correct webhook resource and event for meeting updates, then implement the receiver in this project.

**Send a message**

> Use Webex Developer Knowledge to find the current Webex Messaging API for sending a message and implement the request using this project's existing authentication.

**Troubleshoot an API error**

> Use Webex Developer Knowledge to investigate this Webex API error. Use the operation and authentication context from the project, but do not send secrets or the complete log in the documentation search.

The agent should cite useful Webex documentation source URLs when they are available and clearly state when grounded retrieval is unavailable or insufficient.

## Authentication and data handling

The skill runs a bundled Node.js helper on your computer. The helper uses Webex OAuth Authorization Code with PKCE as a public client; it does not ship or require a client secret.

During authentication and retrieval, the helper:

1. Opens the Webex identity broker in your browser.
2. Listens once on `http://localhost:17177/callback` for the authentication response.
3. Requests the `identity:people_read` and `spark:mcp` scopes. The `spark:mcp` scope does not grant access to your Webex data.
4. Uses the Webex service catalog at `u2c.wbx2.com` to discover the knowledge service.
5. Sends up to eight documentation search queries of up to 500 characters each to the Webex developer knowledge service.

Each search request includes your access token, so the knowledge service associates your queries with your Webex identity. The request also identifies the AI coding client that ran the skill (Codex, GitHub Copilot, or Claude Code) and the selected documentation sources and filter.

The helper sends no data to third-party services. It stores the access token and refresh token locally and refreshes the access token automatically while the refresh token is valid. If the refresh token expires or is rejected, the helper asks you to sign in again. Tokens are stored as follows:

- On macOS, tokens are stored in Keychain.
- On Windows, tokens are stored in a file encrypted with Windows Data Protection API for the current user.

The helper's logout operation deletes the stored tokens from the local token store.

## Update the skill

To update a standalone installation, rerun the installer with the same client and scope and add `--force`. Without `--force`, the installer stops and leaves an existing installation unchanged.

Before you replace an existing installation, review the [skill changelog](https://github.com/webex/webex-skills/blob/main/skills/webex-developer-knowledge/release/CHANGELOG.md) for the release you are installing. To install a reviewed release instead of the latest one, replace `latest` in the package URL with that version.

```bash
npx \
  --package https://raw.githubusercontent.com/webex/webex-skills/main/skills/webex-developer-knowledge/release/webex-developer-knowledge-latest.tgz \
  webex-developer-knowledge install \
  --client all \
  --scope user \
  --force
```

For a plugin installation, update Webex Developer from the Codex or Claude Code plugin marketplace after the marketplace listings are available. Restart the client after updating.

## Troubleshooting

### The skill is not available

Confirm that the skill is installed for the intended client and scope. Restart the AI coding client or start a new session.

### Browser sign-in does not complete

Confirm that local port `17177` is available and that the browser can reach the Webex identity broker. Secure token storage currently requires macOS or Windows.

The helper waits up to five minutes for you to complete sign-in. If sign-in times out, ask the agent to retry the request, or run the helper's `auth` operation from the installed skill directory:

```bash
node <skill-directory>/scripts/webex-knowledge.mjs auth
```

### The knowledge lookup cannot connect

Confirm network access to `idbroker*.webex.com`, `u2c.wbx2.com`, and the discovered `*.wbx2.com` knowledge-service host. If Codex requests network permission for the helper, review and approve the request to connect to these Webex services.

### Results are incomplete

Provide the Webex product, resource, operation, programming language or SDK, and the specific authentication or error context. The skill may refine an empty search once, but it does not repeatedly broaden searches or invent missing API behavior.

### An older pilot skill is also installed

The current skill installs as `webex-developer-knowledge` and does not replace the older `webex-api-development` pilot skill. After confirming that the current skill works, inspect and remove the older installation to avoid duplicate skill discovery.

## Related resources

- [Webex Skills repository](https://github.com/webex/webex-skills)
- [Webex Developer plugin source](https://github.com/webex/webex-skills/tree/main/plugin-packages/webex-developer)
- [Webex Developer Knowledge skill source](https://github.com/webex/webex-skills/tree/main/skills/webex-developer-knowledge)
- [Webex for Developers](https://developer.webex.com/)
