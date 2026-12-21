# Historical broker commissions for futures

This project reconstructs historical broker commissions for **643 futures instruments**. The schedules go back as far as 1975 and help you estimate what a retail trader would have paid at the time of each trade in your backtest.

We give priority to Interactive Brokers (IB) rates and use other brokers’ quotes, exchange fee schedules and old statements to fill gaps. You can trace the estimates back to their sources and [help improve them](#how-to-contribute) by sharing evidence from your own records.

The Handelsmeisterei article [*The Archaeology of Broker Commissions*](https://www.handelsmeisterei.de/papers/08-broker-commissions/) explains how the schedules were built and how historical commissions affected a futures backtest. It uses the December 2026 data. This repository may include later corrections.

[Use the data in a backtest](#use-the-schedules-in-a-backtest) · [Explore the fees](#analyze-the-fees) · [Contribute](#how-to-contribute) · [How the estimates work](#how-the-schedules-were-built)

## Use the schedules in a backtest

Start with [final_fee_schedule.csv](final_fee_schedule.csv). Each rate is for **one contract per side**. You pay once when you buy and again when you sell.

1. **Find your contract** in [instruments.csv](instruments.csv). Check the exchange, currency and multiplier. Full-size, mini and micro contracts have different IDs.
2. **Look up the rate.** Find that ID in the `Instrument` column of the fee schedule. Choose the latest start date (`time`) on or before your trade.
3. **Check coverage.** Find the same ID and start date in [reconstruction.csv](reconstruction.csv). The column `known_through_exclusive` gives the first day the rate no longer applies. Leave dates outside the schedule blank.
4. **Calculate the commission.** Multiply `ContractCosts` by the number of contracts bought or sold. The result is in the currency shown. Account for spreads and slippage separately.

Check the dates against the price series you actually use, including any earlier contracts linked to it. A provider may keep reporting prices after trading stops. A fee on one of those dates lets you value a position. It does not show that you could place a trade.

Check the lot size, too. For `GAS-W-NL` and `GAS-W-UK`, the fee for one contract covers five exchange lots.

### What if the fee changes between buying and selling?

Suppose you buy two CBOT mini wheat contracts (`WHEAT_mini`) on June 30, 2026, and sell them the next day.

| Trade | Fee per contract | Commission |
|---|---:|---:|
| June 30 · Buy 2 | $1.93 | $3.86 |
| July 1 · Sell 2 | $1.92 | $3.84 |
| **Round trip** | | **$7.70** |

Doubling the opening commission would give you $7.72. The round trip costs two cents less because the fee [fell by a cent per contract](#why-did-the-mini-wheat-fee-fall-by-one-cent) on July 1.

### What if your price history links several contracts?

Use the fee for the contract you’re simulating. For example, the `WHEAT_micro` price history starts with full-size wheat, switches to mini wheat on November 23, 2007, and then to micro wheat on June 24, 2025.

If you’re simulating a micro contract throughout, use `WHEAT_micro` throughout. Its early fees are estimates. If you also switch contract sizes in your backtest, switch fee schedules with them. On January 5, 1978, for example, the estimates were $25 for full-size wheat, $19.67 for the mini and $6.31 for the micro.

In `instruments.csv`, read `predecessors` and `migration_dates` together. Each date tells you when the series switched **away from** the corresponding contract. A change of data provider alone doesn’t change the fee.

For more on linking contracts into a single price history, see [*The Messy Business of Building a Futures Security Master*](https://www.handelsmeisterei.de/papers/05-security-master/).

## Analyze the fees

The [three fee explorers](https://handelsmeisterei.github.io/broker-commission-history/) run in your browser. To check a fee, start with the reconstructed series. Choose a contract and enter a date to see the calculation.

| Explorer | What you’ll find | Data |
|---|---|---|
| [Reconstructed](https://handelsmeisterei.github.io/broker-commission-history/reconstructed.html) | The calculation behind each fee and the reason for its start date | [Fee periods](reconstruction.csv) and [inputs](reconstruction_inputs.csv) |
| [Cleaned](https://handelsmeisterei.github.io/broker-commission-history/cleaned.html) | Quotes we kept, with rates per side where available | [Cleaned observations](source_observations_clean.csv) |
| [Raw](https://handelsmeisterei.github.io/broker-commission-history/raw.html) | What each source reported and why we kept, edited or excluded a record | [Original observations](source_observations.csv) |

Working with the CSVs? Use `observation_id` to compare a quote before and after review, `source_id` to find it in [sources.csv](sources.csv), and `reconstruction_id` to match a fee to its inputs.

The paper counts dated fee observations. The raw and cleaned files also include supporting documents and undated fees. [Methods.md](Methods.md#what-the-record-counts-include) breaks down the totals.

## How to contribute

Did IB already charge **$2.40 per side for mini wheat in May 2007**? Our [estimate for the start of electronic trading](https://handelsmeisterei.github.io/broker-commission-history/reconstructed.html#id=WHEAT_mini_grain_fee_model_20070514) relies on a [quote archived in January 2008](https://handelsmeisterei.github.io/broker-commission-history/cleaned.html#id=WHEAT_mini_1). A statement from May 2007 could settle the question.

You can help with any contract. Pick a trade from an old statement and look up its date in the [Reconstructed Fee Explorer](https://handelsmeisterei.github.io/broker-commission-history/reconstructed.html). Divide the commission for that trade by the number of contracts. Check whether your broker listed exchange or regulatory fees separately.

Confirmations are as useful as corrections. Please [open a GitHub issue](https://github.com/handelsmeisterei/broker-commission-history/issues) with the broker, contract, exchange, approximate period, currency and fee. Say what the fee covered and whether it was for one side or a round trip. Include the pricing plan if you know it.

**Keep your statement private.** To document a fee, share only a cropped screenshot with all names, account details, exact trade dates and order information removed. Links to old rate cards and exchange circulars are welcome too.

## How the schedules were built

For each quote, we check the contract, the pricing plan and which charges the broker included. We divide round-trip fees by two and add separately billed charges where the records support them. When IB lists comparable Fixed and Tiered rates, we use Fixed.

Sometimes the amount is clear and the start date is a judgment call.

### Why does the DAX estimate start four months before the quote?

An [IB fee schedule](https://handelsmeisterei.github.io/broker-commission-history/cleaned.html#id=DAX_1) archived on May 8, 1999, lists €7.90 per side. It doesn’t say when the rate took effect. The estimate starts on [January 4, 1999](https://handelsmeisterei.github.io/broker-commission-history/reconstructed.html#id=DAX_approved_european_equity_19990104), when the DAX price series begins in euros.

The €7.90 rate is documented. Applying it to those first four months is an estimate. If your backtest uses only information available at the time, leave January 4 through May 7 blank.

We excluded a later [€12.25 quote from Consors](https://handelsmeisterei.github.io/broker-commission-history/raw.html#id=DAX_14) because the IB schedule already covered the same contract in euros.

### Why did the mini wheat fee fall by one cent?

On July 1, 2026, the National Futures Association (NFA) cut its assessment from two cents to one. The other charges stayed the same.

| Charge for one mini wheat contract | USD per side |
|---|---:|
| IB Fixed brokerage | $0.85 |
| CBOT exchange fee | $1.06 |
| NFA assessment | $0.01 |
| **[Total on July 1](https://handelsmeisterei.github.io/broker-commission-history/reconstructed.html#id=WHEAT_mini_us_fixed_20260701)** | **$1.92** |

A later [IB API estimate](https://handelsmeisterei.github.io/broker-commission-history/cleaned.html#id=WHEAT_mini_63) also recorded $1.92 per contract. The API record doesn’t itemize the charges.

### Where can you find the details?

[Methods.md](Methods.md) explains how we review quotes and fill gaps. For commissions quoted as a percentage of contract value, such as [tin in 1993](https://handelsmeisterei.github.io/broker-commission-history/reconstructed.html#id=TIN_native_annual_1993), [price_evidence.csv](price_evidence.csv) gives the prices and contract sizes behind the estimates.

## License

Any rights held in this compilation are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
