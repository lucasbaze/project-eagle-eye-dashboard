# Economic Utility baseline

## Status

This offline report was generated from canonical compiled evidence at `2026-12-17T16:11:55.737356Z` with research cutoff `2026-12-17`. It reports separate diagnostics and does not create a composite score.

## Headline evidence

- **Historical ledger context — 35,823,456.84 BTC of change-adjusted on-chain transfer value in 2025.** Period: 2025-01-01 to 2025-12-31; source: `data/capital-migration/asset-movement-annual.csv`; status: proxy; confidence: medium; limitation: Change-adjusted, not entity-adjusted; self-transfers and service batching remain possible; some years have missing source days.
- **Observable ledger activity — unavailable at the 2026-12-17 research cutoff.** Period: unavailable; source: `documented gap / no accepted artifact`; status: proxy; confidence: unavailable; limitation: Mechanical ledger activity; change adjustment does not resolve entities, commerce, or final expenditure. The transaction-count companion is also unavailable: Period: unavailable; source: `documented gap / no accepted artifact`; status: proxy; confidence: unavailable; limitation: Batching, consolidation, inscriptions, exchange behavior, and protocol use make transactions non-equivalent to payments or users.
- **Current direct-acceptance baseline — 30,006 active BTC Map locations on 2026-12-17.** Period: 2026-12-17; source: `data/economic-utility/btcmap/2026-12-17.json`; status: direct diagnostic; confidence: medium; limitation: Listing presence is not proof of completed payments, transaction volume, revenue, continuous acceptance, or historical acceptance.

## Interpretation

The annual transfer series is historical ledger-movement context. Change adjustment narrows raw output churn but does not resolve entities, self-transfers, service batching, commerce, final expenditure, revenue, or users. The missing live network artifact remains visible as unavailable rather than being converted to zero.

BTC Map measures a current reported direct-acceptance surface. It is not transaction evidence, and the current snapshot is not back-cast into a historical series. Rail tags, verification age, deleted records, and geography limits remain properties of the source snapshot rather than evidence of economic volume.

## Blockers

- Economic Utility live network activity is unavailable: no accepted live network-activity artifact was supplied; the prior Blockchain.com retrieval returned HTTP 503.

## Guardrails

- No transfer-value-as-commerce or transaction-count-as-users claim.
- No BTC Map back-cast and no listing-to-payment or listing-to-revenue inference.
- Null means unavailable, not zero.
- No composite score.
