---
type: Excerpt
canonical_url: https://developer.webex.com/docs/integrations
lane: production
source_revision: cms-sha256:c876a70df187fef2a4aeef9d9d97f532e017da84fc01af1e43e5b2ffc312d5d8
publication_state: verified_published_snapshot
heading_hierarchy:
- Rotate your client secret
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/integrations). [Full Markdown](../../../../docs/integrations.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Webex Contact Center requirements](004-webex-contact-center-requirements.md) [Scopes](005-scopes.md)

## Article introduction

Create a Webex integration when your application needs a user to authorize access to Webex APIs on their behalf.

[Create an Integration](<https://developer.webex.com/my-apps/new/integration>)

## Selected section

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
