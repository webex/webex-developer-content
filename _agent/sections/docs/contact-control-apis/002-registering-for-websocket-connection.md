---
type: Excerpt
canonical_url: https://developer.webex.com/docs/contact-control-apis
lane: production
source_revision: cms-sha256:947af8b5da7acfc19c4d8160774178df179913d47dee3194f46fb26f5d3ae1b8
publication_state: verified_published_snapshot
heading_hierarchy:
- Registering for Websocket Connection
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/contact-control-apis). [Full Markdown](../../../../docs/contact-control-apis.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Common Payload Fields](003-common-payload-fields.md)

## Article introduction

---

# Contact Control APIs

When invoking the following Contact Control APIs, it is important to know that they are asynchronous and may return any of the notification payloads in this guide at any point.

## Selected section

## Registering for Websocket Connection

To register a websocket connection in order to receive notifications during operations like Login, Logout, State Change and Reload use the following API:

Note: All events sent over the websocket are related to the specific agent/supervisor currently logged in.

- [Subscribe to Web Socket Notifications for Contact Control](https://developer.webex.com/docs/api/v1/notification/subscribe-notification)
