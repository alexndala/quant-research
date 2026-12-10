# Betting Against Beta

Andrea Frazzini and Lasse Heje Pedersen, *Journal of Financial Economics* 111(1), January 2014, pp. 1–25. Page references without appendix prefixes are to the journal article. The complete robustness and calibration appendices are in the May 10, 2013 author draft, PDF pp. 61–80. [Local published article](../../Finance/Betting%20Against%20Beta.pdf) · [Publisher record](https://doi.org/10.1016/j.jfineco.2013.10.005) · [Author copy with Appendices B and C](https://people.stern.nyu.edu/lpederse/papers/BettingAgainstBeta.pdf)

## Why this matters

A portfolio with extra equity risk can obtain it by borrowing to own more diversified exposure or by putting existing capital into securities with higher beta. Frazzini and Pedersen's model explains how the availability of the first route affects the equilibrium price of the second. When leverage is binding for some investors, market exposure acquired by choosing high-beta securities becomes relatively expensive. An investor who can fund a leveraged long book of low-beta securities and hedge it with high-beta securities can earn a spread. The trade loses when funding tightens, and the betas used to construct the hedge may cease to describe the legs in a funding shock.

The paper offers an operational test for the joint claim. It estimates beta with different windows for volatilities and correlations, separates the ranking problem from the beta-scaling problem, and then examines both the mean return of the hedge and what happens to its realized exposure in stressed funding regimes. In U.S. equities the long-run BAB average is 0.70% per month and the annualized Sharpe ratio is 0.78. The importance of the scaling is visible in the value-weighted robustness specification. Its U.S. beta-neutral version returns 0.51% monthly with a 0.57 Sharpe ratio, versus 0.03% and 0.02 for the dollar-neutral counterpart. Their four-factor intercepts are each 0.45% monthly. The difference between mean return and regression alpha matters when the construction changes market exposure.

## Equilibrium with constrained portfolio choice

The economy is overlapping generations. Each generation invests for one period, with type-specific risk aversion $\gamma_i$ and initial wealth $W_{i,t}$. There is a risk-free asset with return $r_f$ and a vector of risky securities with prices $P_t$, supply $x^*$, next-period cum-dividend payoffs $Y_{t+1}=P_{t+1}+\delta_{t+1}$, and conditional covariance $\Omega_t$. Holdings $x_i$ are in shares. The model keeps the initial risk-free borrowing rate common across investors and expresses funding restrictions as a limit on net dollars invested in risky assets. See Section 2, pp. 3–6.

$
\begin{aligned}
\max_{x_i}\;&x_i^\top\big[E_tY_{t+1}-(1+r_f)P_t\big]
-\frac{\gamma_i}{2}x_i^\top\Omega_tx_i,\\
& m_{i,t}P_t^\top x_i\leq W_{i,t}.
\end{aligned}
$

For $m_i=1$, the investor cannot borrow to fund a larger net position in risky assets. For $m_i=0.5$, the investor can reach two times wealth. For $m_i=1.25$, the investor can put at most 80% of wealth in risky assets. This stylized constraint shares a multiplier across securities in a given market. The authors differentiate this assumption from models with security-specific margin requirements.

Write $\psi_i$ for the multiplier on the risky-dollar inequality expressed as $P_t^\top x_i\leq W_i/m_i$, with zero for unconstrained types. In the paper's multiplier normalization, the investor demand is

$
x_i=\frac{1}{\gamma_i}\Omega_t^{-1}
\left[E_tY_{t+1}-(1+r_f+\psi_i)P_t\right].
$

Impose $\sum_i x_i=x^*$, define aggregate risk aversion by $\gamma^{-1}=\sum_i\gamma_i^{-1}$, and form the risk-tolerance-weighted multiplier $\psi=\sum_i(\gamma/\gamma_i)\psi_i$. Then

$
P_t=\frac{E_tY_{t+1}-\gamma\Omega_tx^*}{1+r_f+\psi}.
$

The denominator is common. The numerator retains asset-specific cash-flow expectations and the covariance of each payoff with the market payoff. Dividing through by price and writing $\beta_s$ for conditional return beta yields a security market line with intercept $r_f+\psi$ and slope $\lambda=E_t r^M_{t+1}-r_f-\psi$:

$
E_t r^s_{t+1}=r_f+\psi+\beta_s\lambda,
\qquad
\alpha_s^{CAPM}=\psi(1-\beta_s).
$

This identity makes it possible for low-beta assets to offer lower raw expected returns and higher risk-adjusted returns. The tangent to the unconstrained opportunity set passes through the risk-free asset and an efficient risky portfolio with beta below one. Constrained investors seeking more expected return tilt into riskier securities within their risky capital allowance and, in equilibrium, pull the market portfolio away from that tangency portfolio. Appendix A's mean–standard-deviation diagrams show both a partially levered investor and one who must retain cash. Proposition 5 generalizes the direction of the tilt. If two assets differ only in market exposure, the holding in the riskier asset is higher for an investor whose multiplier exceeds the aggregate multiplier and lower for an investor with a below-average multiplier.

The zero-beta payoff that isolates $\psi$ combines two portfolios with positive formation betas $\beta_L<\beta_H$:

$
r^{BAB}_{t+1}
=\frac{r^L_{t+1}-r_f}{\beta_L}
-\frac{r^H_{t+1}-r_f}{\beta_H},
\qquad
E_t r^{BAB}_{t+1}
=\psi\left(\frac{1}{\beta_L}-\frac{1}{\beta_H}\right).
$

Each leg is scaled to a market beta of one before subtracting the short leg. This removes $\lambda$ from the expected payoff. Financing is part of the payoff definition. Borrowing backs the long leg, while the proceeds of the short leg earn the risk-free return in the stylized construction. Risky gross is $1/\beta_L+1/\beta_H$. Risky net is $1/\beta_L-1/\beta_H$. An increase in $\psi$ therefore lowers prevailing prices and produces an immediate loss on the positive-net risky book at fixed positions, even as the required return of newly formed portfolios rises. Appendix A.2 uses the binding investors' aggregate expenditure to establish that an increase in a binding $m_i$ raises the multiplier in the model. This combination of price impact and future expected compensation generates Proposition 3.

## Estimating and trading the factor in the historical experiment

The underlying U.S. sample is CRSP domestic common stock share codes 10 and 11, January 1926–March 2012, with betas estimated to the CRSP value-weighted index. The international sample includes 19 MSCI developed markets outside the U.S., matching common securities to their primary exchange and estimating versus the corresponding local MSCI index. Returns in those tests are measured in U.S. dollars with no currency hedge, and the risk-free benchmark is a U.S. Treasury bill. Canada is present from 1984 in Table 1, most others from 1989. The pooled Table 4 gives January 1984–March 2012 as the available range. See Section 3 and Tables 1–2, pp. 6–10.

For each asset $i$ and local equity or asset-class market $m$, estimate a preformation beta as

$
\widehat{\beta}^{TS}_{i,t}
=\widehat{\rho}_{im,t}\frac{\widehat{\sigma}_{i,t}}{\widehat{\sigma}_{m,t}},
\qquad
\widehat{\beta}_{i,t}=0.6\,\widehat{\beta}^{TS}_{i,t}+0.4.
$

Where daily data exist, estimate the volatilities as one-year rolling standard deviations of one-day log returns, requiring at least 120 nonmissing days. Estimate the correlation over five years, requiring at least 750 nonmissing days, using overlapping sums of three daily log returns. Use only return triples completed by the formation date. The three-day aggregation reduces nonsynchronous-trading effects on correlation, while the daily variance retains the shorter sampling interval. For assets with monthly inputs, use 12- and 60-month windows for volatilities and correlation with at least 12 and 36 observations, respectively. The common pull toward one leaves the rankings unchanged while changing both scaling multipliers. Realized regression loadings are estimated without this shrinkage. The paper also tests an asset-specific Vasicek shrinkage rule, which gives a mean historical estimate weight of 0.61 in the U.S. cross section. See equation 15 and footnote 14, pp. 8–9.

Form portfolios at the start of each calendar month using information through the prior month. For $n$ available names in the designated universe, let $z_{i,t}$ be the rank of the formation beta, low to high, and let $\bar z_t$ be its mean. Weight each half of the cross section by its distance in rank from the center:

$
k_t=\frac{2}{\sum_i|z_{i,t}-\bar z_t|},
\qquad
w^L_{i,t}=k_t(\bar z_t-z_{i,t})_+,
\qquad
w^H_{i,t}=k_t(z_{i,t}-\bar z_t)_+.
$

Here $(x)_+=\max(0,x)$. The distances sum to the same total on both sides of the mean, so each vector sums to one. The method emphasizes the beta extremes relative to the median and uses ranks, not the magnitude of the beta distances, to decide the security weights. Compute the weighted-average betas of the two legs with these same weights. Use their inverses for the scaling in equation 17. For intuition, the U.S. factor holds approximately \$1.40 in the low-risk book against \$0.70 short in the high-risk book, before the offsetting cash positions. Record the return and estimated beta of each leg, the financing position, and total gross each month. The paper does not specify an operational leverage ceiling for a leg with a very small estimated beta.

The alpha sorts in the primary exhibits are different from the BAB construction. The U.S. diagnostic uses unweighted NYSE count cutoffs to assign all eligible stocks to ten equal-weighted portfolios. The BAB factor uses the two rank-weighted portfolios constructed across the eligible universe. The international country-neutral construction assigns low and high beta within each country so a country is present on both sides. Table 4 also reports pooled international decile results. This distinction matters because the headline factor is a single payoff, while diagnostic deciles characterize the security market line.

For other asset classes, the market used to estimate beta depends on the opportunity set:

- For monthly U.S. Treasury returns over 1952–2012, equal-weight the return series across the underlying noncallable, nonflower Treasury opportunity set for the benchmark. The test assets are maturity portfolios. At this horizon the Treasury beta ordering is close to duration ordering.
- For U.S. credit, use Barclay's maturity and rating index returns, measuring their excess return over a one-month Treasury bill and betas against an equal-weighted bond benchmark. In the maturity analysis, neutralize government bond risk in a separate specification by subtracting a trailing estimate of each index's exposure times that month's government bond index excess return. Start with an initial one-year regression and use data available through the previous month. The benchmark becomes the equal-weighted portfolio of hedged index returns. Include Treasury BAB as an additional benchmark in that exercise.
- For equity index, country government bond, FX and commodity contracts, use excess returns over the financing rate or the change embedded in listed derivative returns. The source series are an internal panel with liquid-contract roll dates, compiled from futures, forwards, and swaps as available. Benchmarks are GDP weighted within the first three groups and equal-risk weighted across commodities. Composite factor results rescale each component to 10% annualized volatility using up to three years of prior observations and then equal weight the returns and corresponding market series. The ex post volatility of the combined return depends on correlation.

Run time-series regressions of monthly portfolio excess returns on its relevant market. For equity factors also add size, value, momentum, and, where available, the Pástor–Stambaugh liquidity factor. Use common windows when comparing regression specifications because the liquidity series truncates the long U.S. sample. In evaluating the decomposition, the two stocks books are alone investable risky legs, while BAB itself is the cash-inclusive spread. See Section 3 and Tables 3–8, pp. 8–16.

## What the portfolio sorts show

| Experiment | Mean excess return per month | Illustrative fitted alpha per month | Annualized Sharpe |
| --- | ---: | ---: | ---: |
| U.S. equity BAB, Table 3 | 0.70% | 0.55%, five factors | 0.78 |
| International equity BAB, Table 4 | 0.64% | 0.28%, five factors | 0.95 |
| Treasury BAB, Table 6 | 0.17% | 0.16%, Treasury market | 0.81 |
| Maturity credit BAB, unhedged, Table 7 | 0.30% | 0.11%, credit market | 0.82 |
| Maturity credit BAB, Treasury-hedged, Table 7 | 0.16% | 0.17%, credit market and Treasury BAB | 1.02 |
| All futures, equal risk, Table 8 | 0.26% | 0.25%, market | 0.40 |
| All assets, equal risk, Table 8 | 0.53% | 0.54%, market | 0.76 |

In the U.S. deciles, the first and tenth portfolios have 0.91% and 0.97% average excess returns, 0.67 and 1.85 realized market betas, and 0.70 and 0.28 Sharpe ratios. Their CAPM alphas are 0.52% and 0.10%. The long-short factor's four-factor alpha is 0.55% with $t=5.59$ and its five-factor alpha is 0.55% with $t=4.09$. Its ex ante estimated beta is zero by construction, while the realized simple market beta is 0.06. International equity alpha spreads are smaller after controls than after market adjustment alone, and the individual-country estimates vary. Table 8's individual FX, country-bond and commodity BAB alphas are individually imprecise, unlike the aggregate. The empirical regularity is broad across markets, with materially different magnitudes and confidence by market.

The paper documents a positive term premium alongside positive Treasury BAB returns. Higher duration gives higher average excess return and lower return per unit of risk in these data. Figure 1 plots regressions rather than raw yields: in the Treasury portfolio sort the alpha curve generally falls as beta rises. The Treasury long book favors short bonds, which require large financing capacity to match the exposure of long-duration bonds. Thus the profitability of a properly scaled hedge and the low realized volatility of the financing-sensitive instruments should be evaluated together.

The author appendix tests strategy design explicitly. Tables B2–B5 vary estimation horizons and benchmarks, sort on size first, split samples, and condition on both the level and change of the one-year standard deviation of beta-adjusted residuals. Among the U.S. size-conditioned portfolios the four-factor alpha is 0.60% per month for the smallest decile and 0.26% for the largest. The authors' broad characterization of subperiod persistence deserves the actual table values: the U.S. 1926–1945 subsample has an excess return of 0.26% with $t=1.00$, and 1995–2000 international equity has 0.13% with $t=0.66$. Table B6 compares financing benchmarks, including T-bill, repo, OIS, Fed funds, and LIBOR in the historical sample. The stock results are less sensitive to the rate choice than the low-beta Treasury leg, where a financing-rate change applies to a larger leveraged notional. B7 and Figure B2 test earlier Datastream data with no overlap in factor holding returns. Outcomes vary by country. B8 tests a monthly global market benchmark covering 1973–2009. It produces an all-equity alpha of 0.53% and all-assets alpha of 0.57% under its construction. B9 forms portfolios on size and beta, then value weights within those portfolios. In that specification, equal-weight the two extreme size-adjusted low-beta portfolios for the long side and the two high-beta portfolios for the short side. The U.S. size split uses the NYSE median and international markets use the 80th percentile of local market cap. The beta split uses 30th and 70th percentiles. U.S. sorts are independent and international beta cuts are conditional on size. Weight country factors by lagged market capitalization for the composite. Sources for these results are the author PDF, pp. 61–76.

## Funding conditions, beta compression, and actual holdings

The funding test uses the three-month Eurodollar LIBOR rate minus the three-month Treasury bill rate as its TED spread. Regress BAB on the prior month-end TED level and its change during the return month for December 1984–March 2012. Add lagged BAB, the reciprocal beta spread implied by Proposition 2, one-year trailing CPI inflation lagged one month, current market return, and the return of a short at-the-money S&P 500 straddle portfolio in the controlled version. For the international equities and all assets panels include asset fixed effects and cluster standard errors by date. For U.S. equities Table 9 column 1 gives −0.025 on lagged TED with $t=-5.24$ and −0.019 on the change with $t=-2.58$. The lagged level has the opposite sign to the model prediction if it directly measures current constraint tightness. The authors suggest that a high level could instead predict further margin tightening, which matters for interpretation but is not independently identified by the regressions. The contemporaneous association has the predicted sign, and the direct premium test on reciprocal beta spread yields positive and imprecise coefficients. See pp. 15–17.

Proposition 4 separates the dispersion of asset betas from the beta of the hedge. In the proof, payoffs and the common pricing multiplier are independent under the stated i.i.d. assumptions. The covariance of a security with the market relative to market variance can be expressed as $(d+c_i)/(d+v)$, where $d$ is the conditional variance of the common discount-rate component, $c_i$ the scaled covariance of its dividend with the market dividend, and $v$ the scaled market dividend variance. As $d$ increases this ratio approaches one. If new information changes the two true leg betas while the original BAB position is outstanding, the new conditional beta is

$
\beta^{BAB}_{new}=\frac{\beta^L_{new}}{\widehat\beta^L_{form}}
-\frac{\beta^H_{new}}{\widehat\beta^H_{form}}.
$

Compression makes the first ratio larger and the second smaller relative to their formation values. The factor becomes more exposed to the market when investors may be unable to resize it cheaply. This model result is distinct from deliberately shrinking beta estimates toward one during factor construction.

For Table 10, calculate the standard deviation of daily TED changes in the prior calendar month, then define three regimes by full-sample tertiles. Compare stock cross-sectional beta dispersion on standard deviation, mean absolute deviation, and the interquintile range. In the U.S. the cross-sectional standard deviation falls from 0.34 in the low-risk regime to 0.29 in the high-risk regime, with a difference $t=-2.71$. In the conditional CAPM the realized U.S. BAB market beta rises from −0.46 to −0.01, and the high-minus-low loading difference of +0.45 has $t=3.01$. The three- and four-factor versions also show compression-related changes in conditional market exposure, and the conditional alpha is economically material. Full-sample credit regime breakpoints suit a historical comparison and would require real-time substitutes in a forecasting strategy. Appendix B's Figure B3 fixes full-sample stock betas, shuffles entire idiosyncratic-return histories across securities, reestimates rolling betas using monthly observations, and repeats 10,000 times with the same calendar TED history. This null preserves common time patterns in residual volatility while allowing finite-sample beta estimation errors. The observed high-minus-low dispersion statistic in the monthly implementation is −0.079, below the displayed bootstrap distribution. The result depends on the assumed exchangeability of residual histories and on the static-beta null. See p. 18 and author PDF pp. 64–65, 77.

Table 11 uses investor types as proxies for borrowing capacity. It computes holding-weighted formation betas and, where feasible, realized betas of returns on holdings portfolios between reports. For value-weighted mutual fund holdings the two estimates are both 1.08. For the value-weighted retail portfolios they are 1.25 and 1.09. Identified leveraged or management buyout targets have a value-weighted preannouncement beta of 0.83. Berkshire Hathaway's stock holdings have ex ante and realized value-weighted betas of 0.91 and 0.77. These estimates are about beta of holdings, with the private-equity estimates before the buyout financing decision enters the security return. Estimating beta in this way reduces contamination from event returns. The holdings comparisons do not observe each group's marginal borrowing capacity and can reflect selection by mandate, industry, client base and liquidity. See pp. 19–20.

## Calibration and replication boundaries

Appendix C normalizes total wealth to 100, gives each of two risky assets unit supply and expected payoffs of 50, selects a risk-free rate of 3.6%, and sets the payoff covariance matrix to diagonal values 40 and 205 with off-diagonal 84. There are two agent types with absolute risk aversion equal to their specified relative risk aversion divided by their wealth share in wealth units. Replicate each table column by solving for $P$, $\psi_1$, and $\psi_2$ subject to market clearing and the funding inequalities, trying the combinations of active constraints. An active multiplier must be nonnegative and its constraint must bind, while an inactive constraint must be satisfied at zero multiplier. Transform the payoff covariance with the solved prices to compute the return covariance, then price the two risky securities relative to the market and form the scaled hedge. The CAPM reference has zero BAB mean. A 50:50 mixture with both types unable to lever and relative risk aversions of 1 and 10 gives roughly 4% annual BAB premium and 0.47 Sharpe. With identical relative risk aversion and one constrained type having a 1.2 margin parameter, the reported Sharpe is 0.01. When 80% of wealth belongs to the more risk-tolerant type with the high margin requirement, the premium is about 7% per year and the Sharpe is 0.78. These parameters illustrate a route to a sizable premium and do not estimate the size or preferences of constrained investor groups. See the author PDF, pp. C1–C3.

A practical reconstruction can start with the U.S. stocks and Table 3. Verify the ex ante beta and cash identities at formation, match the difference between cap-weighted and rank-weighted robustness designs by holding the same point-in-time CRSP panel fixed, and retain realized market beta as a distinct output. In months when low-leg beta is near zero, preserve the originally requested positive-beta strategy definition and record the effect of an explicit ceiling in a sensitivity variant. Long-run compounding, transaction costs, stock-borrow fees, and funding limits all require portfolio-level data beyond the reported gross returns. The proprietary futures construction and several investor-holdings datasets require their historical source series, rolling calendars and mappings for exact replication. The estimates illustrate how funding frictions could generate the return pattern. The spread regressions, funding proxy, and investor comparisons leave room for other channels and do not recover exogenous variation in funding costs.
