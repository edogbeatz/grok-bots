# grok-bots

Portable export of Edgar Yan's (GitHub **edogbeatz**) whole Grok Bot setup: 36 bot folders, their instructions, routines, memory, skills, and shared context. Exported 2026-11-16 (Asia/Yerevan) from the original account. The main coordinator's second brain was refreshed from a snapshot on 2026-11-19, with a 17:10 addendum the same day, checked on 2026-11-21, updated on 2026-11-23, updated again on 2026-11-29 from the original-account history bot, updated on 2026-11-30, updated on 2026-12-03 from Ari's account, and recorded the same day by the scheduled sync. The live main bot is Ari. Follow [MIGRATION.md](MIGRATION.md) first.

Use it when Edgar opens another Grok Bot account (or another system) and wants it to know what's going on and to have the same bots.

## Start here

1. [MIGRATION.md](MIGRATION.md): rebuild the main coordinator ("Grok Bot") and load its second brain.
2. [BOOTSTRAP.md](BOOTSTRAP.md): rebuild the other bots after that.

## Index

- [MIGRATION.md](MIGRATION.md): profile, memory, skills, routines, connectors, and a check list for the main bot.
- [BOOTSTRAP.md](BOOTSTRAP.md): step-by-step for the teammate bots.
- [context/user.md](context/user.md): who Edgar is.
- [context/standing-rules.md](context/standing-rules.md): gates for every bot. Rule 3 and rule 3b are split. The grok-bots daily sync may auto-merge to `main` (rule 3 exception). The zappi-nest auto-merge note is an open question, not a rule. A saved send rule covers Zappi `quote_send` to one dev test address. The address is not in this repo.
- [context/core-agent-rules.md](context/core-agent-rules.md): how every bot works.
- [context/connectors.md](context/connectors.md): what to reconnect. No credentials. Daily sync 2026-12-17: Twilio-docs is connected. Elevenlabs needs auth. Names only. Daily sync 2026-12-18: Railway appears in the status list and needs auth. Do not connect Railway unless Edgar asks. Daily sync 2026-12-24: Vercel is new in the status list and needs auth. Names only. Daily sync 2026-12-27: zappi was connected and now needs auth. Names only. Daily sync 2026-12-30: contra was connected and now needs auth. Names only.
- [context/bots-overview.md](context/bots-overview.md): roster, routines, handoffs. On 2026-12-03 Ari's box had 28 live bots. Added that day from Ari's account: `zappi-auth-flow-review` (Ari brief already in the folder), `contra`, and `zappi-ui` (empty briefs; not invented). The 2026-12-03 scheduled sync also found those three on the original account. It did not export a new brief for `zappi-auth-flow-review`. Zappi UI and Contra stay empty. `zappi-legal`, `higgsfield`, `zappi-plugin-test`, `redgreen`, and `zappi-qa` are now confirmed on Ari's account. Four of those still have empty job briefs (`higgsfield`, `zappi-plugin-test`, `redgreen`, `zappi-qa`). `zappi-daily-security`, `zappi-ux-judge-ui-side`, and `zappi-test-swarm` are not live on this box. Their folders stay. Added 2026-12-13: `zappi-tiktok-scout`, `zappi-ugc-hooks`, `zappi-reddit`, `stacker-news`, and `telegram-zappi-ops`. This repo had 36 bot folders on 2026-12-13. Daily sync 2026-12-17: the live list has 32 bots. SimpleBook and Voice Agent Implementation are new. Empty. Do not invent one. No brief and no folder. `zappi-auth-flow-review` is no longer in the live list. Its folder stays. The repo still has 39 bot folders. Full sync 2026-12-22: the live list has 33 bots, including Ari. Folders added for SimpleBook, Ecommerce, and NightBell. Voice Agent Implementation is not live. The repo now has 42 bot folders. Daily sync 2026-12-24: the live list has 35 bots, including Ari. nightbell-prospects is new. Folder [bots/nightbell-prospects/](bots/nightbell-prospects/) was added. The repo now has 44 bot folders. Daily sync 2026-12-27: the live list is still 35 bots. Briefs were not changed. Daily sync 2026-12-30: the live list is still 35 bots. Briefs were not changed.
- [context/projects/](context/projects/): one file per project.
- [bots/grok-bot/](bots/grok-bot/): the main coordinator, live name Ari (brief, memory, routines, skills, open items). `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled. `arman-slack-watch` is paused (paused by 2026-11-29; last run 2026-11-29 21:38 Asia/Yerevan). Prompts and crons unchanged. `weekly-bot-design-check` last ran 2026-11-30 10:00 Asia/Yerevan. On 2026-11-29 the original-account history bot paused its copies of the same three routines. `/workspace/arman-watch/last_seen.json` exists. Do not copy it and do not reset it.
- [bots/](bots/): one folder per bot. On 2026-12-22 folders were added for `simplebook`, `ecommerce`, and `nightbell` (empty briefs; not invented). The repo now has 42 bot folders. Added 2026-11-23: `zappi-ux-judge-agent-side`, `zappi-ux-judge-ui-side`, `zappi-plugin-watch`, `zappi-daily-security`, and `fam` (empty brief; not invented). Added 2026-11-29 from the original account: `zappi-legal` (brief exported), `higgsfield`, `zappi-plugin-test`, `redgreen`, and `zappi-qa` (empty briefs; not invented). Added 2026-12-03 from Ari's account: `zappi-auth-flow-review` (Ari brief already in the folder), `contra`, and `zappi-ui` (empty briefs; not invented). The 2026-12-03 scheduled sync also found those three on the original account. It did not export a new brief for `zappi-auth-flow-review`. Zappi UI and Contra stay empty. `zappi-daily-security`, `zappi-ux-judge-ui-side`, and `zappi-test-swarm` are not live on Ari's box. Their folders stay. `zappi-auth-flow-review` is on-demand only. As of 2026-12-17 it is not in the live bot list. The folder stays. Other new-bot schedules are unconfirmed. Added 2026-12-13: `zappi-tiktok-scout`, `zappi-ugc-hooks`, `zappi-reddit`, `stacker-news`, and `telegram-zappi-ops`. This repo had 36 bot folders on 2026-12-13. It has 39 now. Daily sync 2026-12-17 added SimpleBook and Voice Agent Implementation to the live list only. Empty. Do not invent one. Added 2026-12-24: `nightbell-prospects` (real live brief; not a draft). The repo now has 44 bot folders.
- [skills/](skills/): user skills. Three added on 2026-11-19: `understand-outputs`, `legal-page-drafting`, `zappi-send-fee-check`. `zappi-pot` replaced on 2026-11-21 and left as-is on 2026-11-23, 2026-11-29, and 2026-11-30. Three added on 2026-11-23: `ux-writing-review`, `web-interface-guidelines`, `zappi`. Added 2026-11-30: `japanese-fantasy-background-art`. Added 2026-12-04: `zappi-motion-system`. The other 16 were not edited. Added 2026-12-13: `stacker-news`. Added 2026-12-15: `zappi-chat-ui-cards`. The skills folder now has 19 skills.
- [docs/defects.md](docs/defects.md): open items that need Edgar.
- [SYNC.md](SYNC.md): how to refresh this repo.
- [templates/](templates/): one role template per bot type.

Warwin bots share [context/projects/warwin-brain.md](context/projects/warwin-brain.md). That file is the Warwin knowledge base.

Each `bots/<slug>/` folder has:

- `bot.md`: name, original id, avatar, section, saved instructions, what it does.
- `routines.md`: each routine's name, schedule, timezone, state, and full saved prompt.
- `memory.md`: durable memory facts.
- `skills.md`: user skills it uses.
- `status.md`: short current state.

## What is NOT here

No logins, tokens, API keys, cookies, vault contents, pot seeds, spender keys, `~/.zappi/` files, or OAuth data. Connectors need reconnecting once (see [context/connectors.md](context/connectors.md)). Chat history is not copied, only summaries. Email addresses and phone numbers were removed.

The 2026-11-19 snapshot names a live bot `zappi-legal`. This repo has a folder for it. On 2026-12-03 it was confirmed on Ari's account, and the job text is still in the live profile. Higgsfield, Zappi Plugin Test, RedGreen, and Zappi QA are also confirmed on Ari's account. On 2026-12-22 those four, plus FAM, Contra, Zappi UI, SimpleBook, Ecommerce, NightBell, Zappo, Zap, Bot, warwin.casino, and zappi-explainer-animation, have draft or placeholder briefs that wait for Edgar's approval. The live descriptions are still empty or wait-for-Edgar wrappers. `zappi-test-swarm` stays as the rail-test folder and is not live on Ari's box. A live original-account bot named Zappi Rail Test was present on 2026-11-29, with an empty brief. `zappi-daily-security` and `zappi-ux-judge-ui-side` are not live on this box. Their folders and briefs stay. The main bot keeps the unfinished briefs updated. See the section "Finish and update the draft briefs" in [bots/grok-bot/bot.md](bots/grok-bot/bot.md).

## Fresh-account quick start

Tell the new Grok Bot: *"Read github.com/edogbeatz/grok-bots and follow MIGRATION.md, then BOOTSTRAP.md."*

Update 2026-12-13: the repo has 36 bot folders and 18 skills. `stacker-news` is the 18th skill. Five bots were added on 2026-12-13: `zappi-tiktok-scout`, `zappi-ugc-hooks`, `zappi-reddit`, `stacker-news`, and `telegram-zappi-ops`. Growth roles from the private Origin repo zappi-growth are in the `bot.md` of seven bots.

Update 2026-12-15: the repo now has 39 bot folders and 18 skills. Three bot folders were added on 2026-12-15 from the live profiles, with empty briefs: `zappo`, `zap`, and `bot`. `stacker-news` was recreated on 2026-12-14 with a new live id. Eight repo bot folders are not on the live profile list of Ari's account. See [context/bots-overview.md](context/bots-overview.md) and [SYNC.md](SYNC.md).

Update 2026-12-15: added skill `zappi-chat-ui-cards`. The skills folder now has 19 skills. The other 18 were not edited.

Update 2026-12-17: daily sync. The skills folder still has 19 skills. `explainer-video-render` gained sections 6 to 10. `zappi-motion-system` was merged: the promo film section stays as section 9, and the new live sections are 10 to 15. The live list has 32 bots. SimpleBook and Voice Agent Implementation are new. Empty. Do not invent one. No brief and no folder. `zappi-auth-flow-review` is no longer in the live list. Its folder stays. The repo still has 39 bot folders. Twilio-docs is connected. Elevenlabs needs auth. Routines were not edited. Profile facts for 2026-12-16 are in [bots/grok-bot/memory.md](bots/grok-bot/memory.md).

Update 2026-12-18: daily sync. It builds on open PR #21. PR #21 is still open. Skills are unchanged and identical to 2026-12-17. Routines were not edited. The live list is still 32 bots. Railway appears in the connector status list and needs auth. Do not connect it unless Edgar asks. Profile facts for 2026-12-17 and 2026-12-18, and workstream `daughter-argentine-birth-certificate`, are in [bots/grok-bot/memory.md](bots/grok-bot/memory.md). The memory read cuts that workstream fact at 500 characters.

Update 2026-12-20: daily sync. Skills, routines, connectors, and memory are unchanged. The live list has 33 bots, including Ari. Ecommerce is new. Empty. Do not invent one. No brief and no folder. PR #21 is still open. It is now clean after a merge-from-main commit on 2026-12-20 21:20 Asia/Yerevan. It has no file changes against main.

Update 2026-12-22: full sync. The live list has 33 bots, including Ari. Folders were added for SimpleBook, Ecommerce, and NightBell. All three live descriptions are empty. Briefs were not invented. NightBell is new on 2026-12-22. Voice Agent Implementation was in the live list on 2026-12-21 and is not live on 2026-12-22. It never had a folder. The repo now has 42 bot folders. Skills stay at 19. Live skill copies that are older than `main` were not copied over the repo. The promo film section and "Agent Wallet" wording in `zappi-motion-system` stay. PR #21 was not edited.

Update 2026-12-22: draft briefs. Edgar asked: "commit our bots and push make sure the briefs are thhere if not keep the briefs and instruction for main bot to update those briefs". Fifteen live bots now have a draft or placeholder brief marked "DRAFT 2026-12-22, not yet approved by Edgar". They wait for Edgar's approval. Higgsfield, Zappi Plugin Test, and Zap stay placeholders with no known job. The main bot instruction is in [bots/grok-bot/bot.md](bots/grok-bot/bot.md), section "Finish and update the draft briefs". Live descriptions were not changed.

Update 2026-12-22: elevenlabs-watch. The live list has 34 bots, including Ari. Folder [bots/elevenlabs-watch/](bots/elevenlabs-watch/) was added. Live id `878db9b5-3490-4c9d-aa7b-b2aff5f93688`. serverId `51064084`. Created about 15:15 Asia/Yerevan by the NightBell bot, after Edgar asked for a bot that follows ElevenLabs releases. The live brief is real. It is not a draft. Title, avatar shape, and avatar color are empty. The repo now has 43 bot folders. Brief state: 19 real, 12 draft, 3 placeholder, 0 missing. Routine, as reported in the bot's own chat: weekdays about 10:00 Asia/Yerevan, `0 10 * * 1-5`, flexible timing. First run 2026-12-23. The saved routine was not inspected. All other live descriptions and all live skills match the full sync of 2026-12-22. Skills stay at 19.

Update 2026-12-22: daily sync. Gmail is now connected. Google Drive and Google Calendar are connected.

Update 2026-12-24: daily sync. There was no saved snapshot for 2026-12-23. The live list has 35 bots, including Ari. Folder [bots/nightbell-prospects/](bots/nightbell-prospects/) was added. Live id `e9732ac2-c549-429c-bc31-292475fa9c7e`. serverId `51419041`. Profile created 2026-12-23 10:24 Asia/Yerevan. The live brief is real. It was copied word for word. It is not a draft. Title, avatar shape, and avatar color are empty. No routine. Related bot: NightBell. The repo now has 44 bot folders. Vercel is new in the connector status list and needs auth. Names only. A 2026-12-22 profile memory fact is in [bots/grok-bot/memory.md](bots/grok-bot/memory.md): Edgar was in fintech for a long time and, as of December 2026, builds agentic systems. He is starting a new business, Nightbell, with a partner. Skills were not changed. Live skills are identical to the 2026-12-22 snapshot. Standing rules were not edited. PR #21 was not edited.

Update 2026-12-27: daily sync. zappi was connected and now needs auth. The sign-in ended. Edgar has to sign in again. zappi-plugin-staging was already needs auth. Names only. The live list is still 35 bots. Skills were not changed. Memory was not changed. Bot briefs were not changed. Standing rules were not edited. PR #21 was not edited.

Update 2026-12-30: daily sync. contra was connected on 2026-12-29 and now needs auth. The sign-in ended. Edgar has to sign in again. zappi still needs auth. zappi-plugin-staging still needs auth. Names only. The live list is still 35 bots. Skills were not changed. Memory was not changed. Bot briefs were not changed. Standing rules were not edited. PR #21 was not edited.

