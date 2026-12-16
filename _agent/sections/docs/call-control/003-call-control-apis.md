---
type: Excerpt
canonical_url: https://developer.webex.com/docs/call-control
lane: production
source_revision: cms-sha256:9d08ccbdef70deb2910c5a198ee7ae3cf6a9ef1e182d68abe86c33af1456111e
publication_state: verified_published_snapshot
heading_hierarchy:
- Call Control APIs
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/call-control). [Full Markdown](../../../../docs/call-control.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Authentication and Authorization](002-authentication-and-authorization.md)

## Article introduction

Third-party services integrate with Webex Calling using admin-level APIs and admin-level tokens provided via Service Apps. This guide covers authentication, call control APIs, discovery APIs, telephony webhooks, and interest registration.

## Selected section

## Call Control APIs

Admin-level call control APIs allow a Service App to retrieve information about active calls and perform actions on them.

The admin-level call control APIs are derived from user-level call control APIs, but with an added `member` URL parameter. A member can be a Person, Workspace, or Virtual Line.

For more information, see the [Call Controls Members API](https://developer.webex.com/docs/api/v1/call-controls-members) documentation.

### Choose a call history API

| If you need | API request | Required scope |
|-------------|-------------|----------------|
| Recent calls for the signed-in user | [`GET /v1/telephony/calls/history`](https://developer.webex.com/docs/api/v1/call-controls) or [`GET /v1/telephony/calls/members/me/history`](https://developer.webex.com/docs/api/v1/call-controls-members-me) | `spark:calls_read` |
| Recent calls for a specific member using a Service App | [`GET /v1/telephony/calls/members/{memberId}/history`](https://developer.webex.com/docs/api/v1/call-controls-members) | `spark-admin:calls_read` |
| Organization-wide call detail records (CDRs) for reporting | [`GET /v1/cdr_feed`](https://developer.webex.com/docs/api/v1/reports-detailed-call-history) for a time range or [`GET /v1/cdr_stream`](https://developer.webex.com/docs/api/v1/reports-live-stream-detailed-call-history) for continuous retrieval | `spark-admin:calling_cdr_read` |

For CDR requests, use the Calling Analytics host listed for your organization's region in the CDR API reference. For user-based access, assign a Control Hub custom role that includes the **Webex Calling Detailed Call History API access** permission.

If your app calls [List Locations](https://developer.webex.com/docs/api/v1/locations/list-locations) to look up location names for the CDR filter, request `spark-admin:locations_read` for that call.

### Set up a Service App for CDRs

1. [Register a Service App](https://developer.webex.com/docs/service-apps#register-your-service-app) and select `spark-admin:calling_cdr_read` for a CDR-only app.
2. Have a Full Admin [authorize the app in Control Hub](https://developer.webex.com/docs/service-apps#full-admin-authorization-of-a-service-app). The authorizing organization must support the CDR reader role so Webex can assign it to the app's machine account. Self-subscription for the CDR service can be disabled.
3. [Retrieve the organization's access and refresh tokens](https://developer.webex.com/docs/service-apps#retrieve-the-access-and-refresh-token-pair). Use the access token as a bearer token when calling the CDR APIs on your organization's regional Calling Analytics host.
4. To verify access, place a test call. Wait at least five minutes after the call ends, then query a time range that includes the call using the [CDR feed](https://developer.webex.com/docs/api/v1/reports-detailed-call-history). Match the returned record using the call identifiers or the calling and called numbers and start time.

If Control Hub reports **Failed to create machine account** when you authorize the app, contact [Webex Developer Support](https://developer.webex.com/support) with the tracking ID and ask them to verify that the organization is provisioned for the CDR reader role.
