---
type: Excerpt
canonical_url: https://developer.webex.com/docs/webex-connect-rate-limits
lane: production
source_revision: cms-sha256:7629ca390f453e7fc3483d6d66ce418ecb9da585600fbe8a47441a33a499b995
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
