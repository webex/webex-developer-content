---
type: Excerpt
canonical_url: https://developer.webex.com/docs/byova-websocket-troubleshooting-validation
lane: production
source_revision: cms-sha256:32e58a99f41d094227a496e1ef8a6ffd555269a1eec1a36cf1999963ead91f3b
publication_state: verified_published_snapshot
heading_hierarchy:
- DTMF
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/byova-websocket-troubleshooting-validation). [Full Markdown](../../../../docs/byova-websocket-troubleshooting-validation.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Connection and authentication](002-connection-and-authentication.md)

## Article introduction

Use these checks to validate a partner BYoVA WebSocket connector and isolate connection, media, turn-taking, DTMF, and cleanup failures.

## Selected section

## DTMF

- Process `dtmf_input` as one ordered collection, not one request per key press.
- Confirm `input_mode` accepts DTMF and `input_handling_config.dtmf_config` sets the intended length, terminator, and inter-digit timeout.
- Check that collection ends on the configured terminator, maximum length, or inter-digit timeout.
- Use `START_OF_DTMF` as the Webex-to-partner DTMF event; do not treat it as a partner output event.
