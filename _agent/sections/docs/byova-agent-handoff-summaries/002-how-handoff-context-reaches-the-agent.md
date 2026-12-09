---
type: Excerpt
canonical_url: https://developer.webex.com/docs/byova-agent-handoff-summaries
lane: production
source_revision: cms-sha256:46efec2a583b9c707ed2e44b806b6e867aefec742a17833d968f4ce174e858a6
publication_state: verified_published_snapshot
heading_hierarchy:
- How handoff context reaches the agent
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/byova-agent-handoff-summaries). [Full Markdown](../../../../docs/byova-agent-handoff-summaries.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Give the receiving human agent context when your Bring Your Own Virtual Agent (BYOVA) integration escalates a call. Return a summary with the transfer event, assign it to an agent-viewable flow variable, and display it in the incoming-interaction popover and Interaction Control pane.

## Selected section

## How handoff context reaches the agent

![The provider summarizes the call, the connector sends metadata.summary with TRANSFER_TO_AGENT over gRPC or WebSocket, and Flow Designer copies MetaData.summary to an agent-viewable String variable for Agent Desktop.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt6502a22b7465c7f7/6afb713832c30612eab1e8eb/agent-handoff-summary-flow-edited.png)

The handoff follows this path:

1. Your virtual-agent provider decides to escalate and supplies a summary.
2. Your connector returns `TRANSFER_TO_AGENT` with `metadata.summary`.
3. The Virtual Agent V2 activity exposes the transfer metadata through its `MetaData` output.
4. The flow copies `MetaData.summary` into an agent-viewable String variable.
5. Agent Desktop displays that variable on the configured surfaces.

Returning metadata does not automatically create or populate a Desktop variable. Configure the flow assignment and Desktop visibility as described below.
