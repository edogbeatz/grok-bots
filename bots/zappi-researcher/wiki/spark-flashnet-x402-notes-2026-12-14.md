<!-- Copied from /workspace/monid-x402-research/spark-flashnet-x402-notes.md on 2026-12-15 (Asia/Yerevan). Research notes, read-only. Public sources only. -->

# Spark, Flashnet and x402 for Zappi pots paying Monid

Researched 2026-12-14, about 17:20 Yerevan time (UTC+4). Read-only.

## Result
- Spark: no official Spark x402 scheme or facilitator in docs.spark.money. Spark's research blog (2026-09-09) says Spark could underpin an x402 facilitator. A third-party demo (SemanticPay, last commit 2026-03-26) shows an x402 flow with Spark BTC invoices.
- Flashnet / Orchestra: no x402 support found. Orchestra can convert spark:USDB to base:USDC. Live limits: min 80 cents. Public estimate for $1.00 gives $0.97 out.
- x402 spec: no Spark scheme. The Lightning scheme (exact lnbtc) accepts a paid invoice proof (preimage) in an "upfront" flow.

## Spark
- https://docs.spark.money/llms.txt : no x402, 402 or facilitator page. Doc search for "x402" returns no x402 page.
- https://www.spark.money/research/x402-protocol-ai-agent-payments (2026-09-09): "x402 currently settles primarily in USDC on Base and Solana"; Spark's instant settlement and USDB "align with the properties x402 facilitators need"; Spark SDK primitives "could underpin a next-generation x402 facilitator". Vision, not a product.
- https://www.spark.money/research/agentic-payments-stablecoin-infrastructure (search snippet 2026-07-25): USDB on Spark for dollar agent payments. No x402 Spark scheme.
- https://docs.spark.money/api-reference/wallet/create-tokens-invoice.md : Spark token invoice with amount, tokenIdentifier, memo, senderSparkAddress. Useful to bind a payment to a request (opinion).
- https://docs.spark.money/wallets/spark-signer.md : keys are BIP32 under m/8797555'; identity key signs ECDSA and Schnorr. No EVM path. No EIP-712 documented.
- https://github.com/SemanticPay/x402-facilitator-spark : third party, last commit 2026-03-26. 402 returns a Spark invoice (network "spark", asset "BTC"); client pays; X-PAYMENT carries the invoice; server checks querySparkInvoices. No separate facilitator.
- Lightspark Agent Accounts (2026-11-17): https://www.lightspark.com/news/lightspark/introducing-lightspark-agent-accounts and https://docs.lightspark.com/agent-accounts/payments.md : limits and approvals, stablecoin payouts incl. Base. No x402 mention.

## Flashnet
- https://docs.flashnet.xyz/llms.txt, llms-full.txt (partial, 524 KB cap), doc search for "x402": no x402 feature.
- https://orchestration.flashnet.xyz/v1/orchestration/limits?sourceChain=spark&sourceAsset=USDB&destinationChain=base&destinationAsset=USDC (generatedAt 2026-12-14T13:19:02Z = 17:19 Yerevan): minCents 80, maxCents 5410000, exactOut supported false, fixedEligible false, dynamicProviderLimits possible (relay).
- Same for spark:BTC -> base:USDC: minCents 80, min 1200 sats.
- Public estimate spark:USDB -> base:USDC: amount 1000000 -> estimatedOut 970000, totalFeeAmountUsd 0.019305. Amount 800000 -> estimatedOut 770000, totalFeeAmountUsd 0.019445. Public estimate, no Zappi app fee.
- https://docs.flashnet.xyz/orchestra/quotes.md : delivers to recipientAddress; fixed-output quotes commit estimatedOut on timely full funding, but this route has fixedEligible false.

## x402
- https://docs.x402.org/schemes/overview : exact networks include EVM, SVM, TON, Stellar, NEAR, XRPL, TRON, Bitcoin Lightning (lnbtc). No Spark.
- Repo x402-foundation/x402 specs/schemes/exact : no spark file. Code search "spark" in that repo: 0 hits.
- specs/schemes/exact/scheme_exact_lnbtc.md : client pays a fresh BOLT11 invoice and returns the preimage; upfront flow. Lightning PR #2861 merged 2026-09-23.
- https://docs.x402.org/extensions/sign-in-with-x.md : SIWX "Works with EVM (Ethereum, Base, etc.) and Solana wallets".

## Gaps
- No official Spark x402 scheme. Whether Spark or Lightspark plan one: unknown.
- No Flashnet x402 or payment-proof API found.
- Whether Orchestra can deliver Base USDC to a contract address or pay an EIP-3009 authorization: not documented.
- Monid workspace top-up methods: not checked.
- X posts not checked.

## Added 2026-12-14 ~17:23 Yerevan
- Breez spark-sdk issue #1242 "x402 support", opened 2026-10-15 by kingonly: add x402 client and server; start from Lightning; asks whether stables can be used for receive. Milestone moved to 0.30.0 on 2026-12-01. https://github.com/breez/spark-sdk/issues/1242
- Sub-issues opened 2026-12-03: #1392 "x402 Core client/server support + Lightning", #1393 "x402 USDC support" (no descriptions). 0 of 2 completed.
- Draft PR #1353 "Add support for the x402 protocol", open, not merged, created 2026-11-27, updated 2026-12-03. "payments made over Lightning". Client: "Pay from a token balance such as USDB or stable balance automatically"; per-payment limits; resume without paying twice. Uses exact lnbtc and shared-key proposal x402 PR #3699. SDK settles itself instead of a facilitator. https://github.com/breez/spark-sdk/pull/1353
- utxodotfun/s402: third-party "Spark-native payment protocol", Spark invoices, proof = invoice fulfillment tx_id. Last commit 2026-03-13. https://github.com/utxodotfun/s402
- X: no posts from @spark/@buildonspark/@sparkmoney/@flashnet/@breez_tech/@lightspark matching x402. Other "x402 spark" hits were unrelated (e.g. Loyal Spark, a Base x402 seller).
- t402 docs: fetch failed again (HTTP 500). UNVERIFIED.
