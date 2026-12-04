---
type: Excerpt
canonical_url: https://developer.webex.com/docs/integrations
lane: production
source_revision: cms-sha256:32e58a99f41d094227a496e1ef8a6ffd555269a1eec1a36cf1999963ead91f3b
publication_state: verified_published_snapshot
heading_hierarchy:
- Webex Contact Center requirements
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/integrations). [Full Markdown](../../../../docs/integrations.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Scopes](004-scopes.md)

## Article introduction

Create a Webex integration when your application needs a user to authorize access to Webex APIs on their behalf.

[Create an Integration](<https://developer.webex.com/my-apps/new/integration>)

## Selected section

## Webex Contact Center requirements

Webex Contact Center integrations use the same registration and OAuth flow as other Webex integrations. The user who authorizes the integration must have the permissions required by the APIs that it calls.

For administrator APIs, use a Webex account backed by Cisco Webex Common Identity and assign the appropriate Webex Contact Center administrator role in Control Hub. See [Webex Contact Center administrator roles and privileges](https://help.webex.com/en-us/article/n5jdj19/Webex-Contact-Center-administrator-roles-and-privileges).
