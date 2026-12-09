---
type: Excerpt
canonical_url: https://developer.webex.com/docs/byova-agent-handoff-summaries
lane: production
source_revision: cms-sha256:7629ca390f453e7fc3483d6d66ce418ecb9da585600fbe8a47441a33a499b995
publication_state: verified_published_snapshot
heading_hierarchy:
- Troubleshooting
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/byova-agent-handoff-summaries). [Full Markdown](../../../../docs/byova-agent-handoff-summaries.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Give the receiving human agent context when your Bring Your Own Virtual Agent (BYOVA) integration escalates a call. Return a summary with the transfer event, assign it to an agent-viewable flow variable, and display it in the incoming-interaction popover and Interaction Control pane.

## Selected section

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Call transfers, but the summary is empty | Confirm `metadata.summary` is on the transfer event and the assignment uses the correct activity name. |
| Flow variable has a value, but Desktop does not show it | Confirm **Agent viewable** is enabled and the variable is selected for the intended Desktop surfaces. |
| Assignment fails when no summary is supplied | Guard the assignment or route its error path to the normal human-agent queue. |
| WebSocket response contains the summary, but the variable stays empty | Use `ActivityName.MetaData.summary` in Flow Designer; omit the JSON `payload` wrapper. |
| Summary is cut off in the incoming popover | Put the most useful context first and check the full value after answering. |
