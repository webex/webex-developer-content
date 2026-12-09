---
type: Excerpt
canonical_url: https://developer.webex.com/docs/vidcast-mcp-server
lane: production
source_revision: cms-sha256:892a7fcf3e25275835b97e120dc734ef7e36cdd978057b789ee53004509ebabb
publication_state: verified_published_snapshot
heading_hierarchy:
- Authentication
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/vidcast-mcp-server). [Full Markdown](../../../../docs/vidcast-mcp-server.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Scopes](005-scopes.md)

## Selected section

## Authentication

**Auth Type:** OAuth 2.0 Bearer Token

**Issuer:** `https://webexapis.com`

**Flow:** The MCP client obtains a Webex OAuth token and passes it via the `Authorization: Bearer <token>` header. The server forwards it to each plugin, and plugins call the Webex REST API on behalf of the authenticated user.

**Rate limits:** 120 invocations per 60 seconds, max 10 concurrent requests
