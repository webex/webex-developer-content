---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/webex-contact-center-web-sdk-authentication
lane: production
source_revision: cms-sha256:8bbe7a5820d49ea2bb03c18eac601a1aef6832afa4c9b1a155923ec606c16400
publication_state: verified_published_snapshot
heading_hierarchy:
- Prerequisites
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/webex-contact-center-web-sdk-authentication). [Full Markdown](../../../../../docs/sdks/webex-contact-center-web-sdk-authentication.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This guide covers authentication; session registration and cleanup; agent station login and logout; automatic relogin; multi-login behavior; and agent state management in the Contact Center SDK.

---



> **Info**
>
> Note: For single-session apps, you can rely on method promises alone, subscribe to events mainly for multi-session support (for example, handling more than one active session).

<br>

## Selected section

## Prerequisites

- A Webex access token (via OAuth or an access token string).
- Initialize the SDK with your token using `Webex.init()` as mentioned in the [Quickstart Guide](https://developer.webex.com/docs/sdks/contact-center/quickstart-guide.md).

Optionally, you can control Contact Center plugin behavior via configuration flags:
- `allowMultiLogin` (default: true)
- `allowAutomatedRelogin` (opt-in)
