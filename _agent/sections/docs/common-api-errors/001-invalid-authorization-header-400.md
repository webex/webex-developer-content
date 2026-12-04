---
type: Excerpt
canonical_url: https://developer.webex.com/docs/common-api-errors
lane: production
source_revision: cms-sha256:5ca280b6d2952dac0bf7ddd25d82d16ea97ed94260a44ef9c3b39f8c2448cf76
publication_state: verified_published_snapshot
heading_hierarchy:
- Invalid Authorization header (400)
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/common-api-errors). [Full Markdown](../../../../docs/common-api-errors.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

Our APIs return standard HTTP status codes for request responses. If an error occurs, more information will be provided in the response.

## Selected section

## Invalid Authorization header (400)

All API requests require an 'Authorization' header, containing a Bearer token. The value of this header must be of the form `Bearer <token string>`.  Else, the request will not be processed, and you will get a 400 response. See [Authentication](https://developer.webex.com/docs/authentication) for how to get a token.
