---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/ios-calling-sdk-basic-webex-calling-usage
lane: production
source_revision: cms-sha256:249f464a4996e6ee44984b126b9015b9c78634a3f1b4b0cf1fdfc6fee2eb30af
publication_state: verified_published_snapshot
heading_hierarchy:
- Hold or Resume a Call
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/ios-calling-sdk-basic-webex-calling-usage). [Full Markdown](../../../../../docs/sdks/ios-calling-sdk-basic-webex-calling-usage.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article outlines the fundamental steps for integrating call functionality using the Webex iOS SDK.

## Selected section

## Hold or Resume a Call

Hold a call:

```swift
call.holdCall(putOnHold: true) { error in 
    if(error == nil) {
        // hold success
    }
}
```

Resume a call:

```swift
call.holdCall(putOnHold: false) { error in 
    if(error == nil) {
        // Resume success
    }
}
```

Check if a call is on hold:

```swift
let isOnHold = call?.isOnHold
```
