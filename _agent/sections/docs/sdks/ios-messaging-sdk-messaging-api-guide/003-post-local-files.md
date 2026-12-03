---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/ios-messaging-sdk-messaging-api-guide
lane: production
source_revision: cms-sha256:eb880c53dddf872b6679ce08642aa5a563fd86666e4cc37bb608df888e187866
publication_state: verified_published_snapshot
heading_hierarchy:
- Post Local Files
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/ios-messaging-sdk-messaging-api-guide). [Full Markdown](../../../../../docs/sdks/ios-messaging-sdk-messaging-api-guide.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article provides detailed information on the messaging features and methods provided by the Webex iOS Messaging SDK.

---

The SDK lets you easily implement real-time messaging capabilities including posting new messages, and deleting, listing, and editing existing messages.

## Selected section

## Post Local Files

To post a message with attached files using local paths:

```swift
guard let fileItem1 = LocalFile.init(path: "{local file path}"),
      let fileItem2 = LocalFile.init(path: "{local file path}", name: "{file name}", mime: "{file mime type}") else {return}
let fileArray = [fileItem1, fileItem2]

webex.messages.post(Message.Text.plain(plain: "{text...}"), toSpace: "{space id}", withFiles: fileArray){ result in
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

### Post Files with Uploading Progress

To post a message with a file and monitor the uploading progress:

```swift
guard let fileItem  = LocalFile.init(path: "{local file path}", name: "{file name}", mime: "{file mime type}", 
    progressHandler: { (progress) in
        // progress as double
    }) else {return}

webex.messages.post(Message.Text.plain(plain: "{text...}"), toSpace: "{space id}", withFiles: [fileItem]){ result in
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

### Post Files with a Thumbnail Preview

To post a message with a file that includes a thumbnail:

```swift
let fileThumb = LocalFile.Thumbnail.init(path: "{file path}", mime: "{mime type}", width: 320, height: 400)
guard let fileItem  = LocalFile.init(path: "{local file path}", name: "{file name}", mime: "{file mime type}", 
    thumbnail: fileThumb, progressHandler: { (progress) in
        // progress as double
    }) else {return}

webex.messages.post(Message.Text.plain(plain: "{text...}"), toSpace: "{space id}", withFiles: [fileItem]){ result in
    switch result {
        case .success(let message):
            // ...
            break
        case .failure(let err):
            // ...
            break
    }
}
```
