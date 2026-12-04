---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/android-meetings-sdk-quickstart
lane: production
source_revision: cms-sha256:cc510153a682c8b393c243328774caabedea663871093228a2fb3c1f48fcfeb4
publication_state: verified_published_snapshot
heading_hierarchy:
- Share the Screen from the SDK Client
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/android-meetings-sdk-quickstart). [Full Markdown](../../../../../docs/sdks/android-meetings-sdk-quickstart.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article provides examples of common API usage within the meetings flow. For detailed API information, please refer to the [SDK API Reference](https://developer.webex.com/docs/sdks/android-sdk-overview#sdk-api-reference).

---

The `Webex` instance serves as the primary entry point for the SDK, providing access to all Webex SDK APIs. The `Call` object represents a meeting and offers APIs for actions such as joining, leaving, muting, and unmuting. The `Call` object is returned as a result of a successful `dial` API call.

## Selected section

## Share the Screen from the SDK Client

To start and stop screen sharing:

```kotlin
call.startSharing(CompletionHandler {
if (it.isSuccessful){
    // ...
}
})
call.stopSharing(CompletionHandler {
if (it.isSuccessful){
    // ...
}
})
```
