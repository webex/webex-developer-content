---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/webex-meetings-sdk-authorization-device-registration
lane: production
source_revision: cms-sha256:365e1aa0111a088e1d386e41e8858df9bed5cabd59812cc540414a5541e0fdee
publication_state: verified_published_snapshot
heading_hierarchy:
- Deregister a Meeting Device
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/webex-meetings-sdk-authorization-device-registration). [Full Markdown](../../../../../docs/sdks/webex-meetings-sdk-authorization-device-registration.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

Authorization and device registration are important first steps in starting a meeting using the Web SDK. This document helps in using SDK for authenticating a user and registering the device with the Webex Meetings servers.

## Selected section

## Deregister a Meeting Device

You can deregister a registered device using the `Meetings` object's `unregister()` method:

```js
await webex.meetings.unregister();
```
