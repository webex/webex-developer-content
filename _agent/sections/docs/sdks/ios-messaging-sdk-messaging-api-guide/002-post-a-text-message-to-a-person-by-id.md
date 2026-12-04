---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/ios-messaging-sdk-messaging-api-guide
lane: production
source_revision: cms-sha256:dd6cd4820a05a2a89b991b29500ca5881bfa2138616e10838d20216ae6c2069f
publication_state: verified_published_snapshot
heading_hierarchy:
- Post a Text Message to a Person by ID
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/ios-messaging-sdk-messaging-api-guide). [Full Markdown](../../../../../docs/sdks/ios-messaging-sdk-messaging-api-guide.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article provides detailed information on the messaging features and methods provided by the Webex iOS Messaging SDK.

---

The SDK lets you easily implement real-time messaging capabilities including posting new messages, and deleting, listing, and editing existing messages.

## Selected section

## Post a Text Message to a Person by ID

To post a text message to a particular participant using their `personId`:

```swift
webex.messages.post(Message.Text.plain(plain: "text..."), toPerson: "{personId}", withFiles: nil){ result in
     switch result {
         case .success(let message):
             // ...
             break
         case .failure(let error):
             // ...
             break
     }
}
```

### Post a Text Message to a Person by Email

To post a text message to a person using their email address:

```swift
guard let emailAddress = EmailAddress.fromString("{person email address}") else{ return }

webex.messages.post(Message.Text.plain(plain: "text..."), toPersonEmail: emailAddress, withFiles: nil){ result in
     switch result {
         case .success(let message):
             // ...
             break
         case .failure(let error):
             // ...
             break
     }
}
```

### Post a Text Message to a Room

To post a text message to a room using its `spaceId`:

```swift
webex.messages.post(Message.Text.plain(plain: "text..."), toSpace: "{spaceId}", withFiles: nil){ result in
     switch result {
         case .success(let message):
             // ...
             break
         case .failure(let error):
             // ...
             break
     }
}
```

### Post Single Mentions

To post a message that includes mention(s) of individual person(s):

```swift
//create person mention items with personId and the mention's start and end positions in the message text
let mentionItem1 = Mention.person(MentionPos(id: "{personId1}", start: start1, end: end1))
let mentionItem2 = Mention.person(MentionPos(id: "{personId2}", start: start2, end: end2))
let mentionArray = [mentionItem1, mentionItem2]

webex.messages.post(Message.Text.plain(plain: "text..."), toSpace: "{spaceId}", mentions: mentionArray, withFiles: nil){ result in
     switch result {
         case .success(let message):
             // ...
             break
         case .failure(let error):
             // ...
             break
     }
}
```

### Post a Group Mention

To post a message that includes a group mention:

```swift
//create a group mention item with the mention's start and end positions in the message text.
let mentionItem = Mention.all(MentionPos(id: "", start: start, end: end))
let mentionArray = [mentionItem]

webex.messages.post(Message.Text.plain(plain: "text..."), toSpace: "{spaceId}", mentions: mentionArray, withFiles: nil){ result in
     switch result {
         case .success(let message):
             // ...
             break
         case .failure(let error):
             // ...
             break
     }
}
```
