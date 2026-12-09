---
type: Excerpt
canonical_url: https://developer.webex.com/docs/webex-connect-rate-limits
lane: production
source_revision: cms-sha256:46efec2a583b9c707ed2e44b806b6e867aefec742a17833d968f4ce174e858a6
publication_state: verified_published_snapshot
heading_hierarchy:
- Best practices
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/webex-connect-rate-limits). [Full Markdown](../../../../docs/webex-connect-rate-limits.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [When a limit is exceeded](002-when-a-limit-is-exceeded.md)

## Article introduction

Webex Connect applies rate limits across its API families to protect service availability and provide predictable performance. The applicable limit depends on the API family, operation, and limits configured for your organization.

## Selected section

## Best practices

- Cache stable resource information instead of retrieving it before every dependent action.
- Avoid sending concurrent updates for the same resource.
- Stagger bulk jobs instead of sending every request at the same time.
- Record the operation, timestamp, organization ID, HTTP status, and transaction identifier for repeated limit responses.
