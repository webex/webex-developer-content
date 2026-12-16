---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/ios-meetings-sdk-background-noise-removal
lane: production
source_revision: cms-sha256:9d08ccbdef70deb2910c5a198ee7ae3cf6a9ef1e182d68abe86c33af1456111e
publication_state: verified_published_snapshot
heading_hierarchy:
- Enable or Disable BNR
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/ios-meetings-sdk-background-noise-removal). [Full Markdown](../../../../../docs/sdks/ios-meetings-sdk-background-noise-removal.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

Use the iOS Meetings SDK background noise removal feature (BNR) to improve the quality and clarity of meeting audio.

---

You enable BNR using the `webex.phone.audioBNREnabled` property.

## Selected section

## Enable or Disable BNR

To enable or disable BNR, set `audioBNREnabled` to `true` or `false` as required:

```swift
webex.phone.audioBNREnabled = true // BNR is enabled.
```
