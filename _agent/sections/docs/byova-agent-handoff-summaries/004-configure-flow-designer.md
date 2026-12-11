---
type: Excerpt
canonical_url: https://developer.webex.com/docs/byova-agent-handoff-summaries
lane: production
source_revision: cms-sha256:365e1aa0111a088e1d386e41e8858df9bed5cabd59812cc540414a5541e0fdee
publication_state: verified_published_snapshot
heading_hierarchy:
- Configure Flow Designer
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/byova-agent-handoff-summaries). [Full Markdown](../../../../docs/byova-agent-handoff-summaries.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Give the receiving human agent context when your Bring Your Own Virtual Agent (BYOVA) integration escalates a call. Return a summary with the transfer event, assign it to an agent-viewable flow variable, and display it in the incoming-interaction popover and Interaction Control pane.

## Selected section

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
