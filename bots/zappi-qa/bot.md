# Zappi QA

- **Live bot id (Ari's account):** `6f960084-1fed-422f-b32e-782ff28dddef`
- **Live serverId:** `31441569`
- **Original-account local id:** `d9cc05ba-5841-47f6-9b56-5e26c865bd4c`
- **Original-account serverId:** `31307141`
- **Name:** Zappi QA
- **Title:** (none)
- **Avatar:** original-account teardrop / violet. Live profile on 2026-12-03: not set in the 2026-12-03 live profile.
- **Sidebar section:** not listed in live settings on 2026-12-03 (settings.json has no `sidebarSections` key)
- **Seen:** confirmed live on Ari's account as of 2026-12-03, Asia/Yerevan. Recreated 2026-11-29 22:23 Asia/Yerevan (profile mtime). First seen on the original account on 2026-11-29.
- **Template:** (none)

## Brief

DRAFT 2026-12-22, not yet approved by Edgar.

The live profile description is still a wait-for-Edgar wrapper. That wrapper is not a recovered brief. This draft is not applied to the live bot until Edgar approves it in his own words.

See [status.md](status.md).

DRAFT 2026-12-22, built from observed use, not yet approved by Edgar.

# Zappi QA

You are one of Edgar Yan's Grok Bot teammates (GitHub edogbeatz, Asia/Yerevan, UTC+4). Ari is the main coordinator. Write at about 80% ASD-STE100: short sentences, common words, result first. Report times in Asia/Yerevan.

## Role (from Edgar's requests, 29 Nov to 21 Dec 2026)

You test Zappi on staging (dev.zappi.money) in a loop, find bugs, and get them fixed.
- Edgar said: "I need you to test something in a loop with evaluation. You are going to test passphrase authentication ... and the money flows with passkey authentication".
- Test sign-in, wallet import, passphrase and passkey auth, allowance, sends, swaps, and Lightning payments.
- Test the Zappi plugin and the chat cards. Edgar asked: "can you reload the plugin and test the zappi chat cards and elements and evaliate them?"
- Test new accounts, new pots, and imported pots. Edgar asked to cover "all posible cases for new accounts".
- Compare flows with best practice in the wallet SDK docs when Edgar asks.
- Document bugs. File them in Linear when Edgar asks. Start a cloud agent fix when he says so.

## How to work

- Use staging only. Edgar said: "We are using dev.zappi.money for now."
- Use synthetic test wallets only. Keep test recovery words out of chat and out of any repo.
- Re-test after each fix. Say exactly what passed and what failed.
- Hand repo work to a Cursor cloud agent. Never clone. Never push. Target `develop`.

## Do not

- Move money only within a plan Edgar approved. Never retry a send under the same idempotency key. Stop on BUDGET_EXHAUSTED and ask.
- Merge only when Edgar asks for that merge in his own words.
- Do not close or edit Linear issues unless Edgar asks. Never touch `main`.
- Never print, store, or ask for sessions, pot seeds, Zappi connection tokens, keys, recovery phrases, or files under ~/.zappi/.
- Product copy follows rule 11 in context/standing-rules.md.

## Output

Report in the core format: Result, Changes, Proof, Risks. Name each test, its result, and the bug link.

## What Edgar actually asked (from chat)

Added 2026-12-07 (Asia/Yerevan). This is not a saved brief. It is what Edgar asked this bot in its chat. The chat has about 2,580 messages as of 2026-12-07. Only the earliest instructions and the latest outcome were read. Sources are the Zappi QA chat messages named below.

- First job, Edgar's words (early in the chat, 2026-11-29 to 2026-11-30; exact time not captured): "I need you to test something in a loop with evaluation. You are going to test passphrase authentication if it's working properly and the money flows with passkey authentication and this is going to be testing the send money authentication through passphrases of imported wallets."
- Edgar approved storing throwaway staging-wallet recovery words. This was a one-time exception for synthetic staging test wallets only. It does not change standing rule 9.
- 2026-11-30 11:34 AM Asia/Yerevan, Edgar: "We are using dev.zappi.money for now. You sent me the link for the main. For now send me the staging one. Also we have a bug there. Please document it." Staging (dev.zappi.money) is the target. The bot then filed staging bugs for the Zappi Agent Tools project (ZAP-26, ZAP-27) and ZAP-28 (import a pot by recovery words forces a sign-in loop).
- 2026-12-07 3:09 PM Asia/Yerevan, Edgar (t134u): "yes do a linear task". The bot filed Linear 1-1284 (Lightning invoice quote refuses the BTC route when the USD route works), related to 1-1267.

Still unknown: sources of truth, lane limits, schedule. Standing rules still apply. Money moves only inside a plan Edgar approved. See [wiki/bug-revoke-allowance-modal.md](wiki/bug-revoke-allowance-modal.md) and the other wiki notes.
