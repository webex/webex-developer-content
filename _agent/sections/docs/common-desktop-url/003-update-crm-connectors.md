---
type: Excerpt
canonical_url: https://developer.webex.com/docs/common-desktop-url
lane: production
source_revision: cms-sha256:c876a70df187fef2a4aeef9d9d97f532e017da84fc01af1e43e5b2ffc312d5d8
publication_state: verified_published_snapshot
heading_hierarchy:
- Update CRM connectors
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/common-desktop-url). [Full Markdown](../../../../docs/common-desktop-url.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Move Webex Contact Center agents and supervisors from a regional Desktop URL to the common URL, [https://wxcc.cisco.com](https://wxcc.cisco.com). After sign-in, Desktop connects each user to their organization's region.

## Selected section

## Update CRM connectors

Replace the regional Desktop URL with `https://wxcc.cisco.com` in the relevant CRM setting:

| CRM | Setting to update |
| --- | --- |
| Salesforce (Version 1—Legacy) | **CTI Adapter URL** in the call center definition |
| ServiceNow (Version 1—Legacy) | `agentdesktop_url` system property |
| Microsoft Dynamics 365 (Version 1—Legacy) | **Channel URL**. When using Channel Integration Framework v2, update `WxCCDesktopUrl` in **Custom Parameters** instead. |
| Zendesk | **Desktop URL** in the Webex Contact Center application settings |
| Freshdesk | **Webex Contact Center platform URL** in the application settings |

Test that Desktop loads inside the CRM and that sign-in, call controls, screen pops, and other integrated workflows operate normally.
