---
type: Excerpt
canonical_url: https://developer.webex.com/docs/byova-agent-handoff-summaries
lane: production
source_revision: cms-sha256:947af8b5da7acfc19c4d8160774178df179913d47dee3194f46fb26f5d3ae1b8
publication_state: verified_published_snapshot
heading_hierarchy:
- Verify the handoff
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/byova-agent-handoff-summaries). [Full Markdown](../../../../docs/byova-agent-handoff-summaries.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Give the receiving human agent context when your Bring Your Own Virtual Agent (BYOVA) integration escalates a call. Return a summary with the transfer event, assign it to an agent-viewable flow variable, and display it in the incoming-interaction popover and Interaction Control pane.

## Selected section

## Verify the handoff

Test each WxCC-facing transport you enable:

1. Generate a synthetic summary and trigger escalation.
2. Confirm the terminal response contains one `TRANSFER_TO_AGENT` event with `metadata.summary`.
3. Confirm the flow assigns that value to `BYOVAHandoffSummary`.
4. Check the incoming popover before the agent answers.
5. Check the Interaction Control pane after the agent answers.
6. Repeat without a summary and confirm the call still reaches the agent.

Lead the summary with the caller's request and the next action. Include completed or outstanding work, and exclude credentials, payment data, and unnecessary personal information.
