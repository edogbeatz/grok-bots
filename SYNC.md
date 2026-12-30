# Sync

Edgar approved a daily sync on 2026-11-19. His words: "Auto-merge the daily grok-bots update to main. Add this as a rule 3 exception for grok-bots only." The routine is `grok-bots-daily-sync` in [bots/grok-bot/routines.md](bots/grok-bot/routines.md): cron `0 22 * * *`, Asia/Yerevan. It may auto-merge to `main` on edogbeatz/grok-bots only. The older Monday 12:00 export plan is not a second routine.

`weekly-bot-design-check` (Monday 10:00 Asia/Yerevan) checks whether bots follow the design. It does not export this repo.

Each sync:
1. Read `/home/box/agent-data/agents/*/profile.json` (name, description, avatar) and `/home/box/agent-data/settings.json` `sidebarSections` (read-only).
2. For routines, read each bot's transcript (ReadTranscript `in=<bot id>`) for UpdateRoutine create/update/get/pause calls, or ask each bot to list its routines with full prompts.
3. Copy `/home/box/agent-data/workflows/*` into `skills/`.
4. Regenerate `bots/<slug>/*.md`, keep `status.md` short.
5. Run the secret scan below, then commit and push through a PR or direct push as Edgar prefers.

Never export: store.db `blobEncryptionKey`, box-secrets.json, host-secrets.json, chrome-cookie-seed.json, vault data, `~/.zappi/`, OAuth data, email addresses, phone numbers.

Secret scan:

```bash
grep -rniE 'sk-[a-z0-9]{10,}|ghp_[a-z0-9]{10,}|zpc_[a-z0-9]{6,}|BEGIN [A-Z ]*PRIVATE KEY|xox[bp]-|AKIA[0-9A-Z]{16}|[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}' .
```

## 2026-11-29 manual sync

Edgar asked: "can you update and push to github grokbots?" This was a manual sync from the original-account history bot, not a scheduled `grok-bots-daily-sync` run. The rule 3 exception still applies: the pull request may auto-merge to `main` on edogbeatz/grok-bots only when checks pass, the diff has no secrets, and there are no conflicts.

What this pass recorded:

- Skills: no change. All 15 folders still match the live workflows.
- Ari's three routines stay enabled. The original-account copies were paused on 2026-11-29 so only Ari runs them.
- New original-account folders: `zappi-legal` (brief exported), `higgsfield`, `zappi-plugin-test`, `redgreen`, `zappi-qa` (empty briefs).
- `zappi-test-swarm` now notes a live original-account bot named Zappi Rail Test, with an empty brief.
- Usage numbers from 2026-11-29 are in [bots/grok-bot/status.md](bots/grok-bot/status.md) only. They are a snapshot, not a rule.

## 2026-11-30 daily sync

- Added skill `japanese-fantasy-background-art`. The skills folder went from 15 skills to 16. No other skill was edited.
- `arman-slack-watch` is paused (paused by 2026-11-29; last run 2026-11-29 21:38 Asia/Yerevan). Prompt and schedule unchanged.
- `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled. `weekly-bot-design-check` last ran 2026-11-30 10:00 Asia/Yerevan.
- Standing rules are unchanged. The rule 3 exception is still edogbeatz/grok-bots only.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-03 manual sync

This was a manual sync from Ari's account, not a scheduled `grok-bots-daily-sync` run. The rule 3 exception still applies: the pull request may auto-merge to `main` on edogbeatz/grok-bots only when checks pass, the diff has no secrets, and there are no conflicts.

What this pass recorded:

- Skills: no change. All 16 folders still match `main`. No skill file was edited.
- Live bots on Ari's box: 28. Repo folders after this sync: 31.
- New folders: `zappi-auth-flow-review` (full brief, on-demand only), `contra` (empty brief), `zappi-ui` (empty brief). Briefs were not invented.
- Confirmed on Ari's account, with new live ids: `zappi-legal` (job text kept byte-for-byte), Higgsfield, Zappi Plugin Test, RedGreen, and Zappi QA. The four empty briefs stay empty. Their live descriptions are wait-for-Edgar wrappers only.
- Not live on this box. Folders and briefs kept: `zappi-daily-security`, `zappi-ux-judge-ui-side`, and `zappi-test-swarm`. `zappi-test-swarm` also records deleted recreate `68bb58cd-cce8-4212-8365-eadc7339d6b2` (serverId `31441537`).
- `dokkodo-daily-three-questions` was created on 2026-12-02 and canceled on 2026-12-03 at Edgar's request. It was not added.
- Ari's routines were not changed. `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled. `arman-slack-watch` stays paused.
- Secret scan: no secrets, tokens, email addresses, or phone numbers. No `~/.zappi/` file contents were copied.

## 2026-12-03 scheduled sync

This is the scheduled `grok-bots-daily-sync` from the original Grok Bot account. The same-day manual sync above stays as written. The rule 3 exception still applies: the pull request may auto-merge to `main` on edogbeatz/grok-bots only when checks pass, the diff has no secrets, and there are no conflicts.

What this pass recorded:

- Skills: no change. All 16 folders still match. No skill file was edited.
- Routines unchanged. `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled. `arman-slack-watch` stays paused (paused by 2026-11-29; last run 2026-11-29 21:38 Asia/Yerevan). Prompts and crons unchanged.
- Standing rules are unchanged. The rule 3 exception is still edogbeatz/grok-bots only. Edgar's words, 2026-11-19: "Auto-merge the daily grok-bots update to main. Add this as a rule 3 exception for grok-bots only."
- The original account has three teammate bots that were missing from the teammate list in [bots/grok-bot/bot.md](bots/grok-bot/bot.md): `zappi-auth-flow-review`, Zappi UI, and Contra. Folders for all three were already added earlier the same day from Ari's account. This pass does not add a second copy.
- `zappi-auth-flow-review` reviews the Zappi auth flow. It reports Result, Changes, Proof, and Risks. This pass did not export a brief. The Ari brief already in the folder was left as it is.
- Zappi UI and Contra still have empty briefs. Briefs were not invented.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-04 daily sync

This is the scheduled `grok-bots-daily-sync` from Ari's account. The rule 3 exception still applies: the pull request may auto-merge to `main` on edogbeatz/grok-bots only when checks pass, the diff has no secrets, and there are no conflicts.

- Added skill `zappi-motion-system`. The skills folder went from 16 skills to 17. The other 16 were not edited.
- Routines unchanged. `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled. `arman-slack-watch` stays paused.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-07 manual full sync

A manual sync at Edgar's request ("push the grokbot to github dont miss briefings and info"). It is not a scheduled run. The rule 3 exception applies as above. It builds on `main` at `e2ef5da` (PR #14, the bot wiki notes). Earlier manual syncs in this period were PRs #10 to #13.

What this pass recorded:

- Skills: 17 folders on `main`. No skill file was edited. The stale "16 skills" text in `BOOTSTRAP.md` and `bots/grok-bot/skills.md` was fixed. Older dated lines that say 16 are history and stay.
- Briefs: Edgar's first real requests are now recorded in `bot.md` for Zappi UI, Zappi QA, Contra, and FAM, quoted and dated. They are not confirmed briefs. RedGreen and zappi-explainer-animation got an observed-use note and a dated correction. Higgsfield and Zappi Plugin Test still have no instruction from Edgar.
- Ari: memory and routines got the 2026-12-03 and 2026-12-04 syncs, PRs #10 to #14, and the pending usage-review suggestions. The suggestions are not a rule.
- New wiki notes: scrubbed UX eval digest and a spec summary for `zappi-ux-judge-agent-side`, a test-loop checklist and log digest for `zappi-qa`, a discovery note for `zappi-test-swarm`, and an index for `zappi-researcher`. Pot names, ids, and balances were removed.
- Left out on purpose: screenshots, raw test logs and vendor dumps, browser profiles, secrets folders, and large raw research files.
- Secret scan: no secrets, tokens, email addresses, phone numbers, pot ids, or balances.

## 2026-12-13 usage-push sync bundle

Edgar's routine `usage-95-push-to-github` started this sync. Edgar's words: "when grokbot reaches 95% of usage push to github". This pass only prepared files. It did not commit, push, or open a pull request. The rule 3 exception still applies to edogbeatz/grok-bots only.

- Skills: added `stacker-news` (18 skills now). Updated `zappi-pot`, `zappi-send-fee-check`, and `zappi-motion-system` from the newer live copies. Kept the PR 8 Spark wording in `zappi` and `zappi-rail-review`.
- New bot folders: `zappi-tiktok-scout`, `zappi-ugc-hooks` (briefs from the live profiles), `zappi-reddit` (brief from the live profile), `stacker-news`, and `telegram-zappi-ops` (empty briefs; not invented). The repo now has 36 bot folders.
- Routines: `grok-bots-daily-sync` is paused. `usage-95-push-to-github` is new and enabled. `weekly-bot-design-check` is enabled. `arman-slack-watch` stays paused.
- Facts recorded: the 2026-12-08 Spark approval and PR 8 merge, the 2026-12-10 close of zappi wiki PR 1104, and the 2026-12-10 zappi-growth repo.
- Secret scan: no secrets, tokens, zpc_ values, private keys, email addresses, phone numbers, pot ids, or balances.

## 2026-12-13 second pass (full sync, after PR 16)

Edgar asked for a second, complete pass: "all dont forget about briefings and the rest". It builds on `main` at `a7a6909` (PR 16). This pass only prepared files. It did not commit, push, or open a pull request.

- Live briefs: all 28 live profiles were compared with `bots/<slug>/bot.md`. 11 differ. Each got a dated "Live profile check" with the live text or the differences. Two (`zappi`, `caretrace-app`) got the full live text because it differs a lot. The live text for several bots still bans Spark. It is older than Edgar's 2026-12-08 approval. Not changed.
- New bots: `routines.md`, `memory.md`, `skills.md`, and `status.md` were filled for the five bots from their chats. Edgar's own words are quoted and dated in `bot.md`. A Telegram bot token that Edgar pasted into a chat is not copied.
- zappi-growth briefs: the seven briefs in `briefs/` (private Origin repo zappi-growth, read at HEAD, tree 39abe87) are added as "Growth role (2026-12-10)" sections.
- Routine: the saved prompt of `usage-95-push-to-github` is in [bots/grok-bot/routines.md](bots/grok-bot/routines.md).
- Other bots: a cheap search of 21 transcripts after 2026-12-07 found no routine or memory change. 14 had no activity since then. Not a deep read.
- Counts: README, MIGRATION, and BOOTSTRAP now say 36 bot folders and 18 skills.
- Secret scan: see the bundle summary.

## 2026-12-15 full sync (manual, after PR 18)

Edgar asked: "can you push all the info to grok bot to github and merge it". This pass builds on `main` at `b679491` (PR 18, 2026-12-14). A cloud agent opens the pull request. This pass only prepared files. It did not commit, push, or open a pull request.

- Rule 11: PR 18 changed product copy rule 11 (Spark and USDB allowed; partner logos on zappi.money; never Orchestra, Flashnet or Nest). Live profile checks were added to `zappi`, `zappi-rail-review`, and `zappi-ux-judge-agent-side`. They are the only briefs whose live text changed since 2026-12-13. The other live briefs still match. The live briefs of RedGreen, Zappi QA, Zappi Plugin Test, Higgsfield, zappi-explainer-animation, and warwin.casino are short or say "unknown". The repo holds more text for them (from chats). Not changed. The other live briefs match the repo.
- `stacker-news`: recreated 2026-12-14. Old id `d121a86f` is gone. New id `390956f3`. Live brief copied into `bots/stacker-news/bot.md` as a dated section.
- New bot folders from the live profiles, with empty briefs and short "observed use" notes (not invented): `zappo`, `zap`, `bot`. The repo now has 39 bot folders.
- Live roster: 31 live bots. Eight repo folders are not on the live list: `zappi-daily-security`, `zappi-plugin-watch`, `zappi-reddit`, `zappi-test-swarm`, `zappi-tiktok-scout`, `zappi-ugc-hooks`, `zappi-ux-judge-ui-side`, `telegram-zappi-ops`. Folders stay. NEEDS EDGAR.
- Skills: `zappi-motion-system` merged (live sections 5 to 8: tokens, Astra workflow, 3D camera, review; the promo film section from `main` kept as section 9; "Agent Wallet" wording from `main` kept; the old copy rule line was replaced with a pointer to rule 11). `explainer-video-render` updated from the live copy (Anime.js and Astra review notes). `zappi`, `zappi-pot`, `zappi-rail-review`, `zappi-send-fee-check`: the live copies are older than `main` (they still say "Don't name Spark" or lack the allowance text), so `main` is kept. `stacker-news` is on `main` but not on the live skill list (17 live, 18 on `main`). Counts stay at 18.
- Ari: routines checked live on 2026-12-15 (`grok-bots-daily-sync` is enabled; `usage-95-push-to-github` is not on Ari's live list). Memory got a 2026-12-15 section.
- Wiki (text only): RedGreen banner notes; Zappi motion kit and 3D camera notes; Spark, Flashnet and x402 research for pots paying Monid.
- Not added: WarWin frontend and VPN files, large research copies, images, and bundles. WarWin VPN files hold access settings and are never copied.
- Secret scan: see the bundle summary.

## 2026-12-15 skill sync

- Added skill `zappi-chat-ui-cards`. The skills folder went from 18 skills to 19. The other 18 were not edited.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-17 daily sync

Scheduled `grok-bots-daily-sync` for 2026-12-17. This pass prepares a pull request against `main`. It does not merge. It does not push to `main`.

- Skills: still 19. No skill added or removed. `explainer-video-render` replaced with the live file (only new sections 6 to 10; two cross-references retargeted). `zappi-motion-system` merged: repo promo film section stays as section 9, Agent Wallet wording stays, section 6 copy-rules line stays, live sections added as 10 to 15.
- Memory: 2026-12-16 profile facts and workstream `wife-armenian-residency-and-citizenship` added to [bots/grok-bot/memory.md](bots/grok-bot/memory.md). No email address.
- Bots: live count 32. SimpleBook and Voice Agent Implementation added to the lists. Empty. Do not invent one. No brief and no folder. `zappi-auth-flow-review` marked as not in the live list as of 2026-12-17. Folder stays. Repo still has 39 bot folders.
- Connectors, names only: Twilio-docs connected. Elevenlabs needs auth.
- Routines: unchanged. Prompts were not edited.
- Standing rules: not edited. The rule 3 exception stays edogbeatz/grok-bots only.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-18 daily sync

Scheduled `grok-bots-daily-sync` for 2026-12-18. This pass prepares a pull request against `main`. It builds on open PR #21 (branch `cursor/daily-sync-2026-12-17-1eff`). It does not merge. It does not push to `main`. It does not edit PR #21.

- Skills: unchanged. The live skills folder is identical to 2026-12-17. Still 19. No skill added or removed.
- Memory: profile facts for 2026-12-17 (Edgar has a Mac; rendering shaders on his Mac is fine) and 2026-12-18 (full legal name in Armenia), plus workstream `daughter-argentine-birth-certificate`, added to [bots/grok-bot/memory.md](bots/grok-bot/memory.md). The memory read cuts that workstream fact at 500 characters. Nothing after "registered the b" is recorded. No document numbers.
- Bots: live count still 32. Same list as 2026-12-17. No bot added or removed.
- Connectors, names only: Railway appears in the status list and needs auth. Do not connect Railway unless Edgar asks.
- Routines: unchanged. Prompts were not edited.
- Repo: PR #21 is still open. This branch builds on it. `main` is still `bc1da4d`.
- Standing rules: not edited. The rule 3 exception stays edogbeatz/grok-bots only.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-22 full sync

Edgar asked on 2026-12-22: "push and merge all our bots". This pass prepares a pull request against `main`. It does not merge. It does not push to `main`. It does not edit PR #21.

- Live roster: 33 bots, including Ari. NightBell is new on 2026-12-22. Empty. Do not invent one.
- Voice Agent Implementation was in the live list on 2026-12-21. It is not live on 2026-12-22. It never had a folder.
- Folders added: `simplebook`, `ecommerce`, `nightbell`. Live descriptions are empty. Briefs were not invented. The repo now has 42 bot folders.
- Briefs: most live job texts match the repo. Three live briefs are older or shorter than the repo (Zappi, Zappi rail review, zappi-ux-judge-agent-side). Repo wording stays. Wait-for-Edgar wrappers were not treated as recovered briefs.
- Skills: still 19 in this repo. Live skill folder has 18. `stacker-news` stays. Live copies of `zappi`, `zappi-pot`, `zappi-rail-review`, `zappi-send-fee-check`, `zappi-motion-system`, and `explainer-video-render` are older than `main` or lack deliberate repo edits. Repo files were not replaced. The promo film section and "Agent Wallet" wording in `zappi-motion-system` stay.
- Routines: not edited.
- Standing rules: not edited. The rule 3 exception stays edogbeatz/grok-bots only.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-22 draft briefs

Edgar asked on 2026-12-22: "commit our bots and push make sure the briefs are thhere if not keep the briefs and instruction for main bot to update those briefs". This pass prepares a pull request against `main`. It does not merge. It does not push to `main`. It does not edit PR #21. The dated 2026-12-22 full-sync notes above stay as history.

- Fifteen live bots now have a draft or placeholder brief in `bots/<slug>/bot.md`, marked "DRAFT 2026-12-22, not yet approved by Edgar". Drafts: FAM, Contra, Zappi UI, SimpleBook, Ecommerce, NightBell, Zappi QA, RedGreen, Zappo, Bot, warwin.casino, zappi-explainer-animation. Placeholders with no known job: Higgsfield, Zappi Plugin Test, Zap.
- Each of those `status.md` files records that the draft brief was added on 2026-12-22 and waits for Edgar's approval.
- The main bot instruction is the section "Finish and update the draft briefs" in [bots/grok-bot/bot.md](bots/grok-bot/bot.md). [MIGRATION.md](MIGRATION.md) points a new main bot to that section.
- Live descriptions were not changed. Drafts are not applied to live bots until Edgar approves them in his own words.
- Standing rules were not edited. The rule 3 exception stays edogbeatz/grok-bots only.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-22 elevenlabs-watch

This pass adds one live bot. It is not a full sync. It prepares a pull request against `main`. It does not merge. It does not push to `main`. The dated 2026-12-22 full-sync and draft-brief notes above stay as history.

- Live roster: 34 bots, including Ari. elevenlabs-watch is new on 2026-12-22. Live id `878db9b5-3490-4c9d-aa7b-b2aff5f93688`. serverId `51064084`. Created about 15:15 Asia/Yerevan by the NightBell bot, after Edgar asked for a bot that follows ElevenLabs releases.
- Folder added: `elevenlabs-watch`. The live brief is real. It was copied word for word into [bots/elevenlabs-watch/bot.md](bots/elevenlabs-watch/bot.md). It is not a draft. Title, avatar shape, and avatar color are empty. The repo now has 43 bot folders.
- Brief state: 19 real, 12 draft, 3 placeholder, 0 missing.
- Routine, as reported in the bot's own chat: weekdays about 10:00 Asia/Yerevan, `0 10 * * 1-5`, flexible timing, delivered to Edgar in the bot's own chat. First run 2026-12-23. The saved routine was not inspected. No saved prompt was added.
- Related bot: NightBell. elevenlabs-watch follows ElevenLabs releases for NightBell.
- All other live descriptions and all live skills match the full sync of 2026-12-22. Skills stay at 19. No skill file was edited.
- Standing rules were not edited. The rule 3 exception stays edogbeatz/grok-bots only.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-24 daily sync

Scheduled `grok-bots-daily-sync` for 2026-12-24. This pass prepares a pull request against `main`. It does not merge. It does not push to `main`. It does not edit PR #21. There was no saved snapshot for 2026-12-23. This pass compares against 2026-12-22.

- Live roster: 35 bots, including Ari. nightbell-prospects is new. Live id `e9732ac2-c549-429c-bc31-292475fa9c7e`. serverId `51419041`. Profile created 2026-12-23 10:24 Asia/Yerevan.
- Folder added: `nightbell-prospects`. The live brief is real. It was copied word for word into [bots/nightbell-prospects/bot.md](bots/nightbell-prospects/bot.md). It is not a draft. Title, avatar shape, and avatar color are empty. No routine. Related bot: NightBell. The repo now has 44 bot folders.
- Connectors, names only: Vercel is new in the status list and needs auth. See [context/connectors.md](context/connectors.md).
- Memory: a 2026-12-22 profile fact is in [bots/grok-bot/memory.md](bots/grok-bot/memory.md).
- Skills: not changed. Live skills are identical to the 2026-12-22 snapshot.
- Standing rules: not edited. The rule 3 exception stays edogbeatz/grok-bots only.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-27 daily sync

Scheduled `grok-bots-daily-sync` for 2026-12-27. This pass prepares a pull request against `main`. It does not merge. It does not push to `main`. It does not edit PR #21. This pass compares against 2026-12-26. The last repo sync on `main` is 2026-12-24.

- Connectors, names only: zappi was connected and now needs auth. The sign-in ended. Edgar has to sign in again. zappi-plugin-staging was already needs auth. See [context/connectors.md](context/connectors.md).
- Live roster: still 35 bots, including Ari. Bot briefs were not changed.
- Skills: not changed. Live skills are identical to the last snapshot.
- Memory: not changed. No new memory facts.
- Standing rules: not edited. The rule 3 exception stays edogbeatz/grok-bots only.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

## 2026-12-30 daily sync

Scheduled `grok-bots-daily-sync` for 2026-12-30. This pass prepares a pull request against `main`. It does not merge. It does not push to `main`. It does not edit PR #21. This pass compares against 2026-12-29. The last repo sync on `main` is 2026-12-27.

- Connectors, names only: contra was connected on 2026-12-29 and now needs auth. The sign-in ended. Edgar has to sign in again. zappi still needs auth. zappi-plugin-staging still needs auth. See [context/connectors.md](context/connectors.md).
- Live roster: still 35 bots, including Ari. Bot briefs were not changed.
- Skills: not changed. Live skills are identical to the last snapshot.
- Memory: not changed. No new memory facts.
- Standing rules: not edited. The rule 3 exception stays edogbeatz/grok-bots only.
- Secret scan: no secrets, tokens, email addresses, or phone numbers.

