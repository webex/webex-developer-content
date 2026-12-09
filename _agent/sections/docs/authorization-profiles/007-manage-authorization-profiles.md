---
type: Excerpt
canonical_url: https://developer.webex.com/docs/authorization-profiles
lane: production
source_revision: cms-sha256:a1fc8b69cac544c8da744f336b5ee5b9d2388bea170f21aeb4a3362ef941646b
publication_state: verified_published_snapshot
heading_hierarchy:
- Manage authorization profiles
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/authorization-profiles). [Full Markdown](../../../../docs/authorization-profiles.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [What authorization profiles do](001-what-authorization-profiles-do.md) [Before you begin](002-before-you-begin.md) [Authentication sources and methods](003-authentication-sources-and-methods.md) [Create an authorization profile](004-create-an-authorization-profile.md) [Use an authorization profile](006-use-an-authorization-profile.md)

## Article introduction

Create and manage authorization profiles in Control Hub so supported Webex experiences can connect to external services using reusable authentication settings.

## Selected section

## Manage authorization profiles

In **Security & Privacy > Authorization Profiles**, use search or filters to find a profile. The list shows its source, method, access status, and last update.

![Control Hub Authorization profiles list showing search, filters, and four example profiles.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/bltb4ec41c49f7d69a8/6b0e45725fb717e7a5cd4286/authorization-profiles-list-example.png)

**Allowed** means Webex permits use of the profile; it does not confirm that credentials are valid or that the provider permits a particular operation. **Blocked** means Webex stops issuing tokens through the profile. Integrations may still use a cached token until it expires from the cache.

Select a profile to view its source and sign-in settings. The following example uses sample values.

![Control Hub example authorization profile showing its source, resource domain, sign-in method, token URL, and tenant ID.](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt4e129af85a90cc00/6b0e45e465e13612892b729b/authorization-profile-details-example.png)

### Edit or rotate credentials

Open the profile and verify its settings. Deactivate it before editing, update the settings or credentials, and save. Reactivate the profile and test the dependent connection. A masked value is not a replacement credential.

### Deactivate or reactivate a profile

To deactivate a profile, turn off **Active**, review the warning, and select **Deactivate**. Webex stops issuing new tokens for the profile but retains its settings. Integrations may still use cached tokens.

When you reactivate the profile, Webex attempts to generate a token. Dependent integrations resume after successful token generation. Reactivation does not renew expired credentials or restore revoked provider permissions.

### Delete a profile

Deactivate the profile before selecting **Delete profile**. Deletion is permanent. An inactive profile can still be referenced by an integration, and Control Hub does not show where it is used. Coordinate with integration owners before deleting it.

Deactivation and deletion do not revoke credentials or permissions at the provider. Revoke access separately with the provider when needed, and account for cached tokens.
