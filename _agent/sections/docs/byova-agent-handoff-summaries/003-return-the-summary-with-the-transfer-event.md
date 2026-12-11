---
type: Excerpt
canonical_url: https://developer.webex.com/docs/byova-agent-handoff-summaries
lane: production
source_revision: cms-sha256:365e1aa0111a088e1d386e41e8858df9bed5cabd59812cc540414a5541e0fdee
publication_state: verified_published_snapshot
heading_hierarchy:
- Return the summary with the transfer event
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/byova-agent-handoff-summaries). [Full Markdown](../../../../docs/byova-agent-handoff-summaries.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Give the receiving human agent context when your Bring Your Own Virtual Agent (BYOVA) integration escalates a call. Return a summary with the transfer event, assign it to an agent-viewable flow variable, and display it in the incoming-interaction popover and Interaction Control pane.

## Selected section

## Return the summary with the transfer event

Include the summary in the metadata of the terminal `TRANSFER_TO_AGENT` event.

| Field | Purpose |
| --- | --- |
| `output_events[].metadata.summary` | Supplies the value used by the flow-variable mapping in this guide. |
| `session_summary.text` | Carries the summary in the dedicated BYOVA response field. It does not replace the flow-variable mapping. |

The examples include both fields. For WebSocket, both appear inside the envelope's `payload`.

### gRPC

Return a final `VoiceVAResponse` on the current `ProcessCallerInput` response stream.

The following protobuf text-format excerpt shows the handoff fields. Retain the input-handling configuration required by your integration.

```textproto
response_type: FINAL

session_summary {
  text: "Caller wants to change a delivery address. No changes were made. Verify the caller and update the address."
}

output_events {
  event_type: TRANSFER_TO_AGENT
  name: "transfer_requested"
  metadata {
    fields {
      key: "summary"
      value {
        string_value: "Caller wants to change a delivery address. No changes were made. Verify the caller and update the address."
      }
    }
  }
}
```

Finish sending the response, then complete the RPC normally. When streaming a transfer announcement, send its audio chunks before the terminal response. Follow the response-completion requirements in [BYOVA over gRPC](https://developer.webex.com/docs/bring-your-own-virtual-agent-over-grpc).

### WebSocket

Send a `VOICE_VA_RESPONSE` JSON text frame on the conversation's existing `/v1/va` connection:

```json
{
  "type": "VOICE_VA_RESPONSE",
  "seq": 27,
  "ts": "2026-11-16T15:00:00Z",
  "conversation_id": "example-call-123",
  "payload": {
    "response_type": "FINAL",
    "session_summary": {
      "text": "Caller wants to change a delivery address. No changes were made. Verify the caller and update the address."
    },
    "output_events": [
      {
        "event_type": "TRANSFER_TO_AGENT",
        "name": "transfer_requested",
        "metadata": {
          "summary": "Caller wants to change a delivery address. No changes were made. Verify the caller and update the address."
        }
      }
    ]
  }
}
```

Use the existing `conversation_id`, your next sender-owned sequence number, and the current timestamp. The values above are illustrative.

If you stream an announcement, send its audio `CHUNK` responses before the terminal `FINAL` containing the transfer event and summary. Flush that response before connection cleanup. The sample gateway then waits for WxCC to close the socket, with a bounded timeout.

A `FINAL` completes a logical reply; the `TRANSFER_TO_AGENT` event requests the handoff. See [BYOVA over WebSocket](https://developer.webex.com/docs/bring-your-own-virtual-agent-over-websocket) for the complete lifecycle.
