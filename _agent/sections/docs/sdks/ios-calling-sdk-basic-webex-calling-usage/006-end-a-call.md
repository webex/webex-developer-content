---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/ios-calling-sdk-basic-webex-calling-usage
lane: production
source_revision: cms-sha256:249f464a4996e6ee44984b126b9015b9c78634a3f1b4b0cf1fdfc6fee2eb30af
publication_state: verified_published_snapshot
heading_hierarchy:
- End a call
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/ios-calling-sdk-basic-webex-calling-usage). [Full Markdown](../../../../../docs/sdks/ios-calling-sdk-basic-webex-calling-usage.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article outlines the fundamental steps for integrating call functionality using the Webex iOS SDK.

## Selected section

## End a call

End a connected call using the `call.hangup()` method:

```swift
call.hangup(completionHandler: { error in
    if error == nil {
        // Call ended successfully.
    }
    else {
        // Failed to end call.
    }
})
```
