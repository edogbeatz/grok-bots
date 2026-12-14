<!-- Scrubbed copy, 2026-12-07 (Asia/Yerevan). Source: the 3-hour test-and-improve loop checklist on Ari's box (/workspace/zappi-test-loop/checklist.md). Test pot names, balances and ids removed. The routine that wrote it may belong to another bot; it is filed under zappi-qa because it is a QA checklist. -->

# Zappi test-and-improve loop — checklist

Living test list for routine `zappi-hourly-network-and-currency-check` (Zappi 3-hour test and improve loop).
Update this file each run: add tests for gaps, remove checks that no longer apply.

Hard limits (every run): move no money (no send, swap, withdraw, deposit), create no pot, sign up for no account, fill no form. Staging only. Never print or store secrets, sessions, seeds, `zpc_` tokens, or `~/.zappi/` files. Contact no one. Never close or edit existing Linear issues.

Copy rules to assert on every user-visible surface:

- Product copy may and should say Spark, and may say USDB. Text never says Orchestra, Flashnet, or Nest.
- Partner logos (Spark, Flashnet) may show on the marketing site (zappi.money).
- Dollars = USDB.
- Network id `spark` is labelled "Spark".
- Internal type names, file names, and API fields may keep vendor names.

## Connector and live catalog

| Check | How | Last run | Result |
| --- | --- | --- | --- |
| `user-zappi` connector authenticated (read-only) | `whoami` | 2026-11-23 12:00 Asia/Yerevan | PASS — signed in, MAINNET (read-only on mainnet allowed by Edgar 2026-11-22). |
| Test pot attached (pass pot to every call) | `get_pot_balance` | 2026-11-23 18:00 | PASS |
| `list_send_assets` | Zappi connector, read-only | 2026-11-23 18:00 | PASS — 5 assets |
| `list_send_networks` for each send asset | Zappi connector, read-only | 2026-11-23 18:00 | PASS — 32 rails |
| Quote / fee estimate for each send asset × network, without sending | Zappi connector quote/fee tools only | 2026-11-23 18:00 | 29/32 quoted (28 with a fee + btc/lightning, which quotes any destination, 1-1204). Not priced: btc/mainnet, usdt/hyperevm, usdb/spark (own pot only) |
| Retry a failed quote once; a single flake is not a bug | same | 2026-11-23 18:00 | usdt/hyperevm refused again on retry; btc/mainnet unpriced again on retry |
| Read-only deposit assets | Zappi connector | 2026-11-23 18:00 | PASS — usd: 5, btc: 1 |
| Read-only deposit networks per asset | Zappi connector | 2026-11-23 18:00 | PASS — 22 rails |
| Read-only deposit addresses (existence / format only; do not store secrets) | Zappi connector | 2026-11-23 18:00 | PASS — 22/22 ready |
| Connector copy: `spark` labeled "Zappi"; no Spark/Orchestra/Flashnet/Nest in tool labels | From live `list_send_networks` / `list_deposit_networks` | 2026-11-23 18:00 | PASS |

### Expected send matrix (baseline, not live this run)

Last live catalog: zappi-test-swarm discovery on 2026-11-20, from `list_send_assets` / `list_send_networks`. Re-verify live once the connector is signed in. Do not treat this table as a pass or fail for a later run until it is quoted again.

Send assets: BTC, ETH, USDC, USDT, USDB.

| Asset | Network id | Shown name | Outside wallet only | Catalog fee hint (2026-11-20) | Arrival hint (2026-11-20) | Live quote this run |
| --- | --- | --- | --- | --- | --- | --- |
| usdb | spark | Zappi | no | Free | Instant | SKIPPED |
| btc | mainnet | Bitcoin | no | Quoted before confirm | ~10–60 min (1–3 confirmations) | SKIPPED |
| btc | lightning | Lightning | no | (none) | About a minute | SKIPPED |
| eth | arbitrum | Arbitrum One | no | Quoted before confirm | Usually a few minutes; payout can take about 30 minutes | SKIPPED |
| eth | base | Base | no | Quoted before confirm | ~1–3 min | SKIPPED |
| eth | ethereum | Ethereum | no | Quoted before confirm | ~3–12 min (12+ confirmations) | SKIPPED |
| eth | optimism | Optimism | yes | Quoted before confirm | ~1–3 min | SKIPPED |
| eth | robinhood | Robinhood Chain | no | Quoted before confirm | ~1–3 min | SKIPPED |
| usdc | arbitrum | Arbitrum One | no | 0.1% | Usually a few minutes; payout can take about 30 minutes | SKIPPED |
| usdc | arc | Arc | no | 0.1% | ~1–3 min | SKIPPED |
| usdc | avalanche | Avalanche | yes | 0.1% | ~1–3 min | SKIPPED |
| usdc | base | Base | no | 0.1% | ~1–3 min | SKIPPED |
| usdc | bsc | BNB | no | 0.1% | ~1–3 min | SKIPPED |
| usdc | ethereum | Ethereum | no | 0.1% | ~3–12 min (12+ confirmations) | SKIPPED |
| usdc | hypercore | HyperCore | yes | 0.1% | ~1–3 min | SKIPPED |
| usdc | hyperevm | HyperEVM | yes | 0.1% | ~1–3 min | SKIPPED |
| usdc | monad | Monad | yes | 0.5% | ~1–3 min | SKIPPED |
| usdc | optimism | Optimism | yes | 0.1% | ~1–3 min | SKIPPED |
| usdc | polygon | Polygon | no | 0.1% | ~2–5 min | SKIPPED |
| usdc | sei | Sei | yes | 0.1% | ~1–3 min | SKIPPED |
| usdc | solana | Solana | no | 0.1% (min $0.12) | ~15–30 seconds | SKIPPED |
| usdc | tempo | Tempo | yes | 0.1% | ~1–3 min | SKIPPED |
| usdt | arbitrum | Arbitrum One | no | 0.1% (min $0.03) | Usually a few minutes; payout can take about 30 minutes | SKIPPED |
| usdt | base | Base | no | 0.1% | ~1–3 min | SKIPPED |
| usdt | bsc | BNB | no | 0.1% | ~1–3 min | SKIPPED |
| usdt | ethereum | Ethereum | no | 0.1% (min $0.51) | ~3–12 min (12+ confirmations) | SKIPPED |
| usdt | hyperevm | HyperEVM | yes | Quoted before confirm | ~1–3 min | SKIPPED |
| usdt | optimism | Optimism | yes | 0.1% | ~1–3 min | SKIPPED |
| usdt | plasma | Plasma | yes | 0.1% (min $0.03) | ~1–3 min | SKIPPED |
| usdt | polygon | Polygon | no | 0.1% | ~2–5 min | SKIPPED |
| usdt | solana | Solana | no | 0.1% (min $0.12) | ~15–30 seconds | SKIPPED |
| usdt | tron | Tron | no | 0.1% | ~1 min (19 confirmations) | SKIPPED |

Total send rails in the 2026-11-20 catalog: 32.

### Expected deposit matrix (baseline, not live this run)

From 2026-11-20 `list_deposit_assets` / `list_deposit_networks` (USD ledger unless noted).

| Ledger / asset | Network id | Shown name | Min deposit (cents, 2026-11-20) | Address this run |
| --- | --- | --- | --- | --- |
| usd / usdb | spark | Zappi | (none in catalog) | SKIPPED |
| usd / usdc | arbitrum, arc, base, bsc, ethereum, polygon, solana | Arbitrum, Arc, Base, BNB, Ethereum, Polygon, Solana | 200 | SKIPPED |
| usd / usdt | arbitrum, base, bsc, ethereum, polygon, solana, tron | same family; Tron min 1500, others 200 | 200 / 1500 | SKIPPED |
| usd / btc | mainnet | Bitcoin | 80 | SKIPPED |
| usd / eth | arbitrum, base, ethereum, robinhood | Arbitrum, Base, Ethereum, Robinhood Chain | 200 | SKIPPED |
| btc / btc | lightning, mainnet | Lightning, Bitcoin | 80 | SKIPPED |

Notes for the next live catalog run:

- USD-ledger BTC deposit listed Bitcoin only; Lightning was called out as crediting the BTC balance, not USD.
- Send ETH/USDC labels used "Arbitrum One"; deposit ETH/USDC labels used "Arbitrum". Re-check live whether that mismatch remains.
- Connector copy on 2026-11-20 already showed `networkId` `spark` as "Zappi". Re-confirm live.

## Staging UI (no sign-in)

| Check | How | Last run | Result |
| --- | --- | --- | --- |
| `https://dev.zappi.money/api/health` returns ok | curl | 2026-11-23 12:00 Asia/Yerevan | PASS — `{"status":"ok"}` |
| Home `/` visible copy, no vendor names; Dollar wording ok | headless Chrome dump-dom | 2026-11-23 18:00 | PASS — "A Bitcoin and Dollar wallet." No Spark/Orchestra/Flashnet/Nest. |
| Sign-in `/?auth=signin` visible copy | headless Chrome dump-dom | 2026-11-23 18:00 | PASS — email / passkey copy only. No vendor names. |
| `/invite` visible copy | headless Chrome dump-dom + raw HTML | 2026-11-23 18:00 | PASS for copy rules. Page is a public demo (`DEMO_CODE` in `app/invite/page.tsx`); says "Your invite" without a demo label. Logged as an observation, not a bug. |
| `/sdk` visible copy | headless Chrome dump-dom | 2026-11-23 18:00 | PASS for copy rules. Demo catalog (USDC, USDT, Bitcoin, 2 networks each). No vendor names. |
| Signed-out app routes (`/send`, `/swap`, `/receive`, `/deposit`, `/withdraw`, `/pots`, …) | curl follow redirects | 2026-11-21 | PASS as auth walls — they redirect to `?auth=signin&next=…`. Not tested inside the signed-in cashier. |
| In-app activity chips, receipt labels, error messages obey copy rules | Staging JS bundles + `develop` source (cannot open signed-in UI) | 2026-11-21 | FAIL — see 1-1179. |

### In-app copy inventory (failed 2026-11-21)

Keep these in the list until the fix ships and the live staging JS no longer contains them.

- `chipFor()` in `lib/wallet/realtime/machine.ts`: "Deposit via Flashnet · …"
- `formatChainLabel()` in `lib/cashier/orchestration-format.ts`: `spark` → "Spark"; route lines from `orchestraRoutePhrase()`
- Settlement / order labels in the same file: "Spark tx hash", "Spark transaction hash", "Spark tx", "Spark transaction", copy-label "Orchestra order"
- `lib/wallet/spark-init-error.ts`: "Could not reach the Spark network from this device…"
- `lib/wallet/spark-send.ts`: "The Spark transfer may already have been sent."
- `lib/wallet/spark-receive.ts`: "Spark did not return a Bitcoin deposit address."
- `lib/wallet/read-local-spark-balance.ts`: "Spark balance unavailable"
- Lower confidence: "Spark wallet operations require MAINNET."; "Invalid Spark address prefix"; "Failed to encode Spark address"; "Spark address is not an invoice" if they can appear in the UI

Do not change explorer destinations (`sparkscan.io`, `orchestra.flashnet.xyz`) without Edgar. Recheck only whether visible labels still name the vendors.

## Live results 2026-11-23 18:00 (test pot)

- Deposit 22/22. Quotes 27/31 (btc/mainnet: 0 sats). New 1-1243 (Orchestra in quote copy), 1-1244 (fee jumps). 1-1227 explained by rewritten ledger.

## Live results 2026-11-23 15:00 (test pot)

- Deposit 22/22. Quotes 28/31 (usdt/hyperevm removed). 1-1204 fixed live. New 1-1227 (USD balance 0, no outflow).

## Live results 2026-11-23 12:00 (test pot)

- Deposit 22/22. Quotes 29/32. No new issues. nest #358 (1-1204) merged 11:26 but not live yet; recheck.

## Live results 2026-11-23 09:00 (test pot)

- Deposit 22/22. Quotes 29/32. No new issues. No PR changes since 06:00.

## Live results 2026-11-23 06:00 (test pot)

- Deposit 22/22. Quotes 29/32. No new issues. No PR changes since 03:00.

## Live results 2026-11-23 03:00 (test pot)

- Deposit 22/22. Quotes 29/32 (outside Solana/Tron wallets restore 3 rails). No new issues. 1-1204 still open (fix nest #358 open); 1-1202 fix nest #359/#360 merged, not verifiable with own pots.

## Live results 2026-11-22 23:55 (test pot)

- Deposit 22/22. Quotes 26/32. New 1-1204 (Lightning quote accepts any destination). Own-pot Solana/Tron/Zappi addresses now self_send.

## Live results 2026-11-22 21:00 (test pot)

- Deposit 22/22. Quotes 27/32. New 1-1203 (BTC cents vs sats minimums). 1-1186, 1-1187, 1-1188, 1-1192, 1-1202 still open.

## Live results 2026-11-22 18:00 (test pot)

- Deposit 22/22. Quotes 27/32. New 1-1202 (Tron min advice). 1-1188 vendor names gone, raw code left.

## Next checks to add

- 1-1243: on any refused quote, scan message for Orchestra/Flashnet/Spark/Nest and "idempotency key".
- 1-1244: quote usdc/ethereum, usdt/ethereum, usdc/hyperevm, usdt/tron 3 times in a row; flag spread > 2x or same networkCost across chains.
- 1-1227: balance must equal ledger; watch that history entries do not change after they appear.
- btc/mainnet: the pot had no BTC after the 16:30 swap; quote is INSUFFICIENT_BTC_BALANCE until BTC returns.
- Tron outside test address: TVjpchRyV9wdpj6kmwqVsBDWY1J8PaFtnb.

- 1-1227: pot USD balance vs ledger. Expected = last balance + ledger in − out. Flag any drop with no ledger entry. 15:00: the balance did not match the ledger.
- usdt/hyperevm left the send catalog 15:00 (31 rails). Flag if it returns and still refuses (1-1186).
- USDC/base 49.8 deposit: processing since 11:29, standing_deposit awaiting_approval. Flag if still stuck after 24 h.

- Outside test destinations (public, not token contracts): EVM 0xd8dA…A96045; Solana 9WzDXw…YtAWWM (System-owned wallet); Tron TMuA6Y…JireY9 (account, no contract); BTC bc1qxy…fjhx0wlh (BIP173 example). Use these for usdc/usdt solana and usdt/tron.
- btc/lightning: "not-an-address", EVM and own bc1p are refused since 15:00 (1-1204 fixed). Keep as a regression check.
- btc/mainnet to own BTC deposit address should be self_send (03:00: still unpriced; 1-1204 note).
- 1-1202: needs a pot on a different account to re-test Tron pot minimum (own pots now self_send). Outside Tron quotes at 500/1700/2000.
- Outside (non-Zappi) Lightning and Zappi destinations so btc/lightning and usdb/spark get a real priced quote.
- Recheck 1-1187 burn address 0x…dEaD on outside EVM rails (03:00: refused on Sei only; base, ethereum, optimism quote it).
- btc/mainnet quote uses amountSats. 5000 sats is too_small ("at least 8,530 sats"); 9000 is unpriced (1-1192).
- Bitcoin min check (1-1203): convert minAmountSmallest sats to cents with the USD-ledger rate (200 cents / its sats). Must match within 10%. 03:00: the check still fails.
- Held deposits: two USDC/solana deposits review_required (standing_internal_funding) for 3+ runs; covered by 1-1027 (not a loop issue; do not comment).
- quote_send needs read_skill zappi-spend first in each session. Use destinationChain to pin one rail (network returns several).
- Compare list_deposit_networks min vs deposit_address min (usd/btc 80 vs 200, 1-1154).
- Solana send arrival copy: list says "~15–30 seconds", quote says pot sentence (1-1154 comment 03:00).
- get_pot_balance reason text: no raw codes like standing_unsupported_asset (1-1188, still fails).

## Older gaps

- Live quote for every row in the send matrix (retry once on failure).
- Live deposit address for every deposit rail that has a Zappi address (skip outside-wallet-only send rails).
- Re-check connector labels vs UI labels (Arbitrum vs Arbitrum One, USDB vs Dollars).
- Signed-in cashier network pickers on dev.zappi.money, still without sending.
