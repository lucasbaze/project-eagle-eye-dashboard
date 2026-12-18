# Capital Migration baseline: Bitcoin is material, but migration is not directly observable

**Decision baseline:** 2026-12-09 research cutoff  
**Observation coverage:** 2000–2026 depending on construct; 2026 adoption observations are partial through the cutoff  
**Evidence base:** eight independently researched datasets; 500 verified rows  
**Reproduction:** `python3 scripts/render_capital_migration_report.py`  
**Generated tables:** [`capital-migration-generated-appendix.md`](capital-migration-generated-appendix.md)

## Answer first

Bitcoin has become a material monetary asset, but the evidence does **not** establish that a measured fraction of global wealth literally migrated into it.

At 2025 year-end, Bitcoin's current-supply network value was **$1.748 trillion**, equal to **0.3376%** of the $517.69 trillion measured private-wealth denominator. The ratio peaked at **0.3931% in 2024**. The denominator after 2022 is a 56-market sample representing more than 92% of estimated world wealth, not the earlier 217-market modeled-world series; the line is useful for scale, but not seamless growth accounting.

Against other scale references:

- annual-mean Bitcoin market capitalization reached **8.403% of estimated total above-ground gold value in 2025**;
- the narrower investment/monetary-gold ratio reached **19.890% in 2024**, but a comparable 2025 category stock was unavailable;
- 2025 year-end Bitcoin network value was **$54.64 million per TWh** of electricity generated globally that year—a unitful stock/flow normalization, not a share of electricity value;
- the best reproducible on-chain movement proxy in this evidence, change-adjusted BTC transfer volume divided by year-end current supply, ranged from **1.79 to 2.34 turns per year in 2021–2025**; it is not beneficial-owner turnover or monetary velocity.

The investment implication is narrower than the price and market-cap growth suggest: **Bitcoin has won measurable balance-sheet scale, but capital ownership, independent custody, accessibility, and economically useful circulation remain only partially observed.** Capital Migration should therefore be tracked as a dashboard of separately defined stock, control, accessibility, movement, and adoption indicators—not a composite score.

![Bitcoin network value as a share of measured private wealth](assets/capital-migration/wealth-share.svg)

## Decision and operating recommendation

1. **Retain the headline KPI:** Bitcoin current-supply network value divided by versioned private net wealth, reported annually with the denominator coverage break visible.
2. **Do not call it “the percentage of world wealth held in Bitcoin.”** The numerator includes companies, governments, custodians, funds, and inaccessible coins; the denominator is private household/adult net wealth. Price appreciation can raise the ratio without net capital inflow.
3. **Use gold as the strongest external monetary scale comparison.** Preserve total above-ground stock, monetary/investment stock, and annual mine output as three different denominators.
4. **Treat electricity only as contextual normalization.** Keep the observed electricity-value ratio null until a consistent global realized-revenue denominator exists.
5. **Keep ownership layers separate.** Address control, entity clusters, legal title, key custody, fund beneficiaries, survey prevalence, and adult net wealth are not interchangeable.
6. **Report likely inaccessible supply as scenarios, not one fact.** Preserve strict proof, practical burn, likely key loss, Satoshi attribution, dormancy, and legal restriction as distinct states.
7. **Track adoption with native indicators.** Do not create a global user count from addresses, accounts, surveys, modeled owner estimates, app users, or merchant data.
8. **Do not build a global wealth-velocity measure.** On-chain transfer, payment-system traffic, securities turnover, real-estate transactions, and inheritance cover different events and overlap.

## What the baseline establishes

### 1. Dollar wealth share: large long-run gain, still below one percent

Bitcoin's measured share rose from **0.00000060% in 2010** to **0.3376% in 2025**. The path was volatile: 0.1883% in 2021, 0.0700% in 2022, 0.1838% in 2023, 0.3931% in 2024, and 0.3376% in 2025.

The metric is best described as **Bitcoin network value as a share of measured private wealth**. It is a relative-scale indicator, not a flow measure and not an ownership census.

**Confidence:** medium-high through 2022 for a modeled-world denominator; medium-low to medium-high for 2023–2025 table-derived 56-market totals. Bitcoin supply, price, and market-cap identity are high confidence.

**Material contradiction:** the 2023 Databook reports 2022 world wealth of $454.385 trillion, while the redesigned 2024 report shows a materially different 2022 “World” result and a separate 56-market sample. The baseline retains the internally consistent older vintage through 2022 and marks the 2023 break rather than back-casting a false continuous series.

### 2. Gold: Bitcoin is a material fraction of the monetary benchmark

![Bitcoin to gold ratios](assets/capital-migration/btc-gold-ratio.svg)

Using matched calendar-year means, Bitcoin rose from **0.00000964% of total above-ground gold value in partial-year 2010** to **8.4030% in 2025**. Against official-sector plus private-investment gold, the ratio reached **19.8896% in 2024**.

The 2025 total-gold ratio increased only modestly from 7.9096% in 2024 despite a much larger average Bitcoin market capitalization because average gold prices also rose sharply. This is the correct interpretation of a relative valuation series: numerator and denominator repricing both matter.

The **555.31%** ratio of 2025 average Bitcoin market cap to annual gold mine-output value is retained only as a scale comparison. It mixes a stock valuation with a one-year production flow and is not market share.

**Confidence:** high for Bitcoin observations and gold price; medium to medium-high for estimated total gold stock; medium at best for the monetary-gold taxonomy. The primary historical category workbook was access-blocked, historical stocks are revised, the gold-price source changes in 2021, and 2025 monetary-category data remain missing.

### 3. Electricity: useful physical normalization, not capital migration

![BTC market value per annual global TWh](assets/capital-migration/btc-market-value-per-global-twh.svg)

Bitcoin's year-end market value per annual global TWh rose from **$70.62/TWh in 2010** to **$54.64 million/TWh in 2025**. The metric is dominated by Bitcoin repricing; global generation rose much more gradually to 31,984.537 TWh in 2025.

No complete, reproducible global series of realized electricity revenue or a transaction-weighted global electricity price was found. Wholesale and retail prices differ by place, time, customer class, taxes, subsidies, grid charges, and market layer. Consequently:

- the observed global electricity market-value denominator is null;
- Bitcoin's “share of electricity value” is null;
- $50/$100/$150 per MWh calculations remain sensitivity scenarios only.

**Confidence:** high through 2023, medium-high in 2024, and medium in 2025 because Ember's latest world totals partly use estimates. The stock/flow dimensional mismatch is permanent even when both input series are accurate.

### 4. Wealth composition: the denominator is about half financial and half non-financial

![Wealth composition and derivatives](assets/capital-migration/wealth-composition-and-derivatives.svg)

The latest internally consistent full-world decomposition is end-2022:

| End-2022 household balance sheet | USD tn | Interpretation |
|---|---:|---|
| Financial assets | 262.3 | 51.1% of gross assets |
| Non-financial assets | 251.1 | 48.9% of gross assets; principally housing and land |
| Gross assets | 513.4 | assets before debt |
| Liabilities | 59.0 | 11.5% of gross assets |
| Net wealth | 454.4 | gross assets less debt |

After assigning debt against the financial side for presentation, net financial wealth was $203.3 trillion, or 44.7% of net wealth, while non-financial wealth was 55.3%. This does not imply that every debt financed a financial asset.

The composition is by household balance-sheet instrument. Financial assets are not fictitious: equity claims may be backed by productive and tangible assets. Non-financial wealth is not all physical world capital; in this dataset it is dominated by housing and land.

Full-world 2023–2025 composition is intentionally missing because later UBS reports changed to a 56-market sample and did not publish a directly spliceable absolute component series.

### 5. Derivatives: contract scale cannot be subtracted from wealth

At end-2025, BIS global OTC statistics reported:

- **$843.401 trillion notional outstanding**;
- **$22.747 trillion gross market value**;
- **$2.902 trillion gross credit exposure**.

These are three different contract/risk measures, not three estimates of “paper wealth.” Notional is a reference base; gross market value sums absolute positive and negative replacement values before counterparty netting; gross credit exposure applies enforceable bilateral netting but is before collateral. The BIS dealer perimeter is not the household sector.

The baseline does **not** subtract any of them from global wealth. Global household-comparable signed net derivative market value and total value of referenced underlyings remain unknown. Sector balance sheets may already include derivative fair values, so a second adjustment could double count.

**Confidence:** high for the reported BIS aggregates; low to none for using them as household wealth adjustments because the construct and perimeter do not match.

### 6. Ownership distribution: visible control is concentrated; beneficial ownership is unresolved

No public dataset supports a direct comparison between global adult Bitcoin ownership percentiles and global adult net-wealth percentiles.

The strongest side-by-side observations are:

- **addresses:** 19,862 addresses with at least 100 BTC—about 0.035% of funded addresses—held 61.85% of parsed UTXO supply on 2026-12-06;
- **clustered entities:** a 2021 Glassnode model estimated that about 2% of network entities controlled 71.5% of BTC, while pooled exchange beneficiaries remained unresolved;
- **global wealth:** WID estimated the top 10% of adults held 76% of household wealth at PPP in 2021;
- **UBS threshold bands:** adults above $1 million—1.5% of adults in the 56-market sample—held 48.4% of modeled net personal wealth in 2025.

These figures are **not commensurable**. Addresses can aggregate millions of customers or split one owner into many scripts. Entity clustering is proprietary and mutable. Adult wealth cohorts include assets and debts outside Bitcoin and use person-level ranking.

River's 2026 inventory assigns 65.6% of terminal supply to “individuals,” but that category is a residual after identified containers. The same chart mixes present owners, legal wrappers, lost coins, an attributed early miner, and future issuance. It is useful as a sector inventory, not a beneficial-owner census.

Legal and economic ownership also diverge: an ETF trust may own BTC, a custodian may control the keys, and shareholders may bear the economic exposure. Adding all three layers would double count the same coins.

**Decision:** present address, entity, container, beneficiary, and wealth-distribution panels separately. Do not publish a Bitcoin-versus-global-wealth concentration ratio.

### 7. Asset movement: multiple valid lenses, no single velocity

![Asset movement and velocity panel](assets/capital-migration/asset-movement-velocity-panel.svg)

Across 2021–2025, the ledger recorded **3.094 billion BTC** of raw output value. Blockchain.com's change-excluding estimate was **203.361 million BTC**, valued at **$10.814 trillion** using daily prices. Raw outputs were 15.21 times the adjusted estimate because output volume counts change and repeated movement.

The preferred reproducible movement ratio here is annual change-adjusted BTC transfer volume divided by year-end current supply:

| Year | Adjusted/current-supply turns | Mean daily dormancy | CDD, bn BTC-days |
|---:|---:|---:|---:|
| 2021 | 2.14 | 35.4 days | 4.53 |
| 2022 | 2.34 | 35.8 days | 3.71 |
| 2023 | 1.88 | 26.2 days | 3.18 |
| 2024 | 2.28 | 55.6 days | 6.36 |
| 2025 | 1.79 | 78.8 days | 6.45 |

This ratio can still contain self-transfers and excludes exchange internal ledgers, Lightning/private channels, custodial reallocations, and other off-chain activity. Current supply includes dormant and inaccessible coins. Coin-days destroyed and dormancy measure coin age consumed, not transfer value or ownership change.

Comparable active-supply series were unavailable, so 15 expected 1-, 3-, and 5-year active-supply observations remain explicit nulls. Stronger Coin Metrics and Glassnode adjusted transfer estimates were not spliced across unavailable years.

Securities turnover, cashless payments, commercial-property investment, residential transactions, and inheritance cannot be combined into global wealth velocity. They differ in coverage, event definition, repeated turnover, netting, and overlap.

### 8. Lost and inaccessible Bitcoin: the hard fact is tiny; material totals are modeled

![Lost and inaccessible BTC ranges](assets/capital-migration/lost-btc-estimate-ranges.svg)

The chain can strictly prove only a small stale floor of permanent absence: **182.67920835 BTC** at block 629,038 in 2020. A broader operational practical-burn series was **3,529.13 BTC** in 2026. Material lost-key estimates are probabilistic:

- River estimated **1,764,211 BTC likely lost excluding Satoshi** on 2026-12-01;
- Chainalysis estimated **2.257–3.712 million BTC** in 2018 using proprietary clusters and inactivity assumptions;
- about **3.60 million BTC** had not moved for ten years by late 2026, but dormancy is not loss;
- plausible Satoshi/dominant-early-miner attribution spans roughly **0.6–1.125 million BTC**, with a 968,400 BTC central convention and unknown key access.

Against 20,118,658 issued BTC in River's 2026 snapshot, the explicit sensitivity scenarios are:

| Scenario | Excluded BTC | Share excluded | Status |
|---|---:|---:|---|
| Strict protocol-proof floor | 182.68 | 0.0009% | stale hard floor |
| River likely-loss model | 1,764,211 | 8.77% | medium-confidence model; Satoshi retained |
| River loss + Satoshi inactivity | 2,732,611 | 13.58% | economic-inactivity scenario, not destroyed-key estimate |
| Chainalysis historical upper | 3,712,000 | 18.45% | old sensitivity bound; includes early inactive clusters |

Seized, frozen, bankruptcy, trustee, and reserve assets are controlled but legally restricted—not permanently lost. Long-dormant coins can revive; old-coin movements in 2025 and 2026 directly falsify a rule that age proves key destruction.

**Decision:** keep nominal current-supply market value as the headline. Add an accessible-capital sensitivity using explicitly versioned likely-loss scenarios. Never add lost, Satoshi, dormancy, free-float exclusions, and restricted balances without UTXO-level set subtraction.

### 9. Adoption: long-run expansion, mixed recent signals

![Adoption core indicators](assets/capital-migration/adoption-core-small-multiples.svg)

The multi-indicator record says **yes over the long run, mixed recently, and dependent on the adoption dimension**:

- mean daily active addresses rose from 12,295 in 2011 to 641,253 in 2026 YTD, but were 35.2% below the 2021 peak;
- nonzero-balance addresses rose from 568,221 at end-2011 to 57.23 million at the cutoff; addresses are not users;
- full-year on-chain transactions rose from 1.84 million in 2011 to 153.69 million in 2025; 2026 is a partial-year flow and not period-matched;
- UK current crypto ownership rose from 3.9% in 2020 to 12% in 2024, then fell to 8% in 2025; US current crypto ownership was 12% in 2023 and 11% in 2024;
- US spot products held about 1.30 million BTC at end-2025 before falling to about 1.18 million BTC by the cutoff;
- Strategy held 853,000 BTC by 2026-12-06, and El Salvador's disclosed addresses held 7,858 BTC by 2026-12-07; both are concentrated examples, not holder counts;
- observed public Lightning capacity reached 5,752.7 BTC at end-2025 and fell to 2,739.9 BTC by 2026-12-08, but private channels and a source break prevent a seamless network conclusion;
- sovereign legal-tender breadth peaked at two countries in 2022 and returned to one from 2023 onward.

Modeled global owner estimates, accounts, wallets, app downloads, exchange users, addresses, and survey respondents cannot be deduplicated into one user count. Survey questions are often crypto-wide rather than Bitcoin-only. Price, market capitalization, and USD AUM remain context, not adoption.

## Facts, estimates, inferences, and unknowns

### Verified or directly reproducible facts

- Coin Metrics current-supply market cap equals visible issued supply times its USD reference price in the stored observations.
- The stored wealth-share, gold, electricity, movement, wealth-accounting, and scenario formulas reproduce within stated source precision and rounding.
- Address/UTXO quantities, issuer filings, regulated fund balances, and disclosed government addresses are strong observations at their named layer and date.
- The full evidence ledger contains 500 rows across eight exact schemas; missing values are retained rather than filled.

### Estimates

- All global wealth totals and components use models, imputations, source revisions, and exchange-rate translation.
- Above-ground gold stocks, likely lost BTC, entity clusters, sector inventories, latest electricity totals, and modeled owner counts are estimates.
- Confidence in an estimate does not make its construct interchangeable with another estimate.

### Inferences

- Bitcoin has achieved material monetary scale relative to private wealth and gold.
- The 2025 decline in wealth share from its 2024 high does not reverse the long-run scale change, but it demonstrates price sensitivity.
- Growth in regulated holdings, balance-sheet holdings, addresses, and infrastructure indicates broader adoption while saying little by itself about self-custody or Bitcoin-native economic activity.
- Accessibility-adjusted network value is useful as sensitivity analysis, not as a replacement valuation law.

### Unknowns that block stronger claims

- Global beneficial ownership of BTC ranked across the same adult population used for wealth percentiles.
- A defensible global self-custody share.
- A stable, audited global Bitcoin user count.
- Comprehensive Bitcoin-native final expenditure or beneficial-owner transfer volume, including custodial and private/off-chain layers.
- A consistent global electricity realized-revenue denominator.
- Full-world 2023–2025 household wealth composition under the earlier 217-market method.
- Transparent modern lost-key probabilities with code, coefficients, exclusions, and calibrated uncertainty.
- Global household-sector signed net derivative positions under the same perimeter as the wealth denominator.

## Confidence and contradiction register

| Claim or tension | Resolution | Confidence |
|---|---|---|
| 2022 wealth totals differ materially across UBS editions | Freeze the 2023 Databook vintage through 2022; mark the 2023 sample break | Medium-high within each stated vintage; low for cross-edition growth |
| Bitcoin/gold ratio suggests displacement | Treat as relative valuation only; no funding-source or owner-overlap evidence | High for ratio mechanics; none for causal migration |
| Bitcoin can be expressed as a share of electricity | Reject percentage without a realized global revenue denominator; retain USD per annual TWh | High for dimensional conclusion |
| Derivatives are $600–800tn of wealth/debt | Separate notional, gross market value, and credit exposure; subtract none from household wealth | High |
| Addresses or entities show who owns Bitcoin | Keep control units separate from people and beneficial owners | High for mechanical concentration; low for ownership inference |
| Individuals own 65.6% of BTC | Relabel as River's residual after identified categories | Low as beneficial ownership |
| 1.76m or 3.7m BTC are “lost facts” | Preserve source vintage, range, Satoshi treatment, and overlap rules | Medium for River model; low for a current broad upper |
| Lightning capacity fell sharply in 2026 | Report the observation, source break, and private-channel blind spot together | Medium-low/medium |
| Adoption can be summarized as one number | Reject composite; report native indicators and confidence separately | High |

## Measurement boundary and update policy

- **Research cutoff:** no observation after 2026-12-09 is used. Retrieval on 2026-12-10 reproduced pre-cutoff observations and source vintages.
- **Frequency:** annual at each source's native defensible aggregation; survey waves and point snapshots remain irregular rather than interpolated.
- **Missingness:** null means unavailable or incompatible, not zero.
- **Revisions:** freeze source vintage and regenerate through the validator; do not silently replace prior baselines.
- **Denominators:** always state terminal supply, issued/current supply, effective accessible supply, free float, gross assets, or net wealth explicitly.
- **Transformations:** figures label log axes, indexing, and display-only scaling. The transformations do not create new economic constructs.
- **Prohibited synthesis:** no composite Capital Migration score, no single global wealth velocity, no single global user count, and no ownership pie that mixes control, legal title, beneficiaries, loss, and future issuance.

## Reproducibility and source map

The quantitative appendix and seven SVGs are regenerated from the eight CSVs by a deterministic, standard-library-only script. The machine-readable [`metric-manifest.json`](../data/capital-migration/metric-manifest.json) records every plotted metric's dataset, frequency, units, confidence, comparability, transformation, and limitations.

Independent methodology and provenance remain in:

- [`capital-migration-global-wealth.md`](../research/capital-migration-global-wealth.md)
- [`capital-migration-bitcoin-vs-gold.md`](../research/capital-migration-bitcoin-vs-gold.md)
- [`capital-migration-bitcoin-vs-electricity.md`](../research/capital-migration-bitcoin-vs-electricity.md)
- [`capital-migration-ownership-distribution.md`](../research/capital-migration-ownership-distribution.md)
- [`capital-migration-wealth-composition-and-derivatives.md`](../research/capital-migration-wealth-composition-and-derivatives.md)
- [`capital-migration-asset-movement-and-velocity.md`](../research/capital-migration-asset-movement-and-velocity.md)
- [`capital-migration-lost-inaccessible-bitcoin.md`](../research/capital-migration-lost-inaccessible-bitcoin.md)
- [`capital-migration-bitcoin-adoption.md`](../research/capital-migration-bitcoin-adoption.md)
