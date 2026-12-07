# Zappi UX specs and drafts: summary page (22 Nov 2026)

Written 2026-12-07 (Asia/Yerevan) by Ari. The full files are large and name test pots and balances. They stay on Ari's box in `/workspace/zappi-ux/` and are not copied. This page keeps the durable findings. Times are Asia/Yerevan.

## Bot-chat skill UX study (10:56 to 11:02, 22 Nov)
Eight user flows were scored on staging. Five were Friction ("how's my money", "can I send 1 dollar to my friend", "cheapest way to send", "how do I add money", "set a limit"). Three were Broken ("what is a pot", recent activity, the after-pair announcement). Top issues, highest first:
1. Three playbooks disagree (website SKILL.md, MCP `read_skill`, live tool text). An agent cannot reliably follow "the skill".
2. `wallet_events` did not match the ledger (phantom events with "Spark" types).
3. `list_send_networks.next` could skip the quote and call `send`. That fights the main safety rule.
4. Internal send as documented did not work (username or pot name returned "Unrecognized address format").
5. Copy leaks of Spark, Orchestra and Nest in user-visible text.
6. `whoami.network` read MAINNET on the dev site (Edgar said that is fine).
7. `need_choice` text was wrong when the pot was only omitted.
8. No user definition of a pot and no in-chat read of the spending limit.
9. `list_held_deposits` called completed deposits "held".
10. Tool descriptions were too long and repeated the same pairing block on read-only tools.

Linear issues filed from this study, after Edgar's approval (11:53): 1-1181, 1-1182, 1-1183, 1-1184, 1-1185. Comments posted on 1-1175 and 1-1177. One draft (mainnet note) was dropped because Edgar said mainnet is OK.

## MCP chat speed and caching spec (22 Nov)
Goal: make the Zappi MCP chat as fast as the Lightspark agent demo, without weakening safety. Do not cache the send catalog or a live balance. Proposed changes:
- A per-chat cache with an explicit handle (not a connection session).
- A combined internal send that quotes inside `send`, then confirms.
- Document the pull command in the spend playbook.
- Shorter, complete tool descriptions.
- Fix copy leaks.
- A low-balance alert for `register_wake`.
Call counts before and after: a new-chat internal send took 9 calls (11 or more if the playbook is followed literally). The target is 2 calls. A warm-chat internal send took 5 to 7 calls. The target is 1 to 2. External or on-chain sends with a non-zero fee keep a separate `quote_send`.
Filed 15:31 after Edgar's approval of all nine drafts: 1-1195 (epic), 1-1196, 1-1197, 1-1198, 1-1199, 1-1200. Comments on 1-1188, 1-1184, 1-1191.

## Payment UX eval (22 Nov)
A reusable regression eval for the agent payment path on staging, with a rubric and a turn list. It records an expired approve link (filed as 1-1193) and a replacement send. Use it as the base for later re-runs.

## Chain sends, pot to pot (22 Nov 20:27 to 20:36)
Budget: $20 cap set by Edgar. Spent: $4.15 gross. Results:
- Solana USDC: Broken. The deposit reached the chain but stayed "held, still on its way" and not refundable, with $0.00 credited.
- Base USDC: Pass, with small friction (credited in about 48 seconds; the quote and the send step showed slightly different fees).
- Lightning: Friction (refused as `internal_destination`; no money moved).
- BTC on-chain: skipped (not enough funds; minimum was 8,530 sats then).
Linear drafts were not filed from this run.
