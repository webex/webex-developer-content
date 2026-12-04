---
type: Excerpt
canonical_url: https://developer.webex.com/docs/webex-developer-skills-and-plugin
lane: production
source_revision: cms-sha256:5ca280b6d2952dac0bf7ddd25d82d16ea97ed94260a44ef9c3b39f8c2448cf76
publication_state: verified_published_snapshot
heading_hierarchy:
- Troubleshooting
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/webex-developer-skills-and-plugin). [Full Markdown](../../../../docs/webex-developer-skills-and-plugin.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](002-before-you-begin.md) [Authentication and data handling](008-authentication-and-data-handling.md)

## Article introduction

Install and use Webex Developer to give AI coding agents grounded Webex Public API knowledge while they explain concepts or build integrations in your project.

## Selected section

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
