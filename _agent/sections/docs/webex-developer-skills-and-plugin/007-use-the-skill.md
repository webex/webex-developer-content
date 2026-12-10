---
type: Excerpt
canonical_url: https://developer.webex.com/docs/webex-developer-skills-and-plugin
lane: production
source_revision: cms-sha256:947af8b5da7acfc19c4d8160774178df179913d47dee3194f46fb26f5d3ae1b8
publication_state: verified_published_snapshot
heading_hierarchy:
- Use the skill
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/webex-developer-skills-and-plugin). [Full Markdown](../../../../docs/webex-developer-skills-and-plugin.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](002-before-you-begin.md) [Authentication and data handling](008-authentication-and-data-handling.md)

## Article introduction

Install and use Webex Developer to give AI coding agents grounded Webex Public API knowledge while they explain concepts or build integrations in your project.

## Selected section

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
