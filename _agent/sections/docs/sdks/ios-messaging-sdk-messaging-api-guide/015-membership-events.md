---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/ios-messaging-sdk-messaging-api-guide
lane: production
source_revision: cms-sha256:c876a70df187fef2a4aeef9d9d97f532e017da84fc01af1e43e5b2ffc312d5d8
publication_state: verified_published_snapshot
heading_hierarchy:
- Membership Events
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/ios-messaging-sdk-messaging-api-guide). [Full Markdown](../../../../../docs/sdks/ios-messaging-sdk-messaging-api-guide.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article provides detailed information on the messaging features and methods provided by the Webex iOS Messaging SDK.

---

The SDK lets you easily implement real-time messaging capabilities including posting new messages, and deleting, listing, and editing existing messages.

## Selected section

## Membership Events

To handle membership change events:

```swift
webex.memberships.onEvent = { membershipEvent in
      switch membershipEvent {
      case .created(let membership):
          // A new membership was created.
      case .deleted(let membership):
          // A membership was deleted.
      case .update(let membership):
          // A membership was updated.
      case .messageSeen(let membership, let lastSeenId):
          // A message was seen by a member.
      }
}
```
