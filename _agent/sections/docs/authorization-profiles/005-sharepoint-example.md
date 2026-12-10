---
type: Excerpt
canonical_url: https://developer.webex.com/docs/authorization-profiles
lane: production
source_revision: cms-sha256:0a29b01347d016374d6f6b1d7603e98b80bf885f5f23a46d85b3bbe48d82eeef
publication_state: verified_published_snapshot
heading_hierarchy:
- SharePoint example
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/authorization-profiles). [Full Markdown](../../../../docs/authorization-profiles.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [What authorization profiles do](001-what-authorization-profiles-do.md) [Before you begin](002-before-you-begin.md) [Authentication sources and methods](003-authentication-sources-and-methods.md) [Create an authorization profile](004-create-an-authorization-profile.md) [Use an authorization profile](006-use-an-authorization-profile.md) [Manage authorization profiles](007-manage-authorization-profiles.md)

## Article introduction

Create and manage authorization profiles in Control Hub so supported Webex experiences can connect to external services using reusable authentication settings.

## Selected section

## SharePoint example

| Setting | Example |
| --- | --- |
| Resource domain URL | `https://contoso.sharepoint.com` |
| Token URL | `https://login.microsoftonline.com/{tenant-id}/oauth2/v2.0/token` |
| Scope | Optional in Control Hub. Use the scope appropriate to the target API, if needed. |

Replace `contoso` and `{tenant-id}` with your own values. Configure the required application permissions and obtain Microsoft administrator consent if required. Do not substitute a Microsoft Graph scope for a SharePoint REST target. See [Microsoft's client credentials guidance](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow).
