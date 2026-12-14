---
type: Excerpt
canonical_url: https://developer.webex.com/docs/call-control
lane: production
source_revision: cms-sha256:f3fe11d4646b880b7394d6d3dac13fa612c1b01a3b35f630381db8773918a8a8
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
