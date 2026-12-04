---
type: Excerpt
canonical_url: https://developer.webex.com/docs/contact-center-mcp-server
lane: production
source_revision: cms-sha256:32e58a99f41d094227a496e1ef8a6ffd555269a1eec1a36cf1999963ead91f3b
publication_state: verified_published_snapshot
heading_hierarchy:
- Scopes
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/contact-center-mcp-server). [Full Markdown](../../../../docs/contact-center-mcp-server.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Authentication](005-authentication.md)

## Selected section

## Scopes

5 OAuth scopes required:

| Scope | Used By |
|-------|---------|
| `spark:mcp` | Required to connect through the Webex MCP server platform. |
| `cjp:config_read` | `wxcc-list-flows`, `wxcc-get-flow`, `wxcc-validate-flow`, `wxcc-get-flow-template`, `wxcc-get-activity-definitions`, `wxcc-describe-activity`, `wxcc-list-event-specifications`, `wxcc-get-choices`, `wxcc-view-config`, `wxcc-realtime` (list event types; list/get subscriptions), `wxcc-journey-get-customer-context`. |
| `cjp:config_write` | `wxcc-create-flow`, `wxcc-save-flow-draft`, `wxcc-patch-flow-draft`, `wxcc-admin-config`, `wxcc-realtime` (create/update/delete subscriptions), `wxcc-journey-get-customer-context`. |
| `cjp:user` | `wxcc-realtime` (WebSocket session provisioning: subscribe-realtime-data, subscribe-notification), `wxcc-journey-get-customer-context`. |
| `spark:people_read` | `wxcc-copilot-run-search-query` (resolves caller's orgId via Webex People API). |

**Full scope string:**

```sh
spark:mcp cjp:config_read cjp:config_write cjp:user spark:people_read
```
