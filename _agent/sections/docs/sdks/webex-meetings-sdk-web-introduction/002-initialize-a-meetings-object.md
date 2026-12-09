---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/webex-meetings-sdk-web-introduction
lane: production
source_revision: cms-sha256:892a7fcf3e25275835b97e120dc734ef7e36cdd978057b789ee53004509ebabb
publication_state: verified_published_snapshot
heading_hierarchy:
- Initialize a Meetings Object
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/webex-meetings-sdk-web-introduction). [Full Markdown](../../../../../docs/sdks/webex-meetings-sdk-web-introduction.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article provides a detailed introduction to the Webex Web SDK `meetings` object. It covers multiple methods and events related to meeting creation and retrieval.

## Selected section

## Initialize a Meetings Object

After [importing and initializing the Web SDK](https://developer.webex.com/docs/sdks/webex-meetings-sdk-web-quickstart), the `Meetings` object is accessible from the `webex` object:

```js
const webex = new Webex.init();
const meetings = webex.meetings;
```

The `meetings` constant contains an instance of the Webex `Meetings` object.
