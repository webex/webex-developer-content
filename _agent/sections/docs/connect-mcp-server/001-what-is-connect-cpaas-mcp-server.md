---
type: Excerpt
canonical_url: https://developer.webex.com/docs/connect-mcp-server
lane: production
source_revision: cms-sha256:e34c0a26b21226951833180197543a564e7b74a670ef115cdef3b50fb6ed5e67
publication_state: verified_published_snapshot
heading_hierarchy:
- What is Connect CPaaS MCP Server?
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/connect-mcp-server). [Full Markdown](../../../../docs/connect-mcp-server.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Authentication](004-authentication.md) [Scopes](005-scopes.md)

## Selected section

## What is Connect CPaaS MCP Server?

Webex Connect CPaaS MCP Server connects AI tools and workflows to Webex Connect messaging capabilities. It enables agents and applications to discover messaging assets and send SMS, email, WhatsApp, and RCS messages through Webex Connect.

For WhatsApp, agents can also discover approved message templates and use them when sending template-based messages. For RCS, agents can check a recipient's RCS capabilities before sending a message.

This makes it easy to automate customer follow-ups, service-status updates, meeting summaries, reminders, supervisor alerts, and operational notifications, while allowing administrators to control which messaging assets are available to AI agents.

> **Prerequisites:** Your organization's administrator must enable this MCP server in Webex Control Hub. See [Provisioning on Control Hub](https://developer.webex.com/docs/provisioning-on-control-hub) for details. Create and configure the assets for the messaging channels you want to use in **Digital Channels** in Control Hub or in Webex Connect. See [Onboard channel assets](https://developer.webex.com/docs/webex-connect#onboard-channel-assets) for setup options.



> MCP server availability and your organization's endpoint require sign-in on the [official portal page](<https://developer.webex.com/docs/connect-mcp-server>).

The following authored configuration is availability-dependent:

**Server URL:** Use the MCP server URL that matches your Webex Connect tenant region.

| Connect Tenant Region | MCP Server URL |
| --- | --- |
| AWS Canada (ca) | [https://mcp.ca.webexconnect.io/mcp/cpaas](https://mcp.ca.webexconnect.io/mcp/cpaas) |
| AWS Ireland (eu) | [https://mcp.eu.webexconnect.io/mcp/cpaas](https://mcp.eu.webexconnect.io/mcp/cpaas) |
| AWS London (uk) | [https://mcp.uk.webexconnect.io/mcp/cpaas](https://mcp.uk.webexconnect.io/mcp/cpaas) |
| AWS Oregon (us) | [https://mcp.us.webexconnect.io/mcp/cpaas](https://mcp.us.webexconnect.io/mcp/cpaas) |
| AWS Mumbai (in) | [https://mcp.in.webexconnect.io/mcp/cpaas](https://mcp.in.webexconnect.io/mcp/cpaas) |
| AWS Sydney (au) | [https://mcp.au.webexconnect.io/mcp/cpaas](https://mcp.au.webexconnect.io/mcp/cpaas) |
| AWS Singapore (sg) | [https://mcp.sg.webexconnect.io/mcp/cpaas](https://mcp.sg.webexconnect.io/mcp/cpaas) |
