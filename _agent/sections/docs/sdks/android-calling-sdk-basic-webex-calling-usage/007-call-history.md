---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/android-calling-sdk-basic-webex-calling-usage
lane: production
source_revision: cms-sha256:947af8b5da7acfc19c4d8160774178df179913d47dee3194f46fb26f5d3ae1b8
publication_state: verified_published_snapshot
heading_hierarchy:
- Call history
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/android-calling-sdk-basic-webex-calling-usage). [Full Markdown](../../../../../docs/sdks/android-calling-sdk-basic-webex-calling-usage.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article outlines the fundamental steps for integrating call functionality using the Webex Android SDK.

## Selected section

## Call history

The SDK provides call history functionality to retrieve, manage, and monitor call records from One-to-One direct calls.

1. Get call history records
    ```kotlin
    // Returns a collection of CallHistoryRecord objects containing
    val callHistoryItems = webex.phone.getCallHistory()
    ```

2. Remove call history records
   ```kotlin
   // Removes specific call history records using their unique identifiers
   // Use the record IDs obtained from getCallHistory() or event callbacks
   webex.phone.removeCallHistoryRecords(recordIds: List<String>)
   ```
3. Register for call history events
   ```kotlin
    webex.phone.setOnCallHistoryEventListener { result ->
        if (result.isSuccessful) {
            val event =  result.data
            when (event) {
                is CallHistoryEvent.SyncCompleted -> { /* Call history synchronization completed */ }
                is CallHistoryEvent.Removed -> { /* Call history records removed successfully. use event.data */ }
                is CallHistoryEvent.RemoveFailed -> { /* Call history record removal failed */ }
            }
        }
    } 
   ```
