# Zappi 3-hour test-and-improve loop: log digest (21 to 23 Nov 2026)

Written 2026-12-07 (Asia/Yerevan) by Ari from the raw loop log on Ari's box (`/workspace/zappi-test-loop/log.md`, 26 KB). Balances, pot names and ids were removed. The checklist is in [test-loop-checklist.md](test-loop-checklist.md). Times are Asia/Yerevan. The loop is read-only: no send, swap, withdraw, deposit, pot, or sign-up. Staging only. At most two fixes per run. Cloud-agent work was not started by the runner.

## Timeline
- **2026-11-21 22:54, first pass (manual start, at Edgar's request).** The Zappi connector needed re-auth, so no live quotes were made. Public staging pages passed copy checks (health, home, sign-in, invite, sdk). In-app copy failed: activity chips, receipt labels, chain labels and error messages still said Flashnet, Spark or Orchestra. Filed Linear 1-1179. Observations (not filed): `/invite` is a public demo page; explorer URLs still point at vendor sites (left as a product choice); a code comment says "Spark stays Spark", which conflicts with the rule that network id `spark` shows as "Zappi".
- **2026-11-21 23:57.** Connector signed in, but every catalog call said no pot attached. The loop did not start pairing (pairing needs Edgar's approval). Open question for Edgar: the connector reports MAINNET, and the routine is staging-only. PR #712 for 1-1179 was open, clean, waiting for a code-owner review.
- **2026-11-22 03:05, 06:00, 09:05.** Same state. No new issues.
- **2026-11-22 15:00, first run with a paired pot.** Deposit addresses 22 of 22 ready. Send quotes 27 of 32 priced. Not priced: btc/mainnet (1-1192), usdt/hyperevm (1-1186), usdt/tron (refused because the destination was the loop's own pot, a test artifact), and two rails refused as `self_send` (own pot). Copy: `get_pot_balance` pending-deposit reasons still said "Flashnet held this deposit" (1-1188). Small inconsistency: list vs deposit-address minimums differ (1-1154). PR #712 for 1-1179 merged to `develop` at 10:23 that day; a proof comment was added.
- **2026-11-22 18:00.** Same counts. New 1-1202: the Tron refusal advises "Send at least $16.34", but the advice ignores the receive-side fee, so that amount is refused. Money path, so report only, no agent. Comments on 1-1188 (raw code `standing_unsupported_asset` still in text) and 1-1187 (a burn-address destination is refused on only one EVM rail while nine others quote it).
- **2026-11-22 18:05.** A duplicate run of the same trigger. Results matched. Nothing filed, no report sent.
- **2026-11-22 21:00.** Same counts. New 1-1203: Bitcoin minimums disagree between cents and sats. `usdc/arc` minimum flaps between 200 and 203 cents (1-1154).
- **2026-11-22 23:55 to 2026-11-23 18:00.** Runs every three hours. Deposit 22 of 22. Quotes 26 to 29 of 31 or 32 depending on the hour. On 23 Nov 18:00 two new items were filed: 1-1243 (Orchestra named in quote copy) and 1-1244 (fee jumps). 1-1204 (BTC Lightning quote accepted any destination) was fixed live by 15:00. 1-1227 (pot USD balance did not match the ledger) was explained by a rewritten ledger.

## Open items the loop tracks (as of 2026-11-23)
1-1186, 1-1187, 1-1188, 1-1192, 1-1202, 1-1203, 1-1154, 1-1243, 1-1244. Most live in `armmosikyan66/zappi-nest` or touch money or security paths, so they are report-only under standing rule 8. None had a fix PR in the loop's GitHub searches on the last runs.

## Rules the loop follows
Read-only. No money moves. No secrets, sessions, seeds, tokens or `~/.zappi/` files. Contact no one. Never close or edit a Linear issue except to file new findings and add comments as the routine allows. Retry a failed quote once; one flake is not a bug.
