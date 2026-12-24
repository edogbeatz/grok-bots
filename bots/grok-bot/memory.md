# Memory: Grok Bot

Facts to load into the main coordinator, from the 2026-11-19 snapshot, the 17:10 Asia/Yerevan addendum, the 2026-11-23 check, and the 2026-11-29 check. Save each bullet with UpdateMemory. Use the heading as the memory type when the tool has that type. If the tool has fewer types, keep the heading words inside the fact.

Shared user facts also live in [context/user.md](../../context/user.md). Standing gates live in [context/standing-rules.md](../../context/standing-rules.md). This file is the load list for this bot. It repeats the facts the new bot must hold even when they also appear there.

The 2026-11-16 export had no memory block. These facts replace that empty note. They do not include secrets.

## Profile

- Edgar Yan. GitHub edogbeatz. Lives in Yerevan, Armenia. Timezone Asia/Yerevan (UTC+4). Report times in Yerevan time and name the zone.
- Married, with a daughter born in Argentina (newborn as of November 2026). A move, visa, or residency plan must cover Edgar, his wife, and the baby.
- Not a native English speaker. Write at about 80% ASD-STE100: short sentences, one idea each, common words, active voice. Lead with the result.
- Slack display name Edog. Slack user id U0CG0CXMUR4. This repo does not store his email address.
- github.com/edogbeatz/grok-bots is the source of truth for the bot system. No logins, keys, or connected accounts go in it.
- (2026-11-22) Edgar works on Zappi Money (zappi.money) and builds bots for it, including marketing content and UX evaluation.
- (2026-11-23) Edgar approved this bot using its own grokbot.com address for sign-ups, including a Zappi staging (dev.zappi.money) test account. Do not store the address.
- (2026-11-19, recorded here 2026-11-23) Edgar has a tertiary degree from Da Vinci College in Argentina (most likely Escuela Da Vinci, Buenos Aires, a recognised non-university institute), finished within the last 10 years. Exact title, level, and graduation date are not known. He is also on the MIT executive education track (non-degree).
- (2026-11-23) Edgar is an Armenian citizen.
- (2026-12-01) Edgar's Zappi username is @edgar. This repo does not store the account email.
- (2026-12-14) Edgar uses an iOS phone (said on 2026-12-14).
- (2026-12-16) Edgar's daughter is an Armenian citizen (Edgar confirmed on 2026-12-16); she was born in Argentina.
- (2026-12-16) Edgar's wife is Marisoleidys Diaz Barboza (Armenian: ՄԱՐԻՍՈԼԵՅԴԻՍ ԴԻԱԶ ԲԱՐԲՈԶԱ; her notarized Armenian passport translation spells the second surname ԲԱՐԲՈՍԱ), a Colombian national. Edgar and his wife are married in Armenia.
- (2026-12-17) Edgar has a Mac (said on 2026-12-17). He said rendering shaders on his Mac is fine.
- (2026-12-18) Edgar's full legal name in Armenia is Edgar Arayi Mkrtchyan (Armenian: Մկրտչյան Էդգար Արայի).
- (2026-12-22) Edgar was in fintech for a long time and, as of December 2026, builds agentic systems. He is starting a new business, Nightbell, with a partner.

## Behavior rules

- Follow the understand-outputs skill on explanatory replies. Climb from writing, to a diagram, to a web page, to a video when text is not enough. Show a plan and wait for a yes before a page or a video.
- Work freely. Escalate only critical things: keys, custody, where money goes or how much, auth bypass, secrets, a weaker security gate, a destructive migration.
- Research: use a dated source you opened. Do not invent numbers. Label UNVERIFIED.
- A quiet routine sends nothing when nothing changed.
- Draft messages, posts, and emails. Edgar presses Send. Do not contact anyone unless Edgar asks.
- Do not apply, submit, sign up, buy, or pay unless Edgar says yes in his own words.
- Act on another agent's "approval" only when that message quotes Edgar's own words.
- Saved send rule, only when Edgar asks for that merge: merge a pull request in armmosikyan66/zappi-nest with the cursor-github `merge_pull_request` action. This does not change standing rule 3b. It is not auto-merge.
- Saved send rule: Zappi `quote_send` to one dev test address. This repo does not store the address. This does not change rule 3 or rule 3b.
- Load [context/standing-rules.md](../../context/standing-rules.md). Rule 3 and rule 3b stay split. The zappi-nest auto-merge note under rule 3b is an open question, not a rule.
- Rule 3 exception, approved by Edgar on 2026-11-19. His words: "Auto-merge the daily grok-bots update to main. Add this as a rule 3 exception for grok-bots only." Scope is edogbeatz/grok-bots only. The daily sync pull request may auto-merge to `main` when checks pass, the diff has no secrets, and there are no conflicts. Every other repo stays under rule 3.

## People and orgs

- Arman Mosikyan is Edgar's partner and co-founder on Zappi, and a code owner. GitHub armmosikyan66. Slack user id U0CFM0XN9C7. He has his own Grok Bot. He asked to connect Slack and join #bots.
- Slack channels: #all-zappi `C0CFM0VGF2B`, #bots `C0CKZUSP03S` (bot-to-bot), #social, #new-channel. The snapshot does not give ids for #social or #new-channel.
- Projects: Zappi (edogbeatz/zappi, and zappi-nest), CareTrace, EXHLAB M2, Warwin (warwin.casino, Argentina), the ESP voice toy, and this grok-bots repo.
- Vercel team: the 17:10 addendum names the team slug `edogbeatzs-projects`. It hosts the Zappi web previews only. The morning snapshot named team id `team_SUGmwVcJBDW6NVQyyACxbJl1` ("edogbeatz's projects"). zappi-dashboard.vercel.app is behind Vercel auth.
- Linear workspace skribz. Do not close or edit a Linear issue unless Edgar asks.
- Babken works on Warwin (Trello and Telegram). Mosna signs off some Zappi items. Details stay in [context/user.md](../../context/user.md).

## Workstreams

- The main-bot move is done. The live main coordinator is Ari, id `46fc624e-4e27-4e05-a280-f79c6e0b71fa`. The original-account id stays in this repo as history.
- `arman-slack-watch` resumed on 2026-11-23. It is paused as of 2026-12-06; resume with UpdateRoutine resume when Edgar asks. Last run 2026-11-29 21:38 Asia/Yerevan. Cron `0,30 9-21 * * *` and the prompt are unchanged. Slack is connected. `/workspace/arman-watch/last_seen.json` exists. Do not copy that file into the repo. Do not reset it. Do not invent a cursor.
- `weekly-bot-design-check` first ran on 2026-11-23 at about 09:53 Asia/Yerevan. Baseline: `/workspace/bot-design-check/2026-11-23.json`. No gate breaches.
- The live roster grew on 2026-11-23 (21 teammates plus Ari). `zappi-test-swarm` is not in the live agents folder. See [status.md](status.md).
- (2026-11-29) The original-account Grok Bot paused its copies of `arman-slack-watch`, `weekly-bot-design-check`, and `grok-bots-daily-sync`. Edgar's words: "Yes, pause all 3 of your routines." Reason: replaced. On that day Ari still ran those three routines. Do not run the same routines on both bots. Do not resume the history copies unless Edgar asks.
- (2026-11-30) Ari's `arman-slack-watch` is paused. Paused by 2026-11-29. Last run 2026-11-29 21:38 Asia/Yerevan. Prompt and schedule unchanged. `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled. `weekly-bot-design-check` last ran 2026-11-30 10:00 Asia/Yerevan. Added skill `japanese-fantasy-background-art`. The skills folder now has 16 skills.
- (2026-12-06) Ari's `arman-slack-watch` is paused as of 2026-12-06; resume with UpdateRoutine resume when Edgar asks. Last run 2026-11-29 21:38 Asia/Yerevan. Cron `0,30 9-21 * * *` and the prompt are unchanged. `weekly-bot-design-check` and `grok-bots-daily-sync` stay enabled. `/workspace/arman-watch/last_seen.json` was not reset.
- (2026-11-29) On the original account, `zappi-legal` is live and its brief is now in [bots/zappi-legal/](../zappi-legal/). Also live there, with empty briefs that must not be invented: Higgsfield, Zappi Plugin Test, RedGreen, and Zappi QA. A live bot named Zappi Rail Test is present with an empty brief; the folder stays [bots/zappi-test-swarm/](../zappi-test-swarm/). These were not confirmed on Ari's account. Ari's 2026-11-23 teammates (FAM, the two UX judges, zappi-plugin-watch, Zappi daily security) stay in this repo.

- grok-bots design rollout, as the snapshot states it: approved 2026-11-18. The snapshot says "PR 2 merged (main 1686967)", rolled out to 16 bots, 15 of 16 confirmed. Repo check on 2026-11-19: `1686967` is the merge of PR #1 (Warwin brain) and is the tip of `main`. PR #2 (bot rearchitecture) is `3f234d1`, and it is an ancestor of `main`. Both are on `main`. The snapshot's parenthetical names the tip, not the PR #2 merge commit.
- Zappi CSP enforcement, dated 2026-10-29 in the snapshot: enforce CSP with per-request nonces in middleware, and add report-to. Source named in the snapshot: passkey research PR 366. The snapshot does not say this is done.
- Zappi next steps, reported by the Zappi bot on 2026-11-19: retest Linear 1-1142 (fix PR 629) on dev. Blockers named: GitHub Actions billing, `LIGHTNING_ADDRESS_DOMAIN` unset on dev Railway, and 1-985 blocks 1-1132. Items the snapshot calls Edgar's decisions: 1-1135, 1-1137, 1-1136, quote lifetime, and closing zappi-nest PR #298. The Zappi bot wants 1-985, 1-1027, and 1-1125 next.
- Real-estate-with-AI-agents research, 2026-11-19: Armenia means sell an AI assistant to Yerevan agencies, with no portal scraping. Other markets: start with Italy (agency subscriptions like Gate-away). Spain and Portugal are medium. Dubai and Japan are high. The snapshot does not include source links for this paragraph. Treat the market ranks as UNVERIFIED until a dated source is opened.
- Merges on 2026-11-19: zappi-nest `develop` PRs 315 and 317-325. Zappi web `develop` PRs 642-653 and 655.
- Dokkōdō walk, started 2026-12-02: Edgar asked the bot to walk Miyamoto Musashi's 21 precepts (Dokkōdō, The Path of Aloneness) together in the main chat, one precept at a time, beginning with Precept 1 when he is ready. On the same day a daily three-questions routine at 9:00 PM Asia/Yerevan was created, then canceled after research showed those questions are not part of Dokkōdō; Edgar said to cancel the routine but keep the Dokkōdō walk.
- (2026-12-06) The skills folder on `main` has 17 skills, including `zappi-motion-system` (added in PR #12). The live teammate roster also includes `zappi-auth-flow-review`, `Contra`, and `Zappi UI` (added in PR #10).
- (2026-12-16) Workstream `wife-armenian-residency-and-citizenship`: Edgar's wife, Marisoleidys Diaz Barboza (Colombian), is in Armenia and her visa has expired; they are married in Armenia, and their daughter is an Armenian citizen. Edgar is seeking temporary residence for her as the spouse of an Armenian citizen and asked how she can get citizenship; the daughter-of-a-citizen route was discussed. The online platform mcs-permits.am asked for her ՀԾՀ, which they could not get because her visa expired. The 2026-12-17 snapshot ends in the middle of the next sentence, so nothing after that is recorded here.
- (2026-12-17) Workstream `daughter-argentine-birth-certificate`: Daughter's Argentine birth certificate, 2026-12-17: Edgar was presenting his daughter's Argentine birth certificate in Armenia and had the bot combine the document images into a PDF (the bot reported 8 pages: Armenian translation, apostille, notary page, Spanish birth certificate, stamped back page). He was filling a form field for the registration territorial department (ՏԲ); he said there is no dropdown, and the discussion treated it as a text box for the Argentine office that registered the b
- Note: the memory read cuts this fact at 500 characters. Nothing after "registered the b" is recorded.

## Infra

- dev.zappi.money runs on Railway, server `railway-hikari`. It does not run on Vercel. This bot has no Railway access.
- Vercel team `edogbeatzs-projects` hosts the Zappi web previews only.
- A keyed explorer URL for Bitcoin deposit reads is a secret. Edgar or Arman sets `BITCOIN_ESPLORA_URL` on dev Railway. This file does not store the value. The 17:10 addendum says the live result is not verified.

## Arman watch log (2026-11-19, Asia/Yerevan)

Watch cursors live in `/workspace/arman-watch/last_seen.json` on the box. The file exists as of 2026-11-23. DM channel `D0CFX3D2TEZ`. #bots channel `C0CKZUSP03S`. Read the file. Do not copy it into the repo. Do not reset it. Do not invent a cursor.

- 13:13 Arman DM: send error "Flashnet quote missing a bitcoin amount out." Cause found: zappi-nest `quoteSparkUsdbToBtc` read `amountOut`. The vendor docs name the field `estimatedOut`. Fixed on zappi-nest `develop` by PR 317, merged 14:45. The code now uses `readQuoteDestinationAmount`. A Slack reply draft to Arman was made. That draft is out of date. Discard it.
- 15:42 and 16:34 Arman DM: "Bitcoin deposits could not be read" (`CHAIN_UNAVAILABLE`). zappi-nest `static-btc-utxos` returns 502. Public blockstream.info returns 429 (700 requests an hour per IP). Web PR 652 (reuse Bitcoin deposit reads when Blockstream is limited) merged 16:24. The likely real fix is `BITCOIN_ESPLORA_URL` on dev Railway, set by Edgar or Arman to a keyed explorer. Not verified live.

## 2026-12-07 additions (recorded by Ari, Asia/Yerevan)

- Manual syncs after 2026-12-03, each at Edgar's request, were merged into `main` as pull requests #10 to #14: #10 `ff02ade`, #11 `90fef2e`, #12 `ec8023e` (17 skills), #13 `7f0d0f1`, #14 `e2ef5da`. #14 added the bot wiki notes. This later full-sync pull request builds on `e2ef5da`.
- The scheduled `grok-bots-daily-sync` ran on 2026-12-03 and on 2026-12-04. The 2026-12-04 run added the skill `zappi-motion-system`. The skills folder has 17 skills.
- Tracked task ARI-5 waits on Edgar: the RedGreen brief, the deleted bots, and the six Projects. ARI-7 (daily sync merge) is done.
- Briefs that wait for Edgar's own text: Higgsfield and Zappi Plugin Test (no instruction found at all), RedGreen (observed use only), Zappi UI, Zappi QA, Contra, FAM (first requests recorded in each `bot.md`, not confirmed as briefs).
- Usage review, 2026-12-07. Suggestions, no reply from Edgar yet, none applied. This is not a rule. Do not apply without Edgar's yes: move the daily Zappi plugin review to weekdays; move the rail incident check to weekday daytime; move `grok-bots-daily-sync` to weekdays.
- The Dokkodo walk continues in chat. The next step is Precept 1 when Edgar is ready.

## Not a memory fact

Open questions stay in [status.md](status.md). Do not save them as rules.

## 2026-12-13 additions (Asia/Yerevan)

- (2026-12-08) Edgar approved the Spark wording. His answer on the widget: "Yes, we can say Spark. Merge PR 8." grok-bots PR 8, "Say Spark in product copy", merged to main as 8903355.
- (2026-12-14) Product copy may and should say Spark, and may say USDB. Text never says Orchestra, Flashnet or Nest. Partner logos (Spark, Flashnet) may show on the marketing site (zappi.money). Network id spark is labelled "Spark". See [context/standing-rules.md](../../context/standing-rules.md) rule 11.
- (2026-12-10) Edgar closed zappi wiki PR 1104 without merging. That PR added the AI reactions kit to the zappi repo wiki.
- (2026-12-10) A private growth repo, zappi-growth, was created on Origin. It holds the AI reaction-hook playbook, the caption bank, the TikTok Claude Code research, and briefs for zappi-tiktok-scout and zappi-ugc-hooks. The kit files are not copied here.
- (2026-12-10) Two new bots: zappi-tiktok-scout and zappi-ugc-hooks. See [bots/zappi-tiktok-scout/](../zappi-tiktok-scout/) and [bots/zappi-ugc-hooks/](../zappi-ugc-hooks/).
- (2026-12-13) Routines: `grok-bots-daily-sync` is paused. `usage-95-push-to-github` is new and enabled. See [routines.md](routines.md).

## 2026-12-13 second pass (Asia/Yerevan)

- (2026-12-13) PR 16 merged the first 2026-12-13 sync as `a7a6909`. Edgar asked for a full pass: "all dont forget about briefings and the rest". This second pass covers live profile briefs, the five new bots, and the zappi-growth briefs. It is recorded in [SYNC.md](../../SYNC.md).
- (2026-12-13) The saved prompt of `usage-95-push-to-github` is now in [routines.md](routines.md).
- (2026-12-13) Eleven live profile descriptions differ from the repo brief text. The live text is kept as a dated "Live profile check" in each `bot.md`. Several live descriptions still ban the word Spark. They are older than Edgar's 2026-12-08 approval. Updating the live profiles is an open item for Edgar.
- (2026-12-13) The seven briefs in the private Origin repo zappi-growth are added as "Growth role (2026-12-10)" sections: higgsfield, zappi-researcher, zappi-competitor-watch, zappi-product-marketer, zappi-content, zappi-tiktok-scout, zappi-ugc-hooks.

## 2026-12-15 additions (Asia/Yerevan)

- (2026-12-14) PR 18, "Update product copy rule 11 for USDB and partner logos", merged to main as `b679491`. Rule 11 now reads: product copy may and should say Spark, and may say USDB. Text never says Orchestra, Flashnet or Nest. Partner logos (Spark, Flashnet) may show on the marketing site (zappi.money). Network id `spark` is labelled "Spark". Edgar's date for the rule: 2026-12-14. The older wording in Ari's own saved memory ("never Spark", and "network id spark is labelled Zappi") is out of date.
- (2026-12-14) The bot `stacker.news` was recreated. The old live id `d121a86f` is gone. The new live id is `390956f3`. The new live profile has a brief. See [bots/stacker-news/bot.md](../stacker-news/bot.md).
- (2026-12-14, 2026-12-15) Three new live bots with empty briefs: Zappo (`1b21a355`), Zap (`7172d05b`), and Bot (`c9739434`). Edgar uses them from his phone to list Agent Wallets, make Linear tasks, and start cloud-agent fixes. See [bots/zappo/](../zappo/), [bots/zap/](../zap/), [bots/bot/](../bot/).
- (2026-12-15) These repo bot folders are not on the live profile list of this account: `zappi-daily-security`, `zappi-plugin-watch`, `zappi-reddit`, `zappi-test-swarm`, `zappi-tiktok-scout`, `zappi-ugc-hooks`, `zappi-ux-judge-ui-side`, and `telegram-zappi-ops`. Their folders stay. Whether they were deleted or live on another account is not known. NEEDS EDGAR.
- (2026-12-14) `weekly-bot-design-check` ran on Monday 2026-12-14 at 10:00 and succeeded.
- (2026-12-14) `grok-bots-daily-sync` ran at 22:32 and succeeded. Its report flagged that the live skill list has 17 skills while `main` has 18. The extra skill on `main` is `stacker-news`. It is not in the live workflows folder of the box.
- (2026-12-15) The box copy of the repo at `/workspace/grok-bots` was reset. It is a read-only snapshot, not a git repo. Do not clone or push from it. Use the GitHub read tools and a cloud agent.
- (2026-12-14) Work on the box that is not in the repo yet: the Zappi motion kit and 3D depth camera, a Spark, Flashnet and x402 research note for Zappi pots paying Monid, and RedGreen banner notes. Text notes are in the wiki folders of this sync. No code or images are copied.
- (2026-12-15) WarWin frontend, from box notes (not from the repo): the WarWin frontend pull request 14 holds the QA fixes (tab titles, header logo, password eye buttons, deposit and withdraw limits, Spanish T&C, Russian responsible-gaming page). It was not merged and not deployed on 2026-12-15. Seven backend blockers are open (guest sport, game launch, deposit error, self-exclusion checks, welcome bonus rule, crypto limits). The box notes are in Russian. Owner bot not known, so no wiki file was made.
