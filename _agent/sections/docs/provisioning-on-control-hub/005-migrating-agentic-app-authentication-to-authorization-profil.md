---
type: Excerpt
canonical_url: https://developer.webex.com/docs/provisioning-on-control-hub
lane: production
source_revision: cms-sha256:960e44367e034a8042cf5d16719c12478405f26c1e8d6b7401b20ec338ab7d96
publication_state: verified_published_snapshot
heading_hierarchy:
- Migrating Agentic App Authentication to Authorization Profiles
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/provisioning-on-control-hub). [Full Markdown](../../../../docs/provisioning-on-control-hub.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Authentication](003-authentication.md)

## Article introduction

Use the [Webex Control Hub](https://admin.webex.com/) to provision Agentic Apps for your organization. This includes configuring user access and authentication, and defining governance controls to manage which agentic capabilities are available to organizational users.

---



> **Info**
>
> Users acknowledge and agree that they bear full responsibility for understanding, complying with, and managing all aspects of the liability framework related to their use of MCP applications.





> **Info**
>
> This guide is for administrators only. This includes configuring user access and authentication, and defining governance controls to manage which agentic capabilities are available to organizational users.

## Selected section

## Migrating Agentic App Authentication to Authorization Profiles

Agentic Apps currently require authentication details, such as client IDs and other credentials, to be configured separately across MCP servers, A2A agents, and other integrations. This results in duplicated configuration and makes credential management more difficult.

With this enhancement, existing MCP and A2A authentication configurations can be migrated to a central **Authorization Profile**. Authentication details are configured once and reused across supported Agentic Apps.

### Migration flow

1. Review the authentication configuration currently used by the Agentic App.
2. Create an Authorization Profile or select an existing compatible profile.
3. Add the required authentication details to the profile.
4. Update the Agentic App to use **Authorization Profile** as its authentication type.
5. Associate the profile with the relevant MCP server or A2A agent.
6. Validate the connection and confirm that authentication succeeds.
7. Remove the previous app-level authentication configuration after successful validation.
