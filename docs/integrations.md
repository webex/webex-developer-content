---
type: Guide
title: Integrations & Authorization
display_title: Integrations
canonical_url: https://developer.webex.com/docs/integrations
content_type: documentation
product_group:
- webex-suite
- webex-contact-center
categories:
- admin
- calling
- create
- meeting
- messaging
- webex-contact-center
---

> Official Webex documentation: [View this page on Webex for Developers](https://developer.webex.com/docs/integrations)

Create a Webex integration when your application needs a user to authorize access to Webex APIs on their behalf.

[Create an Integration](<https://developer.webex.com/my-apps/new/integration>)

## When to use an integration

An integration is an OAuth 2.0 client registered with Webex. It receives a temporary access token after a Webex user signs in and approves the requested scopes. Use an integration for applications that act on behalf of a user and can send that user through an interactive authorization flow.

You don't need to register an integration to explore the APIs with your own [personal access token](https://developer.webex.com/docs/getting-your-personal-access-token).

For unattended, organization-wide automation that should not depend on a user's lifecycle, use a Service App. Webex Contact Center developers should see [Contact Center Service Apps](https://developer.webex.com/webex-contact-center/docs/contact-center-service-apps).



## Create an integration

1. Sign in and open [My Webex Apps](https://developer.webex.com/my-apps).
2. Select **Create a New App**, then select **Create an Integration**.
3. Enter a user-facing name and description, and add an icon.
4. Add each redirect URI that your application can use for the OAuth callback.
5. Select only the [integration scopes](https://developer.webex.com/docs/integration-scopes) required by your application.
6. Save the integration and copy its client ID and client secret.

Webex shows the client secret when you create the integration and when you regenerate it. Store it securely and never expose it in browser or mobile application code.



> **Info**
>
> Each Webex user account is limited to 20 integrations.



## Rotate your client secret

In [My Webex Apps](https://developer.webex.com/my-apps), open your integration, select **Regenerate the client secret**, and confirm. Store the new secret securely. The secret you just replaced stays usable during rollout so running applications can still request and refresh tokens.

```text
Secret A (Valid, latest)
    │
    ↓ First regeneration
Secret A (Still valid)
Secret B (Valid, latest)
    │
    ↓ Second regeneration takes effect
Secret A (No longer valid)
Secret B (Still valid)
Secret C (Valid, latest)
```

For a planned rotation, regenerate once, deploy the replacement to all instances, and verify token refresh on each instance. The secret that was current before regeneration remains usable during this rollout.

If you also need to invalidate the original secret without interrupting service, regenerate again after every instance is using the verified replacement. Deploy the final secret while the first replacement still works, and repeat the token checks.

If you suspect exposure, identify which secret was exposed before you regenerate, then act promptly:

- **The most recently generated secret.** Regenerate twice. The first regeneration keeps the exposed secret usable during rollout. The second invalidates it once the change takes effect.
- **The secret generated immediately before the newest one.** Regenerate once. The secret that was newest when you started remains usable during rollout.

Deploy only the final secret after completing the required regenerations. Instances still using the exposed secret will be unable to request or refresh tokens once invalidation takes effect.

After regenerating to invalidate a secret, [test token refresh](https://developer.webex.com/docs/authentication#using-the-refresh-token) in a controlled environment with the same client ID. Use the latest valid refresh token for each request. If a successful refresh returns a replacement refresh token, use it for the next request. Invalidation can take time. Verify that the endpoint returns `invalid_client` for the secret you intended to invalidate and that refresh succeeds with the newest secret.

If access or refresh tokens may also have been exposed, revoke the affected tokens separately. See the [Authorizations API](https://developer.webex.com/docs/api/v1/authorizations).

## Webex Contact Center requirements

Webex Contact Center integrations use the same registration and OAuth flow as other Webex integrations. The user who authorizes the integration must have the permissions required by the APIs that it calls.

For administrator APIs, use a Webex account backed by Cisco Webex Common Identity and assign the appropriate Webex Contact Center administrator role in Control Hub. See [Webex Contact Center administrator roles and privileges](https://help.webex.com/en-us/article/n5jdj19/Webex-Contact-Center-administrator-roles-and-privileges).

## Scopes

Scopes control which resources and operations the integration can access. Review [Integration Scopes](https://developer.webex.com/docs/integration-scopes), select the minimum required access during registration, and request the same registered scopes during authorization.





## Authorize your integration

After registration, implement the [Authentication](https://developer.webex.com/docs/authentication) flow to request user authorization, handle the callback, exchange the authorization code, refresh access, and call Webex APIs.
