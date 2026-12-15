---
type: Excerpt
canonical_url: https://developer.webex.com/docs/common-desktop-url
lane: production
source_revision: cms-sha256:2dbd91001f5dbfb0ecb87b6e1312f7b3380ab8b2398dcb475e3944043d16721f
publication_state: verified_published_snapshot
heading_hierarchy:
- Recreate installed Desktop applications
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/common-desktop-url). [Full Markdown](../../../../docs/common-desktop-url.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Move Webex Contact Center agents and supervisors from a regional Desktop URL to the common URL, [https://wxcc.cisco.com](https://wxcc.cisco.com). After sign-in, Desktop connects each user to their organization's region.

## Selected section

## Recreate installed Desktop applications

A PWA installed from `https://wxcc.cisco.com` is a separate application from a PWA installed using a regional URL.

Each user of an installed Desktop PWA should:

1. Open and sign in to [https://wxcc.cisco.com](https://wxcc.cisco.com).
2. Install Desktop again as a PWA from the browser.
3. Confirm that the new application opens and works correctly.
4. Remove the PWA created from the regional URL.
5. Replace pinned taskbar, Dock, Start menu, or desktop shortcuts.

For centrally managed PWA installations, administrators must update the deployment policy to use the common URL. Remove the old application after validating the new deployment.
