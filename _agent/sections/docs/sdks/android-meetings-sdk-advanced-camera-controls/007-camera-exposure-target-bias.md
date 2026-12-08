---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/android-meetings-sdk-advanced-camera-controls
lane: production
source_revision: cms-sha256:960e44367e034a8042cf5d16719c12478405f26c1e8d6b7401b20ec338ab7d96
publication_state: verified_published_snapshot
heading_hierarchy:
- Camera Exposure Target Bias
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/android-meetings-sdk-advanced-camera-controls). [Full Markdown](../../../../../docs/sdks/android-meetings-sdk-advanced-camera-controls.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

The Android Meetings SDK provides methods that let you have enhanced control over the device's system camera. Users can adjust exposure values, set the zoom factor, manage the camera torch, and more.

---



> **Info**
>
> Available starting from SDK version 3.3.0 and later.

## Selected section

## Camera Exposure Target Bias

Get the minimum, maximum, and current values of the camera's target bias. Default is 0 until set:

```kotlin
getCameraExposureTargetBias(): CameraExposureTargetBias
```
