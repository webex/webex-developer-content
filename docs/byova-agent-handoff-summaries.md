---
type: Guide
title: Bring Your Own Virtual Agent | Agent Handoff Summaries
display_title: Agent Handoff Summaries
canonical_url: https://developer.webex.com/docs/byova-agent-handoff-summaries
content_type: documentation
product_group:
- webex-contact-center
categories:
- mcp
- webex-contact-center
---

> Official Webex documentation: [View this page on Webex for Developers](https://developer.webex.com/docs/byova-agent-handoff-summaries)

Give the receiving human agent context when your Bring Your Own Virtual Agent (BYOVA) integration escalates a call. Return a summary with the transfer event, assign it to an agent-viewable flow variable, and display it in the incoming-interaction popover and Interaction Control pane.

## Before you begin

This guide covers both gRPC and WebSocket integrations. The response format differs by transport; the Flow Designer configuration is shared.

You need:

- A working BYOVA integration using [gRPC](https://developer.webex.com/docs/bring-your-own-virtual-agent-over-grpc) or [WebSocket](https://developer.webex.com/docs/bring-your-own-virtual-agent-over-websocket).
- Access to edit the associated flow in Flow Designer.
- An **Escalated** path from the Virtual Agent V2 activity to a human-agent queue.
- An agent account that can receive a test call.

The examples use a provider-generated summary. Your connector is responsible for obtaining that summary and mapping it into the BYOVA response.

## How handoff context reaches the agent

![The provider summarizes the call, the connector sends metadata.summary with TRANSFER_TO_AGENT over gRPC or WebSocket, and Flow Designer copies MetaData.summary to an agent-viewable String variable for Agent Desktop.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt6502a22b7465c7f7/6afb713832c30612eab1e8eb/agent-handoff-summary-flow-edited.png)

The handoff follows this path:

1. Your virtual-agent provider decides to escalate and supplies a summary.
2. Your connector returns `TRANSFER_TO_AGENT` with `metadata.summary`.
3. The Virtual Agent V2 activity exposes the transfer metadata through its `MetaData` output.
4. The flow copies `MetaData.summary` into an agent-viewable String variable.
5. Agent Desktop displays that variable on the configured surfaces.

Returning metadata does not automatically create or populate a Desktop variable. Configure the flow assignment and Desktop visibility as described below.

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

## Configure Flow Designer

Use these steps for either transport.

### 1. Create an agent-viewable variable

Open the flow's **Global flow properties > Variable definition > Configuration** and create:

| Setting | Value |
| --- | --- |
| Name | `BYOVAHandoffSummary` |
| Type | String |
| Default value | Empty |
| Desktop label | AI Handoff Summary |
| Agent viewable | Enabled |
| Agent editable | Disabled |

### 2. Assign the transfer metadata

On the Virtual Agent V2 activity's **Escalated** branch, add a **Set Variable** activity before the human-agent queue path.

Select `BYOVAHandoffSummary`, choose **Set value**, and enter:

```text
{{BYOVA_Virtual_Agent.MetaData.summary}}
```

Replace `BYOVA_Virtual_Agent` with your activity's actual name.

Use this expression for both gRPC and WebSocket. The WebSocket `payload` wrapper belongs to the transport message and is not part of the Flow Designer expression.

### 3. Preserve routing when the summary is absent

A missing summary must not prevent the caller from reaching a human agent.

Connect the assignment's success path to the normal queue path. If accessing a missing `summary` key produces an **Undefined Error**, connect that error path to the same queue path or guard the assignment with a condition.

Leave the variable empty when no summary is available.

### 4. Select the Desktop surfaces

Open **Variable definition > Desktop viewability & order**.

Add `BYOVAHandoffSummary` to:

- **Incoming popover**
- **Interaction control pane and monitoring control pane**

Choose its display order, validate the flow, and publish it.

This approach uses Desktop variable configuration and does not require a custom widget or Desktop JSON layout. See the [sample guide's configuration screenshots](https://github.com/webex/webex-byova-gateway-python/blob/c98273b039910103e01c25cb940a25051951ac17/docs/BYOVA_HANDOFF_CONTEXT.md#wxcc-flow-mapping).

## What the agent sees

These screenshots use synthetic handoff content in a nonproduction organization. The `[BYOVA-SUMMARY-PROBE]` marker identifies test content.

### Before answering

The incoming-interaction popover shows **AI Handoff Summary** with the other request details. The narrow popover may truncate a long value, so lead with the caller's request and the next action.

![Incoming Agent Desktop offer showing the AI Handoff Summary field with synthetic content; caller phone numbers are redacted.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt805774d53070e6a7/6afb4095bca05864e2711485/byova-handoff-summary-incoming-offer-redacted.png)

### After answering

The full summary appears in the Interaction Control pane beneath the call controls.

![Active Agent Desktop interaction showing the full synthetic AI Handoff Summary beneath the call controls; caller phone numbers are redacted.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt1dd7a1c429bf2ee6/6afb4051b3e8485c6fdf365c/byova-handoff-summary-active-interaction-redacted.png)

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

## Verify the handoff

Test each WxCC-facing transport you enable:

1. Generate a synthetic summary and trigger escalation.
2. Confirm the terminal response contains one `TRANSFER_TO_AGENT` event with `metadata.summary`.
3. Confirm the flow assigns that value to `BYOVAHandoffSummary`.
4. Check the incoming popover before the agent answers.
5. Check the Interaction Control pane after the agent answers.
6. Repeat without a summary and confirm the call still reaches the agent.

Lead the summary with the caller's request and the next action. Include completed or outstanding work, and exclude credentials, payment data, and unnecessary personal information.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Call transfers, but the summary is empty | Confirm `metadata.summary` is on the transfer event and the assignment uses the correct activity name. |
| Flow variable has a value, but Desktop does not show it | Confirm **Agent viewable** is enabled and the variable is selected for the intended Desktop surfaces. |
| Assignment fails when no summary is supplied | Guard the assignment or route its error path to the normal human-agent queue. |
| WebSocket response contains the summary, but the variable stays empty | Use `ActivityName.MetaData.summary` in Flow Designer; omit the JSON `payload` wrapper. |
| Summary is cut off in the incoming popover | Put the most useful context first and check the full value after answering. |
