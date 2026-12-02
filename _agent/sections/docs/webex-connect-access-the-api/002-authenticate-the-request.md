---
type: Excerpt
canonical_url: https://developer.webex.com/docs/webex-connect-access-the-api
lane: production
source_revision: cms-sha256:b2eedc2d85220de24861398135ff09590f909dba3ad7a9e959dd056b653caf96
publication_state: verified_published_snapshot
heading_hierarchy:
- Authenticate the request
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/webex-connect-access-the-api). [Full Markdown](../../../../docs/webex-connect-access-the-api.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Use a Webex personal access token to call the digital asset onboarding APIs for Email, Live Chat, and In-App assets.

## Selected section

## Authenticate the request

Send the personal access token using the bearer scheme:

```http
Authorization: Bearer <personal-access-token>
```

Personal access tokens are the supported authentication method for these digital asset APIs.
