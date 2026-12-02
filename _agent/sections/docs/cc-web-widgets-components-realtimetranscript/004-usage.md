---
type: Excerpt
canonical_url: https://developer.webex.com/docs/cc-web-widgets-components-realtimetranscript
lane: production
source_revision: cms-sha256:3478756f884abbd71ce3ff5d659049da04a45c0a4eae92d4146b45f11e6173a1
publication_state: verified_published_snapshot
heading_hierarchy:
- Usage
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/cc-web-widgets-components-realtimetranscript). [Full Markdown](../../../../docs/cc-web-widgets-components-realtimetranscript.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

The `RealTimeTranscript` component renders the live voice transcript for the currently selected task.

## Selected section

## Usage

```js
<RealTimeTranscript />
```

With custom styling:

```js
<RealTimeTranscript className="agent-transcript-panel" />
```

With fallback transcript entries:

```js
<RealTimeTranscript
  liveTranscriptEntries={[
    {
      id: 'line-1',
      speaker: 'Customer',
      message: 'Hello, I need help with my order.',
      timestamp: Date.now(),
    },
  ]}
/>
```
