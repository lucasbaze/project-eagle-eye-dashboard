# Mining-pool concentration adjacent-window sensitivity

## Status and interpretation

This analysis measures **attributed pool coordination**, not miner ownership, geography, common control, template authority, or capture probability.

Across five exact, non-overlapping adjacent windows, top-four share ranges from 70.6845% to 73.5119%, and HHI ranges from 1,520.84 to 1,603.22. All five windows have a top-four majority. The original 71.0813% top-four / 1,565.90 HHI result should be read against this observed range, not as a noiseless point estimate. No statistical noise threshold is set by this five-window descriptive sensitivity check.

The anchor's ordered heights and hashes match the frozen baseline exactly. Original attribution was 71.0813% top-four, 1,565.90 HHI, and 0.2976% Unknown; current-registry attribution is 71.0813%, 1,565.90, and 0.2976%, respectively. The explicit restatement deltas are +0.0000% top-four, +0.00 HHI, and +0.0000% Unknown. These are attribution restatements, not sampling variation. Category-level deltas are preserved in the dataset.

## Exact-window results

| Window | Heights | Top-four share | HHI | Unknown | Change vs previous (top-four / HHI / Unknown) |
|---|---:|---:|---:|---:|---:|
| 1 (preceding) | 969,135–971,150 | 73.5119% | 1,603.22 | 2 (0.0992%) | n/a |
| 2 (preceding) | 971,151–973,166 | 72.5198% | 1,575.31 | 10 (0.4960%) | -0.9921% / -27.90 / +0.3968% |
| 3 (preceding) | 973,167–975,182 | 71.2798% | 1,536.79 | 8 (0.3968%) | -1.2401% / -38.53 / -0.0992% |
| 4 (preceding) | 975,183–977,198 | 70.6845% | 1,520.84 | 7 (0.3472%) | -0.5952% / -15.94 / -0.0496% |
| 5 (anchor) | 977,199–979,214 | 71.0813% | 1,565.90 | 6 (0.2976%) | +0.3968% / +45.06 / -0.0496% |

Every window contains exactly 2,016 requested blocks. All heights and hashes are unique, boundaries are exact, predecessor links are continuous within and across windows, every block has a pool name, `Unknown` remains a category, and stored metrics and adjacent changes match recomputation.

## Provenance

- Dataset: `data/mining-pool-concentration/20261217T155726Z-adjacent-window-sensitivity.json`
- Dataset SHA-256: `482de4f3e23ebabfa7ebcaad14af3e83b8eface425e7494d6d407fb419293f3f`
- Retrieval mode: `live`
- Retrieved: 2026-12-17T16:11:55.737356+00:00
- Blocks API: https://mempool.space/api/v1/blocks/:startHeight
- Observed mining-pools registry HEAD: `51347ee21f813d0a46f61b341f240f5ea00e83f3` (2026-11-29T15:11:55Z)
- Registry caveat: Observed registry HEAD is provenance context; mempool.space does not expose the exact registry commit deployed by its API.
- Canonical baseline: `data/mining-pool-concentration/20261207T235809Z.json`
- Canonical baseline SHA-256: `7f876843625a14fd9257f5c7eccb196d679776d7d933b97bc78eb57e42fba1fc`
- Anchor policy: heights 977,199–979,214; four immediately preceding contiguous windows.

## Limits

- This measures attributed pool coordination, not miner ownership, beneficial ownership, geography, or common control.
- It does not identify transaction-template authority or estimate capture probability.
- Pool attributions can be revised; the API does not expose its exact deployed registry commit.
- Adjacent 2,016-block realized shares include ordinary mining luck; no noise threshold is asserted.

The variation shown is ordinary adjacent-window realized-share variation under one retrieval run and attribution vintage. It cannot separate mining luck from changes in hashrate, pool choice, or attribution, and it does not support a causal or ownership claim.
