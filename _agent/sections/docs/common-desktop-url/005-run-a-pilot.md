---
type: Excerpt
canonical_url: https://developer.webex.com/docs/common-desktop-url
lane: production
source_revision: cms-sha256:56fbc4284a7ccfbe43fdc9d1296bdb41e3873643ac4cb783d29f98b67bdf31b3
publication_state: verified_published_snapshot
heading_hierarchy:
- Run a pilot
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/common-desktop-url). [Full Markdown](../../../../docs/common-desktop-url.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](001-before-you-begin.md)

## Article introduction

Move Webex Contact Center agents and supervisors from a regional Desktop URL to the common URL, [https://wxcc.cisco.com](https://wxcc.cisco.com). After sign-in, Desktop connects each user to their organization's region.

## Selected section

## Run a pilot

Move a small group of agents and supervisors to the common URL using their normal:

- Desktop layouts
- Custom widgets
- CRM integrations
- Authentication workflows
- Browser and network configurations
- PWA installations, if applicable

Run the pilot during normal work for several days. Validate:

- Users can sign in and are connected to the correct organization and region.
- Standard agent and supervisor workflows operate normally.
- Every page in the Desktop layout loads correctly.
- Custom widgets display data and complete their workflows.
- Desktop loads and operates correctly inside each configured CRM.
- The new PWA opens the common URL.

Use the browser developer tools to check the Console and Network tabs. Errors such as `Refused to frame`, `Refused to connect`, `Blocked by CORS policy`, or redirect URI errors usually identify the widget, server, or identity-provider configuration that must be updated.
