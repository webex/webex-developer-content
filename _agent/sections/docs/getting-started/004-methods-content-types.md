---
type: Excerpt
canonical_url: https://developer.webex.com/docs/getting-started
lane: production
source_revision: cms-sha256:8bbe7a5820d49ea2bb03c18eac601a1aef6832afa4c9b1a155923ec606c16400
publication_state: verified_published_snapshot
heading_hierarchy:
- Methods & Content Types
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/getting-started). [Full Markdown](../../../../docs/getting-started.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Accounts and Authentication](002-accounts-and-authentication.md)

## Article introduction

The Webex APIs give you easy access to the Webex Platform to build [Bots](https://developer.webex.com/docs/bots) or [Integrations](https://developer.webex.com/docs/integrations). If you're ready to start using the Webex APIs, keep reading.



To view or copy your personal access token, open the [official portal page](<https://developer.webex.com/docs/getting-started>) and sign in.

## Selected section

## Methods & Content Types

The Webex APIs are RESTful. In REST, each resource is represented by a base URL like `/messages` and the HTTP methods `GET`, `POST`, `PUT` and `DELETE` are used to request data and perform actions on those resources.

For methods that accept request parameters the platform accepts either `application/json` or `application/x-www-form-urlencoded` content types and currently only supports returning data in `application/json` format.
