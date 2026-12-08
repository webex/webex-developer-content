---
type: Excerpt
canonical_url: https://developer.webex.com/docs/common-api-errors
lane: production
source_revision: cms-sha256:960e44367e034a8042cf5d16719c12478405f26c1e8d6b7401b20ec338ab7d96
publication_state: verified_published_snapshot
heading_hierarchy:
- Invalid Access Token (401)
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/common-api-errors). [Full Markdown](../../../../docs/common-api-errors.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Invalid Authorization header (400)](001-invalid-authorization-header-400.md)

## Article introduction

Our APIs return standard HTTP status codes for request responses. If an error occurs, more information will be provided in the response.

## Selected section

## Invalid Access Token (401)

The token provided in Authorization header must be valid (unaltered) and unexpired.  Else, you will get `401 Unauthorized` response and the request will not be processed. See [Authentication](https://developer.webex.com/docs/authentication) for how to get a token.
