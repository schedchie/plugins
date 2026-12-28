# Weekly post review

A skill for Claude that does your weekly social media review and turns it into next week's schedule.

Say "review my week on social and plan next week", and Claude:

1. reads the last 7 days (or 30, if the week was quiet) on every account you connected;
2. ranks your posts per platform with the platforms' own numbers, best and weakest;
3. says what your best posts have in common, only when there are enough posts to show it, and says so plainly when there are not;
4. finds the best times to post for each account that has enough history;
5. drafts next week's posts from what you have ready, with a caption written for each platform;
6. shows you the plan and schedules only the posts you say yes to.

It never makes up a number or a reason, it does not create videos or photos, and nothing is scheduled without your yes.

## What you need

- Claude (claude.ai, the Claude app, or Claude Code).
- A Schedchie account with your social accounts connected. New accounts start with a 14-day free trial: https://www.schedchie.com

## Install

**Claude Code**

```
claude plugin marketplace add schedchie/plugins
claude plugin install schedchie@schedchie
```

Then start `claude`, run `/mcp` and sign in to Schedchie. The plugin brings this skill, the other Schedchie skills and the connection in one go.

**claude.ai and the Claude app**

1. Add Schedchie as a connector: Customize, Connectors, + Add, Add custom connector, address `https://mcp.schedchie.com/mcp`, then sign in. Steps with pictures: https://www.schedchie.com/ai/claude
2. claude.ai has no install from GitHub. Make a project, open its instructions, and paste in the whole of [SKILL.md](SKILL.md).
3. In a chat inside that project, say "review my week on social and plan next week".

**Other assistants that read skills:** see the install table in the [main README](../../README.md).

## An example run

From a test on a small set of test accounts (30 days, account names removed). Shortened; real numbers, nothing filled in:

> Your last 30 days. There were 9 posts. 6 have numbers from the platforms; the other 3 went to a chat channel, where there are none.
>
> **Instagram:** best was a video (Tue, 21:31) with 75 views and 2 likes. A photo (Sat, 17:38) got 1 view and 1 comment.
> **Facebook:** best was a text post (Sat, 17:34) with 2 views and 1 comment. A video (Tue, 21:31) got 1 view.
> **Threads:** one video, 4 views.
>
> With only 6 posts there isn't enough yet to see a pattern.
>
> **Best times:** no account has enough posts yet to point at a time. Facebook has 10 of the 20 needed, Instagram 2.
>
> What do you have for next week, and how many posts?

## Good to know

- Numbers come from each platform. A missing number is shown as missing, never as zero.
- Best times need enough posts on that account; a new account gets none yet.
- Follower history starts the day an account was connected.
- X has no numbers in Schedchie analytics, and X posting starts with your first paid month.

Questions: https://www.schedchie.com/contact
