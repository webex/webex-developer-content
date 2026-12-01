---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/android-meetings-sdk-common-apis
lane: production
source_revision: cms-sha256:ee923e0d8ea874af64af86d1c0a8e8f916dce92ca04ae7efb1c0e76250b18591
publication_state: verified_published_snapshot
heading_hierarchy:
- Enable/Disable and Configure Noise Reduction
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/android-meetings-sdk-common-apis). [Full Markdown](../../../../../docs/sdks/android-meetings-sdk-common-apis.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article provides an overview of the common APIs used to implement Webex functionality in your Android application.

---

It covers essential configurations such as setting video frame rates, toggling camera usage, enabling background video streaming, setting screen sharing frame rates, and configuring noise reduction. These APIs help you optimize the performance and quality of your Webex integration.

## Selected section

## Enable/Disable and Configure Noise Reduction

Enable or disable background noise removal:

```kotlin
webex.phone.enableAudioBNR(enable: Boolean)
```

Configure background noise removal mode:

```kotlin
webex.phone.setAudioBNRMode(mode: Phone.AudioBRNMode)
```
