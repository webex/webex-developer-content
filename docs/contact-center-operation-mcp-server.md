---
type: Guide
title: Webex MCP Server | Contact Center Operation MCP Server
display_title: Contact Center Operation MCP Server
canonical_url: https://developer.webex.com/docs/contact-center-operation-mcp-server
content_type: documentation
product_group:
- webex-contact-center
categories:
- mcp
---

> Official Webex documentation: [View this page on Webex for Developers](https://developer.webex.com/docs/contact-center-operation-mcp-server)

## What is Contact Center Operation MCP Server?

The Webex Contact Center Operation MCP Server gives AI assistants read-only access to Webex Contact Center data. Use it to report on contacts and agent activity, inspect routing and flow configuration, trace individual contact journeys, and retrieve available contact summaries and captured transcripts.

Use contact reports for volume, service level, and routing outcomes. Use human agent reports for staffing and activity, and AI Agent reports for session outcomes and escalation trends. To investigate a specific interaction, start with its contact timeline. Use the transcript tool for captured conversation text or the recordings tool to check which recording artifacts are available.

> **Prerequisites:** This MCP server must be enabled by your organization's admin in Webex Control Hub before it can be used.



> MCP server availability and your organization's endpoint require sign-in on the [official portal page](<https://developer.webex.com/docs/contact-center-operation-mcp-server>).



## Tools

The server provides 26 read-only tools.

### Reporting & Search (5)

| Tool | Description |
|------|-------------|
| `wxcc-operations-describe-metrics` | Lists supported report presets, measures, dimensions, filters, and Search fields. Use it to choose fields before building a report. |
| `wxcc-operations-generate-report` | Reports historical contact and routing-leg outcomes, including volume, service level, abandonment, handle time, transfers, and topics. |
| `wxcc-operations-generate-agent-report` | Reports historical human agent workload, staffing, login time, occupancy, and unanswered offers (RONA). |
| `wxcc-operations-run-search-query` | Runs a read-only GraphQL query against the Webex Contact Center Search API when the reporting tools cannot express the query or you need raw Search fields. |
| `wxcc-operations-validate-schema` | Checks reporting fields, enum values, and supported aggregations against the live Search API schema. |

### Configuration (4)

| Tool | Description |
|------|-------------|
| `wxcc-operations-describe-org` | Summarizes organization configuration with totals and limited samples for sites, teams, queues, skills, and entry points. |
| `wxcc-operations-list-config` | Lists or counts supported configuration resources. Use returned continuation actions to view more results. |
| `wxcc-operations-get-config-object` | Retrieves a supported configuration object and explains applicable settings, such as profile assignments and the conditions under which settings take effect. |
| `wxcc-operations-get-configuration-references` | Finds configuration objects that reference a specified object. Use returned continuation actions to inspect more references. |

### Flows (2)

| Tool | Description |
|------|-------------|
| `wxcc-operations-list-flows` | Lists Flow Designer flows and their entry point bindings. |
| `wxcc-operations-export-flow` | Reads a Flow V2 definition or routing graph to inspect configured activities and possible routes. Use the contact timeline to see recorded flow execution. |

### Routing & Staffing (3)

| Tool | Description |
|------|-------------|
| `wxcc-operations-explain-queue-routing` | Explains a queue's configured routing, skill requirements, related flows, and optional configured agent coverage. |
| `wxcc-operations-get-agent-activity` | Retrieves one human agent's history, including states, login sessions, and consult, conference, transfer, or hold activity. It can also show the latest state per channel within the requested window. |
| `wxcc-operations-get-agents-by-skill` | Finds agents with direct skill assignments through static skill profiles or supported dynamic assignments. |

### Contact Journeys, Transcripts & Recordings (4)

| Tool | Description |
|------|-------------|
| `wxcc-operations-get-contact-timeline` | Traces one contact's recorded lifecycle, including flow milestones and available AI Agent, queue, and human agent activity. |
| `wxcc-operations-get-contact-summaries` | Retrieves available Cisco AI Assistant summaries for an interaction, an agent, or the organization, including mid-call and post-call summaries where available. |
| `wxcc-operations-get-contact-transcript` | Retrieves captured voice or digital conversation text for one contact task ID. The response identifies the capture source. Use the returned `nextPage` token to continue. Voice vCon captures exclude Dialogflow ES and CX conversation text. |
| `wxcc-operations-list-recordings` | Lists call recording, screen recording, and transcript metadata for one or more contact task IDs. Use the transcript tool for available conversation text. |

### AI Agent Performance & Handoffs (2)

| Tool | Description |
|------|-------------|
| `wxcc-operations-generate-ai-agent-report` | Reports aggregate Contact Center AI Agent session volume, recorded outcomes, escalation rates, response times, and workload. |
| `wxcc-operations-analyze-ai-agent-handoffs` | Traces recorded handoffs and downstream outcomes for interactions with escalated AI Agent sessions. The tool reports when incomplete evidence prevents it from computing metrics. |

### AI Assistant Settings & AI Agent Studio (6)

| Tool | Description |
|------|-------------|
| `wxcc-operations-get-ai-features` | Shows the organization's Cisco AI Assistant feature settings. |
| `wxcc-operations-list-ai-agents` | Searches, lists, counts, or summarizes agents configured in AI Agent Studio. |
| `wxcc-operations-audit-ai-agent` | Inspects one AI Agent's saved configuration or audits observed activity in a specified session or a small recent sample. |
| `wxcc-operations-list-ai-agent-sessions` | Counts AI Agent Studio sessions for one agent, or lists or summarizes a limited set of those sessions. |
| `wxcc-operations-get-ai-agent-session` | Retrieves metadata for one AI Agent Studio session, including state, timestamps, and available identifiers. |
| `wxcc-operations-get-ai-agent-session-messages` | Counts or retrieves messages for one AI Agent Studio session and shows observed tool, grounding, or routing activity where available. |

## Connect to your MCP Client

Select your AI client to get connection instructions:

- [Amazon Quick](https://developer.webex.com/docs/webex-agentic-mcp-servers-amazon-quick)
- [Claude Code](https://developer.webex.com/docs/webex-agentic-mcp-servers-claude-code)
- [Claude Desktop](https://developer.webex.com/docs/webex-agentic-mcp-servers-claude-desktop)
- [Codex](https://developer.webex.com/docs/webex-agentic-mcp-servers-codex)
- [Copilot Studio](https://developer.webex.com/docs/webex-agentic-mcp-servers-copilot-studio)
- [Cursor](https://developer.webex.com/docs/webex-agentic-mcp-servers-cursor)
- [Gemini CLI](https://developer.webex.com/docs/webex-agentic-mcp-servers-gemini-cli)
- [VS Code](https://developer.webex.com/docs/webex-agentic-mcp-servers-vscode)

## Authentication

**Auth Type:** OAuth 2.0 Bearer Token

**Issuer:** `https://idbroker.webex.com`

**Flow:** The MCP client obtains a Webex OAuth token and passes it via the `Authorization: Bearer <token>` header. The server validates organization access and forwards the token to Webex Contact Center APIs on behalf of the authenticated user.

## Scopes

Use these OAuth scopes to connect to the server and access the tools listed above.

| Scope | Description |
|-------|-------------|
| `spark:mcp` | Required to connect through the Webex MCP server platform. |
| `cjp:config_read` | Read access to Webex Contact Center configuration and reporting-related APIs. |
| `spark:people_read` | Read access to Webex identity information used for organization and agent resolution. |

**Full scope string:**

```sh
spark:mcp cjp:config_read spark:people_read
```
