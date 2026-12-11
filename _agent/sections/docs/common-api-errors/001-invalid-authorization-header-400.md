---
type: Excerpt
canonical_url: https://developer.webex.com/docs/common-api-errors
lane: production
source_revision: cms-sha256:365e1aa0111a088e1d386e41e8858df9bed5cabd59812cc540414a5541e0fdee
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
