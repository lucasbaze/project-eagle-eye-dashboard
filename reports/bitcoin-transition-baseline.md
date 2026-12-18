# Bitcoin-transition baseline

## Canonical status

Generated offline at `2026-12-17T16:11:55.737356Z` from accepted artifacts through `2026-12-17`. The lanes remain separate; there is no composite score.

## Capital Migration

- **Scale — Bitcoin equaled 0.3376% of measured private wealth at 2025-12-31.** Period: 2025-01-01 to 2025-12-31; source: `data/capital-migration/global-wealth-annual.csv`; status: proxy; confidence: medium; limitation: Network value includes inaccessible and institutionally held BTC; repricing is not net capital migration; denominator scope changes at 2023.
- **Comparability break — the wealth denominator changes at 2023-12-31.** Period: 2023-01-01 to 2023-12-31; source: `data/capital-migration/global-wealth-annual.csv`; status: proxy; confidence: medium-low; limitation: Network value includes inaccessible and institutionally held BTC; repricing is not net capital migration; denominator scope changes at 2023. Methodology break at 2023: Derived by summing rounded 2023 wealth-pyramid bands (USD 213.8tn + 177.2tn + 56.5tn + 2.4tn); methodology/sample break from 2022.

The pre-2023 217-market modeled denominator and the 2023-onward UBS 56-market sample are distinct comparable series. The break is not backfilled or silently spliced, and price-driven network-value change is not treated as net capital migration.

## Economic Utility

- **Observable ledger activity — unavailable at the 2026-12-17 research cutoff.** Period: unavailable; source: `documented gap / no accepted artifact`; status: proxy; confidence: unavailable; limitation: Mechanical ledger activity; change adjustment does not resolve entities, commerce, or final expenditure.
- **Direct acceptance — 30,006 active BTC Map locations on 2026-12-17.** Period: 2026-12-17; source: `data/economic-utility/btcmap/2026-12-17.json`; status: direct diagnostic; confidence: medium; limitation: Listing presence is not proof of completed payments, transaction volume, revenue, continuous acceptance, or historical acceptance.

The BTC Map point is current only. It is not a historical acceptance series and does not establish completed transactions, volume, revenue, or continuous acceptance.

## Resistance to Capture

- **Frozen pool-attribution baseline — top-four share 71.0813% and HHI 1,565.90 across blocks 977199 to 979214.** Period: 977199 to 979214; source: `data/mining-pool-concentration/20261207T235809Z.json`; status: proxy; confidence: medium; limitation: Attributed pool coordination is not miner ownership, beneficial ownership, common control, geography, or transaction-template authority. HHI metadata: Period: 977199 to 979214; source: `data/mining-pool-concentration/20261207T235809Z.json`; status: proxy; confidence: medium; limitation: Category HHI reflects pool labels, not ownership or common control.
- **Adjacent-window sensitivity — five exact 2,016-block windows span 70.6845–73.5119% top-four share, 1520.84–1603.22 HHI, and 2–10 Unknown blocks.** Period: 969135 to 979214; source: `data/mining-pool-concentration/20261217T155726Z-adjacent-window-sensitivity.json`; status: proxy; confidence: medium; limitation: Five-window descriptive range does not establish a statistical noise threshold or ownership concentration.
- **Exact anchor — 71.081349% top-four / 1565.90 HHI, with zero restatement delta (+0.0000% top-four, +0.00 HHI, +0.0000% Unknown).** Period: 977199 to 979214; source: `data/mining-pool-concentration/20261217T155726Z-adjacent-window-sensitivity.json`; the ordered anchor heights and hashes match the pinned frozen baseline.

These values describe attributed pool categories. They do not identify miner ownership, beneficial ownership, common control, geography, transaction-template authority, or capture probability.

The five-window range is descriptive realized-share variation under one retrieval run and attribution vintage. It does not establish a statistical noise threshold, separate mining luck from changes in hashrate or pool choice, support a causal or quarterly conclusion, or convert pool attribution into ownership concentration.

## Documented gaps

- **Monetary Sovereignty — documented gap at 2026-12-17.** Period: unavailable; source: `documented gap / no accepted artifact`; status: unavailable; confidence: unavailable; limitation: No accepted beneficial-owner and custody-mode census exists.
- **Financial Maturity — documented gap at 2026-12-17.** Period: unavailable; source: `documented gap / no accepted artifact`; status: unavailable; confidence: unavailable; limitation: No accepted complete, non-duplicative global exposure dataset exists.
- **Commercial Adoption — documented gap at 2026-12-17.** Period: unavailable; source: `documented gap / no accepted artifact`; status: unavailable; confidence: unavailable; limitation: No accepted aggregate business-revenue dataset exists.
- **Labor Adoption — documented gap at 2026-12-17.** Period: unavailable; source: `documented gap / no accepted artifact`; status: unavailable; confidence: unavailable; limitation: No accepted global payroll census distinguishes direct BTC compensation from conversion services.
- **Institutional Resilience — documented gap at 2026-12-17.** Period: unavailable; source: `documented gap / no accepted artifact`; status: unavailable; confidence: unavailable; limitation: No accepted versioned legal taxonomy and jurisdiction review is compiled.

## Blockers

- Commercial Adoption is a documented gap: No accepted aggregate business-revenue dataset exists.
- Economic Utility live network activity is unavailable: no accepted live network-activity artifact was supplied; the prior Blockchain.com retrieval returned HTTP 503.
- Financial Maturity is a documented gap: No accepted complete, non-duplicative global exposure dataset exists.
- Institutional Resilience is a documented gap: No accepted versioned legal taxonomy and jurisdiction review is compiled.
- Labor Adoption is a documented gap: No accepted global payroll census distinguishes direct BTC compensation from conversion services.
- Monetary Sovereignty is a documented gap: No accepted beneficial-owner and custody-mode census exists.

## Guardrails

- No composite score.
- No back-cast BTC Map series.
- No attributed-pool-equals-ownership claim.
- No transfer-value-as-commerce or transaction-count-as-users claim.
- Unavailable values remain null, not numeric zero.
