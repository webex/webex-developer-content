---
type: Excerpt
canonical_url: https://developer.webex.com/docs/become-a-byova-provider
lane: production
source_revision: cms-sha256:a1fc8b69cac544c8da744f336b5ee5b9d2388bea170f21aeb4a3362ef941646b
publication_state: verified_published_snapshot
heading_hierarchy:
- Build your provider onboarding service
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/become-a-byova-provider). [Full Markdown](../../../../docs/become-a-byova-provider.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](002-before-you-begin.md)

## Article introduction

Build and operate a Webex App Hub Service App that securely connects your virtual agent gateway to each customer's Webex Contact Center organization.

## Selected section

## Build your provider onboarding service

Your onboarding service turns an authorization into a customer-specific BYODS
connection. It must keep each organization isolated, even if multiple
customers use the same multi-tenant gateway hostname.

If you subscribe to Service App authorization events, Webex sends a
`serviceApp` `authorized` webhook when a customer Full Admin authorizes your
Service App. Before acting on it, verify the signature over the unmodified raw
request body, require the expected resource and event, and confirm that
`data.id` equals the expected Service App ID. Use `data.authorizerOrgId` as the
customer organization ID. The top-level `orgId` identifies the organization
that owns the webhook. The event does not provide the organization token pair.

If you onboard without webhooks, ask the customer's Full Admin to authorize
your Service App and share the
[organization ID from Control Hub](https://help.webex.com/en-us/article/k5pal8).
If they share a raw UUID, base64url-encode
`ciscospark://us/ORGANIZATION/<organizationId>` and remove trailing `=` padding.
Use an already encoded Webex organization ID as provided.

In the Developer Portal, open your Service App's details page and search
**Org Authorizations** by the encoded Webex organization ID. Confirm that
the organization appears in the results before requesting its tokens.

Retrieve the Service App access and refresh tokens for that customer through
the supported [application-token
flow](https://developer.webex.com/docs/contact-center-service-apps). Call the token endpoint with the OAuth
Integration's `spark:applications_token` bearer token, the Service App client
credentials, and the customer's encoded Webex organization ID as `targetOrgId`.
Store the resulting token pair encrypted and scoped to that organization only.
Do not ask the customer to provide Webex credentials, and never expose your
Service App client secret in a customer setup guide or browser application.

If your onboarding needs a human-readable organization identity, use that
customer's Service App access token to call [Get Organization
Details](https://developer.webex.com/docs/api/v1/organizations/get-organization-details) with the same
Webex organization ID. This requires the Service App to have been authorized
with `spark-admin:organizations_read`. Store only the returned basic identity,
such as `displayName`, that your onboarding needs. The authorization webhook
does not include an organization name, support contact, or other customer
profile details.

If your service requires account linking, have the customer or your onboarding
team confirm which account in your service matches the customer's Webex
organization. After the customer authorizes your Service App and any required
match is confirmed, use the Data Sources API to create or reconcile one [data
source](https://developer.webex.com/create/docs/bring-your-own-datasource) for that organization. Complete
registration before the customer configures the Virtual Agent feature in
Control Hub.

Record the datasource ID, organization ID, gateway route, credential expiry,
and provisioning status. The customer uses the datasource ID when configuring
the Virtual Agent feature.
