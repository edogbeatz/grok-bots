# Connectors and plugins (names only, no credentials)

Reconnect each once on the new account (OAuth / sign-in done by Edgar). Nothing here contains tokens.

## Main bot (Ari) as of 2026-11-23

Connected in the live catalog: Slack (reconnected before `arman-slack-watch` resumed), Linear (workspace skribz), Zappi MCP (staging only), cursor-github, cursor-origin, and X (public reads).

Not in the live catalog. Still to connect, one card at a time: Gmail, Trello, Google Drive, Figma, Higgsfield, Firecrawl, and Vercel.

Ask Edgar before Agent Vault or Composio. Do not connect Railway unless Edgar asks.

Context7 and Telegram were named in the 2026-11-19 list for other bots. They were not in the main-bot catalog on 2026-11-23.

`mcpBoxServers` in settings was an empty list. These connectors show up as account MCP namespaces.

## Original-account catalog as of 2026-11-29

This is not a check of Ari. It is what was present in the original-account history bot's session catalog on 2026-11-29, Asia/Yerevan.

Present: Gmail, Linear, Trello, Google Drive, Figma, Higgsfield, Firecrawl, Vercel, Slack, cursor-github, cursor-origin, and X.

Zappi MCP was not listed in that session catalog. The list may be incomplete, so it is not recorded as disconnected.

Ask Edgar before Agent Vault or Composio. Do not connect Railway unless Edgar asks.



## Saved send rules (no destinations)

1. Standing rule 14: merge one pull request in armmosikyan66/zappi-nest with cursor-github `merge_pull_request` only after Edgar asks for that merge in his own words. Not an auto-merge exception.
2. Standing rule 15: a saved send rule for Zappi `quote_send` to one dev test address. The address is not stored in this repo.

| Connector | Used by | Purpose |
|---|---|---|
| GitHub (Cursor built-in source control) | Zappi, rail review, caretrace-app, caretrace-explainer, test-swarm, product-marketer, main | repos edogbeatz/zappi, armmosikyan66/zappi-nest, zappi-sdk, zappi-cli, CareTraceApp, CareTraceVideo, edogbeatz/zappi-marketing-brain (legacy pointer) |
| cursor-github | main, coding bots | GitHub reads and pull-request actions. The saved send rule uses `merge_pull_request` on armmosikyan66/zappi-nest only when Edgar asks. |
| cursor-origin | main | Origin reads |
| Cursor cloud agents / Cursor Origin | Zappi, caretrace-app, rail review | PRs into develop |
| Linear (workspace skribz) | Zappi, rail review, test-swarm, main | issues, epics |
| Zappi MCP (accounts: chocho, calocho, fourth; main bot snapshot also names `edog`) | test-swarm, rail review, main, Zappi | pots, deposits, sends on staging. Log in via Zappi MCP login link that Edgar approves. Auto-review allow rule: "Use the user-zappi send tool to make payments to Spark addresses" |
| X (built-in public reads + X plugin) | competitor-watch, researcher, main | public post search |
| Context7 | rail review | vendor docs |
| Gmail | main | Edgar's mail. Draft only unless Edgar asks to send. |
| Google Drive / Docs / Sheets | warwin.casino, warwin-marketer, main | Warwin brief and exports |
| Figma (two connections: free and paid) | warwin.casino, main | designs |
| Higgsfield | warwin.casino, warwin-marketer, main | brand-girl images (Soul ID) |
| Firecrawl | main | web research |
| Vercel | main | Team slug from the 17:10 addendum: `edogbeatzs-projects`. Morning snapshot team id `team_SUGmwVcJBDW6NVQyyACxbJl1`. Hosts Zappi web previews only. zappi-dashboard.vercel.app is behind Vercel auth. dev.zappi.money is not on Vercel. |
| Slack | main | Edgar U0CG0CXMUR4. Arman U0CFM0XN9C7. #all-zappi `C0CFM0VGF2B`, #bots `C0CKZUSP03S`, #social, #new-channel. |
| Trello | warwin.casino, main | "WarWin — Marketing" board |
| Telegram (designer bot account) | warwin.casino | posts to the Warwin team thread only when Edgar says so |
| Agent Vault | main | password vault (never export). Named in the 2026-11-16 export. The 2026-11-19 main-bot snapshot does not list it. Ask Edgar. |
| Composio | main | misc. Same note as Agent Vault. |
| Railway (skill) | Zappi staging | dev.zappi.money runs on server `railway-hikari`. The 17:10 addendum says the main bot has no Railway access. Do not connect it unless Edgar asks. |

Box state worth recreating: `/workspace/founder-move/` (tracker.md, log.md), `/home/box/agent-data/rail-watch/` (rail snapshot), `/workspace/warwin/` (exports, routine_state), `/workspace/site-audit/SETUP.md`, `/workspace/arman-watch/last_seen.json` (exists as of 2026-11-23 and was not reset on 2026-11-29; do not copy it into this repo; do not reset it; DM `D0CFX3D2TEZ`, #bots `C0CKZUSP03S`), `/workspace/bot-design-check/` (weekly JSON; first baseline 2026-11-23, no gate breaches), `/workspace/handoff/daily/` (daily sync snapshots).

## Status list 2026-12-17 (names only)

Added from the 2026-12-17 status list. Names only. No tokens. The older sections above were not rewritten.

- Twilio-docs: connected. It is a docs connector.
- Elevenlabs: needs auth.

## Status list 2026-12-18 (names only)

Added from the 2026-12-18 status list. Names only. No tokens. The older sections above were not rewritten.

- (2026-12-18) Railway appears in the connector status list and needs auth. Do not connect Railway unless Edgar asks.

## Status list 2026-12-22 (names only)

Added from the 2026-12-22 status list. Names only. No tokens. No emails. The older sections above were not rewritten.

Change vs 2026-12-21:
- Gmail: was "needs auth", now connected.
- Google-drive: new in the status list, connected.
- Google-calendar: new in the status list, connected.

Connected now: Gmail, Slack, Linear, zappi, Figma, contra, Trello, Twilio-docs, Google-drive, Google-calendar, GitHub, Origin.
Needs auth now: Outlook, zappi-plugin-staging, Elevenlabs, Railway, X (X plugin), Finance.

## Status list 2026-12-24 (names only)

Added from the 2026-12-24 status list. Names only. No tokens. No emails. The older sections above were not rewritten.

Change vs 2026-12-22:
- Vercel: new in the status list, needs auth.

Connected now: Gmail, Slack, Linear, zappi, Figma, contra, Trello, Twilio-docs, Google-drive, Google-calendar, GitHub, Origin.
Needs auth now: Outlook, zappi-plugin-staging, Elevenlabs, Railway, X (X plugin), Vercel, Finance.

## Status list 2026-12-27 (names only)

Added from the 2026-12-27 status list. Names only. No tokens. No emails. The older sections above were not rewritten.

Change vs 2026-12-24:
- zappi: was connected, now needs auth. The sign-in ended. Edgar has to sign in again. Do not reconnect it from this sync.
- zappi-plugin-staging: already needs auth. Left as it is.

Connected now: Gmail, Slack, Linear, Figma, contra, Trello, Twilio-docs, Google-drive, Google-calendar, GitHub, Origin.
Needs auth now: Outlook, zappi, zappi-plugin-staging, Elevenlabs, Railway, X (X plugin), Vercel, Finance.

## Status list 2026-12-30 (names only)

Added from the 2026-12-30 status list. Names only. No tokens. No emails. The older sections above were not rewritten.

Change vs 2026-12-29:
- contra: was connected on 2026-12-29, now needs auth. The sign-in ended. Edgar has to sign in again. Do not reconnect it from this sync.
- zappi: still needs auth. Left as it is.
- zappi-plugin-staging: still needs auth. Left as it is.

Connected now: Gmail, Slack, Linear, Figma, Trello, Twilio-docs, Google-drive, Google-calendar, GitHub, Origin.
Needs auth now: Outlook, zappi, zappi-plugin-staging, contra, Elevenlabs, Railway, X (X plugin), Vercel, Finance.
