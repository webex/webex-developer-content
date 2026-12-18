---
type: Excerpt
canonical_url: https://developer.webex.com/docs/common-desktop-url
lane: production
source_revision: cms-sha256:c876a70df187fef2a4aeef9d9d97f532e017da84fc01af1e43e5b2ffc312d5d8
publication_state: verified_published_snapshot
heading_hierarchy:
- Before you begin
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/common-desktop-url). [Full Markdown](../../../../docs/common-desktop-url.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

Move Webex Contact Center agents and supervisors from a regional Desktop URL to the common URL, [https://wxcc.cisco.com](https://wxcc.cisco.com). After sign-in, Desktop connects each user to their organization's region.

## Selected section

## Before you begin

Complete these preparations before moving users:

- Allow `https://wxcc.cisco.com` through firewalls and web proxies.
- Review custom widgets and integrations for references to regional Desktop URLs.
- Update CRM connector configurations.
- Prepare to recreate Desktop Progressive Web Apps (PWAs).
- Identify bookmarks, shortcuts, kiosk configurations, internal documentation, and training material that use a regional URL.
- Select a small group of agents and supervisors for pilot testing.



> **Info**
>
> During the transition, keep both the regional URLs and `https://wxcc.cisco.com` allowed where integrations must support users on both URLs.
