---
type: Excerpt
canonical_url: https://developer.webex.com/docs/authorization-profiles
lane: production
source_revision: cms-sha256:0a29b01347d016374d6f6b1d7603e98b80bf885f5f23a46d85b3bbe48d82eeef
publication_state: verified_published_snapshot
heading_hierarchy:
- Before you begin
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/authorization-profiles). [Full Markdown](../../../../docs/authorization-profiles.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [What authorization profiles do](001-what-authorization-profiles-do.md) [Authentication sources and methods](003-authentication-sources-and-methods.md) [Create an authorization profile](004-create-an-authorization-profile.md) [Use an authorization profile](006-use-an-authorization-profile.md) [Manage authorization profiles](007-manage-authorization-profiles.md)

## Article introduction

Create and manage authorization profiles in Control Hub so supported Webex experiences can connect to external services using reusable authentication settings.

## Selected section

## Before you begin

- Only Control Hub administrators can create and manage authorization profiles. Sign in to the organization that will use the profile. A Contact Center administrator role is not required.
- Identify the external service, target API, resource domain, and Webex experience that will use the profile.
- Obtain the required endpoints, application ID, and credentials from the service administrator. Confirm that the provider-side permissions and any required consent are in place.
- Keep credentials out of screenshots, support requests, and shared documents. Coordinate changes with owners of integrations that depend on the profile.
