---
type: Excerpt
canonical_url: https://developer.webex.com/docs/authorization-profiles
lane: production
source_revision: cms-sha256:eb880c53dddf872b6679ce08642aa5a563fd86666e4cc37bb608df888e187866
publication_state: verified_published_snapshot
heading_hierarchy:
- Authentication sources and methods
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/authorization-profiles). [Full Markdown](../../../../docs/authorization-profiles.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [What authorization profiles do](001-what-authorization-profiles-do.md) [Before you begin](002-before-you-begin.md) [Create an authorization profile](004-create-an-authorization-profile.md) [Use an authorization profile](006-use-an-authorization-profile.md) [Manage authorization profiles](007-manage-authorization-profiles.md)

## Article introduction

Create and manage authorization profiles in Control Hub so supported Webex experiences can connect to external services using reusable authentication settings.

## Selected section

## Authentication sources and methods

Choose **SharePoint** for the preconfigured SharePoint Online source, or **Custom** for an external service that supplies its own OAuth 2.0 settings.

| OAuth 2.0 option | Sources | How it works |
| --- | --- | --- |
| Client credentials with a client secret | SharePoint, Custom | The application authenticates using its client ID and secret. No user signs in. |
| Client credentials with a certificate | SharePoint, Custom | The application authenticates using its client ID and a certificate-backed credential. No user signs in. |
| Authorization code | Custom | An authorized user signs in and grants access through the provider. |

The first two options use the same client credentials grant. Available methods and required settings depend on the provider and the Webex experience.
