# How the fee history was built

The cleaning rules explain which quotes we kept and why. The heuristics explain how we estimated fees when the evidence was incomplete. Both sections come from the appendices of [*The Archaeology of Broker Commissions*](https://www.handelsmeisterei.de/papers/08-broker-commissions/).

The [README](README.md#how-the-schedules-were-built) walks through two examples, DAX and mini wheat.

## Find the rule behind a decision

| Explorer | What to look for |
|---|---|
| Raw Fee Explorer | In [source_observations.csv](source_observations.csv), `decision` tells you what we did with each quote, including those we dropped. See `reason`, `review_basis` and `rule_ids` for the explanation. |
| Cleaned Fee Explorer | Find the same `observation_id` in [source_observations_clean.csv](source_observations_clean.csv) and the [raw file](source_observations.csv). The raw file’s `changed_fields` column tells you which values to compare. |
| Reconstructed Fee Explorer | In [reconstruction.csv](reconstruction.csv), `cleansing_rule_ids` and `heuristic_ids` explain why we chose a particular fee for a given period. The rules for reviewing the original quote may be different. |

Take the €7.90 per side that Interactive Brokers quoted for the DAX (`DAX_1`). Rule 1 explains why we kept that quote. The fee schedule was archived in May 1999, but it doesn’t say when the rate took effect. Heuristic 4 explains why we used it from January. You might prefer to start in May.

When two quotes leave the date of a change uncertain, look at `fee_model_date_basis` in the cleaned file. It gives the previous quote date where available.

## What the record counts include

The paper counts dated fee observations. The explorers also list supporting documents and undated fees. A document can appear under several contracts.

| Records | Raw | Cleaned |
|---|---:|---:|
| Dated fee observations | 13,749 | 9,095 |
| Supporting documents | 6,225 | 6,118 |
| Undated fees | 401 | 401 |
| **Total** | **20,375** | **15,614** |

To count the dated fees in either CSV, select rows with an `observation_date` and exclude rows where `evidence_type` is `source_document`.

## Reading the sources

The [source list](sources.csv) gives the original and archived links where available. For Common Crawl records, the numbers after `#bytes-` mark the first and last byte of one compressed record, inclusive. Opening the link in a browser can download the whole archive. To retrieve just the record, request that byte range from the URL before the `#`, then decompress it.

An API capture gives the amount recorded per contract. A blank `normalized_per_side` means we haven’t established a separate per-side figure for that record. For example, the mini wheat fee of $1.92 per side comes from the three charges in the [worked example](README.md#why-did-the-mini-wheat-fee-fall-by-one-cent).

## Reading undated fees

We leave trade dates out of the public files to protect traders’ privacy. The start or end of a fee period can sometimes give you a clue about when a trade took place.

A broker statement shows what someone paid. A converted fee is an estimate, and a paper trade shows what the broker’s simulator would have charged. We use these per-side rates either directly or to estimate other fees.

When we combine several trades, we publish only the weighted average fee per contract. We keep the individual charges and trade sizes private.

## Data cleaning rules

The rules govern which observations to keep, when to combine charges and which dates to use. Some quotes remain in the cleaned file solely for comparison. For example, Phillip’s yen quotes and Pulsar’s mini silver quotes are marked `comparison_fee`. They let you compare brokers even after the IB cutoff in Rule 1. They don’t set the reconstructed fees. In the inputs file, only rows marked `calculation` enter the formula.

### Rule 1. Interactive Brokers Has Priority

For each contract and currency, keep another broker’s documented all-in quotes only if they predate the first documented all-in fee from Interactive Brokers (IB). Keep other outside records only if they predate IB’s first fee record of any kind. Apply each cutoff only if the corresponding IB record exists.

Treat a fee as all-in only if the source confirms that it includes brokerage and all applicable exchange, clearing, and regulatory charges. Give that fee priority only for the pricing plan and period it covers. If the broker later bills charges separately, keep them even if an earlier quote or trade showed a single total.

**How this applies to US futures.** On April 12, 2010, IB announced separate brokerage, exchange, and regulatory charges for US futures under Fixed pricing (source 801). Earlier bundled quotes therefore do not exclude later components from the applicable US schedules. Identify the market by the contract and exchange, even when the fee is quoted in another currency. An exchange fee table alone does not establish that a broker bills the charge separately on another market.

In the cleaned file, a separate charge retains its original amount and currency. Where available, the source locator identifies the relevant page, table or tariff row. If it is blank for a published fee, look up the source ID in the catalog and check the contract and plan in the document. Conditional surcharges retain their conditions. A payment documents a particular trade. Neither a payment nor a standalone charge establishes a new tariff on its own. Rule 3 explains when to combine charges.

### Rule 2. Drop Redundant Charges Before the First Price

For each contract and currency, find the first date in the price history. If a published fee quote, a reconstructed total, a fee recorded on a trade, or an IB API fee estimate predates the first price, drop standalone fee components dated before that first price. If those components are the only fee evidence from before the first price, keep them.

### Rule 3. Build an All-In Fee from Separate Charges

Add the brokerage, exchange, regulatory, and any applicable clearing charges for buying or selling one contract. Combine charges only when they cover the same contract, currency, and pricing plan. Count each charge once. Keep the original records and date the total to the latest of the records used.

### Rule 4. Fill In Missing Exchange and Regulatory Charges

If an IB quote gives only the brokerage charge, check the fee schedules before and after the date of the quote. If both list the same exchange and regulatory charges for that contract, add those charges to the brokerage quote and mark the total as an estimate. If the schedules disagree, use a dated source to establish which charges applied. Leave the gap open if the charges cannot be verified.

### Rule 5. Use IB’s Standard Fixed Rate When the Brokerage Charge Is Missing

If a contract is covered by IB’s Fixed pricing plan but has no brokerage charge listed separately, use the standard brokerage rate for that plan. Add the contract’s exchange and regulatory charges if the fee schedules before and after the date show the same amounts. Mark the combined fee as an estimate.

### Rule 6. Choose Fixed When Both Plans Are Quoted

When a broker quotes both Fixed and Tiered fees for the same contract on the same date, use the Fixed quote if both quotes are in the same currency and cover the same types of charges.

### Rule 7. Decide When a New Fee Starts

If a source states when a fee change took effect, use that date. Otherwise, switch to the new fee on the first date for which it can be verified. When available, record the last date the old fee was confirmed so the possible timing of the change stays visible.

### Rule 8. Calculate Commissions for Positions Held Overnight

Use the brokerage rate that applies when a position is held overnight. Divide any round-trip quote by two to get the fee per side, then add any separate exchange, clearing, and regulatory charges on the same per-side basis. If the total uses a negotiated rate or a required minimum, label it accordingly.

### Rule 9. Drop Unsupported One-Off Quotes

Check the fee schedules before and after the quote. Compare rates for the same broker, contract, currency, and pricing plan that cover the same charges. If both schedules show the same rate and the isolated quote shows a different one, drop it unless another source confirms the change.

## Estimation heuristics

Use `reason` to check why the study chose an amount and `date_reason` to check when it applies. Read `calculation` for the arithmetic. To reproduce it, match the decision’s `reconstruction_id` to [reconstruction_inputs.csv](reconstruction_inputs.csv) and substitute the named calculation inputs into the `formula` in [reconstruction.csv](reconstruction.csv).

### Heuristic 1. What Did Smaller Contracts Cost?

I used the smaller contract’s own fee whenever I could. To fill gaps, I scaled the full-size fee by the ratio of like-for-like quotes. If I had no such pair, I used the ratio of contract multipliers.

In March 2008, IB quoted $2.40 per side for mini wheat and $3.05 for full-size wheat. Applying that ratio to my $25 estimate for full-size wheat in 1978 gave me $25 × ($2.40 ÷ $3.05) = $19.67 per side.

Note: I divided the smaller contract’s fee or multiplier by the larger one. Some contracts needed a further adjustment. For example, I used a fee factor of 1.25 for `TOPIX_mini` in 1990 and a minimum of $0.47 per side for `DOW_micro` in December 2000. The formula for each period shows where these adjustments apply.

### Heuristic 2. One Rate for the Whole Market

I checked the tariff against any quotes I could find for that contract under the same plan. Sometimes I had to estimate the rate or the date the broker first offered the contract.

IB’s German tariff, archived on June 2, 2002, listed €2 per contract. I used €2 per side for the full-size DAX from that date. IB’s quote of January 30, 2004 confirmed the rate.

Note: June 2 was the archive date. I couldn’t establish the exact day the DAX fee changed. For `BRENT-LAST-W`, I used the standard IB NYMEX rate of $2.75 per side from the first price on July 31, 2007. I couldn’t verify the contract’s own rate or whether IB clients could trade it that day.

### Heuristic 3. Adjust for Lot Size

When the lot size changed, I worked out the old fee per pound, bushel or tonne. I then applied that rate to the lot in my backtest.

The published fee for 30,000 pounds of cocoa was $30 per side. At a tenth of a cent a pound, I estimated $22.05 per side for my 10-tonne lot (about 22,046 pounds).

Note: I used 0.45359237 kilograms per pound for cocoa. Throughout the reconstruction, `round_to` rounds to the nearest specified increment, with exact ties rounded half up. For example, the January 2011 `NASBIO` fee was $2.01 × 25 ÷ 50 = $1.005, which rounds to $1.01 per side.

### Heuristic 4. How Far Back Could I Go?

I kept the last known fee until I could verify a change. To work backwards, I looked for an event that might explain when the rate took effect. I recorded the dates each estimate covered.

The first IB quote I found specifically for mini wheat was archived on January 29, 2008. It listed $2.40 per side. I assumed that rate had applied since May 14, 2007, the day the mini began trading electronically.

### Heuristic 5. Comparable Contract

When I couldn’t find a fee, I looked for a similar contract trading at the time. I compared exchanges, lot sizes, trading methods and customer types, then allowed for any known differences in fees.

A Kansas State study assumed $50 per round trip for Kansas City wheat in 1977 and 1978. Chicago’s contract also covered 5,000 bushels. I used $25 per side in Chicago from January 1978 until a broker’s quote in June 1987.

Note: My Chicago price series began on January 5, 1978, between the identical Kansas City estimates of July 1977 and July 1978. I carried the rate forward under Heuristic 4. The $25 estimate also supplied the full-size wheat fee in Heuristic 1.

### Heuristic 6. Relative Fees

Some contracts have relative fees. I applied the percentage rate to the value of one lot. For LME metals, I recalculated the fee in dollars each year.

The customary LME brokerage rate was 0.25% round trip, or 0.125% per side. At $1,139.93 per tonne, a 25-tonne lot of aluminium was worth $28,498.25. I estimated $35.62 per side.

Note: The brokerage rate comes from a 1991 account of LME practice (source 557). I averaged all twelve monthly IMF prices for 1993 (source 558) to get $1,139.93 per tonne. The estimate starts on July 12, 1993, so it uses prices from later in the year. When the rate changed during a year, I applied each rate to the same annual average price. [Price evidence](price_evidence.csv) gives the price window and fee period for each estimate.

### Heuristic 7. A New Contract or a New Price Source?

The fee followed the contract in my backtest, even when I changed price sources. I used the previous contract’s fee only if the new fee was missing.

My CORRA backtest rolled from BAX to CRA on December 8, 2023. I used C$2.40 per side for both. On April 26, 2024, the exchange converted BAX contracts expiring after June 2024.

Note: Both contracts represented C$2,500 per index point, so the roll required no adjustment for size. The June 2024 BAX contract continued trading until expiry. The [Montréal Exchange notice](https://www.m-x.ca/en/resources/notices/advisory-notices?id=62) lists the expiries affected by the conversion.

### Heuristic 8. Broker Fees

I deducted venue fees from a comparable all-in quote. I converted the estimated brokerage at the average of monthly exchange rates and added the local exchange, clearing and regulatory fees.

For New Zealand 10-year bond futures in 2005, A$5 less A$0.99 left A$4.01. At NZ$1.16488956 per A$1, the average from June 1993 to September 2019, that was NZ$4.67. With NZ$2 in fees, I got NZ$6.67 per side.

Note: The all-in quote came from the Australian three-year bond contract (observation `AUS3_2`). The A$4.01 may include taxes or other charges. I averaged 316 monthly observations from the Reserve Bank of Australia’s FXRNZD series (sources 955 and 956) and rounded the rate to eight decimal places. I used that rate throughout, so the 2005 estimate includes later exchange rates. I added the New Zealand fee before rounding the total to cents.
