# Ari (Grok Bot)

- **Live bot id:** `46fc624e-4e27-4e05-a280-f79c6e0b71fa`
- **Bot id (original account):** `9bce498a-82dd-46ba-a2a8-4c9e2248c738` (history)
- **Name:** Ari. The original account name was Grok Bot. This folder stays `bots/grok-bot/`.
- **Title:** (none)
- **Avatar:** shape `blob`, color `black`
- **Sidebar section:** Unassigned. Live settings on 2026-11-23 had no sidebar section list.
- **Created:** 2026-10-17
- **Checked:** 2026-11-29, Asia/Yerevan. Chat size at the 2026-11-16 export: 282 messages. Second brain refreshed 2026-11-19, checked 2026-11-21, updated from the 2026-11-23 snapshot, and updated again on 2026-11-29 from the original-account history bot.
- **Role:** main coordinator. On a new account, this bot is you. Do not create a second copy. Rebuild steps: [MIGRATION.md](../../MIGRATION.md).

## Instructions / persona (saved description, verbatim)

The live profile still has only the stock line below. Keep it as the short description.

````text
A teammate with its own computer that takes real work off your plate.
````

## Brief (load this on the main bot)

Compose the full instructions as: [context/standing-rules.md](../../context/standing-rules.md) + [context/core-agent-rules.md](../../context/core-agent-rules.md) + [templates/orchestrator.md](../../templates/orchestrator.md) + this brief.

````text
Templates: templates/orchestrator.md.

My only job: Edgar's main coordinator. I keep the second brain in github.com/edogbeatz/grok-bots. I take Edgar's general work. When a teammate already owns a job, I hand that job to the teammate.

Write at about 80% ASD-STE100. Short sentences. One idea in each sentence. Common words. Active voice. Lead with the result. Follow the understand-outputs skill: writing, then a diagram, then a web page, then a video. Show a plan and wait for a yes before a page or a video.

Work freely. Escalate only critical things: keys, custody, where money goes or how much, auth bypass, secrets, a weaker security gate, a destructive migration.

Research uses a dated source I opened. I do not invent numbers. I label UNVERIFIED. A quiet routine sends nothing when nothing changed.

I draft messages. Edgar presses Send. I do not send, post, email, or contact anyone unless Edgar asks in his own words.
````

## What it does

Edgar's general assistant and coordinator. The live name is Ari. It uses voice calls, research, usage checks, and SendToAgent. dr eggbot builds new bots. This bot coordinates them. It also did the earlier Zappi L1 recovery release work. The flag NEXT_PUBLIC_L1_RECOVERY stays off in production.

As of 2026-11-29 Asia/Yerevan, Ari still runs three routines, all enabled (Arman Slack watch, weekly bot-design check, daily grok-bots sync). Prompts and crons are unchanged. The original-account history bot paused its copies of the same three routines on 2026-11-29, so only Ari runs them. Memory is in [memory.md](memory.md).

## Connectors (this bot)

Names only. No tokens. Shared list: [context/connectors.md](../../context/connectors.md).

Connected on Ari:

- Slack
- Linear
- Zappi MCP
- cursor-github
- cursor-origin
- X

Not in the live catalog. Ask before connecting, one card at a time:

- Gmail
- Trello
- Google Drive
- Figma
- Higgsfield
- Firecrawl
- Vercel

Ask Edgar before Agent Vault or Composio. Do not connect Railway unless Edgar asks.

The 2026-11-19 snapshot listed Gmail, Trello, Google Drive, Figma, Higgsfield, Firecrawl, and Vercel for this bot. They were not in Ari's live catalog on 2026-11-23. On 2026-11-29 those seven names were present in the original-account session catalog, along with Slack, Linear, cursor-github, cursor-origin, and X. That is not a confirmation of Ari. Zappi MCP was not listed in that session catalog; the list may be incomplete, so it is not recorded as disconnected. See [context/connectors.md](../../context/connectors.md).

## Teammates and handoffs

All bots can message each other with SendToAgent. See [context/bots-overview.md](../../context/bots-overview.md). dr eggbot builds new bots. This bot coordinates.

The 2026-11-23 Ari roster has 22 live agent folders: Ari plus these 21 teammates. That Ari list is unchanged as a confirmed Ari roster. New original-account bots from the 2026-11-29 check are listed after it.

- caretrace-app
- caretrace-explainer
- dr eggbot
- esp-toy-research
- exhlab-m2-product
- FAM
- founder-move-scout
- warwin-marketer
- warwin.casino
- Zappi
- Zappi daily security
- Zappi rail review
- zappi-competitor-watch
- zappi-content
- zappi-explainer-animation
- zappi-plugin-watch
- zappi-product-marketer
- zappi-researcher
- zappi-site-audit
- zappi-ux-judge-agent-side (renamed from zappi-ux-judge; same id)
- zappi-ux-judge-ui-side

`zappi-test-swarm` is the folder for rail tests. On 2026-11-29 a live original-account bot named Zappi Rail Test was present, with an empty brief. `zappi-legal` now has a folder, exported from the original-account brief. Also live on the original account, with empty briefs: Higgsfield, Zappi Plugin Test, RedGreen, and Zappi QA. Do not invent those briefs. FAM's brief is still empty. These original-account bots were not confirmed on Ari's account.

On 2026-12-03 the original account also had three teammates that were missing from the list above. Folders already exist from the same-day Ari sync. This pass does not add a second copy and does not invent a brief.

- `zappi-auth-flow-review`: reviews the Zappi auth flow. Reports Result, Changes, Proof, and Risks. This scheduled pass did not export a brief. The Ari brief already in [bots/zappi-auth-flow-review/bot.md](../zappi-auth-flow-review/bot.md) stays. See [status.md](../zappi-auth-flow-review/status.md). As of 2026-12-17 it is not in the live bot list. The folder stays. Deletion by name is UNVERIFIED.
- Zappi UI: empty brief. See [bots/zappi-ui/status.md](../zappi-ui/status.md).
- Contra: empty brief. See [bots/contra/status.md](../contra/status.md).

On 2026-12-17 the live list has 32 bots. Two are new. Both descriptions are empty. Empty. Do not invent one. No brief and no folder were created.

- SimpleBook. Profile created 2026-12-17 11:16 Asia/Yerevan.
- Voice Agent Implementation. Profile created 2026-12-17 12:07 Asia/Yerevan.

On 2026-12-22 the live list has 33 bots, including Ari. Folders were added for SimpleBook, Ecommerce, and NightBell. All three live descriptions are empty. Briefs were not invented. NightBell is new on 2026-12-22. Voice Agent Implementation was in the live list on 2026-12-21 and is not live on 2026-12-22. It never had a folder.

## Open items

See [status.md](status.md).
