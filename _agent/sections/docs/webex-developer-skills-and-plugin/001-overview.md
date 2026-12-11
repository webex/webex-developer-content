---
type: Excerpt
canonical_url: https://developer.webex.com/docs/webex-developer-skills-and-plugin
lane: production
source_revision: cms-sha256:365e1aa0111a088e1d386e41e8858df9bed5cabd59812cc540414a5541e0fdee
publication_state: verified_published_snapshot
heading_hierarchy:
- Overview
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/webex-developer-skills-and-plugin). [Full Markdown](../../../../docs/webex-developer-skills-and-plugin.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](002-before-you-begin.md) [Authentication and data handling](008-authentication-and-data-handling.md)

## Article introduction

Install and use Webex Developer to give AI coding agents grounded Webex Public API knowledge while they explain concepts or build integrations in your project.

## Selected section

## Overview

Webex Developer helps AI coding agents retrieve current Webex developer documentation before explaining an API or writing integration code. It supports Webex REST APIs, OAuth integrations, webhooks, meetings, messaging, calling, contact center, and related developer questions.

The public [Webex Skills repository](https://github.com/webex/webex-skills) provides two installation options:

- **Webex Developer plugin:** Bundles the skill for Codex and Claude Code.
- **Webex Developer Knowledge skill:** Installs the portable `webex-developer-knowledge` skill for Codex, GitHub Copilot in Visual Studio Code, or Claude Code.

Both options use the same knowledge workflow. Webex Developer assists with development in your local project. It does not administer a live Webex organization or perform Control Hub administration.
