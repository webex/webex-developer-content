---
type: Excerpt
canonical_url: https://developer.webex.com/docs/byova-websocket-troubleshooting-validation
lane: production
source_revision: cms-sha256:32e58a99f41d094227a496e1ef8a6ffd555269a1eec1a36cf1999963ead91f3b
publication_state: verified_published_snapshot
heading_hierarchy:
- Connection and authentication
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/byova-websocket-troubleshooting-validation). [Full Markdown](../../../../docs/byova-websocket-troubleshooting-validation.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

Use these checks to validate a partner BYoVA WebSocket connector and isolate connection, media, turn-taking, DTMF, and cleanup failures.

## Selected section

## Connection and authentication

| Symptom | Checks |
| --- | --- |
| WebSocket handshake is rejected | Confirm the endpoint is reachable over `wss://`, the certificate is valid for its hostname, and the bearer token is present and accepted. |
| The first message is rejected | Confirm `SESSION_START` is the first application input and that the request uses the expected JSON envelope. |
| Messages are associated with the wrong call | Keep one connection per `conversation_id` and return the same conversation ID in partner responses and errors. |
| Heartbeat fails | Respond promptly to `PING` with `PONG` using the same sequence number. |
