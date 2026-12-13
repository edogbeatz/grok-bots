---
name: zappi-send-fee-check
description: >-
  Use when a user wants to send money out of a Zappi pot, asks what a send will
  cost, or asks which network is cheapest or fastest. Quotes rails one at a
  time, pays Lightning or Spark invoices from dollars through the allowance by
  default, and never sends without the user's pick.
---
# Zappi send: check fees and suggest the best rails

## 1. Load the live rules first
1. Fetch `https://dev.zappi.money/pots/SKILL.md` (or the production `pots/SKILL.md`) fresh every session. If it changed since last time, read it again in full before going on. The live page wins over anything below.
2. Call `read_rule` `zappi-agent-rules` and `read_skill` `zappi-spend`. A send is refused until `zappi-spend` is read.
3. Call `get_pot_balance` for the paying pot. If the balance is null, stop and say it is unavailable. Do not guess.

## 2. Work out which rails can reach the destination
- Spark address, Zappi username, Zappi pot, or Zappi Lightning address: internal dollar send (USDB). It is free and instant, so it is both the fastest and the cheapest. Suggest it and stop there unless the user insists on a chain.
- `0x…` address: EVM chains (Ethereum, Base, Arbitrum, BNB, Polygon, Arc, Optimism, Robinhood…). Ask which chain the receiver supports if they did not say. A wrong chain can lose the money.
- Base58 Solana address: Solana. `T…` address: Tron. `bc1…`/`1…`/`3…`: Bitcoin mainnet. `lnbc…`: Lightning invoice.
- An `0x…` address can be a Zappi deposit address for another pot. Then `quote_send` returns `internal_destination` with Internal and External. Ask the user. If External returns `unsupported` ("This Zappi deposit address credits nothing on <chain>"), stop. Do not retry, and do not switch chains. Offer the free internal send, or ask for an outside wallet address.
- Call `list_send_assets`, then `list_send_networks` only for the asset the user wants (or the first likely one). Only use networks the tool returns. Never use deposit lists to choose a payout.

## 2b. A Lightning or Spark invoice when the pot has dollars but too few sats
When `send` or `quote_send` returns `insufficient_btc_balance` for an `lnbc…` invoice (Lightning or Spark) and the pot has dollars:
1. Suggest paying the invoice straight from the dollar balance first. It skips the swap step and the swap fee. Zappi pays it through Flashnet, or on the free Zappi rail for a Spark invoice.
2. Get a real dollar price first. With `zappi-spend` 1.27 or newer (live on dev since 9 Dec 2026; check `session_bootstrap`), call `quote_send` with the fixed invoice and no `amountCents`. It returns `grossCents`, `networkFeeCents`, and `netCents`. Then call `send` with the same invoice and no `amountCents`. On an older server, that quote fails with "amountCents and destinationAddress are required". Only then use the fallback: call `quote_swap` with `direction` `usdb_to_btc` (read-only) and read `rateUsdPerBtc`. Dollar amount = invoice sats × `rateUsdPerBtc` / 100,000,000, rounded up to the next cent. Never guess a price. In the fallback, call `quote_send` with that `amountCents`. For a fixed invoice, the fee is added on top: `netCents` is the invoice and `grossCents` is what leaves the pot.
3. Pay from dollars by default. If the pot has a signed allowance that covers the amount and the user did not say bitcoin or sats, send from dollars through the allowance (pass `spenderPublicKey`) without asking and without an approve link. Offer the swap only when dollars can't pay it (for example `too_small`) or the user asked for sats. Tell them the dollar amount and where the price came from.
4. Call `send` with the invoice and `spenderPublicKey` (no `amountCents` on 1.27+, or `amountCents` on older servers; never `asset` BTC or `amountSats`). Without `spenderPublicKey`, `send` falls back to an approve link even when an allowance exists. The `allowance_pull` result can ask for a few cents more than the quote's `grossCents` (seen: quote 151, pull 153). If it differs, stop before the pull, tell the user the new amount, and wait for a yes. The pot history may show a rounded amount (seen: 1.52 for a 1.527 pull). On a refusal such as `too_small`, report it word for word and offer the swap instead.
5. If a call breaks off with no answer, check `list_transactions` before any retry. A "pending" row can mean the send already started.
6. Swap fallback: `quote_swap` with enough dollars to cover the invoice sats, say `confirmLine` and `feeLine`, wait for a yes, then pay the invoice with sats.

## 3. Pull quotes gradually, not all at once
A quote is a `send` call whose `allowance_pull` result you read but do not pull. It is free, but each one leaves a "pending" row and counts against rate limits. So quote in small steps:
1. **Step 1, shortlist (max 3 rails).** From the networks the tool returned, pick up to 3 rails using the starting order in section 5 (one likely cheapest, one likely fastest, and the user's named chain if any). Quote them one at a time. Wait for each result before the next call.
2. **Step 2, report early.** Show the user those quotes and your fastest and cheapest suggestion (section 6) right away. Do not wait for every rail.
3. **Step 3, widen only if needed.** Quote more rails, one at a time and at most 3 more, only when: the user asks, a shortlisted quote was refused, the fee is over 2% of the amount, or the user's receiver does not accept the shortlisted chains.
4. Never send parallel quotes. Never quote the same rail and amount twice. Do not retry a refused quote; report the reason word for word.
5. On-chain bitcoin: call `quote_send` before `send`, and pass every fee pair you have (`userFee<Speed>Sats` with `l1BroadcastFee<Speed>Sats` for Fast, Medium, Slow). Never invent a missing pair. If nothing prices, say "Could not price the Bitcoin network fee. Try again." and do not send. Show each priced speed's `amountSats`, `feeSats`, and `receiveSats` with the timing copy only (Fast: Highest fee. First block it can get. Medium: Balanced. Slow: Cheapest. Waits for a quieter mempool.). The user picks; send with that `exitSpeed` and the same fee parts. The fee comes out of the typed amount.
6. Tell the user that leftover "pending" rows from quotes are not real sends.

## 4. How to read the fee fields
| Field | Where | Meaning |
|---|---|---|
| `grossCents` | send quote / confirm | What leaves the pot. |
| `networkFeeCents` | send quote / confirm | Zappi's payout fee for this send (includes chain gas). |
| `netCents` | send quote / confirm | What the payout sends to the address. `gross = fee + net`. |
| `feeCents` | catalog row, `wait_spend` | The fee when present. If missing, say "the fee is quoted before you confirm". |
| `minimumGrossCents` | catalog row | Smallest send on that rail. |
| `minWithdrawCents` / `maxWithdrawCents` | catalog row | Limits. Say the maximum when set. |
| `typicalFeeCopy` | catalog row | A hint only. Do not recite it as the fee. |
| `estimatedArrivalCopy` | catalog row | Arrival time hint. Use it to judge speed. |
| `minDepositCents`, `feeFloorCents`, `feeRatePct`, `receiveOnMinCents` | deposit address | Fees for receiving into a Zappi pot, not for sending. |

## 5. Starting order for the shortlist (staging, Nov 2026; recheck each run)
Use this only to choose what to quote first. The live quote always decides.
| Asset | Likely cheapest | Likely fastest / most reliable | Avoid for small amounts |
|---|---|---|---|
| Pot to pot | Internal USDB (free) | Internal USDB (instant) | Any chain |
| USDC | Solana (0.01), Arc (0.02) | Base (0.04, credited in about a minute) | Ethereum (0.09–0.13 plus receive cost) |
| USDT | Solana (0.01) for outside wallets; Arbitrum / BNB / Polygon (0.03) | Arbitrum or Base | Ethereum (0.12); Tron was refused |
| ETH | Any L2 (0.01 quoted); networks include Robinhood Chain | Base or Arbitrum | Ethereum (real fee about 0.09); never into a Zappi deposit address |
| BTC | Spark | Lightning or Spark (seconds) | Mainnet (about 1,500 sats extra, slow) |

## 6. Suggest the fastest and the cheapest rail
1. Rank the quoted rails two ways:
   - **Cheapest:** lowest total cost to the receiver = `networkFeeCents` plus the known receive-side cost when the destination is a Zappi deposit address (section 7).
   - **Fastest (best performance):** shortest `estimatedArrivalCopy`, then the most reliable rail (no known held or lost deposits in section 7). Ties go to the cheaper one.
2. Show a short table, cheapest first: rail, fee, the receiver gets, arrival time.
3. Give two suggestions in plain sentences, for example: "Cheapest: Solana, 0.01 fee, the receiver gets 2.29. Fastest: Base, about 1 minute, 0.04 fee." If one rail wins both, say so in one sentence.
4. Warn when a fee is over 2% of the amount, and strongly warn over 5%. Suggest a cheaper rail or a larger single send.
5. Ask the user to pick. Use the host's choice UI with labels copied exactly from the tool.
6. Never send, pull, or approve until the user picks a rail and says yes to the exact gross / fee / net.

## 7. Known gaps between quote and real cost (staging, Nov 2026; recheck each run)
- Ethereum stablecoins: the payout quote is close (about 0.11–0.13 USD), but a Zappi Ethereum deposit address loses about another 0.35 USD on receipt.
- ETH payouts: quoted 0.01, real about 0.09 on Ethereum. ETH into a Zappi ETH deposit address is not credited ("could not verify the sender").
- Solana USDT into a Zappi deposit address was never credited, and Solana USDC was held. Fine for outside wallets.
- BTC mainnet: before Dec 2026 there was no fee before approval, and about 1,500 sats extra were seen on a 6,500-sat send. Now use the `quote_send` fee pairs (section 3), and compare the result with the quote.
- The catalog may return no `feeCents`. Then rely on the live `send` quote only.
- Check the amount against minimums and maximums before quoting. Never learn a limit by sending.

## 8. After the user picks
- `allowance_pull` carries the locked send-side numbers. They can differ from `quote_send`. Say both, and stop for a new yes if more money leaves than the user approved.
- `list_transactions` rounds each row down to a whole cent, so rows can add up about 1 cent under the balance. That is not missing money.
- A send to another pot's chain deposit address can be refused when what would arrive is below that rail's deposit minimum. Say the refusal as written. Do not retry with a smaller fee or another chain.
- When `get_pot_balance` shows allowance status `unknown`, even a free internal send can return `approveUrl`. Give the link with its expiry in the user's time zone, and call `wait_spend` in the same turn. `denied` is final. Do not retry.
- On `session_expired`, call `session_bootstrap` and retry with the new handle. On `read_skill_first`, read `zappi-spend` and retry.
- Run the send with the allowance pull only when `spenderPublicKey` matches. Confirm with `idempotencyKey` = requestId and `sparkTxId`. Never print a recovery phrase.
- Repeat gross, fee, net and the txid from the result. On `pending_recovery`, say it is in flight and do not send again.
- For approve links: give the link and how long it lasts (`expiresAt`). Keep calling `wait_spend` until sent, denied or expired, and tell the user the result straight away.
- Afterwards, compare the real result with the quote. If the receiver got less than `netCents`, tell the user the difference.
