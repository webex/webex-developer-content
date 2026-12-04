---
type: Excerpt
canonical_url: https://developer.webex.com/docs/webex-developer-skills-and-plugin
lane: production
source_revision: cms-sha256:cc510153a682c8b393c243328774caabedea663871093228a2fb3c1f48fcfeb4
publication_state: verified_published_snapshot
heading_hierarchy:
- Update the skill
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/webex-developer-skills-and-plugin). [Full Markdown](../../../../docs/webex-developer-skills-and-plugin.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Before you begin](002-before-you-begin.md) [Authentication and data handling](008-authentication-and-data-handling.md)

## Article introduction

Install and use Webex Developer to give AI coding agents grounded Webex Public API knowledge while they explain concepts or build integrations in your project.

## Selected section

## Update the skill

To update a standalone installation, rerun the installer with the same client and scope and add `--force`. Without `--force`, the installer stops and leaves an existing installation unchanged.

Before you replace an existing installation, review the [skill changelog](https://github.com/webex/webex-skills/blob/main/skills/webex-developer-knowledge/release/CHANGELOG.md) for the release you are installing. To install a reviewed release instead of the latest one, replace `latest` in the package URL with that version.

```bash
npx \
  --package https://raw.githubusercontent.com/webex/webex-skills/main/skills/webex-developer-knowledge/release/webex-developer-knowledge-latest.tgz \
  webex-developer-knowledge install \
  --client all \
  --scope user \
  --force
```

For a plugin installation, update Webex Developer from the Codex or Claude Code plugin marketplace after the marketplace listings are available. Restart the client after updating.
