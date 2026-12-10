---
type: Excerpt
canonical_url: https://developer.webex.com/docs/byova-agent-handoff-summaries
lane: production
source_revision: cms-sha256:947af8b5da7acfc19c4d8160774178df179913d47dee3194f46fb26f5d3ae1b8
publication_state: verified_published_snapshot
heading_hierarchy:
- What the agent sees
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/byova-agent-handoff-summaries). [Full Markdown](../../../../docs/byova-agent-handoff-summaries.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Give the receiving human agent context when your Bring Your Own Virtual Agent (BYOVA) integration escalates a call. Return a summary with the transfer event, assign it to an agent-viewable flow variable, and display it in the incoming-interaction popover and Interaction Control pane.

## Selected section

## What the agent sees

These screenshots use synthetic handoff content in a nonproduction organization. The `[BYOVA-SUMMARY-PROBE]` marker identifies test content.

### Before answering

The incoming-interaction popover shows **AI Handoff Summary** with the other request details. The narrow popover may truncate a long value, so lead with the caller's request and the next action.

![Incoming Agent Desktop offer showing the AI Handoff Summary field with synthetic content; caller phone numbers are redacted.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt805774d53070e6a7/6afb4095bca05864e2711485/byova-handoff-summary-incoming-offer-redacted.png)

### After answering

The full summary appears in the Interaction Control pane beneath the call controls.

![Active Agent Desktop interaction showing the full synthetic AI Handoff Summary beneath the call controls; caller phone numbers are redacted.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt1dd7a1c429bf2ee6/6afb4051b3e8485c6fdf365c/byova-handoff-summary-active-interaction-redacted.png)
