---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/ios-messaging-sdk-messaging-api-guide
lane: production
source_revision: cms-sha256:a1fc8b69cac544c8da744f336b5ee5b9d2388bea170f21aeb4a3362ef941646b
publication_state: verified_published_snapshot
heading_hierarchy:
- List Messages That Mentioned Your ID
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/ios-messaging-sdk-messaging-api-guide). [Full Markdown](../../../../../docs/sdks/ios-messaging-sdk-messaging-api-guide.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article provides detailed information on the messaging features and methods provided by the Webex iOS Messaging SDK.

---

The SDK lets you easily implement real-time messaging capabilities including posting new messages, and deleting, listing, and editing existing messages.

## Selected section

## List Messages That Mentioned Your ID

To list messages in which your ID is mentioned within a group room, get your person ID and pass it in the `mentionedPeople` array:

```swift
webex.people.getMe { result in
    guard case .success(let me) = result, let myId = me.id else { return }
    let mentioned = [Mention.person(MentionPos(id: myId, start: 0, end: 0))]
    webex.messages.list(spaceId: "{space id}", max: 50, mentionedPeople: mentioned) { result in
        switch result {
        case .success(let messages):
            // ...
            break
        case .failure(let err):
            // ...
            break
        }
    }
}
```
