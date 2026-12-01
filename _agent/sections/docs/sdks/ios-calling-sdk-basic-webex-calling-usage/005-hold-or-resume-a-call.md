---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/ios-calling-sdk-basic-webex-calling-usage
lane: production
source_revision: cms-sha256:97aa805a756e297703ebb3bc850e50aa742ea68d34ebfe397f711e6fbaf3a866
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
    if(error != nil) {
        // hold success
    }
}
```

Resume a call:

```swift
call.holdCall(putOnHold: false) { error in 
    if(error != nil) {
        // Resume success
    }
}
```

Check if a call is on hold:

```swift
let isOnHold = call?.isOnHold()
```
