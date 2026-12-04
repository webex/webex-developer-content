---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/webex-calling-sdk-web-voicemail
lane: production
source_revision: cms-sha256:5ca280b6d2952dac0bf7ddd25d82d16ea97ed94260a44ef9c3b39f8c2448cf76
publication_state: verified_published_snapshot
heading_hierarchy:
- Delete a Voicemail
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/webex-calling-sdk-web-voicemail). [Full Markdown](../../../../../docs/sdks/webex-calling-sdk-web-voicemail.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

The `VoicemailClient` object is a supplementary Calling SDK module that adds comprehensive support for voicemail functionality. 

---

Before continuing, refer to the [Quickstart Guide](https://developer.webex.com/docs/sdks/webex-calling-sdk-web-quickstart) to understand how `Call` objects are created and how different modules are instantiated. The `VoicemailClient` object offers a variety of functions which are covered in this article in detail.

## Selected section

## Delete a Voicemail

The `deleteVoicemail()` deletes a voicemail. It takes a `messageID` as an argument:

```javascript
const voicemailDeleteResponse = await voicemailClient.deleteVoicemail(messageID);
```



|            |                                   |
| ---------- | --------------------------------- |
| Parameters | messageID\<string\>               |
| Returns    | Promise\<VoicemailResponseEvent\> |

Here's an example response from the `deleteVoicemail()` method upon successfully deleting a voicemail:

```javascript
{
    statusCode: 200,
    data: {},
    message: SUCCESS,
};
```
