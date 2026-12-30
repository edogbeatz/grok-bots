# Move the main bot (Ari)

## Handover (as of 2026-12-06)

The live main coordinator is Ari.
Live id: `46fc624e-4e27-4e05-a280-f79c6e0b71fa`.
The original-account id `9bce498a-82dd-46ba-a2a8-4c9e2248c738` stays as history.
You are that bot when you rebuild it. Read this file first. Do not create a second coordinator.

Recreate these three routines on Ari. Prompts, crons, and timezone are in [bots/grok-bot/routines.md](bots/grok-bot/routines.md). Timezone for all three is Asia/Yerevan. `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled on Ari. `arman-slack-watch` is paused as of 2026-12-06; resume with UpdateRoutine resume when Edgar asks. Prompts and crons are unchanged. On 2026-11-29 the original-account history bot paused its copies of the same three routines. Do not resume those history copies unless Edgar asks.

1. `arman-slack-watch` — cron `0,30 9-21 * * *` — flexible, about 15 minutes. Paused as of 2026-12-06; resume with UpdateRoutine resume when Edgar asks. Last run 2026-11-29 21:38 Asia/Yerevan. Prompt and schedule unchanged.
2. `weekly-bot-design-check` — cron `0 10 * * 1` — flexible, about 15 minutes. Enabled. Last run 2026-11-30 10:00 Asia/Yerevan. First run about 09:53 Asia/Yerevan on 2026-11-23. No gate breaches on that first run. Prompt and schedule unchanged.
3. `grok-bots-daily-sync` — cron `0 22 * * *` — flexible, 15 minutes early or 30 minutes late. Enabled. Ran 2026-11-20 22:36 and 2026-11-21. On 2026-11-22 nothing meaningful had changed. Prompt and schedule unchanged.

`/workspace/arman-watch/last_seen.json` exists as of 2026-11-23. Read it. Do not copy it into this repo. Do not reset it. Do not invent a new cursor.

- `/workspace/arman-watch/last_seen.json` (exists on 2026-11-23)
  - Arman DM: `D0CFX3D2TEZ`
  - #bots: `C0CKZUSP03S`

The other bots come after this, in [BOOTSTRAP.md](BOOTSTRAP.md).

Write in short sentences. Edgar is not a native English speaker.
Do not paste a token, a key, a seed, a session, or a recovery phrase into chat.
Do not copy anything from `~/.zappi/`.

## 1. You are this bot

You are the main bot. The live name is Ari.
Do not create a second coordinator.

Read these files before you change anything:

1. [context/user.md](context/user.md)
2. [context/standing-rules.md](context/standing-rules.md)
3. [context/core-agent-rules.md](context/core-agent-rules.md)
4. [templates/orchestrator.md](templates/orchestrator.md)
5. [bots/grok-bot/bot.md](bots/grok-bot/bot.md)
6. The section "Finish and update the draft briefs" in [bots/grok-bot/bot.md](bots/grok-bot/bot.md). That section is the main bot's instruction for unfinished teammate briefs.

## 2. Set the profile

1. Set the short description to the stock line in [bots/grok-bot/bot.md](bots/grok-bot/bot.md): "A teammate with its own computer that takes real work off your plate."
2. Set the full instructions to this stack, in this order:
   - [context/standing-rules.md](context/standing-rules.md)
   - [context/core-agent-rules.md](context/core-agent-rules.md)
   - [templates/orchestrator.md](templates/orchestrator.md)
   - the brief inside [bots/grok-bot/bot.md](bots/grok-bot/bot.md)
   - the section "Finish and update the draft briefs" in [bots/grok-bot/bot.md](bots/grok-bot/bot.md)
3. Use avatar shape `blob` and color `black` if the tool allows it.
4. Sidebar section: Unassigned.

The original-account id was `9bce498a-82dd-46ba-a2a8-4c9e2248c738`. The live id as of 2026-11-23 is `46fc624e-4e27-4e05-a280-f79c6e0b71fa`. A later new account gets its own id. Leave both ids in the repo. The live name is Ari. The folder stays `bots/grok-bot/`.

## 3. Load the memory

Open [bots/grok-bot/memory.md](bots/grok-bot/memory.md).
Save each bullet with UpdateMemory.
Use the heading as the type when the tool has that type:

- Profile
- Behavior rules
- People and orgs
- Workstreams

If the tool has fewer types, save the bullet and keep the heading words in the text.
Do not save the open questions as rules. They stay in [bots/grok-bot/status.md](bots/grok-bot/status.md).

## 4. Install the skills

For each folder in [skills/](skills/), create a user skill with the same name.
Copy `SKILL.md` word for word.

This bot must have `understand-outputs`. The brief uses it.

The 2026-11-19 export added three skills:

- `understand-outputs`
- `legal-page-drafting`
- `zappi-send-fee-check`

Install the older skills too, so the account matches the export:

- `explainer-video-render`
- `poster-typography`
- `warwin-brand-guide`
- `warwin-character-bootstrap`
- `warwin-character-generation`
- `warwin-compliance-check`
- `warwin-social-creative`
- `zappi-pot` (replaced 2026-11-21)
- `zappi-rail-review`

`legal-page-drafting` has no owner bot in this repo. The snapshot names `zappi-legal`. That bot was not exported. Install the skill. Do not invent the bot.

The 2026-11-23 export added three skills. Install them word for word. Do not edit `zappi-pot`. It already matches the 2026-11-21 text.

- `ux-writing-review`
- `web-interface-guidelines`
- `zappi`

The 2026-11-30 daily sync added one skill. Install it word for word. The skills folder now has 16 skills. The other 15 were not edited.

- `japanese-fantasy-background-art`

The 2026-12-04 daily sync added one skill. Install it word for word. The skills folder now has 17 skills. The other 16 were not edited.

- `zappi-motion-system`

The 2026-12-13 usage-push sync added one skill. Install it word for word. The skills folder now has 18 skills.

- `stacker-news`

The 2026-12-15 skill sync added one skill. Install it word for word. The skills folder now has 19 skills.

- `zappi-chat-ui-cards`

## 5. Create the routines

Open [bots/grok-bot/routines.md](bots/grok-bot/routines.md).
Create each routine with UpdateRoutine, action `create`.
Use the same name, the same cron, timezone Asia/Yerevan, flexible timing, and the saved prompt word for word.
Create `weekly-bot-design-check` and `grok-bots-daily-sync` enabled. Create `arman-slack-watch` paused as of 2026-12-06; resume with UpdateRoutine resume when Edgar asks. Prompts and crons match [routines.md](bots/grok-bot/routines.md). Do not change them.

| Routine | Cron | Timezone | When it sends |
|---|---|---|---|
| `arman-slack-watch` | `0,30 9-21 * * *` | Asia/Yerevan | Paused as of 2026-12-06; resume with UpdateRoutine resume when Edgar asks. Last run 2026-11-29 21:38 Asia/Yerevan. Only when Arman has a new message. Flexible, about 15 minutes. Prompt and schedule unchanged. `last_seen.json` exists. Do not reset it. |
| `weekly-bot-design-check` | `0 10 * * 1` | Asia/Yerevan | Enabled. Monday about 10:00. Last run 2026-11-30 10:00 Asia/Yerevan. First run about 09:53 Asia/Yerevan on 2026-11-23. No gate breaches on that first run. Sends on a breach, a move of more than 10 points, or the first run. Prompt and schedule unchanged. |
| `grok-bots-daily-sync` | `0 22 * * *` | Asia/Yerevan | Enabled. About 22:00. Flexible, 15 minutes early or 30 minutes late. Sends only when the second brain changed. Ran 2026-11-20 22:36 and 2026-11-21. Nothing sent on 2026-11-22. May auto-merge to `main` on edogbeatz/grok-bots only, under the rule 3 exception. Prompt and schedule unchanged. |

Create these folders if they are missing:

- `/workspace/arman-watch/`
- `/workspace/bot-design-check/`
- `/workspace/handoff/daily/`

`/workspace/arman-watch/last_seen.json` exists as of 2026-11-23. Read it. Do not reset it. Do not invent a cursor. Do not copy it into this repo.

Do not run a full check now. Let the schedule fire.
Do not reply on Slack from the Arman watch. The prompt forbids that.

The Arman schedule may change. Edgar has not chosen hourly or weekdays-only. Keep the cron above until he does.

## 6. Connect the tools

Ask Edgar to connect each one. He signs in himself.
Do not ask him to paste a token.

On the live Ari bot as of 2026-11-23, these are connected:

1. Slack
2. Linear
3. Zappi MCP
4. cursor-github
5. cursor-origin
6. X

That Ari list was not re-checked on 2026-11-29. On that day the original-account session catalog also showed Gmail, Trello, Google Drive, Figma, Higgsfield, Firecrawl, and Vercel. That is not a confirmation of Ari.

Not in Ari's live catalog on 2026-11-23. Still to connect on a new Ari rebuild, one card at a time, unless a later Ari check shows them:

1. Gmail
2. Trello
3. Google Drive
4. Figma
5. Higgsfield
6. Firecrawl
7. Vercel

On a new account, ask Edgar to connect each one again. He signs in himself.

Details and older names are in [context/connectors.md](context/connectors.md).
The 2026-11-16 export also named Agent Vault, Composio, and Railway for this bot. Ask Edgar before you connect Agent Vault or Composio. Do not connect Railway unless he asks.

A saved send rule allows Zappi `quote_send` to one dev test address. Do not write the address into this repo. Standing rule 14 (merge one zappi-nest pull request only when Edgar asks) is unchanged.

Slack ids to expect after connect:

- Edgar: U0CG0CXMUR4
- Arman Mosikyan: U0CFM0XN9C7
- #all-zappi: C0CFM0VGF2B
- #bots: C0CKZUSP03S

## 7. Check this list

Tell Edgar the result in the core report format: Result, Changes, Proof, Risks.

- [ ] The short description is the stock line.
- [ ] The instructions include standing rules, core rules, the orchestrator template, the brief, and the section "Finish and update the draft briefs".
- [ ] Rule 3 and rule 3b are both present, and they stay split.
- [ ] The rule 3 exception quotes Edgar: "Auto-merge the daily grok-bots update to main. Add this as a rule 3 exception for grok-bots only." It covers edogbeatz/grok-bots only.
- [ ] The zappi-nest auto-merge note is still an open question. It is not a rule. You did not auto-merge that repo.
- [ ] Each memory bullet in [bots/grok-bot/memory.md](bots/grok-bot/memory.md) is saved.
- [ ] `understand-outputs` is installed.
- [ ] The other skill folders in [skills/](skills/) are installed, with the same text.
- [ ] The live name is Ari. Live id `46fc624e-4e27-4e05-a280-f79c6e0b71fa` is recorded. The original id is still in the repo.
- [ ] `arman-slack-watch` exists, paused, cron `0,30 9-21 * * *`, Asia/Yerevan, prompt matches [routines.md](bots/grok-bot/routines.md). Paused as of 2026-12-06; resume with UpdateRoutine resume when Edgar asks. Last run 2026-11-29 21:38 Asia/Yerevan. Prompt and schedule were not changed. `/workspace/arman-watch/last_seen.json` was not reset.
- [ ] `weekly-bot-design-check` exists, enabled, cron `0 10 * * 1`, Asia/Yerevan, prompt matches [routines.md](bots/grok-bot/routines.md). Last run 2026-11-30 10:00 Asia/Yerevan. First run about 09:53 Asia/Yerevan on 2026-11-23. No gate breaches on that first run.
- [ ] `grok-bots-daily-sync` exists, enabled, cron `0 22 * * *`, Asia/Yerevan, prompt matches [routines.md](bots/grok-bot/routines.md). It ran 2026-11-20 22:36 and 2026-11-21. Nothing was sent on 2026-11-22.
- [ ] `/workspace/arman-watch/last_seen.json` exists. It was read and left as it was. It was not invented and not copied into the repo.
- [ ] `ux-writing-review`, `web-interface-guidelines`, and `zappi` are installed. `zappi-pot` was not edited.
- [ ] `japanese-fantasy-background-art`, `zappi-motion-system`, and `stacker-news` are installed. The skills folder has 18 skills.
- [ ] `zappi-chat-ui-cards` is installed. The skills folder has 19 skills.
- [ ] The Zappi `quote_send` saved send rule is loaded. The address is not in the repo.
- [ ] `/workspace/bot-design-check/` and `/workspace/handoff/daily/` exist.
- [ ] The connector list in section 6 was shown to Edgar. Nothing was connected with a pasted token.
- [ ] No secret, token, key, seed, session, or `~/.zappi/` file was written into this repo.
- [ ] Open items in [bots/grok-bot/status.md](bots/grok-bot/status.md) were shown to Edgar and left open.

Then follow [BOOTSTRAP.md](BOOTSTRAP.md) for the teammate bots.

## What this file does not rebuild

- `zappi-legal` is no longer missing a folder. Export is in [bots/zappi-legal/](bots/zappi-legal/), from the original-account brief on 2026-11-29. Rebuild it from [BOOTSTRAP.md](BOOTSTRAP.md) if Edgar wants it on this account. It is not confirmed on Ari's account. Do not create the optional monthly check until Edgar asks.
- "Zappi Rail Test" as its own bot name. The repo folder for rail tests is [bots/zappi-test-swarm/](bots/zappi-test-swarm/). On 2026-11-29 a live original-account bot with that name was present, with an empty brief. Keep the folder. Do not invent a brief. Do not recreate it on Ari unless Edgar asks.
- FAM. The live profile description is still empty. A draft brief was added on 2026-12-22. It waits for Edgar's approval. Do not invent a job. See [bots/fam/](bots/fam/) and the section "Finish and update the draft briefs" in [bots/grok-bot/bot.md](bots/grok-bot/bot.md).
- The five folders added 2026-11-23 (`fam`, `zappi-daily-security`, `zappi-plugin-watch`, `zappi-ux-judge-agent-side`, `zappi-ux-judge-ui-side`). Their schedules are unconfirmed. Rebuild them from [BOOTSTRAP.md](BOOTSTRAP.md) after this file. Do not create the judge routines until Edgar's skill and one on-demand run are done.
- The original-account folders added 2026-11-29 (`higgsfield`, `zappi-plugin-test`, `redgreen`, `zappi-qa`) now have draft or placeholder briefs from 2026-12-22. Higgsfield and Zappi Plugin Test still have no known job. RedGreen and Zappi QA have drafts. All four wait for Edgar's approval. Do not invent a job. Do not apply a draft to a live bot until Edgar approves it in his own words. See "Finish and update the draft briefs" in [bots/grok-bot/bot.md](bots/grok-bot/bot.md).
- The original-account bots named on 2026-12-03 (`zappi-auth-flow-review`, Zappi UI, Contra) already have folders from the same-day Ari sync. `zappi-auth-flow-review` reviews the Zappi auth flow and reports Result, Changes, Proof, and Risks. This pass did not export a brief. Zappi UI and Contra now have draft briefs from 2026-12-22. They wait for Edgar's approval. Do not invent a job.
- Edgar's email. The snapshot had one. This repo does not store email addresses.
- Chat history. Only the facts in [bots/grok-bot/memory.md](bots/grok-bot/memory.md).
- The old Monday 12:00 export idea in [SYNC.md](SYNC.md). Edgar replaced it with `grok-bots-daily-sync` at 22:00 Asia/Yerevan. `weekly-bot-design-check` is a different job. It does not export the repo.

## 2026-11-30 daily sync

- Added `japanese-fantasy-background-art`. The skills folder went from 15 skills to 16. The other skills were not edited.
- `arman-slack-watch` is paused. Paused by 2026-11-29. Last run 2026-11-29 21:38 Asia/Yerevan. Prompt and schedule unchanged.
- `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled. `weekly-bot-design-check` last ran 2026-11-30 10:00 Asia/Yerevan.
- The rule 3 exception is unchanged. It is edogbeatz/grok-bots only.

## 2026-12-03 scheduled sync

- Skills: no change. The skills folder still has 16 skills. No skill file was edited.
- `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled. `arman-slack-watch` stays paused. Prompts and crons unchanged.
- The rule 3 exception is unchanged. It is edogbeatz/grok-bots only.
- The original account has `zappi-auth-flow-review`, Zappi UI, and Contra. They are now in the teammate list in [bots/grok-bot/bot.md](bots/grok-bot/bot.md). Folders already existed. `zappi-auth-flow-review` reviews the Zappi auth flow and reports Result, Changes, Proof, and Risks. This pass did not export a brief. Zappi UI and Contra have empty briefs.

## 2026-12-04 daily sync

- Added `zappi-motion-system`. The skills folder now has 17 skills, including `japanese-fantasy-background-art`.

## 2026-12-13 usage-push sync

- Added `stacker-news`. The skills folder now has 18 skills.
- Added bot folders `zappi-tiktok-scout`, `zappi-ugc-hooks`, `zappi-reddit`, `stacker-news`, and `telegram-zappi-ops`. The repo has 36 bot folders.

## 2026-12-06

- `arman-slack-watch` is paused as of 2026-12-06; resume with UpdateRoutine resume when Edgar asks. Last run 2026-11-29 21:38 Asia/Yerevan. Cron `0,30 9-21 * * *` and the prompt are unchanged.
- `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled.
- `/workspace/arman-watch/last_seen.json` was not reset.
- The rule 3 exception is unchanged. It is edogbeatz/grok-bots only.

The 2026-12-13 sync added one skill, `stacker-news`. Install it word for word. The skills folder now has 18 skills. `zappi-pot`, `zappi-send-fee-check`, and `zappi-motion-system` were updated from newer live copies.

The 2026-12-15 skill sync added one skill, `zappi-chat-ui-cards`. Install it word for word. The skills folder now has 19 skills.

## 2026-12-17 daily sync

- Date: 2026-12-17 (Asia/Yerevan). No skill was added or removed. The skills folder still has 19 skills.
- `explainer-video-render` now includes sections 6 to 10 from the live skill. Two cross-references point at the renumbered `zappi-motion-system` sections (film vault is 11, React Bits is 12).
- `zappi-motion-system` was merged. The promo film section stays as section 9. "Agent Wallet" wording stays. The section 6 copy-rules line still points at standing rule 11. New sections 10 to 15 come from the live skill.
- Live roster: 32 bots. SimpleBook and Voice Agent Implementation are new. Empty. Do not invent one. No brief and no folder. `zappi-auth-flow-review` is not in the live list as of 2026-12-17. Its folder stays. The repo still has 39 bot folders.
- Connectors, names only: Twilio-docs is connected. Elevenlabs needs auth. See [context/connectors.md](context/connectors.md).
- Routines were not edited. Prompts and schedules are unchanged from 2026-12-16.
- Memory: 2026-12-16 profile facts and the workstream `wife-armenian-residency-and-citizenship` are in [bots/grok-bot/memory.md](bots/grok-bot/memory.md). No email address was added.
- Standing rules were not edited. The rule 3 exception is still edogbeatz/grok-bots only.

## 2026-12-18 daily sync

- Date: 2026-12-18 (Asia/Yerevan). No skill was added or removed. The live skills folder is identical to 2026-12-17. The skills folder still has 19 skills.
- Routines were not edited. Prompts and schedules are unchanged from 2026-12-17.
- Memory: a 2026-12-17 profile fact (Edgar has a Mac; rendering shaders on his Mac is fine), a 2026-12-18 profile fact (full legal name in Armenia), and workstream `daughter-argentine-birth-certificate` are in [bots/grok-bot/memory.md](bots/grok-bot/memory.md). The memory read cuts that workstream fact at 500 characters. Nothing after "registered the b" is recorded. No document numbers were added.
- Connectors, names only: Railway appears in the status list and needs auth. Do not connect Railway unless Edgar asks. See [context/connectors.md](context/connectors.md).
- PR #21 (2026-12-17 daily sync) is still open. This branch builds on it. `main` is still `bc1da4d`.
- Standing rules were not edited. The rule 3 exception is still edogbeatz/grok-bots only.

## 2026-12-20 daily sync

- Date: 2026-12-20 (Asia/Yerevan). Skills are unchanged. Routines, connectors, and memory are unchanged.
- Live roster: 33 bots, including Ari. Ecommerce is new. Empty. Do not invent one. No brief and no folder. SimpleBook and Voice Agent Implementation still have empty descriptions.
- PR #21 is still open. It is now clean after a merge-from-main commit on 2026-12-20 21:20 Asia/Yerevan. It has no file changes against main.
- Standing rules were not edited. The rule 3 exception is still edogbeatz/grok-bots only.

## 2026-12-22 full sync

- Date: 2026-12-22 (Asia/Yerevan). Skills stay at 19 in this repo. Live skill copies that are older than `main` were not copied over the repo. The promo film section and "Agent Wallet" wording in `zappi-motion-system` stay.
- Live roster: 33 bots, including Ari. NightBell is new on 2026-12-22. Empty. Do not invent one. Folders added: `simplebook`, `ecommerce`, `nightbell`. Voice Agent Implementation was in the live list on 2026-12-21 and is not live on 2026-12-22. It never had a folder. The repo now has 42 bot folders.
- Routines were not edited.
- PR #21 was not edited.
- Standing rules were not edited. The rule 3 exception is still edogbeatz/grok-bots only.

## 2026-12-22 draft briefs

- Date: 2026-12-22 (Asia/Yerevan). Fifteen live bots now have a draft or placeholder brief marked "DRAFT 2026-12-22, not yet approved by Edgar". They wait for Edgar's approval.
- A new main bot must read the section "Finish and update the draft briefs" in [bots/grok-bot/bot.md](bots/grok-bot/bot.md). Keep those unfinished briefs updated. Do not invent a job. Apply a brief to a live bot only after Edgar approves it in his own words.
- Higgsfield, Zappi Plugin Test, and Zap stay placeholders with no known job.
- Standing rules were not edited. PR #21 was not edited.

## 2026-12-22 elevenlabs-watch

- Date: 2026-12-22 (Asia/Yerevan). elevenlabs-watch is live. Live id `878db9b5-3490-4c9d-aa7b-b2aff5f93688`. serverId `51064084`.
- Live roster: 34 bots, including Ari. The repo now has 43 bot folders.
- Brief state: 19 real, 12 draft, 3 placeholder, 0 missing. The elevenlabs-watch brief is real. It is not a draft.
- Rebuild it from [BOOTSTRAP.md](BOOTSTRAP.md) after this file. Copy the live brief word for word. Do not invent a saved routine prompt.
- Skills stay at 19. Standing rules were not edited.

## 2026-12-22 daily sync

- Date: 2026-12-22 (Asia/Yerevan). Connector change on Ari, names only. See [context/connectors.md](context/connectors.md).
- Gmail was "needs auth" and is now connected. Google-drive is new in the status list and connected. Google-calendar is new in the status list and connected.
- Connected now: Gmail, Slack, Linear, zappi, Figma, contra, Trello, Twilio-docs, Google-drive, Google-calendar, GitHub, Origin.
- Needs auth now: Outlook, zappi-plugin-staging, Elevenlabs, Railway, X (X plugin), Finance.
- On a new account, Gmail, Google Drive, and Google Calendar are connected on the current account. Edgar must reconnect them. He signs in himself. Do not ask him to paste a token.
- Live roster is still 34 bots. The repo already records NightBell and elevenlabs-watch (PR 24, PR 26).
- Standing rules were not edited. PR #21 was not edited.

## 2026-12-24 daily sync

- Date: 2026-12-24 (Asia/Yerevan). There was no saved snapshot for 2026-12-23. This pass compares against 2026-12-22.
- Live roster: 35 bots, including Ari. nightbell-prospects is new. Live id `e9732ac2-c549-429c-bc31-292475fa9c7e`. serverId `51419041`. Profile created 2026-12-23 10:24 Asia/Yerevan. Title, avatar shape, and avatar color are empty. Folder [bots/nightbell-prospects/](bots/nightbell-prospects/) added. The live brief is real. Copy it word for word. It is not a draft. No routine. Related bot: NightBell. The repo now has 44 bot folders.
- Connectors, names only: Vercel is new in the status list and needs auth. See [context/connectors.md](context/connectors.md).
- Connected now: Gmail, Slack, Linear, zappi, Figma, contra, Trello, Twilio-docs, Google-drive, Google-calendar, GitHub, Origin.
- Needs auth now: Outlook, zappi-plugin-staging, Elevenlabs, Railway, X (X plugin), Vercel, Finance.
- Memory: a 2026-12-22 profile fact is in [bots/grok-bot/memory.md](bots/grok-bot/memory.md): Edgar was in fintech for a long time and, as of December 2026, builds agentic systems. He is starting a new business, Nightbell, with a partner.
- Skills were not changed. Live skills are identical to the 2026-12-22 snapshot.
- Standing rules were not edited. The rule 3 exception is still edogbeatz/grok-bots only. PR #21 was not edited.

## 2026-12-27 daily sync

- Date: 2026-12-27 (Asia/Yerevan). Connector change on Ari, names only. See [context/connectors.md](context/connectors.md).
- zappi was connected and now needs auth. The sign-in ended. Edgar has to sign in again. Do not reconnect it from this sync.
- zappi-plugin-staging was already needs auth. Left as it is.
- Connected now: Gmail, Slack, Linear, Figma, contra, Trello, Twilio-docs, Google-drive, Google-calendar, GitHub, Origin.
- Needs auth now: Outlook, zappi, zappi-plugin-staging, Elevenlabs, Railway, X (X plugin), Vercel, Finance.
- On a new account, zappi needs Edgar to sign in again. He signs in himself. Do not ask him to paste a token.
- Live roster is still 35 bots. Skills were not changed. Memory was not changed. Bot briefs were not changed.
- Standing rules were not edited. The rule 3 exception is still edogbeatz/grok-bots only. PR #21 was not edited.

## 2026-12-30 daily sync

- Date: 2026-12-30 (Asia/Yerevan). Connector change on Ari, names only. See [context/connectors.md](context/connectors.md).
- contra was connected on 2026-12-29. On 2026-12-30 it needs auth. The sign-in ended. Edgar has to sign in again. Do not reconnect it from this sync.
- zappi still needs auth. zappi-plugin-staging still needs auth. Left as they are.
- Connected now: Gmail, Slack, Linear, Figma, Trello, Twilio-docs, Google-drive, Google-calendar, GitHub, Origin.
- Needs auth now: Outlook, zappi, zappi-plugin-staging, contra, Elevenlabs, Railway, X (X plugin), Vercel, Finance.
- On a new account, contra needs Edgar to sign in again. He signs in himself. Do not ask him to paste a token.
- Live roster is still 35 bots. Skills were not changed. Memory was not changed. Bot briefs were not changed.
- Standing rules were not edited. The rule 3 exception is still edogbeatz/grok-bots only. PR #21 was not edited.
