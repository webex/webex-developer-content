---
type: Excerpt
canonical_url: https://developer.webex.com/docs/byova-agent-handoff-summaries
lane: production
source_revision: cms-sha256:a1fc8b69cac544c8da744f336b5ee5b9d2388bea170f21aeb4a3362ef941646b
publication_state: verified_published_snapshot
heading_hierarchy:
- Before you begin
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/byova-agent-handoff-summaries). [Full Markdown](../../../../docs/byova-agent-handoff-summaries.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

Give the receiving human agent context when your Bring Your Own Virtual Agent (BYOVA) integration escalates a call. Return a summary with the transfer event, assign it to an agent-viewable flow variable, and display it in the incoming-interaction popover and Interaction Control pane.

## Selected section

## Before you begin

This guide covers both gRPC and WebSocket integrations. The response format differs by transport; the Flow Designer configuration is shared.

You need:

- A working BYOVA integration using [gRPC](https://developer.webex.com/docs/bring-your-own-virtual-agent-over-grpc) or [WebSocket](https://developer.webex.com/docs/bring-your-own-virtual-agent-over-websocket).
- Access to edit the associated flow in Flow Designer.
- An **Escalated** path from the Virtual Agent V2 activity to a human-agent queue.
- An agent account that can receive a test call.

The examples use a provider-generated summary. Your connector is responsible for obtaining that summary and mapping it into the BYOVA response.
