---
type: Excerpt
canonical_url: https://developer.webex.com/docs/common-desktop-url
lane: production
source_revision: cms-sha256:9d08ccbdef70deb2910c5a198ee7ae3cf6a9ef1e182d68abe86c33af1456111e
publication_state: verified_published_snapshot
heading_hierarchy:
- Complete the migration
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/common-desktop-url). [Full Markdown](../../../../docs/common-desktop-url.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Move Webex Contact Center agents and supervisors from a regional Desktop URL to the common URL, [https://wxcc.cisco.com](https://wxcc.cisco.com). After sign-in, Desktop connects each user to their organization's region.

## Selected section

## Complete the migration

After the pilot succeeds:

- Move all agents and supervisors to `https://wxcc.cisco.com`.
- Recreate or redeploy PWA applications from the common URL.
- Update bookmarks, shortcuts, kiosk browsers, internal help pages, and training material.
- Remove old PWA applications and regional URL shortcuts.
- Confirm that CRM connectors use the common URL.
- Confirm that custom widgets and third-party applications trust the common URL.
- Remove support for regional URLs from customer-owned integrations only after all users have migrated.
