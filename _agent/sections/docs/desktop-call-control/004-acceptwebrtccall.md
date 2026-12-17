---
type: Excerpt
canonical_url: https://developer.webex.com/docs/desktop-call-control
lane: production
source_revision: cms-sha256:4d9b37c4c334594455c1ec44c43c38aad8ce03b8878361729266c17babf55520
publication_state: verified_published_snapshot
heading_hierarchy:
- Desktop Actions
- acceptWebRtcCall()
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/desktop-call-control). [Full Markdown](../../../../docs/desktop-call-control.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before You Begin](001-before-you-begin.md)

## Article introduction

Retrieve tasks and control interactions, WebRTC calls, and call recording from Desktop widgets.

## Parent context

## Desktop Actions

The `Desktop.actions` module retrieves data and performs actions for Desktop widgets.

## Selected section

### acceptWebRtcCall()

Accepts an incoming WebRTC call. This method allows agents to answer WebRTC-based voice calls routed through the contact center.

**Example**

```javascript
await Desktop.actions.acceptWebRtcCall();
// => Accept the incoming WebRTC call
```

Returns
 The response will be similar to the "AgentContactAssigned" event.
