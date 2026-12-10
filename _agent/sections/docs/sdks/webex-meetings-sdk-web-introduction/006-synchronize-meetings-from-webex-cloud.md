---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/webex-meetings-sdk-web-introduction
lane: production
source_revision: cms-sha256:0a29b01347d016374d6f6b1d7603e98b80bf885f5f23a46d85b3bbe48d82eeef
publication_state: verified_published_snapshot
heading_hierarchy:
- Synchronize Meetings from Webex Cloud
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/webex-meetings-sdk-web-introduction). [Full Markdown](../../../../../docs/sdks/webex-meetings-sdk-web-introduction.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

This article provides a detailed introduction to the Webex Web SDK `meetings` object. It covers multiple methods and events related to meeting creation and retrieval.

## Selected section

## Synchronize Meetings from Webex Cloud

If your application is running on behalf of a registered Webex user, and that user has meetings running, you can use the `Meetings` object's `syncMeetings()` method to synchronize and then retrieve a list of those meetings.

```js
await webex.meetings.syncMeetings();
```



|              |                        |
| ------------ | ---------------------- |
| Asynchronous | Yes                    |
| Parameters   | No parameters required |
| Returns      | Promise\<undefined\>   |

After the `syncMeetings()` call is successful, use the `getAllMeetings` method to retrieve the list of meetings:

```js
await webex.meetings.syncMeetings();
const meetingList = webex.meetings.getAllMeetings();
```
