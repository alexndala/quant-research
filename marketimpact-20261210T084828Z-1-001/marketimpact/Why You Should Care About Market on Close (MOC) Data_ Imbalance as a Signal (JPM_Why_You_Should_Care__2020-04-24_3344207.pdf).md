# Why You Should Care About Market on Close (MOC) Data: Imbalance as a Signal

Peng Cheng, Thomas J. Murphy, Min Moon, and Marko Kolanovic, J.P. Morgan Global Quantitative & Derivatives Strategy, April 24, 2020. Source: [JPM_Why_You_Should_Care__2020-04-24_3344207.pdf](../../Finance/JP%20Morgan/JPM_Why_You_Should_Care__2020-04-24_3344207.pdf). Ten pages, six substantive and four disclosure pages, read in full. Tables 1–3 and Figures 2–6 contain the empirical design and findings.

## Why this matters

Closing-auction demand is publicly visible before continuous trading ends. Aggregated stock imbalances may therefore predict the last few minutes of index futures movement, particularly when futures depth is low. The report's contribution is the interaction between imbalance and liquidity, plus a volatility-filtered prototype. It is a short in-sample study with results heavily influenced by two stress episodes, not evidence that a fixed rule remains profitable indefinitely.

## Signal, timing, and execution

For each S&P 500 constituent, multiply signed auction-imbalance shares by price and sum across stocks. Buy imbalances are positive and sell imbalances negative. Express the aggregate $I_t$ in billions of dollars. The sample begins January 2018 and runs into April 2020; the precise last observation is not tabulated.

Use the 15:55 snapshot for October 29, 2018–November 4, 2019 and the 15:50 snapshot for other dates, reflecting the report's Nasdaq dissemination convention. Enter front-month E-mini S&P futures one minute later, at 15:56 or 15:51, and exit at 16:00. Long when $I_t>0$, short when $I_t<0$. Zero-signal handling is not stated. The prototype assumes a 0.01% round-trip cost, equal to one basis point of futures notional per trade.

A second version trades only when contemporaneous VIX at the snapshot is approximately 22 or above. Text alternates “above 22” and “≥22”; implement a declared boundary. This is a fixed volatility filter, not a strategy sized by the interaction regression's fitted coefficient. Both versions are flat outside their end-of-day holding interval.

The lag after publication is an important realism feature, but the document does not specify bid/ask versus midpoint entry, fill assumptions, contract-roll dates, exchange-clock alignment, constituent histories, feed revisions, or treatment of early closes. Those details affect a several-minute edge.

## Volatility and imbalance magnitudes

Table 1 groups 563 observations by VIX. High volatility, 22–83, has 72 days, average absolute imbalance USD 1.69 billion, closing-auction notional USD 21.02 billion, and closing notional 8.82% of daily volume. For VIX 18–22, 88 observations have imbalance 0.71 billion and closing notional 14.81 billion. VIX 15–18 has 135 observations, imbalance 0.84 billion, and closing notional 15.87 billion. VIX 10–15 has 268 observations, imbalance 0.71 billion, and closing notional 15.06 billion.

The report estimates average absolute imbalance around USD 2 billion since late February 2020 versus 0.8 billion from January 2018 through February 2020, a 150% increase. These are magnitude comparisons; imbalance direction still determines the trading signal. A larger closing-auction notional does not necessarily imply deeper continuous futures quotes.

## Return regression and depth interaction

A univariate regression gives $R^2=0.014$, with a USD 1 billion imbalance associated with 0.024% subsequent futures return, or 2.4 basis points. This is statistically detectable but small relative to the assumed round-trip cost.

Depth $D_t$ is the average number of front-month contracts at the best bid and offer at the imbalance snapshot. The expanded regression, with return measured in percent, is

$
r_t=0.0088+0.1607I_t-0.0313I_t\log D_t+\epsilon_t.
$

Adjusted $R^2$ is 0.048. Intercept, imbalance, and interaction standard errors are 0.0110, 0.0316, and 0.0070; corresponding t-statistics are 0.7975, 5.0914, and -4.4707. The source does not identify a heteroskedasticity/autocorrelation correction, so those standard errors should not be relabeled robust without evidence.

Marginal imbalance sensitivity is $0.1607-0.0313\log D_t$ percentage points per billion. It declines with depth and crosses zero near 170 contracts. This fitted linear-in-log relation should not be extrapolated as a structural impact law outside the observed range. In particular, the coefficient 0.1607 is not a typical unconditional effect; it is the model's intercept in log-depth at one contract.

VIX-filtered scatterplots yield adjusted $R^2=-0.001$ below 22 and 0.032 at or above 22. The filter substitutes a volatility proxy for directly observed depth. These in-sample comparisons support state dependence but do not uniquely identify its mechanism or separate volatility from crisis-specific order composition.

## Reported strategy returns

Table 3 reports annualized Sharpe 2.06 for the high-volatility strategy. Its listed active-month returns, in percent, are: February 2018 0.32; March -0.26; April 0.01; October -0.32; November 0.07; December 1.95; January 2019 -0.11; August 0.10; February 2020 -0.67; March 4.82; April -0.68. The table contains only months with activity; these are not annualized monthly observations.

December 2018 and March 2020 dominate the gains. Figure 6 ends with the high-volatility variant around +6%, while the all-days signal is around flat to negative after costs. The annualization sample, treatment of inactive days, capital base, and precise daily return series are not provided. Thus the reported Sharpe cannot be independently reconstructed from the eleven monthly values alone.

## Reproduction and inference boundaries

A faithful test archives the originally disseminated imbalance and VIX/depth snapshots, delays entry one minute, applies a declared futures-roll rule, exits at the stated time, subtracts one basis point per trade, and reports both calendar-day and active-day statistics. It should retain zero-position days and separate transaction costs from gross predictability. The raw inputs, code, and uncertainty on strategy Sharpe are absent.

No prospective holdout, threshold-selection analysis, multiple-testing adjustment, alternative cost sensitivity, or market-impact capacity study is reported. A fixed cost particularly understates uncertainty in the same low-depth high-volatility state that supplies the apparent edge. The useful result is a testable imbalance–liquidity interaction with clear information timing. The claim that it should continue to be profitable is the authors' forecast, not an established out-of-sample result.
