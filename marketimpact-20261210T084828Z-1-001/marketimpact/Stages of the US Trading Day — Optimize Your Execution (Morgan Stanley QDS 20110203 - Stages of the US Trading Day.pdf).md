# Stages of the US Trading Day — Optimize Your Execution

Simon Emrich and Amir Khandani, Morgan Stanley Quantitative and Derivative Strategies, Quant Times, February 3, 2011. [Source PDF](<../../Finance/Morgan Stanley QDS 20110203 - Stages of the US Trading Day.pdf>). The local document has 15 PDF pages, including cover and disclosures; printed page numbers are one less than PDF page numbers after the cover. This is a sales-desk analytical communication, expressly distinguished in the source from a Morgan Stanley Research Department report. Its evidence describes historical market conditions rather than a current execution recommendation.

## Why this matters

A volume profile alone is an incomplete guide to execution. The same minute's traded volume can represent informed stock selection, mechanical basket demand, or competing market makers, with different implications for adverse selection and the information revealed by a parent order. This note proposes identifying intraday changes in that mixture and using them to decide when, how urgently, and how predictably to trade.

Its core hypothesis is that U.S. large-cap trading in 2010 had three approximate phases: overnight information incorporation from 09:30–10:00; institutional stock-specific portfolio rebalancing from 10:00–13:00; and increasingly market-exposure-driven activity from 13:00–16:00. A sufficiently patient idiosyncratic order might face less price impact when executed amid afternoon basket flow. The qualification “sufficiently patient” is crucial: waiting sacrifices time-sensitive alpha, and a sufficiently large order changes the market's assessment of whether the flow is stock-specific.

The contribution is an empirical diagnostic framework and a mechanism connecting participant horizons, order-flow persistence, and liquidity supply. It is not an identified causal estimate of algorithmic trading's effect, a solved optimal-control model, or a demonstrated reduction in basis-point execution cost.

## Empirical universe, timing, and preprocessing

The main profiles use S&P 500 constituents in 2010, computing observations for each minute of the trading day and averaging the resulting statistics over trading days. May 6, 2010, the Flash Crash, is excluded. A separate set of heatmaps covers January 2008–November 2010; comparisons of raw and normalized profiles contrast 2010 with 2005. The source does not say whether constituent membership is contemporaneous, fixed at a particular date, or reconstructed with a historical membership file.

One-minute returns use volume-weighted average transaction prices in the current and previous interval. The standard session boundaries are expressed in U.S. market time. The text does not specify the exact timestamp inclusion rule at minute boundaries, treatment of opening or closing auction prints, half-days, trading halts, missing observations, locked or crossed quotes, corporate actions, or trade-condition filters. Nor does it identify a vendor, quote consolidation protocol, or point-in-time shares-outstanding convention. These omissions prevent exact reconstruction of the original numerical series from the communication alone.

The calculation sidebar is on PDF p. 4. Return-dispersion measures trim the top and bottom 5% of securities by the relevant return before calculating cross-sectional standard deviation. The authors state that trimming has little effect on the intraday shape. This removes extreme observations cross-sectionally within an interval; it is not a five-percent time-series winsorization or a filter applied to the entire year's pooled returns.

Charts sometimes transform variables to a 0–1 range to compare their shapes. The heatmap discussion also describes removing each day's average to emphasize intraday deviations. These operations answer different questions and must be retained separately in a reconstruction. A normalized curve cannot establish an economic spread level, dollar depth, or marginal price impact without the corresponding raw scale.

## Precisely defined market metrics

Let $P_{i,d,m}$ denote security $i$'s minute VWAP on day $d$, minute $m$. The source uses adjacent-interval VWAP returns. A direct reconstruction would define $r_{i,d,m}=P_{i,d,m}/P_{i,d,m-1}-1$ while documenting this arithmetic-return convention, since the text does not explicitly distinguish arithmetic and log returns.

**Spread.** The spread profile is the median across index constituents of bid–ask spread divided by the volume-weighted average interval price. The source does not fully specify whether the numerator is the last spread, an interval average, or time-weighted; this matters when reproducing minute-level estimates. It is a quoted spread measure, not realized spread, effective spread, or implementation shortfall.

**Available size.** For each security and interval, average the last bid and ask sizes at the national best bid and offer, then take the cross-sectional median. This measures displayed size at the best prices. It neither measures total book depth nor consolidates executable hidden liquidity, and no exact share-to-notional conversion is given.

**One-minute dispersion.** At each minute, take the cross-sectional standard deviation of trimmed one-minute returns. **Cumulative dispersion** instead uses returns accumulated since the open, with the same trimming idea. Overnight returns are excluded from the latter. The authors say that including overnight returns changes its starting point but not its shape. Cumulative dispersion is a cross-sectional statistic; it should not be mistaken for the cumulative standard deviation of a representative stock's time-series return.

**Turnover.** For each stock and interval, divide shares traded by shares outstanding. The displayed turnover profile uses cross-sectional summaries, including the median in the initial exhibit. Free-float and total shares are not distinguished. Absolute volume and turnover can behave differently when share counts or universe composition change.

**Liquidity measure.** The page image resolves an important extraction ambiguity: the dependent variable is the absolute return, not its signed value. For every minute of each day, the displayed regression is

$
|r_{i,d,m}|=\beta_{d,m}T_{i,d,m}+\epsilon_{i,d,m},
$

where $T$ is turnover. The reported liquidity measure is $-\beta_{d,m}$, averaged over trading days for each clock minute. As printed, the equation contains no intercept. More negative coefficients on turnover correspond to a lower score, and larger scores correspond to less absolute price change per unit of turnover. It is a negative price-sensitivity proxy, not reciprocal depth.

This regression does not sign buyer- and seller-initiated trades or isolate a trade's causal effect. Absolute returns reflect news, volatility, and trading jointly. Calling a change in this score “lower market impact” is the authors' interpretation; a researcher should retain that distinction when testing an execution policy.

**Index-turnover attribution.** For every minute, regress individual-stock dollar volume $V^{\$}_{i,d,m}$ on market capitalization $M_{i,d,m}$:

$
V^{\$}_{i,d,m}=\gamma_{d,m}M_{i,d,m}+u_{i,d,m}.
$

The index-turnover score is the regression $R^2$, subsequently averaged by clock minute. Again, the displayed equation has no intercept, so a reconstruction must state whether the associated $R^2$ is centered or uncentered; the document does not resolve that convention. A high fit is compatible with capitalization-weighted basket trading, but does not identify the actual fraction of volume due to index funds. Large firms can trade more for other reasons.

**Median pairwise correlation.** At each minute, calculate every pairwise constituent-return correlation using the prior 30 minutes of one-minute returns, then take the median across approximately 125,000 stock pairs. For 500 names there are 124,750 distinct pairs. This is an intraday rolling dependence measure, distinct from correlations estimated from daily close-to-close returns. Treatment of the first 29 session minutes and zero-variance windows is not specified.

## Stock versus market-risk decomposition

A second design compares SPY with an unnamed representative large-cap constituent. For each clock minute, the authors pool that stock's observations across trading days and run

$
r^{\mathrm{stock}}_{d,m}=\alpha_m+\beta_m r^{\mathrm{SPY}}_{d,m}+\varepsilon_{d,m}.
$

This is a separate regression for each minute, not a rolling regression within one day. With one regressor and an intercept, the variance identities are

$
R_m^2=\rho_m^2,\qquad
\sigma_{\varepsilon,m}^2=\sigma_{\mathrm{stock},m}^2(1-\rho_m^2).
$

These identities explain the source's residual-dispersion and explained-variance curves. They do not imply that the stock's beta equals one. The market component depends on both covariance and scale; $R^2$ measures the fraction of time-series variation explained at that clock minute, rather than a portfolio weight or share of market capitalization.

The representative security is not identified, and its selection criterion is not supplied. Consequently, the strongest directly supported conclusion concerns the illustrated case, supplemented by cross-sectional profiles. The document does not establish that every S&P 500 stock has the same intraday $R^2$ path.

## Principal historical observations

Exhibit 1, PDF p. 3, places wide spreads and rapid return dispersion near the open, while displayed depth and turnover become more back-loaded. The text reports that more than 30% of total trading volume occurs during the last hour. It does not provide a standard error, exact denominator implementation, or year-by-year table for that figure.

The derived metrics move in a way the authors associate with more beta-driven flow later in the session. Median pairwise correlation rises after approximately 13:00. Index-turnover attribution declines during the morning, rises after 14:00, and increases particularly after 15:30. Available NBBO size increases through the day, especially near the close. Greater simultaneous movement and dollar volume aligned with capitalization are jointly consistent with basket demand, but the note does not match these measures to observed fund orders.

Exhibit 2, PDF pp. 5–6, shows that these shapes recur across many days from 2008 to late 2010. The crisis period in late 2008 and stress in April–May 2010 have elevated correlations, turnover, and turnover attribution. These heatmaps support persistence and regime variation; they are not a formal stability test or a confidence band around an estimated population profile.

The stock–SPY comparison in Exhibits 5–7, PDF pp. 9–10, reveals a more complicated pattern than a uniform “quiet afternoon.” Both ETF and stock volume concentrate toward the close, but SPY also trades relatively heavily early. Single-stock spreads fall rapidly in the first hour and again after approximately 14:30. SPY's spread spikes around 10:00, then declines or plateaus and increases again after 14:00 before falling toward the close. The interpretation is continuing uncertainty about aggregate exposure even as uncertainty about individual stock orders dissipates.

For the illustrated stock, dispersion rises after 14:00 primarily through the SPY-related component, while residual dispersion remains approximately flat until near the close. Increasing stock–SPY correlation and $R^2$ support this decomposition. The report links the ETF's 10:00 pattern to macroeconomic announcements, but notes that daily synchronization is broader than those announcements alone.

The 2005–2010 comparison, Exhibits 8–10 on PDF pp. 11–12, shows lower quoted spreads and higher turnover by 2010. The later year's turnover is more concentrated in the final hour, spreads fall faster after the open, and half-hour spikes are more pronounced. In 2005, pairwise correlation declines during the final half-hour; in 2010, it continues upward. The authors relate the difference to more systematic basket trading, while acknowledging that the U.S. pattern differs from markets discussed in a separate companion communication.

The most explicit numerical comparison is the representative stock's minute-specific market-regression $R^2$: approximately 20%–30% during 2005 versus almost 70% immediately before the close in the later evidence. Exhibit 10 displays several years, and the text emphasizes a nearly monotonic afternoon rise since 2007. These are historical chart-based magnitudes; they are not a precisely estimated causal effect of algorithms, nor a universal value for all individual stocks.

## Mechanism: who supplies liquidity to whom?

The investment-horizon pyramid places buy-to-hold investors above fundamental managers, quantitative investors, statistical arbitrageurs, and high-frequency market makers. Its organizing idea is that investors with shorter horizons can intermediate the trading requirements of investors with longer horizons. At the longest horizon, desired cash flows determine holdings. At shorter horizons, investors expect to resell positions and earn compensation for bearing temporary inventory or information risk.

The authors distinguish front-ended and back-ended provision. Front-ended activity resembles market making: buy while another participant sells, bear inventory, and expect the demand shock to decay. Back-ended provision resembles positioning ahead of expected demand: buy before future buyers arrive, then sell into their demand. Their “back-ended” label does not mean passively placing an offer now; it describes when the position is established relative to future liquidity needs.

Order-flow persistence determines which activity is attractive. A market maker can profit from temporary, idiosyncratic demand but loses by standing against persistent informed flow. When uncertainty concerns a large parent order's direction and remaining size, each child execution can update beliefs about that order. Predictable scheduling accelerates this inference. Thus the informational cost of an execution algorithm depends on the pattern it reveals, in addition to its average participation rate.

The morning mechanism is adverse selection around overnight information, followed by learning about stock-specific institutional rebalancing. The afternoon mechanism is increasing aggregate-exposure demand through mutual-fund flows, index rebalancing, and derivative hedging. In the authors' account, an idiosyncratic trade can be harder to distinguish inside the latter flow, lowering its incremental informational impact. This remains a proposed mechanism rather than a structural model estimated from labeled parent orders.

## Execution implications and what can actually be reproduced

The source's main decision variables are start time, urgency, schedule dependence, responsiveness to prices or liquidity, and information leakage. A fast-decaying news signal can justify paying the wider morning spread. A slow valuation signal permits waiting for more favorable conditions. Funding orders can inherit urgency from the asset purchase they finance rather than from an independent alpha forecast. Futures or ETF overlays can sometimes manage interim beta while stock positions transition more slowly, but the note supplies no optimized overlay rule or cost comparison.

The algorithm taxonomy distinguishes benchmark-oriented methods such as TWAP, VWAP, arrival-price execution, and price-reactive participation from liquidity-seeking methods across dark and displayed venues. Its role is to expose the trade-off between aggressiveness and adaptability. Proprietary product names are not reproducible algorithm specifications. The note does not report parameter settings, parent-order sizes, participation caps, queue rules, fill probabilities, or routing logic.

A second recommendation is to make parent intentions difficult to infer. Randomized child orders may help, but the authors argue that changing the way algorithms themselves are selected and combined is also necessary. The term “non-invertible” is qualitative: there is no estimator of order-inference accuracy, formal concealment objective, entropy criterion, or quantified reduction in leakage.

The empirical profiles can be reconstructed to the extent definitions permit. An initial implementation would produce minute-by-minute daily metrics, then clock-time averages; retain raw units before normalization; separately create daily-mean-adjusted heatmaps; and reproduce stock–SPY regressions with one regression per clock minute. That sequence follows the stated design. Choices about data cleaning, universe history, early correlation windows, and regression-$R^2$ conventions must be exposed as replication assumptions rather than attributed to the authors.

Testing the proposed execution improvement requires an additional experiment absent from the source. Comparable parent orders would need matched urgency, size, side, volatility, and signal decay, with a declared benchmark and all relevant costs. Waiting until the afternoon can reduce quoted spread yet worsen implementation shortfall if the market moves against the order. More aggressive hidden-liquidity searching can change fill risk and adverse selection. These are consequences of the recommendation's objective trade-offs, not results the report measures.

## Limitations and practical takeaway

No formal uncertainty estimates, event-study identification, out-of-sample execution validation, or after-cost benefit is reported. Correlation, capitalization-related volume, spread, and depth are informative proxies but cannot uniquely classify the trader behind an execution. The exclusion of the Flash Crash makes the average-day analysis especially unsuitable for inferring behavior during the most severe liquidity failures.

The source also does not establish a timeless U.S. intraday regime. Its own comparison with 2005 demonstrates that profile shapes can change substantially. The transferable research contribution is to estimate the changing mixture of market and stock-specific trading pressure and integrate that information with alpha urgency. The three clock-time stages are a historical empirical hypothesis to re-estimate, not a fixed schedule that proves optimal execution today.
