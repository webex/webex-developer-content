---
type: Excerpt
canonical_url: https://developer.webex.com/docs/byova-agent-handoff-summaries
lane: production
source_revision: cms-sha256:0a29b01347d016374d6f6b1d7603e98b80bf885f5f23a46d85b3bbe48d82eeef
publication_state: verified_published_snapshot
heading_hierarchy:
- Use the Python gateway sample
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/byova-agent-handoff-summaries). [Full Markdown](../../../../docs/byova-agent-handoff-summaries.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Give the receiving human agent context when your Bring Your Own Virtual Agent (BYOVA) integration escalates a call. Return a summary with the transfer event, assign it to an agent-viewable flow variable, and display it in the incoming-interaction popover and Interaction Control pane.

## Selected section

## Use the Python gateway sample

If you extend the [Python BYOVA gateway](https://github.com/webex/webex-byova-gateway-python), normalize your provider's escalation response into the shared connector format:

```json
{
  "message_type": "transfer",
  "handoff": {
    "summary": "Caller wants to change a delivery address. No changes were made. Verify the caller and update the address."
  }
}
```

The shared conversation processor maps this summary to the transfer event's metadata and `session_summary`. The WebSocket adapter serializes those fields into its JSON response.
