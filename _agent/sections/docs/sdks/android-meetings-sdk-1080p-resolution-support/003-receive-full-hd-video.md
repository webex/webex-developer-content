---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/android-meetings-sdk-1080p-resolution-support
lane: production
source_revision: cms-sha256:46efec2a583b9c707ed2e44b806b6e867aefec742a17833d968f4ce174e858a6
publication_state: verified_published_snapshot
heading_hierarchy:
- Receive Full HD Video
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/android-meetings-sdk-1080p-resolution-support). [Full Markdown](../../../../../docs/sdks/android-meetings-sdk-1080p-resolution-support.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

Enabling 1080p video resolution (Full HD) is possible for 1-1 calls, space meetings, and Webex meetings by setting the preferred maximum video bandwidth to 1080p.

---



> **Info**
>
> Supported by version 3.5.0 and later of the Android SDK.

## Selected section

## Receive Full HD Video

To enable the reception of full HD video:

```kotlin
webex.phone.setVideoMaxRxBandwidth(Phone.DefaultBandwidth.MAX_BANDWIDTH_1080P.getValue())
```
