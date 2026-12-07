# Zappi agent-side UX eval: round digest (22 to 27 Nov 2026)

Written 2026-12-07 (Asia/Yerevan) by Ari from the raw eval notes on Ari's box (`/workspace/zappi-ux/`). The raw notes stay on the box. They name test pots and show balances, so they are not copied. This digest drops pot names, ids, transaction ids, and balances. It keeps the scores, the regressions, and the fixes.

How to read it. Each round runs the same flow list ("J01..." and, from round 20, "J47-J57") through the Zappi MCP tools on staging (dev.zappi.money), as a human user would. Scores are Pass, Friction, Broken, or Skipped. Times are Asia/Yerevan (UTC+4). A "Skipped" often means a safety block or the no-send rule, not a product bug.

## Score table

| Round | Date and time | Pass / Friction / Broken / Skipped | Main change |
| --- | --- | --- | --- |
| Re-run 2 | 22 Nov 18:18 | 9 / 4 / 1 / 1 Blocked | The $0.10 internal send did not run. Staging now refuses sends between your own pots (`self_send`) until a website setting is on (1-1189). Earlier run (16:03) was 4 / 7 / 5. |
| 2 | 22 Nov 18:51 | 13 / 5 / 2 / 1 | Most targeted fixes live. Two new Broken items in balances. Payment skipped (setting off). |
| 3 | 22 Nov 19:08 | 11 / 0 / 6 / 1 | Blocker: `quote_send`, `list_send_assets`, `list_send_networks` failed with an output-schema validation error (schema declared, text-only result). |
| 4 | 22 Nov 19:21 | 23 / 1 / 0 / 1 | GREEN. Schema error fixed. |
| 5 | 22 Nov 23:04 | 19 / 5 / 0 / 1 | structuredContent still returned. Five Friction items. |
| 6 | 22 Nov 23:31 | 22 / 1 / 0 / 2 | No regression. |
| 7 | 23 Nov 00:24 | 24 / 2 / 0 / 2 (27 / 3 / 0 / 2 with new J29-J32) | Regression J17 (Tron): told minimum was one cent too low. |
| 8 | 23 Nov 00:51 | 30 / 0 / 1 / 1 | J17 Tron Broken: the told minimum was refused for a new reason (credit below the deposit-address floor). |
| 9 | 23 Nov 01:15 | 31 / 2 / 0 / 1 | J17 fixed: the told minimum now quotes and one cent less is refused. Solana minimum now includes receive-side cost. |
| 10 | 23 Nov 10:51 | 31 / 4 / 0 / 1 | History tools still work after PR 361 removed unused routes. Floors move with route price. |
| 11 | 23 Nov 12:33 | 38 / 4 / 0 / 4 | PR 358 refusals work. |
| 12 | 23 Nov 12:51 | 40 / 0 / 0 / 6 | The four Friction items passed. Extra Skips were eval limits. |
| 13 | 23 Nov 13:10 | 39 / 0 / 0 / 7 | One-point drop was Auto-review blocks, not product. |
| 14 | 23 Nov 15:40 | 27 / 1 / 4 / 14 | The same-account pot setting read OFF, so sibling addresses return `self_send`. |
| 15 | 23 Nov 15:52 | 24 / 1 / 1 / 20 | PR 366 fix confirmed (sibling Lightning address returns `self_send` with a settings link). No product regression. |
| 16 | 23 Nov 16:30 | 25 / 0 / 1 / 20 | J06 allowance line fixed (says no allowance is active, every send needs approval). |
| 17 | 23 Nov 16:46 | 24 / 0 / 1 / 21 | J07 history fixed (old rows rewritten to Send out). New regression J08: one pot's history returned only "Request refused." |
| 18 | 23 Nov 16:55 | not scored | Session had no attached pot ("Paired elsewhere" on every pot) after the MCP session was re-authorized. Every per-pot call failed. |
| 18b | 23 Nov 17:05 | 25 / 0 / 0 / 21 | J08 fixed. J07 still holds. |
| 19 | 23 Nov 17:09 | 23 / 0 / 0 / 23 | Two quotes blocked by Auto-review (eval-side). Not retried. |
| 20 | 23 Nov 17:47 | 23 / 0 / 1 / 22, plus J47-J57: 5 / 6 / 0 / 0 | Broken J40: a testnet Lightning invoice was quoted on mainnet. |
| 21 | 27 Nov 15:09 | did not run | The Zappi connector needed re-auth (needsAuth). Deploy 5fc2374 seen at 15:10. No scores. |
| 22 | 27 Nov 16:00 | did not run | Same auth block. The routine paused itself (recurring auth failure). |

Last scored state: round 20, Pass 28 / Friction 6 / Broken 1 / Skipped 22 (RED because of J40).

## Fixed during the rounds
- 1-1185: `quote_send` without a pot now asks "Which pot should I use?".
- 1-1201: false inbound rows on the sender's history are gone.
- 1-1182: `wallet_events` first page now matches `list_transactions`.
- 1-1184: `list_pots` text no longer leaks "Spark" wording (only a structured key remains).
- 1-1175: history says "Send out" and "Receive in".
- Minimum-amount copy: told minimums for Solana and Tron now quote, and one cent less is refused with the same figure.
- PR 366: own sibling Lightning address returns `self_send` with a settings link, for BTC and USD.
- PR 369 and a history backfill: old "Receive in" rows rewritten to "Send out".

## Open or recurring problems
- J40: a testnet Lightning invoice is quoted on mainnet (round 20). Fix needed in the quote step.
- The playbook (zappi-spend v1.14.0) contradicted itself on whether an internal send quotes itself, and said `self_send` means the address belongs to the paying pot. That meaning became wrong after 1-1189.
- The playbook needed spender commands the installed spender binary lacked (only `version`, `pubkey`, `pull`), so the "You can spend X of Y" line could not be said.
- After a connector re-auth, the session can list pots but cannot act on them until a pot is attached again (round 18).
- Many "Skipped" rows are Auto-review blocks of quotes to external addresses. They are eval limits. Do not retry a blocked call.

## Rules the judge followed
No money moves without Edgar's approved budget. Edgar's cap for the chain-send test was $20. No key, token, session, or `~/.zappi/` file is read or stored. No retry of a blocked or refused call. No Linear change unless Edgar asks (the Linear drafts below were filed only after Edgar's approval).
