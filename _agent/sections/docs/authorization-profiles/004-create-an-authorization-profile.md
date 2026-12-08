---
type: Excerpt
canonical_url: https://developer.webex.com/docs/authorization-profiles
lane: production
source_revision: cms-sha256:960e44367e034a8042cf5d16719c12478405f26c1e8d6b7401b20ec338ab7d96
publication_state: verified_published_snapshot
heading_hierarchy:
- Create an authorization profile
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/authorization-profiles). [Full Markdown](../../../../docs/authorization-profiles.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [What authorization profiles do](001-what-authorization-profiles-do.md) [Before you begin](002-before-you-begin.md) [Authentication sources and methods](003-authentication-sources-and-methods.md) [Use an authorization profile](006-use-an-authorization-profile.md) [Manage authorization profiles](007-manage-authorization-profiles.md)

## Article introduction

Create and manage authorization profiles in Control Hub so supported Webex experiences can connect to external services using reusable authentication settings.

## Selected section

## Create an authorization profile

1. In Control Hub, select your organization and go to **Security & Privacy > Authorization Profiles**.
2. Select **Create authorization profile**.
3. Under **Profile**, enter a descriptive name and description. Under **Source**, select the authentication source.
4. Enter the **Resource domain URL**. For SharePoint, use your organization's SharePoint domain. The resource domain limits where the consuming experience can use the token and is separate from the token endpoint.
5. Select **Next** and complete **Configure sign-in** using the applicable method below.

Control Hub validates the configuration when you save. If validation fails, correct the settings and try again.

### Client credentials with a client secret

1. Under **Sign in method**, select **Client credentials – client secret**.
2. Enter the provider's **Token URL**, then enter the **Client ID** and **Client secret** under **Credentials & Permissions**.
3. Enter **Scope** if applicable. The field is optional for SharePoint.
4. Review the settings and select **Save**.

### Client credentials with a certificate

1. Under **Sign in method**, select **Client credentials – certificate** and enter the provider's **Token URL**.
2. Under **Credentials & Permissions**, enter the **Client ID**, public certificate, and matching private key. Supply the certificate and key in PEM format and register the certificate with the provider.
3. Enter **Scope** if applicable, review the settings, and select **Save**.

### Custom OAuth 2.0 authorization code

Select **Authorization code** for a **Custom** source. Authorization profiles do not support Proof Key for Code Exchange (PKCE); use this option only when the provider supports an authorization-code configuration without PKCE.

1. Enter the provider's **Authorization URL**, **Token URL**, **Client ID**, and **Client secret**.
2. Register the Webex-provided **Redirect URI** with the provider.
3. Enter **Scope** if the provider requires it.
4. Select **Save**, then sign in and grant access when prompted.

Webex refreshes tokens when the provider supports it. If a refresh token expires or is revoked, the integration can receive an unauthorized error.

### Optional custom settings

A **Custom** source supports up to five static headers and five query parameters to send to the token endpoint. Use **Add header** or **Add query parameter** to add only the values the provider requires. Do not put secrets in these fields.
