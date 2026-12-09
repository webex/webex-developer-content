---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/webex-meetings-sdk-authorization-device-registration
lane: production
source_revision: cms-sha256:892a7fcf3e25275835b97e120dc734ef7e36cdd978057b789ee53004509ebabb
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
