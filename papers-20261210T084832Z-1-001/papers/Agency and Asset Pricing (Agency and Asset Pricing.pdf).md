# Agency and Asset Pricing

Michael J. Brennan and Feifei Li, manuscript dated March 11, 2008, SSRN abstract 1104546. [Source PDF](<../../Finance/Agency and Asset Pricing.pdf>). References below use the PDF's numbered pages, which coincide with PDF page positions. This is the 2008 empirical study, distinct from Brennan's 1993 working paper bearing the same title.

## Why this matters

A manager judged against an equity index faces a different optimization problem from an investor concerned with total wealth. Holding securities that covary with the benchmark reduces the manager's relative-performance risk. When sufficiently much capital is managed this way, that demand can raise those securities' prices and reduce their expected returns. A priced covariance need not represent an undesirable consumption risk: it can represent something delegated managers want to own.

The paper's main addition is empirical evidence for this mechanism, especially its dependence on firm size and historical period. It extends an existing agency-pricing framework, rather than discovering relative-performance preferences or providing a complete theory of optimal contracting. Its central result is a negative cross-sectional price for exposure to the part of the S&P 500 return unexplained by the broader CRSP value-weighted market. The result is strongest for large stocks and the later half of the sample, consistent with the growth of institutional ownership. Equal-weighted portfolios of the unrestricted universe provide little supporting evidence.

For replication, the key distinction is between a historical cross-sectional pricing test and an implementable forecast. The study uses full-sample factor residualization and portfolio beta estimation. Its large annualized return illustration is a coefficient-times-exposure calculation, not a reported net return from an independently validated trading strategy.

## Preferences and the manager's portfolio problem

Section 3 assumes a competitive, single-period market with normally distributed risky-asset returns having mean vector $\mu$ and positive-definite covariance matrix $\Omega$. Let $\mathbf 1$ be the vector of ones. Individuals have exponential utility over their own investment outcomes. Agents have exponential utility over return relative to an exogenously specified benchmark. Capital allocation to managers and benchmark choice are taken as given; the paper does not solve the principal's contracting problem.

Agent $i$ manages wealth $W_i$, has relative-return risk aversion $a_i>0$, and benchmark weights $x_{0i}$ satisfying $\mathbf1'x_{0i}=1$. The agent must invest the entire portfolio in equities, so $\mathbf1'x_i=1$. There is no long-only restriction in the mathematical problem. Linear compensation in relative return, combined with normality and exponential preferences, gives the mean–variance objective

$
\max_{x:\mathbf1'x=1}\ (x-x_{0i})'\mu-\frac{a_i}{2}(x-x_{0i})'\Omega(x-x_{0i}).
$

Introducing the budget multiplier and differentiating gives

$
x_i=x_{0i}+\frac{1}{a_i}\Omega^{-1}(\mu-\mu_v\mathbf1),\qquad
\mu_v=\frac{\mathbf1'\Omega^{-1}\mu}{\mathbf1'\Omega^{-1}\mathbf1}.
$

Here $\mu_v$ is the expected return of the global minimum-variance risky portfolio. The active overlay is a zero-net-investment position and, at given expected returns and covariance, does not depend on the benchmark's composition. The benchmark still changes the manager's total holdings one for one. This is the demand channel through which agency concerns enter equilibrium.

Individual $j$, with risk-aversion coefficient $b_j>0$, may also hold the risk-free asset at return $R_F$. The internally consistent individual problem and solution are

$
\max_x\ x'(\mu-R_F\mathbf1)-\frac{b_j}{2}x'\Omega x,
\qquad x_j=\frac{1}{b_j}\Omega^{-1}(\mu-R_F\mathbf1).
$

The PDF prints $\Omega^{-1}$ inside the quadratic penalty in equation (3), but its equation (4) and stated covariance interpretation require $\Omega$ there. The corrected objective above is an algebraic correction, not a different assumed investor preference. An implementation should not optimize the misprinted objective and expect to obtain the paper's subsequent equilibrium.

The normal/exponential assumptions make mean and variance sufficient. The framework excludes nonlinear incentive fees, endogenous flows, changing opportunity sets, heterogeneous beliefs, short-sale constraints, and explicitly modeled transaction costs. Those omissions matter when moving from a static mechanism to actual institutional demand.

## Market clearing and the negative benchmark price

Let $W_j^*$ be individual wealth, $W_m$ the total equity-market value, and $x_m$ market-capitalization weights. Define total wealth-weighted risk tolerance, benchmark capital, and the aggregate benchmark as

$
T=\sum_i W_i/a_i+\sum_j W_j^*/b_j,\qquad
W_A=\sum_iW_i,\qquad
x_0=\frac{\sum_iW_ix_{0i}}{W_A}.
$

The paper calls $T$ by the symbol $W^*$. Define $\theta_1=W_m/T$, $\theta_2=W_A/T$, and

$
R_F^*=\frac{\mu_v\sum_iW_i/a_i+R_F\sum_jW_j^*/b_j}{T}.
$

Substituting demands into $\sum_iW_ix_i+\sum_jW_j^*x_j=W_mx_m$ gives its principal equilibrium condition, equation (5):

$
\mu=R_F^*\mathbf1+\theta_1\Omega x_m-\theta_2\Omega x_0.
$

For stock $k$, expected return therefore increases with covariance with the market, holding benchmark covariance fixed, and decreases with covariance with the aggregate benchmark, holding market covariance fixed. The benchmark coefficient is negative because $W_A/T>0$. The intercept is generally not the risk-free rate: managers cannot freely substitute a risk-free position for their fully invested equity mandate.

To isolate the additional exposure, regress benchmark return on market return with an intercept:

$
R_{0t}=\alpha_0+\beta_{0m}R_{mt}+e_t.
$

Since $e$ is orthogonal to $R_m$, define $\beta_{km}=\operatorname{Cov}(R_k,R_m)/\sigma_m^2$ and $\beta_{ke}=\operatorname{Cov}(R_k,e)/\sigma_e^2$. Then

$
\mu_k=R_F^*+\lambda_m\beta_{km}-\lambda_e\beta_{ke},
\qquad\lambda_m=(\theta_1-\theta_2\beta_{0m})\sigma_m^2,
\quad\lambda_e=\theta_2\sigma_e^2\geq0.
$

This is equation (13) with transparent normalization. A positive benchmark-residual loading earns a lower return, conditional on market beta. In the empirical regressions the coefficient on that loading is entered directly with a plus sign; its predicted sign is therefore negative. Confusing that estimated coefficient with the nonnegative theoretical $\lambda_e$ reverses the interpretation.

If benchmark and market coincide, the residual disappears. The market-beta coefficient becomes $(W_m-W_A)\sigma_m^2/T$, positive if individuals have a net positive equity position. Equation (14) prints $\theta_1-\theta_2$ without the market-variance factor, despite the preceding beta normalization. That expression is the covariance-price normalization; a beta-price implementation needs the variance factor. For a distinct benchmark, positivity of the market-beta price requires the corresponding condition on $\theta_1-\theta_2\beta_{0m}$; it does not follow from $\theta_1>0$ alone.

With several benchmarks, a market term plus benchmark-residual covariance terms gives a multifactor representation. Long–short style factors such as SMB and HML need not have an unambiguously negative price, because each combines positive and negative positions in underlying benchmarks. This is a possible agency interpretation of style pricing, not evidence that familiar factors exclusively arise from contracting.

There is another implementational typo on page 12. Substituting equilibrium means into the agent demand requires

$
x_i=x_{0i}+\frac{R_F^*-\mu_v}{a_i}\Omega^{-1}\mathbf1
       +\frac{\theta_1}{a_i}x_m-\frac{\theta_2}{a_i}x_0.
$

Equations (16)–(17) omit $-\mu_v$ in the minimum-variance component. Retaining it is necessary for consistency with equation (2) and full investment. These corrections leave the central equilibrium covariance prediction intact; they do prevent blindly translating every displayed source formula into code.

## Data and construction of the test assets

Section 4 identifies monthly returns and market values from CRSP, beginning December 1925 and ending December 2006. The reported pricing sample is January 1931–December 2006. CRSP's value-weighted index proxies for the market; Global Financial Database supplies S&P 500 returns; Kenneth French's website supplies the one-month Treasury-bill return, SMB, HML, and NYSE size breakpoints. The historical S&P series predates the modern 500-stock index; the paper notes earlier index constructions rather than assuming today's composition existed in 1931.

The base procedure is sufficiently specific to reconstruct its broad design:

1. Regress S&P returns on CRSP value-weighted returns over the whole sample with an intercept, and retain monthly residuals $e_t$.
2. At each year beginning, 1931 through 2006, select securities with at least 24 monthly observations in the previous 60 months. Regress each eligible security's monthly return on market return and $e_t$ with an intercept.
3. Form market-beta quintiles, then independently within each market-beta group form five benchmark-residual-beta groups. This is a sequential $5\times5$ sort, not two unconditional sorts intersected afterward.
4. For the next twelve months calculate both initially equal-weighted and initially capitalization-weighted returns for each of the 25 portfolios. Initial capitalizations are from the preceding year-end. There is no within-year rebalancing, so initially equal weights subsequently drift.
5. Link the annual holding periods into portfolio return histories. Regress those histories on market and residual returns to obtain the portfolio exposures used in the cross-sectional pricing tests.

The paper calls its underlying data all stocks on CRSP, but does not supply a complete security/share-code filter, exchange-specific eligibility rules, treatment of delisting returns, or rules for securities disappearing during a holding year. It also does not state sorting tie conventions or the treatment of incomplete months. These choices should be documented in a replication instead of silently being described as author-specified.

Portfolio size is an equal- or value-weighted mean of constituent log market capitalizations, matching the return-weighting variant. This differs from the log of aggregate portfolio capitalization. The covariance exposure and size are strongly related: page 13 reports benchmark-beta/size correlations of 0.83 for EW and 0.90 for VW portfolios. This motivates explicit size controls and stratification rather than treating the negative benchmark price as automatically distinct from size.

Table 1 reports full-period monthly volatility of 5.38% for CRSP, 5.51% for S&P, and 0.83% for the residual, with index correlation about 0.99 and S&P market beta 1.01. Small residual variance does not mean negligible relative-performance risk: residual monthly extremes are approximately +4.39% and −5.09%. The subperiod rows do not mechanically nest those full-period extrema, suggesting separately estimated residuals or an unresolved reporting inconsistency. A replication should distinguish a single full-period residual definition from subperiod refits.

## Cross-sectional estimation and inference

For each month, estimate across the 25 portfolios

$
R_{pt}=c_t+\gamma_{mt}\widehat\beta_{pm}
                 +\gamma_{et}\widehat\beta_{pe}
                 +\gamma_{st}\operatorname{Size}_{pt}+u_{pt},
$

with and without the size term. Average monthly coefficients over the chosen period. The paper uses Fama–MacBeth inference with Newey–West adjustment to the coefficient time series. It does not report the HAC lag length or kernel/bandwidth implementation beyond naming Newey–West, so an exact numerical standard-error replication needs an additional convention and sensitivity analysis.

The portfolio exposures in this second pass are final time-series estimates, not the annual security-level betas used for sorting. The distinction is important: annual estimates produce ex ante portfolio memberships, while final portfolio betas characterize the resulting return histories. The text does not completely specify whether every reported subperiod re-estimates all final betas within that subperiod. That choice should be tested and disclosed.

The comparison periods are 1931–1968 and 1969–2006, with quarters 1931–1949, 1950–1968, 1969–1987, and 1988–2006. These are historical sample splits, not train/validation/test partitions. The full-sample residualization itself uses future observations relative to early formation dates. A real-time strategy adaptation would require rolling or expanding residual estimation and independent evaluation; it would no longer exactly reproduce the published test.

Table 4 instead estimates a GLS cross-sectional regression of mean returns on exposures. Its standard errors include the Shanken correction, and it reports likelihood-ratio and Lagrange-multiplier specification tests. The article does not provide enough computational detail to reproduce the exact GLS covariance estimator and finite-sample versions of those tests solely from its prose. The distinction between a negative coefficient and a globally adequate pricing model must remain explicit.

## Main results: weighting, size, and historical concentration

The table below uses Table 3's specifications without the additional size regressor. Prices are percentage points of monthly return per unit exposure; parenthesized values are the table's reported absolute t-ratios. They are not annualized premia.

| Period | EW benchmark price | VW benchmark price | VW market price |
|---|---:|---:|---:|
| 1931–2006 | −0.03 (0.61) | −0.17 (3.88) | 0.62 (2.64) |
| 1931–1968 | −0.07 (1.23) | −0.06 (1.38) | 1.09 (2.87) |
| 1969–2006 | 0.00 (0.05) | −0.28 (3.84) | 0.15 (0.59) |
| 1969–1987 | 0.05 (0.47) | −0.22 (1.99) | −0.36 (1.81) |
| 1988–2006 | −0.04 (0.36) | −0.35 (3.58) | 0.67 (1.44) |

Adding size leaves VW benchmark prices essentially unchanged over the full period and the second half: −0.17 and −0.28, with absolute t-ratios 3.58 and 3.45. Thus the unrestricted EW result is weak, whereas the value-weighted result is economically larger, negative, and concentrated in later observations. Figure 2's cumulative monthly coefficient paths corroborate that contrast. These cumulative sums are estimated pricing coefficients, not cumulative portfolio wealth.

The authors illustrate economic magnitude with a late-period price of roughly −0.28 percentage points and an exposure gap of $1.12-(-2.71)=3.83$. Their product is about −1.07 percentage points monthly, or approximately −12.9 percentage points under multiplication by twelve. This is a conditional linear-model contrast across exposures, not a compounded annual return, a risk-neutral spread, or a demonstrated low-cost hedge. The article's prose ranges for portfolio characteristics also differ from some individual Table 2 entries; exact reconstruction should use the actual portfolio calculations and table cells rather than assume every stated range is an extrema calculation.

The GLS evidence is more favorable for VW than EW assets in the later period. For 1969–2006, Table 4 gives a VW benchmark price of −0.21, absolute t 4.73, LRT p=0.99 and LMT p=0.87. The EW counterpart is −0.04, absolute t 0.79, with LMT p reported as 0.00 despite LRT p=0.60. Failure to reject for VW is not proof of the mechanism. The substantial disagreement between specification tests warrants reporting both. Page 16's final sentence says the model is generally rejected using VW portfolios immediately after describing favorable VW results; the surrounding discussion and table indicate the intended contrast is with EW portfolios.

## Size stratification and the extended factor specification

The next experiment partitions stocks annually using preceding-year NYSE capitalization breakpoints: small below the 30th percentile, medium between the 30th and 70th, and large above the 70th. It repeats the sequential beta sort inside each size group, producing 25 portfolios per group and 75 overall. Table 5 reports VW results; a footnote says EW results are similar but slightly less significant without displaying them.

For large stocks, benchmark prices without size controls are −0.14 over 1931–2006 (absolute t=2.89) and −0.24 over 1969–2006 (3.50). With size controls they are −0.15 (2.69) and −0.28 (3.06). In contrast, the no-size-control later-period coefficients for medium and small stocks are −0.05 (0.61) and +0.02 (0.16). These results support the paper's central size qualification. The last-quarter large-stock coefficient is −0.22 with absolute t=1.92 without size controls, and −0.28 with 1.85 with controls. This does not support the prose's claim of 1% significance for that particular table; the numerical evidence should take precedence.

For the joint 75-portfolio test, define normalized size as capitalization minus the NYSE median, divided by that median. This is not the log-size variable. The paper forms portfolio size measures and interacts normalized size with intercept and beta terms. For EW portfolios the benchmark interaction coefficient is −0.04 in 1969–2006, absolute t=4.31; for VW it is −0.01, absolute t=2.72 (Table 6). Monthly end-of-month size is mentioned for interactions. This is contemporaneous conditioning and should not be represented as an already lagged investable signal.

Section 6 adds SMB and HML to the security and portfolio time-series regressions, while retaining the benchmark-residual exposure. Sorts are based on the resulting market and benchmark betas. Table 7's caption describes the residual as S&P regressed on market, SMB, and HML, whereas the main text explicitly describes residualizing on the market alone. The discrepancy affects the factor definition and should be resolved by running both specifications. When SMB and HML are included jointly, the partial coefficient on the S&P innovation can be equivalent under residualization, but that does not guarantee identical market-beta sorts or every reported intermediate quantity.

Table 8's VW benchmark price without size controls is −0.15 (absolute t=3.67) for the full period, −0.19 (3.26) for 1969–2006, and −0.23 (2.90) for 1988–2006. Adding size reduces the full-period coefficient to −0.09 (1.95) and the later-half value to −0.14 (2.03). The prose says full-period significance holds with and without size, but the adjusted value is borderline by a conventional two-sided 5% threshold. EW results again do not support a generally negative benchmark price.

Within large stocks, Table 9's extended-model prices are −0.18 (3.02) for the full sample, −0.29 (3.12) for the later half, and −0.39 (2.71) for the final quarter. With size controls these become −0.18 (2.72), −0.32 (3.01), and −0.46 (2.53). Medium- and small-stock evidence is generally weak. In the 75-portfolio extended specification, Table 10 gives the size-by-benchmark interaction as −0.02 (2.91) overall and −0.04 (3.09) in the later half. The final-quarter interaction is −0.03 (1.93), again marginal rather than decisive.

## Interpretation and replication limits

The evidence aligns with benchmark demand: institutional portfolios favor larger securities, and negative prices for benchmark-residual exposure emerge where and when institutional influence should be stronger. Figure 1's ownership trends and Figure 3's large-stock coefficient path provide historical context. They do not identify causality. The study does not link stock-level return effects to observed manager contracts, exogenous benchmark changes, or an instrument for delegated capital. Size, index membership, liquidity, changing index construction, and correlated omitted characteristics remain possible contributors.

The aggregate benchmark is proxied by one index, not measured from actual manager allocations. Institutional share statistics motivate the test; they are not inputs that identify $a_i$, $b_j$, or $\theta_2$. Consequently the model is not structurally calibrated from its reported cross-sectional prices. Nor does it estimate a unique fundamental value distortion or welfare cost.

A faithful first replication should reproduce the annual sequential sorts, the two weighting schemes, historical splits, size strata, monthly coefficient averages, GLS comparison, and the extended-factor alternatives. It should explicitly record data vintage, total-return and delisting conventions, security filters, annual weight drift, breakpoint and tie handling, residualization sample, final-beta estimation sample, and HAC lags. These items include both reported design choices and unresolved inputs; they are not all supplied by the source.

A separate research extension could impose information available at formation, update benchmark residuals recursively, use historical index definitions, test genuine held-out periods, and measure turnover, financing, and shorting costs. Such an extension would test practical predictability beyond this article. The paper's durable contribution is a specific equilibrium mechanism and a sharply qualified empirical pattern: benchmark covariance can be rewarded negatively, especially among large stocks in the institutional era. Its tables support that narrower conclusion more securely than an unconditional claim that benchmark tracking generates a universally exploitable return spread.
