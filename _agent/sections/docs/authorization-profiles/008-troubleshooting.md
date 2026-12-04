---
type: Excerpt
canonical_url: https://developer.webex.com/docs/authorization-profiles
lane: production
source_revision: cms-sha256:32e58a99f41d094227a496e1ef8a6ffd555269a1eec1a36cf1999963ead91f3b
publication_state: verified_published_snapshot
heading_hierarchy:
- Troubleshooting
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/authorization-profiles). [Full Markdown](../../../../docs/authorization-profiles.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [What authorization profiles do](001-what-authorization-profiles-do.md) [Before you begin](002-before-you-begin.md) [Authentication sources and methods](003-authentication-sources-and-methods.md) [Create an authorization profile](004-create-an-authorization-profile.md) [Use an authorization profile](006-use-an-authorization-profile.md) [Manage authorization profiles](007-manage-authorization-profiles.md)

## Article introduction

Create and manage authorization profiles in Control Hub so supported Webex experiences can connect to external services using reusable authentication settings.

## Selected section

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Authorization Profiles is unavailable | Confirm that you're in the correct Control Hub organization and have administrator access. |
| A profile is missing from an integration | Check its organization and access status, and confirm that the integration supports its source and method. |
| Authentication or resource access fails | Verify the resource domain, token endpoint, credentials, API scope, permissions, and provider consent. For certificates, check provider registration and that the private key matches. |
| An authorization-code connection stops working | Check whether the provider revoked authorization or the refresh token expired or was revoked. Follow the provider's process to authorize again. |
| Delete is unavailable | Deactivate the profile first. If it's already inactive, verify your management permissions. |
