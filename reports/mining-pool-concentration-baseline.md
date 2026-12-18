# Mining-pool concentration baseline

## Result

**Attributed pool concentration was high in this fixed window: the four largest attributed categories produced 71.0813% of blocks; HHI was 1,565.90.** This is a pool-coordination warning indicator, not a measure of mining ownership or ultimate control.

| Field | Value |
|---|---|
| Measure | Resistance to Capture |
| Metric status | Proxy |
| Observation window | 2,016 contiguous Bitcoin main-chain blocks, heights 977,199–979,214 inclusive |
| Tip anchor | `00000000000000000000f222ee9f73ddc0119cb91299928d05bfb8a6f452c161` |
| Retrieved | 2026-12-07T23:58:09.355296+00:00 |
| Attributed categories | 17 |
| Top-4 share | 71.081349% |
| HHI (0–1) | 0.156590 |
| HHI (0–10,000) | 1,565.90 |
| Unknown | 6 blocks (0.297619%) |
| Calculation confidence | High |
| Construct confidence | Medium-low |

## Attributed block distribution

| Rank | Attributed pool | Blocks | Share |
|---:|---|---:|---:|
| 1 | Foundry USA | 476 | 23.6111% |
| 2 | AntPool | 462 | 22.9167% |
| 3 | F2Pool | 324 | 16.0714% |
| 4 | ViaBTC | 171 | 8.4821% |
| 5 | SpiderPool | 159 | 7.8869% |
| 6 | MARA Pool | 119 | 5.9028% |
| 7 | Luxor | 107 | 5.3075% |
| 8 | OCEAN | 75 | 3.7202% |
| 9 | SECPOOL | 71 | 3.5218% |
| 10 | Braiins Pool | 20 | 0.9921% |
| 11 | Poolin | 10 | 0.4960% |
| 12 | CloverPool | 8 | 0.3968% |
| 13 | Unknown | 6 | 0.2976% |
| 14 | TrustPool | 5 | 0.2480% |
| 15 | 2Miners | 1 | 0.0496% |
| 16 | Braiins Solo | 1 | 0.0496% |
| 17 | Public Pool | 1 | 0.0496% |

## Definition and interpretation

Pool share is each mempool.space-attributed category's block count divided by 2,016. Top-4 share sums the four largest categories. HHI is the sum of squared shares across all categories, including `Unknown`.

**Verified fact:** the frozen dataset contains one named attribution for every block in a complete, hash-linked 2,016-block window. The recorded metrics exactly match an independent recomputation by `scripts/render_mining_pool_report.py`.

**Inference:** concentrated attributed block production suggests reliance on a small number of pool coordinators. The result does not establish common ownership, geography, censorship authority, or who constructed each block template.

## Provenance and reproducibility

- Dataset: `data/mining-pool-concentration/20261207T235809Z.json`
- Dataset SHA-256: `7f876843625a14fd9257f5c7eccb196d679776d7d933b97bc78eb57e42fba1fc`
- Blocks API: https://mempool.space/api/v1/blocks/:startHeight
- Tip APIs: https://mempool.space/api/blocks/tip/height and https://mempool.space/api/blocks/tip/hash
- Attribution registry: https://github.com/mempool/mining-pools
- Registry HEAD observed during collection: `51347ee21f813d0a46f61b341f240f5ea00e83f3` (2026-11-29T15:11:55Z)
- Registry caveat: Observed registry HEAD is provenance context; mempool.space does not expose the exact registry commit deployed by its API.
- Reproduce report: `python3 scripts/render_mining_pool_report.py --input data/mining-pool-concentration/20261207T235809Z.json --output reports/mining-pool-concentration-baseline.md`

## Known limitations

- Pool attribution is not miner ownership, beneficial ownership, geography, or common control.
- The API does not report who constructed each block template or miner-selected job usage.
- Attribution may be revised when the registry changes.
- A 2,016-block realized-share window includes ordinary mining luck.

Additional exclusions: pool labels are treated as independent categories unless documented evidence supports grouping; ordinary mining luck can move realized shares; later attribution updates can restate labels. The baseline therefore supports quarterly monitoring and follow-up investigation, not a claim that the four largest pools own or control the same share of Bitcoin mining.

## Update rule

Re-run quarterly using a new exact 2,016-block snapshot. Preserve each frozen dataset and report rather than overwriting history. Treat small changes as unresolved until sampling sensitivity and attribution changes are assessed.
