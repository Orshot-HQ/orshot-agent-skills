---
description: Put a social account on autopilot with Orshot: a new post on your topic, designed and scheduled every day or week, with no one in the chat.
argument-hint: "topic or niche [platform, e.g. Instagram] [cadence, e.g. every morning] [review or auto]"
---

Set up a recurring post job for the user with Orshot. Load the `orshot-autopilot` skill and follow it, with the format's skill (`orshot-social-media-content`, `orshot-carousel` or `orshot-video-generator`) and `orshot-design` for the craft.

1. Read `$ARGUMENTS` for the topic source, the platform, the cadence and the approval mode. Ask only what is missing, in one message with a default for each: ideas from their niche, a 4:5 post, daily at a good time, review mode for the first week.
2. If a post was made earlier in this chat, it is the first post and the style reference. Otherwise make the first post now, to the format skill's bar, and show it.
3. Check the account with `orshot_list_social_accounts`. If the platform has none, `orshot_connect_social_account` returns a sign-in link where that tool is available; otherwise point to the dashboard. Save the first post as a draft or scheduled for the next slot.
4. Write the job spec from the skill's `references/job-spec.md`, show it in a few lines and get the user's yes.
5. Schedule it with the strongest scheduler this agent has: in Claude Code, `/schedule` with the job spec as the prompt (the Orshot connector must be added at claude.ai for cloud runs); in Claude.ai or Cowork, a scheduled task the user confirms. No scheduler here: design and schedule the next 7 to 14 posts now as one batch.
6. Run it once and check the new post with `orshot_list_social_posts`. Report in three lines: what runs and when, where the posts wait, and how to pause it.

Nothing posts more widely than the approved spec: its accounts, its cadence, its approval mode.

If no `orshot_*` tools are available, Orshot is not connected: ask the user to add the Orshot connector and sign in, then continue.
