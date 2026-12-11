---
type: Excerpt
canonical_url: https://developer.webex.com/docs/create-your-own-google-task-bot-integrated-with-webex
lane: production
source_revision: cms-sha256:df35897148bedd20402e7c4acfe6e2794a44a74e11c5a7b306149c1c81ee8cd5
publication_state: verified_published_snapshot
heading_hierarchy:
- Build the OAuth App
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/create-your-own-google-task-bot-integrated-with-webex). [Full Markdown](../../../../docs/create-your-own-google-task-bot-integrated-with-webex.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

Setup and context to read: [Prerequisites](001-prerequisites.md)

## Article introduction

This article explains how you can create your own Webex-integrated Google Task bot.

## Selected section

## Build the OAuth App

To build the app:

1. Use the Google Tasks API to authenticate users and access their tasks.
1. Use the Webex Messages API to post task updates to a Webex space.
1. When a task is created or updated in Google Tasks, use the Webex API to send a message to the relevant Webex space.
