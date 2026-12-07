---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/ios-calling-sdk-quickstart
lane: production
source_revision: cms-sha256:becbe164513321e2ed5f43df7adb3eba83c68e5d73902ebdddb9282ca36f9b52
publication_state: verified_published_snapshot
heading_hierarchy:
- Check Feature Entitlements for the Logged-in User
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/ios-calling-sdk-quickstart). [Full Markdown](../../../../../docs/sdks/ios-calling-sdk-quickstart.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This guide provides the fundamental steps for integrating calling features into your iOS application using the Webex iOS Mobile SDK. For comprehensive parameters and methods, please refer to the [SDK API Reference](https://developer.webex.com/docs/sdks/ios-sdk-overview#sdk-api-reference).

---

At the core of the SDK is the `Webex` object, serving as the gateway to all SDK functionalities. The `Call` object represents an active call and provides methods to manage various aspects of the call lifecycle, such as answering, hanging up, muting, and unmuting. You obtain a `Call` object either as a result of a successful outgoing call through the `dial` method or as an incoming call event.

## Selected section

## Check Feature Entitlements for the Logged-in User

The user's license dictates their access to messaging, meeting, and calling features. The `webex.people.getProductCapability()` method enables you to verify the user's product capabilities:

```swift
let capability: PersonClient.ProductCapability = webex.people.getProductCapability()
let hasCalling = capability.isCallingSupported
let hasMeeting = capability.isMeetingSupported
let hasMessaging = capability.isMessagingSupported
```
