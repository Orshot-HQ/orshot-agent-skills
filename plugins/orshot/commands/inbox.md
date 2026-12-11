---
description: Clear your social inbox with Orshot: the comments, reviews and DMs nobody has answered yet, sorted, with a reply drafted for each. Nothing is sent without your yes.
argument-hint: "[platform or account, e.g. Instagram] [period, e.g. this week]"
---

Help the user answer their social comments, reviews and direct messages with Orshot. Load the `orshot-social-media-inbox` skill and follow it.

1. Read `$ARGUMENTS` for a platform, an account or a period. Default: every connected account, everything still open.
2. List open comments, mentions and reviews with `orshot_list_social_comments`, and open conversations with `orshot_list_social_conversations`. Read each conversation you will answer with `orshot_get_social_conversation`. Nothing waiting: say so in one line and stop.
3. Sort the items into the skill's groups (needs you, questions, praise, reviews, spam) and show the counts.
4. Draft a reply for each in the brand's voice (`orshot_get_brand_kit`), and flag every item only the user can answer. Show the drafts as one numbered list.
5. Send only the drafts the user approves, with their edits: `orshot_reply_social_comment` for comments, `orshot_send_social_message` for DMs. Never delete without the word delete; hide spam only when approved.
6. Mark handled conversations done, resolve answered items, and report in three lines: sent, waiting on the user, hidden. Then offer one post idea from the question people asked most.

If no `orshot_*` tools are available, Orshot is not connected: ask the user to add the Orshot connector and sign in, then continue.
