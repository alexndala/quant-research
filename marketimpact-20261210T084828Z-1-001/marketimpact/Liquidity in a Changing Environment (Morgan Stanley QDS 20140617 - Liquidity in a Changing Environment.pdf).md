# Liquidity in a Changing Environment

Kathryn Berkow, Boris Lerner, and Akram Khan, Morgan Stanley QDS, June 17, 2014. Source: [Morgan Stanley QDS 20140617 - Liquidity in a Changing Environment.pdf](../../Finance/Morgan%20Stanley%20QDS%2020140617%20-%20Liquidity%20in%20a%20Changing%20Environment.pdf). Six-page sales/trading communication; all pages read. Its main contribution is a descriptive contrast between stable quoted spreads and declining displayed depth, with a stylized intraday-reversal diagnostic.

## Why this matters

A spread is a marginal price for a small trade, not a full liquidity supply curve. A stable spread can coexist with less size available at that price and higher impact for an institutional order. The paper examines that divergence in large-cap US stocks and asks whether declining short-horizon liquidity-provider profitability offers an explanation.

The depth decline is observed. Withdrawal by high-frequency traders is a proposed mechanism, not causally identified from trader-specific order records. Distinguishing those claims is essential before using the note to calibrate capacity or change execution speed.

## Sample dates and measurements

The analysis compares S&P 500 and Russell 2000 constituents with series beginning around 2010. Volume figures are current to June 13, 2014; subsequent liquidity and strategy sections use data to May 21. Mixing those endpoints can produce small mismatches. Charts commonly use 20-day moving averages. The exact constituent-history, exchange-feed, and quote-cleaning rules are not supplied.

Year-to-date large-cap share volume is down 10% against 2013, while Russell 2000 volume is up 26%. From first to second quarter, those volumes fall 14% and 5%, respectively. Dollar volume is up for both indices. Rising prices and reduced splitting partly explain why share and dollar measures diverge; the report invokes slower growth in hedge-fund capital than the equity index as a further hypothesis, not a flow-accounting identity.

For S&P 500 stocks, size available at the national best bid and offer falls 29% since mid-2013, and another roughly 7% from first to second quarter 2014. Russell 2000 depth declines more gradually, including about 4% quarter on quarter. Figure 3 measures depth in 100-share lots, not dollars. Figure 4 shows quoted spreads in basis points. The large-cap spread stays roughly constant while small-cap spreads rise as depth falls.

The authors say the large-cap depth pattern persists when partitioning by daily volume, price, capitalization, and sector. They do not provide a formal matched-sample regression, confidence interval, or complete tables for those subgroup checks.

## Alternative explanations investigated

A migration to off-exchange trading is not an obvious contemporaneous explanation: off-exchange share declines slightly in late 2013/early 2014 while depth continues to fall. Russell 2000 off-exchange trading declines about 1.5 percentage points of daily volume from Q1 to Q2. The report describes an overall level around 30%.

Opening and closing auctions grew over earlier years but their volume shares retreat in early 2014. Monthly options-expiration dates are removed from the auction chart; index-rebalance dates still cause moving-average oscillations. The paper also checks Fridays to distinguish ordinary growth from the possible contribution of weekly options. Auction migration therefore does not obviously explain the timing of the depth contraction either.

These comparisons weaken simple one-variable stories but do not establish that either channel has no effect. Both demand and supply can move together, and the report has no structural identification or exogenous instrument.

## The intraday mean-reversion diagnostic

For each horizon $n\in\{1,2,3,4,5,10\}$ minutes, rank stocks within sector by return over the preceding $n$ minutes. Buy the bottom 20% and short the top 20%; hold each vintage for $n$ minutes and launch a new vintage every minute. Thus at steady state the strategy has overlapping vintages rather than one portfolio held until the next signal horizon.

An explicit reconstruction should define gross capital per vintage and divide by the number of overlapping vintages if reporting returns on constant total gross exposure. Otherwise horizons are not comparable. The source does not state portfolio weighting, capital normalization, signal price, execution lag, auction treatment, or transaction costs. Its cumulative-return chart cannot be reproduced uniquely without these choices.

Figure 7 shows substantial differences across horizons: some 2–5-minute variants rise before mid-2013, while 1- and 10-minute variants perform poorly. Profits of even previously successful variants flatten or fall around the time displayed depth contracts. This is consistent with lower rewards to a simple liquidity-provision proxy, but the model is not an actual market maker: it does not model quotes, fills, inventory limits, cancellations, rebates, or adverse selection explicitly.

The paper also cites contemporaneous high-frequency-firm closures/consolidation and earnings pressure. Those observations support plausibility rather than isolate causation. Less depth can reduce opportunities, or lower opportunities can reduce depth, while both may respond to another state variable.

## Intraday risk versus daily endpoints

The note reports rising intraday volatility relative to VIX despite low close-to-close volatility. Opposing intraday moves can cancel at the close, so a quiet endpoint return does not imply a quiet execution path. The chart divides an unspecified intraday volatility estimate by VIX; a comparison with trailing close-to-close realized volatility reportedly gives similar trends.

The exact intraday volatility estimator, sampling interval, overnight convention, and annualization are not given. Its ratio is not automatically a variance ratio or a direct estimator of execution risk. A reproduction must align units before interpreting its level.

## Implications and remaining uncertainty

The authors suggest slowing nonurgent orders, posting passively, working large trades across days, and using auctions or broker facilitation. This follows a tradeoff between impact and delay risk, but no optimized schedule or net implementation-shortfall experiment is supplied. A stock-specific rapidly decaying forecast can make delay costly even when the index has low daily volatility.

The reproducible core is the comparison of volume, time-weighted spread, displayed size, venue shares, auction shares, and explicitly lagged reversal portfolios. The practical lesson is to track depth and intraday path risk alongside spread and ADV. The proposed high-frequency-supply explanation and the claimed benefit of patient execution remain hypotheses to test with realistic orders, fills, costs, and information timing.
