# Zappi staging discovery, 20 Nov 2026 (condensed)

Written 2026-12-07 (Asia/Yerevan) by Ari from the raw run on Ari's box (`/workspace/zappi-test-swarm/run-2026-11-20/discovery.md`, 24 KB, plus raw tool output). Pot names, ids, addresses, balances and transaction ids were removed. Raw tool output is not copied. Read-only: no send, swap, refund, deposit mint, pairing or login was called. Network was MAINNET (real money) on `https://dev.zappi.money`. Started 2026-11-20 21:29 Asia/Yerevan. Playbooks read: `zappi-spend` 1.12.2, `zappi-deposit` 1.13.1, `zappi-agent-rules` 1.5.3.

## Can the chat pay without a per-send approval?
Not confirmed. Treat every spend as needing approval unless Edgar confirms an active allowance on the pot page. `list_pots` said a spender key was registered and the human saves the allowance on the pot page. Neither pot returned an allowance id or a remaining-allowance figure. `zappi-spend` says bitcoin is approval-only even with a dollar allowance, and Lightning sends return an approve link.

## Catalog size
32 send rails across 5 send assets (BTC, ETH, USDC, USDT, USDB). 22 deposit rails. The `spark` network shows as "Zappi". The full expected matrix is in [../../zappi-qa/wiki/test-loop-checklist.md](../../zappi-qa/wiki/test-loop-checklist.md).

## Swap quotes (USD to BTC, same pot, quotes only, `swap` never called)
- USD to BTC: 1 and 50 cents refused ("That amount is below the minimum for this route"). $1.00 quoted: fee 10 bps ($0.01), 1,663 sats out, about $60,132 per BTC.
- BTC to USD: 1, 100 and 1,000 sats refused. 1,663 sats quoted: fee 11 bps, 96 cents out, about $57,727 per BTC. The minimum is between 1,001 and 1,663 sats.
- Spread to flag in product review: a $1.00 round trip (USD to BTC to USD) returns about $0.96. That is about 4% all in. Rates are point-in-time and quote ids expire quickly, so quote again before any approved swap.

## Baseline history findings (for the web UI review)
- Several failed `spark_send_out` rows in sats history: check that the error copy is not empty or misleading.
- Unsupported-asset rows, a Solana USDC deposit stuck "funding the internal leg", and two 1-wei ETH deposits shown as refundable. Check that the list is usable and that the refund call to action is clear. Do not refund unless Edgar says so.
- One `spark_receive_in` row appeared in `list_transactions` but not in `wallet_events`.
- The staging fee card at `/.well-known/agent-skills/zappi-agent-pot/fees` had no live card.

## Proposed test plan (no money moves until Edgar says yes)
- **Phase A, no outside address:** internal USDB send between the two test pots and back (expected fee $0), then a $1.00 USD to BTC swap and a 1,663-sat BTC to USD swap (expected cost about $0.04 all in).
- **Phase B, outside destinations Edgar must paste:** USDC on Base, Solana and Ethereum; USDT on Tron and Solana; ETH on Base; Lightning; Bitcoin. Suggested $2.00 per dollar rail, then use the live quote for the true minimum and fee. A full sweep of all rails would cost more than the pot held, so run it in slices.
- **Phase C, web UI review** after or alongside each send: list vs detail labels, direction, amounts, status, times, counterparties.
- Safety: never invent addresses; prefer an address Edgar controls. Re-quote right before any send. Per-send approval applies.

Later runs of this plan are in the 2026-11-21 raw notes (phase A sends and returns) and the 22 Nov chain-send test summarised in [../../zappi-ux-judge-agent-side/wiki/ux-specs-summary-2026-11-22.md](../../zappi-ux-judge-agent-side/wiki/ux-specs-summary-2026-11-22.md).
