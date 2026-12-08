---
type: Excerpt
canonical_url: https://developer.webex.com/docs/webex-developer-skills-and-plugin
lane: production
source_revision: cms-sha256:e34c0a26b21226951833180197543a564e7b74a670ef115cdef3b50fb6ed5e67
publication_state: verified_published_snapshot
heading_hierarchy:
- Authentication and data handling
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/webex-developer-skills-and-plugin). [Full Markdown](../../../../docs/webex-developer-skills-and-plugin.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](002-before-you-begin.md)

## Article introduction

Install and use Webex Developer to give AI coding agents grounded Webex Public API knowledge while they explain concepts or build integrations in your project.

## Selected section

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
