# View from the skew: Convergence of “now” vs. “later”

Joseph J. Mezrich, Junbo Feng, and Aki Matsui, Nomura Global Quantitative Research, February 9, 2010. Source: [2010.02.09 - View from the skew_Nomura.pdf](../../Finance/2010.02.09%20-%20View%20from%20the%20skew_Nomura.pdf). Six pages, including disclosures, read in full. A contemporary market interpretation with chart-based evidence; no independent forecast-validation exercise is reported.

## Why this matters

Near-term and longer-term option skews can normalize at different speeds after a crisis. The authors interpret their divergence as disagreement between immediate and longer-horizon optimism, then connect equity-market and value-factor performance with a common risk-repricing narrative. The useful research question is whether such options information adds prospective explanatory power beyond the market and other risk proxies.

The paper does not establish that a skew difference equals a physical expected-return forecast, and it does not test a trading rule based on convergence. Its forecast that normalization could last until summer 2010 is an ex ante opinion at publication, not a demonstrated result.

## Skew definition and available data

For each maturity $T$, define $K_T=\sigma_{50\Delta,T}^{call}-\sigma_{25\Delta,T}^{call}$, the implied-volatility difference between approximately at-the-money and out-of-the-money S&P 500 calls. The report examines thirty-day and one-year maturities using OptionMetrics and Nomura data from January 3, 2007 to February 5, 2010. Longer-run means use data since 1996.

A value of 2.5% here means 2.5 implied-volatility percentage points, not a 2.5% option premium or expected equity return. Constant delta means the corresponding strike changes with market state and maturity. The publication does not specify delta convention, forward versus spot ATM, quote side, liquidity filters, surface interpolation, or constant-maturity construction.

A higher-strike call is cheaper than a lower-strike call for mechanical payoff reasons. Expressing prices as implied volatilities removes some strike dependence but does not turn them into direct probabilities or isolate investor optimism. Skew reflects risk-neutral tail pricing, risk premia, supply/demand, and model conventions. The authors' optimism interpretation is one possible economic account.

## Reported skew dynamics

Since 1996, one-year call skew averages approximately 2.5 volatility points and one-month skew approximately 2 points. Both are around 5 points when the March 2009 rally begins. One-month skew falls quickly and is below 2 points by mid-July 2009, while the one-year measure declines more slowly.

The authors describe the term divergence as reaching a record in summer 2009 and interpret early-2010 turbulence as reconciliation between horizons. They extrapolate the longer-dated downward trend toward its historical mean. No estimated mean-reversion coefficient, convergence speed, half-life, confidence band, or predictive regression supports the forecast here. A historical mean is not a guaranteed future equilibrium.

## Risk proxies and factor portfolios

Exhibit 2 standardizes daily levels of VIX, Markit CDX, and inverse SPX over December 31, 2008–February 5, 2010. Similar paths show contemporaneous co-movement of risk proxies and the equity market. Standardized nonstationary levels are not independently estimated return sensitivities or evidence that credit risk causes subsequent equity movements. The exact CDX series and z-score window convention are omitted.

Exhibit 3 uses Russell 1000 long–short portfolios. Each buys the highest hundred names and shorts the lowest hundred on one of four characteristics: book/price, beta, default risk, or analyst-estimate dispersion. Daily cumulative returns are standardized and plotted over the same late-2008-to-early-2010 period, excluding transaction costs. The cheap-stock portfolio therefore shares the recovery pattern of high-beta, high-default-risk, and high-uncertainty stocks.

The plot supports a warning that the contemporary value payoff may overlap risk exposure. It does not prove that value and default risk are economically identical, or that a factor-adjusted value alpha is zero. Missing details include weighting, rebalance schedule, point-in-time accounting lags, beta-estimation window, default-risk formula, analyst forecast horizon, universe histories, and treatment of missing values and delistings.

## Replication limits and takeaway

An exploratory reproduction can reconstruct the two skew series, their term difference, standardized market-risk charts, and the four factor portfolios after declaring the missing conventions. A predictive test would additionally require a prespecified signal, forecast horizon, information lag, controls, training window, and subsequent holdout period. None is supplied in this report.

The strongest implication is diagnostic: a factor's strong crisis-recovery performance may reflect shared risk repricing, and option skews provide complementary state information. The report remains a narrative interpretation of a short historical episode. Its claims about future convergence and the duration of risk dominance should retain that status rather than be promoted into a calibrated options model or validated investment strategy.
