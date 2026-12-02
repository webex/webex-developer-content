---
type: Guide
title: Authorization Profiles | Overview
display_title: Overview
canonical_url: https://developer.webex.com/docs/authorization-profiles
content_type: documentation
product_group:
- webex-suite
categories:
- mcp
---

> Official Webex documentation: [View this page on Webex for Developers](https://developer.webex.com/docs/authorization-profiles)

Create and manage authorization profiles in Control Hub so supported Webex experiences can connect to external services using reusable authentication settings.

## What authorization profiles do

An authorization profile stores the authentication settings for an external service. Select a profile when configuring a supported AI agent, prebuilt action, or MCP integration.

Creating a profile does not create an integration or grant access in the external service. The provider still controls which resources and operations the application can access.
Planned use cases across Webex Contact Center and Webex Suite include Webex Calling experiences such as AI Receptionist, as well as Meetings, Messaging, and the Workspaces MCP Server.

## Before you begin

- Only Control Hub administrators can create and manage authorization profiles. Sign in to the organization that will use the profile. A Contact Center administrator role is not required.
- Identify the external service, target API, resource domain, and Webex experience that will use the profile.
- Obtain the required endpoints, application ID, and credentials from the service administrator. Confirm that the provider-side permissions and any required consent are in place.
- Keep credentials out of screenshots, support requests, and shared documents. Coordinate changes with owners of integrations that depend on the profile.

## Authentication sources and methods

Choose **SharePoint** for the preconfigured SharePoint Online source, or **Custom** for an external service that supplies its own OAuth 2.0 settings.

| OAuth 2.0 option | Sources | How it works |
| --- | --- | --- |
| Client credentials with a client secret | SharePoint, Custom | The application authenticates using its client ID and secret. No user signs in. |
| Client credentials with a certificate | SharePoint, Custom | The application authenticates using its client ID and a certificate-backed credential. No user signs in. |
| Authorization code | Custom | An authorized user signs in and grants access through the provider. |

The first two options use the same client credentials grant. Available methods and required settings depend on the provider and the Webex experience.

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

## SharePoint example

| Setting | Example |
| --- | --- |
| Resource domain URL | `https://contoso.sharepoint.com` |
| Token URL | `https://login.microsoftonline.com/{tenant-id}/oauth2/v2.0/token` |
| Scope | Optional in Control Hub. Use the scope appropriate to the target API, if needed. |

Replace `contoso` and `{tenant-id}` with your own values. Configure the required application permissions and obtain Microsoft administrator consent if required. Do not substitute a Microsoft Graph scope for a SharePoint REST target. See [Microsoft's client credentials guidance](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow).

## Use an authorization profile

Create the profile before configuring the integration. Select it from the supported AI agent, prebuilt action, or MCP configuration and complete any service-specific steps. For example, authorizing a SharePoint knowledge source is separate from choosing sites and content. A successful token request does not guarantee access to a particular resource.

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

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Authorization Profiles is unavailable | Confirm that you're in the correct Control Hub organization and have administrator access. |
| A profile is missing from an integration | Check its organization and access status, and confirm that the integration supports its source and method. |
| Authentication or resource access fails | Verify the resource domain, token endpoint, credentials, API scope, permissions, and provider consent. For certificates, check provider registration and that the private key matches. |
| An authorization-code connection stops working | Check whether the provider revoked authorization or the refresh token expired or was revoked. Follow the provider's process to authorize again. |
| Delete is unavailable | Deactivate the profile first. If it's already inactive, verify your management permissions. |
