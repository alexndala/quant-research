# High-Priced Stocks and Trading Volume

Charles Crow and Simon Emrich, Morgan Stanley QDS, Quant Times, November 5, 2012. Source: [Morgan Stanley QDS 20121105 - High-Priced Stocks and Trading Volume.pdf](../../Finance/Morgan%20Stanley%20QDS%2020121105%20-%20High-Priced%20Stocks%20and%20Trading%20Volume.pdf). Eight-page sales/trading communication. All pages and exhibits were read; key references are Exhibits 8–10 for the split simulation and 13–15 for liquidity. Historical trading-rule statements describe 2012.

## Why this matters

Share volume is sensitive to the arbitrary denomination of equity. A reduction in stock splits can lower reported shares traded while leaving dollars traded nearly unchanged. The paper separates that accounting effect from a potential real microstructure effect: a fixed 100-share quote size can require a large capital commitment in expensive stocks.

The empirical contribution is a counterfactual split simulation and descriptive comparisons of spreads, displayed depth, and off-exchange volume. It does not establish a causal trading-cost estimate from a randomized split decision.

## Universe, dates, and volume arithmetic

The universe is S&P 500 constituents rather than a broader aggregate mixing ETFs, ADRs, and closed-end funds. The long price/split comparisons begin around 1990; the current cross-section is late September 2012. Year-to-date daily share volume is 2.56 billion, 17% below 2011, 28% below 2010, and 40% below 2009. Dollar volume is USD 96.5 billion per day, respectively 7% below, 4% below, and 4% above those years.

For transactions $k$, share volume is $\sum_kq_k$, while dollar volume is $\sum_kp_kq_k$. A split multiplying shares by $s$ and dividing prices by $s$ leaves dollar volume unchanged under the paper's counterfactual assumption. An equally weighted average stock price is not the volume-weighted price linking aggregate dollar and share volume, so one cannot reconstruct the reported 15% volume effect from average prices alone.

The average constituent price is approximately USD 57.6, while the median remains closer to historical norms. AAPL and GOOG disproportionately affect especially the capitalization-weighted mean, so figures show versions excluding them. The ranked price distributions at two dates are repeated cross-sectional ranks, not returns on a fixed rank-sorted investment portfolio.

## Split-frequency evidence and simulation

Average splits per quarter fall from 16.5 in the late-1990s expansion to 7.5 in 2003–2007 and 2.7 since March 2009. Among stocks above USD 100, roughly 20% split in a subsequent quarter in the earlier regime versus 1.5% in the current cycle. Forty-one constituents exceed USD 100 versus a 1990–2008 average of thirteen.

Exhibit 8 estimates next-quarter split probabilities by previous-quarter nominal price bins using December 31, 2002–December 31, 2007. The displayed bins run through thresholds 10, 20, …, 100, 125, and above 125 dollars. The average split ratio in that calibration period is 1.91:1.

The paper runs 1,000 counterfactual paths applying those earlier split tendencies to the later period. Nominal stock prices and share counts must evolve consistently when a simulated split occurs. It assumes the underlying dollar trading volume is unaffected. By third-quarter 2012, simulated average price is USD 43.7 rather than 57.6, and quarterly share volume is 368 billion rather than 321 billion: about 14.6% higher. The charts show simulation means and approximately two-standard-deviation bands, not confidence bands for an estimated causal treatment effect.

The report does not tabulate every bin probability, exact path recursion, treatment of actual versus counterfactual splits, random seeds, or stock-entry history. Its design is reconstructible in principle, but exact matching requires those details and data. Applying historical price-dependent probabilities to a changed corporate environment is a counterfactual assumption rather than an estimated behavioral law.

## Liquidity comparisons

Stocks above USD 100 account for 21% of dollar volume despite being about 8% of names and 17% of capitalization. Exhibit 13 uses five-day time-weighted quoted spreads as of October 19, 2012. Cheap stocks often sit at the one-cent spread floor, while expensive stocks lie farther above their minimum possible proportional spread. This does not mean every expensive stock has a larger basis-point spread than every cheap stock; the tick floor itself scales inversely with price.

Exhibit 14 compares displayed bid-plus-ask dollar size by time of day and price groups. The text refers to primary-exchange depth while the exhibit title refers to NBBO available size; a replication must resolve that venue convention. Seven persistently deep names—BAC, S, F, DELL, RF, HBAN, CSCO—are shown separately, as are AAPL and GOOG. Expensive stocks have less displayed dollar depth and less intraday improvement in this comparison.

October off-exchange volume averages around 26% below USD 100 and 29% above it. The authors interpret this as willingness to wait for natural counterparties. Trade prints alone do not identify whether the reason is capital constraints, adverse selection, customer composition, volatility, or venue economics.

## Mechanism, limitations, and implementation

With fixed round lots, the capital committed by quoting one lot is proportional to price. For a fixed dollar parent order, expensive stocks also allow fewer round-lot child orders, potentially increasing schedule granularity and VWAP slippage. These mechanisms motivate execution plans that condition on price, depth, and order size rather than share ADV alone.

The paper provides neither a controlled regression isolating nominal price nor an event study comparing otherwise similar split and nonsplit firms. It reports no net execution-cost improvement from the proposed patient strategy. Company size, investor clientele, volatility, and liquidity may jointly determine price, splitting, and execution conditions.

To reproduce the descriptive work, retain unadjusted prices for nominal-price bins and split-adjusted quantities only where economically appropriate; use point-in-time constituents; keep dollar/share definitions separate; estimate split probabilities before the test period; and distinguish displayed depth from realized fill capacity. The historical result is a warning against interpreting declining share volume as an equal decline in dollar liquidity, together with a testable lot-size mechanism—not a current claim about present trading rules or an implementable alpha signal.
