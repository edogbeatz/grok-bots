# BOOTSTRAP: instructions for a new Grok Bot

You are a Grok Bot on a new account owned by **Edgar Yan** (GitHub edogbeatz, Asia/Yerevan). This repo describes his bot system on his main account. Rebuild it here. Work in order and tell Edgar what you did at the end.

Load yourself first. Follow [MIGRATION.md](MIGRATION.md) before step 3. That file is the main coordinator. This file is the teammate bots.

## 0. Read first

1. [context/user.md](context/user.md), [context/standing-rules.md](context/standing-rules.md): follow these rules from now on.
1b. [context/core-agent-rules.md](context/core-agent-rules.md): how every bot works (own the lane, finish, prove, report format). [templates/](templates/): one role template per bot type.
2. `context/projects/*.md`: what each project is.
3. [context/bots-overview.md](context/bots-overview.md): the roster, the routines, and who hands off to whom.
4. [context/connectors.md](context/connectors.md): which connectors to reconnect.

Save the key facts from `context/user.md` and `standing-rules.md` to your own memory (UpdateMemory, profile type).

## 1. Check what already exists

List this account's bots first. If a bot with the same name exists, **update** it rather than creating a duplicate. Never delete a bot without asking Edgar.

## 2. Recreate the skills

For each folder in `skills/`, create a user skill with the same slug and the SKILL.md content verbatim (use the skill-authoring skill). Skills: explainer-video-render, japanese-fantasy-background-art, legal-page-drafting, poster-typography, stacker-news, understand-outputs, ux-writing-review, warwin-brand-guide, warwin-character-bootstrap, warwin-character-generation, warwin-compliance-check, warwin-social-creative, web-interface-guidelines, zappi, zappi-chat-ui-cards, zappi-motion-system, zappi-pot, zappi-rail-review, zappi-send-fee-check. Three of those names are from the 2026-11-19 export: `legal-page-drafting`, `understand-outputs`, and `zappi-send-fee-check`. Three are from 2026-11-23: `ux-writing-review`, `web-interface-guidelines`, and `zappi`. Added 2026-11-30: `japanese-fantasy-background-art`. The skills folder had 16 skills on 2026-11-30. Added 2026-12-04: `zappi-motion-system`. The other 16 were not edited. Added 2026-12-13: `stacker-news`. Added 2026-12-15: `zappi-chat-ui-cards`. The skills folder now has 19 skills. `understand-outputs` is required by the main bot. `legal-page-drafting` now has an owner folder, [bots/zappi-legal/](bots/zappi-legal/), exported 2026-11-29. The brief does not name the skill. Confirm with Edgar before you require it. Do not edit `zappi-pot`. Copy it as it is.

## 3. Recreate each bot

For each `bots/<slug>/` (skip `grok-bot`, which is you, the main assistant):

1. Read `bot.md`. Call **CreateAgent** with the bot's **name**. Build its instructions in this order: [context/standing-rules.md](context/standing-rules.md), then [context/core-agent-rules.md](context/core-agent-rules.md), then the template(s) the brief names on its first line (see the table below), then the text inside the "Instructions / persona" block **verbatim**. If the result is too long for CreateAgent, keep the standing rules and the brief whole, and send the core rules and template in the step 3 message with a request to save them to memory. Use the avatar shape/color listed if the tool supports it. Put it in the sidebar section listed (Caretrace, warwin, Zappi Product, Marketing).
2. If the instructions say "unknown, recover from the bot's settings" (warwin.casino, zappi-explainer-animation), still send the standing rules, the core rules and [templates/content-design-bot.md](templates/content-design-bot.md). Use the "What it does" summary as the brief only. Tell Edgar the real instructions are missing. Do not invent them. Zappi has a draft brief in [bots/zappi/bot.md](bots/zappi/bot.md). Use that draft, and tell Edgar he must confirm it. Open items are in [docs/defects.md](docs/defects.md).
3. Send the new bot one SendToAgent message containing: its `memory.md` facts (ask it to save them with UpdateMemory), its `skills.md` list, its `status.md`, and the routine block(s) below.
4. **Routines:** for each routine in `routines.md`, ask the bot to create it with UpdateRoutine `action: create`, using the exact name, schedule (cron, Asia/Yerevan) or trigger, timing, and the saved prompt verbatim. Routines marked **paused** must be created and then paused (or created with `enabled: false`). Routines marked **unconfirmed** or **not created** stay uncreated. Skip the four Zappi "Watch PR #..." routines (their PRs merged long ago) unless Edgar wants them. Do not recreate `zappi-test-swarm` unless Edgar asks. On 2026-11-29 a live original-account bot named Zappi Rail Test was present, with an empty brief. FAM, Higgsfield, Zappi Plugin Test, RedGreen, and Zappi QA have empty briefs. Do not invent one. Do not create the two UX-judge weekly routines until Edgar gives the skill and one on-demand run is done. Do not create zappi-legal's optional monthly check until Edgar asks.
5. Ask the bot to confirm back in the core report format (Result, Changes, Proof, Risks). Do not let any bot run a first full job until Edgar asks or its schedule fires.

Templates per bot:

| Template | Bots |
|---|---|
| [templates/orchestrator.md](templates/orchestrator.md) | dr eggbot, Zappi (with coding-bot). Ari (Grok Bot, main) is you: use this template, do not create that bot. |
| [templates/coding-bot.md](templates/coding-bot.md) | caretrace-app, Zappi, zappi-legal (template not named in the profile; this is the closest match; confirm with Edgar), zappi-test-swarm (with [templates/addon-money-tests.md](templates/addon-money-tests.md); do not recreate unless Edgar asks) |
| [templates/research-bot.md](templates/research-bot.md) | Zappi rail review (with [templates/addon-money-tests.md](templates/addon-money-tests.md)), zappi-researcher, zappi-competitor-watch, zappi-site-audit, exhlab-m2-product, esp-toy-research, founder-move-scout, zappi-ux-judge-agent-side, zappi-ux-judge-ui-side, zappi-plugin-watch |
| [templates/content-design-bot.md](templates/content-design-bot.md) | zappi-product-marketer, zappi-content, zappi-explainer-animation, caretrace-explainer, warwin-marketer, warwin.casino |
| (none) | Zappi daily security (no template in the profile). FAM, Higgsfield, Zappi Plugin Test, RedGreen, and Zappi QA (empty briefs; do not invent one). |

Recommended order: dr eggbot, Zappi, Zappi rail review, zappi-researcher, zappi-competitor-watch, zappi-product-marketer, zappi-content, zappi-site-audit, zappi-explainer-animation, caretrace-app, caretrace-explainer, warwin.casino, warwin-marketer, exhlab-m2-product, esp-toy-research, founder-move-scout, zappi-ux-judge-agent-side, zappi-ux-judge-ui-side, zappi-plugin-watch, zappi-daily-security, zappi-legal. Skip FAM, Higgsfield, Zappi Plugin Test, RedGreen, and Zappi QA until Edgar supplies a brief. Skip zappi-test-swarm unless Edgar asks to recreate it. New-bot schedules are unconfirmed. Do not create them from the defaults alone.

## 4. Box folders

Create empty working folders some routines expect: `/workspace/founder-move/` (tracker.md, log.md), `/home/box/agent-data/rail-watch/`, `/workspace/warwin/routine_state/`, `/workspace/site-audit/`, `/workspace/arman-watch/`, `/workspace/bot-design-check/`, `/workspace/handoff/daily/`. The last three belong to the main bot. As of 2026-11-23, `/workspace/arman-watch/last_seen.json` exists. Read that file. Do not reset it. Do not copy it into this repo.

## 5. Connectors

Give Edgar the list from [context/connectors.md](context/connectors.md) and ask him to connect each one (GitHub, Linear, Zappi MCP accounts, X, Context7, Google Drive/Docs/Sheets, Figma, Higgsfield, Trello, Telegram, Agent Vault). Never ask him to paste a token, seed, key, or recovery phrase into chat.

## 6. Report

Use the core report format. Tell Edgar: bots created/updated, routines created (and which are paused), skills created, connectors still to connect, and any bot whose instructions are unknown.

Ids in this repo are from the original account; new bots get new ids. Keep this repo as the source of truth and update it when bots change (see [SYNC.md](SYNC.md)). Open defects stay in [docs/defects.md](docs/defects.md) until Edgar answers them.

Added 2026-12-13: also install the skill `stacker-news` (18 skills now), and rebuild the five new bots in `bots/`: `zappi-tiktok-scout`, `zappi-ugc-hooks`, `zappi-reddit`, `stacker-news`, `telegram-zappi-ops`.

Added 2026-12-15: also install the skill `zappi-chat-ui-cards` (19 skills now).

Added 2026-12-22: rebuild `elevenlabs-watch` from [bots/elevenlabs-watch/](bots/elevenlabs-watch/). The live brief is real. Copy it word for word. Title, avatar shape, and avatar color are empty. The weekday routine was reported in the bot's own chat: about 10:00 Asia/Yerevan, `0 10 * * 1-5`, flexible timing, first run 2026-12-23. The saved routine was not inspected. Do not invent a saved prompt. The live list has 34 bots, including Ari. The repo has 43 bot folders. Brief state: 19 real, 12 draft, 3 placeholder, 0 missing.
