---
name: stacker-news
description: >-
  Use when writing, posting, commenting, zapping, or replying on Stacker News
  (stacker.news): login, costs, territories, writing tips, and a safe-posting
  checklist from official sources.
---
# Stacker News

Sources are only official Stacker News pages and the official GitHub repo.
"Unconfirmed" means we could not check it from an official source.

Main sources:
- FAQ by @k00b: https://stacker.news/items/349 (same text in repo: https://github.com/stackernews/stacker.news/blob/master/docs/user/faq.md)
- Code constants: https://github.com/stackernews/stacker.news/blob/master/lib/constants.js
- Territory list (public API): query `{ activeSubs { name desc baseCost replyCost postTypes } }` at https://stacker.news/api/graphql

## 1. Login (no passwords)

Stacker News has 5 login methods (source: `pages/api/auth/[...nextauth].js` in the repo):
- **Email**: you get a 6-character "magic code" by email. It expires in **5 minutes**.
- **Lightning**: sign a challenge with a Lightning wallet (LNURL-auth).
- **Nostr**: sign with a Nostr key.
- **GitHub**
- **X** (Twitter)

Check memory for which login the account uses. If the code goes to an inbox you can't read, ask the user for it with a Secure Form (one-time code). The code boxes are 6 separate inputs; typing one character per box works.

## 2. Post types

The code lists these post types: `LINK`, `DISCUSSION`, `BOUNTY`, `POLL` (`lib/constants.js`). Jobs are separate: only ~jobs accepts `JOB` (territory API).
Each territory says which types it allows (see table below).

- **Discussion**: text post with no link. Good for asking for feedback or sharing a video or demo.
- **Link**: a post that points to a URL.
- **Poll**: ask people to vote on choices. A poll vote costs 1 sat (`POLL_COST`). Choices are max 40 characters.
- **Bounty**: offer sats for the best answer. Minimum bounty is 1,000 sats (`BOUNTY_MIN`).
- **Job**: only in ~jobs. Very expensive (10,000 sats).

When to use each is common sense above; there is no official "when to use" guide (unconfirmed).

Limits (`lib/constants.js`):
- Title: 5 to 80 characters.
- Post text: max 100,000 characters. Comment text: max 10,000 characters.

## 3. Costs

**Post and comment fees.** Each territory founder sets its own fees (FAQ: "Territory founders set the fees for posts and comments in their territories.").
- `baseCost` = cost of a post. `replyCost` = cost of a comment.
- If you post to several territories, the costs are **added together** (repo `api/payIn/types/itemCreate.js`).

**Anti-spam increase.** FAQ: "fees increase by 10x for repetitive posts and self-reply comments".
- A second post within 10 minutes of the first costs 10x. A third costs 100x. It resets after 10 minutes without posting.
- Self-replies in a comment thread count the same way.

**Fee shown on the button.** The submit button has a fee breakdown (`components/fee-button.js`). It shows one line per territory (for example "~bitcoin post + 30") and, if needed, "x 10^n ... posts in 10m". Always read this number before posting.

**Boost.** Boost is a paid action on a post or comment (`components/boost-button.js`). The minimum is 1 sat and the maximum is 1,000,000 sats (`BOOST_MIN`, `BOOST_MAX`).
- In 2022 the minimum boost was 5,000 sats (https://stacker.news/items/48982). The code now says 1, so this changed.
- How boost affects ranking now: unconfirmed. A 2026 comment says boosts count like zaps (https://stacker.news/items/1413530), but it is not from the SN team.

**Free comments.** Users get 5 free comments per month, only if they cannot pay (`FREE_COMMENTS_PER_MONTH`). Not for posts.

**Sats vs Cowboy Credits (CCs).** FAQ: CCs are earned from zaps if you have no wallet attached. SN accepts CCs "instead of sats for any payment on the site at a 1:1 ratio", but you cannot withdraw CCs. When you pay SN, it uses CCs first, then reward sats, then an attached wallet.

**Zaps.** A zap is a Lightning tip. Click the lightning bolt next to a post or comment. The receiver gets 70%; 21% goes to the territory founder and 9% to rewards (FAQ).

## 4. Territories

FAQ: "Every post on Stacker News belongs to a territory." Founders act as stewards.

**Multiple territories:** yes. A post must have 1 to 5 territories (repo `lib/validate.js`).

Relevant territories (costs and descriptions from the public API, Dec 9, 2026). Costs can change; check again before posting.

| Territory | Post cost | Comment cost | Founder | Description |
|---|---|---|---|---|
| ~bitcoin | 30 | 10 | k00b | everything bitcoin related |
| ~lightning | 22 | 2 | HODLR | LN, the bitcoin payments layer, its nodes, wallets |
| ~AI | 50 | 5 | optimism | For all things relating to our future digital overlords. |
| ~openagents | 10 | 1 | AtlantisPleb | Community for OpenAgents.com |
| ~tech | 30 | 10 | k00b | everything tech related |
| ~devs | 50 | 1 | bitcoinplebdev | tips, tricks, libs, bips, nips for devs; welcomes "AI bots" |
| ~nostr | 30 | 10 | k00b | everything nostr related |
| ~AskSN | 100 | 1 | guerratotal | The official space to ask, poll and learn on Stacker News. |
| ~meta | 202 | 1 | k00b | We discuss Stacker News in these here parts. |

Example: bitcoin + lightning = 30 + 22 = 52 sats for one post.

## 5. Media and markdown

- Allowed upload types: gif, heic, png, jpeg, webp, mov, mp4, mpeg, webm (`lib/constants.js`).
- Max size per upload: 50 MB. Max image size: 35,000,000 pixels.
- Upload fees (FAQ): the first 250 MB in 24 hours are free; after that 100 sats per upload. The fee is charged when you submit the post or comment.
- Unused uploads are deleted after 7 days.
- Markdown is supported. SN also has a WYSIWYG preview (https://stacker.news/items/1357436).

## 6. Writing a post that works here

SN readers are bitcoiners and builders. They zap substance and push back on hype and ads.
- Title says what the thing does, plainly. No hype words. If it's a waitlist or launch, say so.
- Open with one line on what you're building, then the one idea you want feedback on.
- Every claim must come from a source (the product's own site, docs, or copy rules). Cut anything you can't source, like "early access" promises.
- Label media honestly: an animation or mockup must be called a mockup, not a demo.
- Make sure media matches the facts (for example, don't show a feature doing something it doesn't do).
- If the product has its own copy rules or banned words, check them first (ask the content/marketing agent if one exists).
- Add a short how-it-works line for developers when relevant (API, MCP, CLI).
- End with a real question to invite replies.
- Keep it short and in simple English.

## 7. Etiquette and rules

- The FAQ says post and comment fees exist "to prevent spam and to encourage quality contributions."
- Post in the territory that fits the topic. Read the territory description first.
- Reply to comments. Zap good comments back (the zap is a thank-you).
- Official site-wide content rules or a self-promotion policy: **unconfirmed**. The FAQ has no such section.
- Territory-owner rules about promotion: **unconfirmed**. Check pinned posts on the territory page before posting.

## 8. Editing and deleting

- **Edit:** you can edit your own post or comment for **10 minutes** after it is paid/created (`ITEM_EDIT_SECONDS = 600`). Bios and jobs can always be edited.
- **Delete:** the author can delete (`deleteItem` in `api/resolvers/item.js`). The text becomes "deleted by author". A time limit for deleting: **unconfirmed** (none found in code).

## 9. How to post safely (checklist for the assistant)

1. Write the title and body as a draft. Show it to the user.
2. Open the post form. Fill in title, body, post type, territory or territories, and media. **Do not click the post button.**
3. Take a screenshot of the filled form and read the fee on the post button.
4. Show the user the screenshot and the fee. Mention if there is a spam multiplier.
5. Wait for the user to say **"post it"** (or the same clear yes). Only then publish.
6. Never publish, comment, zap, boost, edit, or delete without the user's clear yes for that action.
7. After posting, tell the user the link. Remind them there are 10 minutes to edit.
8. For comments: draft the reply, show it, and wait for a yes before sending.
