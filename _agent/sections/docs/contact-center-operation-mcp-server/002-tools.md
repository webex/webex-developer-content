---
type: Excerpt
canonical_url: https://developer.webex.com/docs/contact-center-operation-mcp-server
lane: production
source_revision: cms-sha256:9de0543225da65b329ac955bd4ec38248a763ddb329074d3f3522e2563e6d144
publication_state: verified_published_snapshot
heading_hierarchy:
- Tools
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/contact-center-operation-mcp-server). [Full Markdown](../../../../docs/contact-center-operation-mcp-server.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Authentication](004-authentication.md) [Scopes](005-scopes.md)

## Selected section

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
