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

Empty. The live profile has no job brief. A 2026-11-29 wait-for-Edgar standing-rules wrapper is present (2021 characters). That wrapper only says the repo brief is empty and tells the bot not to invent a job. It is not a recovered brief. Do not invent one. Do not treat the wrapper as the missing original brief.

See [status.md](status.md).

## What Edgar actually asked (from chat)

Added 2026-12-07 (Asia/Yerevan). This is not a saved brief. It is what Edgar asked this bot in its chat. The chat has about 2,580 messages as of 2026-12-07. Only the earliest instructions and the latest outcome were read. Sources are the Zappi QA chat messages named below.

- First job, Edgar's words (early in the chat, 2026-11-29 to 2026-11-30; exact time not captured): "I need you to test something in a loop with evaluation. You are going to test passphrase authentication if it's working properly and the money flows with passkey authentication and this is going to be testing the send money authentication through passphrases of imported wallets."
- Edgar approved storing throwaway staging-wallet recovery words. This was a one-time exception for synthetic staging test wallets only. It does not change standing rule 9.
- 2026-11-30 11:34 AM Asia/Yerevan, Edgar: "We are using dev.zappi.money for now. You sent me the link for the main. For now send me the staging one. Also we have a bug there. Please document it." Staging (dev.zappi.money) is the target. The bot then filed staging bugs for the Zappi Agent Tools project (ZAP-26, ZAP-27) and ZAP-28 (import a pot by recovery words forces a sign-in loop).
- 2026-12-07 3:09 PM Asia/Yerevan, Edgar (t134u): "yes do a linear task". The bot filed Linear 1-1284 (Lightning invoice quote refuses the BTC route when the USD route works), related to 1-1267.

Still unknown: sources of truth, lane limits, schedule. Standing rules still apply. Money moves only inside a plan Edgar approved. See [wiki/bug-revoke-allowance-modal.md](wiki/bug-revoke-allowance-modal.md) and the other wiki notes.
