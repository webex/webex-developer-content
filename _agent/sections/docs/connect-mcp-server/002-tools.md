---
type: Excerpt
canonical_url: https://developer.webex.com/docs/connect-mcp-server
lane: production
source_revision: cms-sha256:892a7fcf3e25275835b97e120dc734ef7e36cdd978057b789ee53004509ebabb
publication_state: verified_published_snapshot
heading_hierarchy:
- Tools
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/connect-mcp-server). [Full Markdown](../../../../docs/connect-mcp-server.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Authentication](004-authentication.md) [Scopes](005-scopes.md)

## Selected section

## Tools

| Tool | Description                                                                                                                                                                                                                                                                 |
|------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `webex-sender-ids` | Returns messaging assets available for messaging. Results can be filtered by channel to select an appropriate sender before sending a message.                                                                                                                              |
| `webex-sms-message` | Sends a non-templated SMS using an approved sender ID. The recipient must be in E.164 format, and the message body must not exceed 1,024 characters. Use `contentType` `text` for GSM 03.38 characters and `unicode` when the message contains characters outside GSM 03.38. |
| `webex-email-message` | Sends a non-templated plain-text or HTML email using an approved email sender. Supports attachments. Existing email content and message-size limits continue to apply.                                                                                                     |
| `webex-whatsapp-message` | Sends a WhatsApp message using an approved WhatsApp messaging asset. Supports template-based messages using approved message templates.                                                                                                                                     |
| `webex-message-templates` | Discovers message templates. For WhatsApp messaging, use it to find an approved template before sending a template-based message.                                                                                                                                           |
| `webex-rcs-capabilities` | Retrieves the RCS capabilities available for a recipient to determine whether RCS messaging and supported RCS features are available before sending a message.                                                                                                              |
| `webex-rcs-message` | Sends an RCS message using an approved RCS messaging asset.                                                                                                                                                                                                       |
