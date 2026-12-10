# Path-dependence of Leveraged ETF returns

Marco Avellaneda and Stanley Zhang, May 19, 2009, Courant Institute and Finance Concepts. Source: [ETF_AvellanedaZhang_2009.pdf](../../Finance/ETF_AvellanedaZhang_2009.pdf). All 25 pages, nine tables, figures, and the three-part appendix were inspected. This note describes the supplied manuscript, not a later revision. Its main equations are exact for a continuous Itô model and approximate for actual daily-reset products.

## Why this matters

A fund delivering twice an index's daily return does not promise twice its quarterly return. Daily resetting changes exposure after every price move, so two paths with the same terminal index level can produce different fund values. Realized variance, financing, expenses, and short-borrow costs help explain the difference. Comparing only horizon-end returns loses that information.

The paper contributes an explicit path identity with financing and expense terms, an empirical comparison across 56 leveraged ETFs, and a dynamic strategy for using a leveraged ETF to target the return of its underlying. It also explains why both leveraged long and inverse funds can lose relative to a static leveraged comparator when the underlying ends near its starting level after a volatile path.

The result is an accounting and replication relationship under stated assumptions. It is not evidence of an arbitrage from automatically shorting leveraged funds, nor a forecast that they always underperform. Large sufficiently directional moves can reverse a simple buy-and-hold comparison. Implementation costs, borrow availability, dividends, and jumps matter when converting the identity into trading positions.

## Daily reset and the exact discrete product

Write $S_i$ for the underlying ETF price and $L_i$ for the leveraged fund price. The target daily leverage is $\beta$, with the study focusing on $\beta=2,-2,3,-3$. Let $R_i=S_i/S_{i-1}-1$, $\Delta t=1/252$ year, reference financing rate $r$, annual expense rate $f$, and annual stock-borrow spread $\lambda_i$. Set $\lambda_i=0$ for long funds.

Using the main text's sign convention, the daily fund-return model is

$
R_i^L=\beta R_i+[(1-\beta)r-f+\beta\lambda_i]\Delta t.
$

For $\beta>1$, the financing term is negative when $r>0$, reflecting borrowing to maintain extra exposure. For $\beta<0$, a positive borrow spread also lowers returns because $\beta\lambda_i<0$. The spread is defined relative to the reference rate and the rebate on short-sale proceeds. It is not an additional positive yield earned by the investor.

The exact discrete value *within this daily-return model* is $L_N/L_0=\prod_{i=1}^N(1+R_i^L)$. Compute this product directly whenever the daily inputs are available. It avoids a Taylor approximation and is a useful benchmark for examining whether remaining discrepancies come from compounding approximation, fees, or product tracking.

Every factor must remain positive for the log calculations below. A sufficiently adverse daily move can violate that requirement in a linear daily-leverage model. The smooth positive continuous-time model does not describe a daily fund's bankruptcy, termination, intraday deleveraging, or reset changes near an extreme loss.

Appendix 7.1 defines an auxiliary daily cost with a borrow sign that conflicts with Eqs. (1)–(2). The corrected cost to subtract is $(\beta-1)r+f-\beta\lambda_i$. Increasing borrow expense must not improve an inverse fund's modeled return. This elementary sign check should accompany any implementation based on the appendix.

## Continuous-time identity and its derivation

Assume a strictly positive continuous underlying with

$
\frac{dS_t}{S_t}=\mu_tdt+\sigma_tdW_t,
$

where coefficients are adapted and sufficiently integrable. The drift and volatility may be stochastic. The leverage-maintaining fund satisfies

$
\frac{dL_t}{L_t}=\beta\frac{dS_t}{S_t}+[(1-\beta)r-f+\beta\lambda_t]dt.
$

Define integrated variance $V_t=\int_0^t\sigma_s^2ds$ and integrated borrow spread $H_t=\int_0^t\lambda_sds$. Itô's formula gives

$
d\log L_t-\beta d\log S_t=\left[(1-\beta)r-f+\beta\lambda_t-\frac{\beta^2-\beta}{2}\sigma_t^2\right]dt.
$

Integrating yields the main result, Eq. (10):

$
\frac{L_t}{L_0}=\left(\frac{S_t}{S_0}\right)^\beta\exp\left\{\frac{\beta-\beta^2}{2}V_t+\beta H_t+[(1-\beta)r-f]t\right\}.
$

The underlying drift cancels because the same price increment enters both log-return equations. No independence between successive returns and no deterministic-volatility assumption is required for this continuous-path identity. A stochastic funding or fee rate would enter through an integral rather than a constant multiplied by time.

Appendix Eqs. (27)–(28) print financing/expense signs inconsistent with the main SDE and the resulting identity. The corrected log drift is the one displayed above. In particular, positive expenses lower fund value. Copying the appendix's plus-expense term would reverse that mechanism.

For leverage outside the interval $[0,1]$, the integrated-variance coefficient is negative. It equals −1 for $\beta=2$, −3 for $\beta=-2$, −3 for $\beta=3$, and −6 for $\beta=-3$. Inverse products therefore have stronger variance dependence than corresponding positive-leverage products of equal absolute magnitude. The statement is about log value holding the terminal underlying ratio and the other integrated terms fixed. It is not an unconditional forecast of expected simple returns.

The same formula would have a positive coefficient for fractional leverage $0<\beta<1$. Thus “negative variance exposure” should be stated for the leveraged and inverse products studied, not for every possible constant leverage. Nor is a daily-reset leveraged product mathematically identical to a static leveraged investment merely because both begin with the same exposure.

## Approximation at a daily frequency

Expanding $\log(1+x)$ to second order gives the discrete analogue

$
\log(L_N/L_0)\approx\beta\log(S_N/S_0)+\frac{\beta-\beta^2}{2}V_N+\beta H_N+[(1-\beta)r-f]N\Delta t.
$

The source defines $V_N=\sum_i(R_i-\bar R)^2$ and $H_N=\sum_i\lambda_i\Delta t$. These are integrated quantities, not annualized volatility and not variance averaged over the horizon. The centered realized-variance sum differs from $\sum_iR_i^2$ by $N\bar R^2$. That difference vanishes under the appropriate fine-mesh scaling, but it is not exactly zero for a fixed daily sample.

The appendix assumes daily returns of the form $\xi_i\sqrt{\Delta t}+\mu\Delta t$, with stationary shocks and finite absolute third moments. Its neglected terms involve sums of $|R_i|^3$, $|R_i|\Delta t$, and $(\Delta t)^2$. Under suitable averaging conditions they are of order horizon times $\sqrt{\Delta t}$. Stationarity alone is not enough to replace every sample average by its expectation; an ergodic or comparable law-of-large-numbers condition is needed for that part of the explanation.

The order argument is an asymptotic approximation, not a numerical bound guaranteeing negligible errors during a crisis. Large daily moves and high leverage enlarge the higher-order terms. A finite jump also contributes a log-compounding term $\log(1+\beta x)-\beta\log(1+x)$ that is not generally captured exactly by a continuous quadratic-variation correction alone. The continuous Itô theorem should therefore not be relabeled an exact theorem for arbitrary daily observations or jump paths.

The useful diagnostic is to calculate both the exact daily product and the variance approximation. If their difference is already material, attributing all observed fund deviations to financing or borrow costs would be premature. Conversely, close agreement of those two calculations isolates the additional product-tracking and data-convention questions.

## Static buy-and-hold comparisons and break-even boundaries

Ignore rates, fees, and borrow spreads temporarily. Let $X=S_t/S_0$ and compare a one-unit fund investment with a static position of $\beta$ units of underlying notional plus cash $1-\beta$. Their terminal-value difference is

$
E(X,V)=X^\beta e^{-(\beta^2-\beta)V/2}-\beta X-(1-\beta).
$

For $\beta=2$, this becomes $e^{-V}X^2-2X+1$. At $X=1$, it is negative for positive variance. For large enough moves in either direction, convexity can produce a positive difference. The zeroes are

$
X_\pm=e^V\left(1\pm\sqrt{1-e^{-V}}\right).
$

For $\beta=-2$, the difference is $e^{-3V}X^{-2}+2X-3$, and positive break-even ratios solve $2X^3-3X^2+e^{-3V}=0$. Larger realized variance moves the relevant boundaries farther from the starting ratio.

These comparisons are terminal values of specified portfolios; the static leveraged comparator can itself have negative equity on adverse paths. A scatterplot of twice an underlying simple return is not a stand-alone fund with a guaranteed nonnegative value. The comparison also omits financing, margin calls, and securities-lending frictions by construction. Restore those before interpreting the difference as an attainable profit.

The convexity resemblance to options does not imply that the fund contains a free option. The payoff depends on integrated realized variance as well as terminal price, so it is not a fixed European power payoff on the underlying alone. Holding a terminal price fixed while varying variance changes the result; treating all convexity as pure option gamma would omit the associated path dependence.

## Empirical sample, inputs, and tracking statistic

The empirical section uses 44 ProShares products: 22 double-long and 22 double-short funds paired with underlying ETFs. Its stated window is January 2, 2008–March 20, 2009, 308 business days. The pairs cover broad US indexes, size/style indexes, sectors, real estate, and utilities. Table 1 provides all tickers. A second sample adds six triple-long and six triple-short Direxion products beginning in November 2008, with a much shorter history. Table 2 identifies their ETFs or index proxies, including Russell financial-services and energy indexes.

The abstract describes quarterly comparisons, and the introductory charts use overlapping 60-business-day returns. Some figure captions mistakenly give an end date in March 2008 while discussing later crisis observations. The empirical section's 2009 end date is the coherent overall window, but exact rolling start/end conventions must be recovered from data or code to reproduce every chart. The file does not supply the daily dataset or program used to generate the tables.

Funding uses the three-month LIBOR series from the Federal Reserve H.15 release. Expense ratios come from ProShares prospectuses. Borrow spreads are set to zero in the actual comparison, even for short funds. Therefore discrepancies attributed to hard-to-borrow conditions are economic interpretations of residuals, not estimates using observed borrow fees.

Volatility is estimated from the five daily underlying returns preceding each date. The displayed estimator is the mean squared return over those five observations minus their squared mean, using divisor five rather than four. To insert it into a time integral expressed in years, annualize the daily variance by $1/\Delta t$ or, equivalently, accumulate daily variances without multiplying by another annual fraction. The article does not spell out that normalization cleanly. Under iid constant volatility, the divisor-five centered estimator also has a finite-window downward bias relative to the population daily variance. Matching that convention matters in a replication.

The index in the mean term of Eq. (12) is inconsistent with the surrounding local time notation. Interpret a rolling estimate using the same preceding five days for both terms, then report that repair. The text also occasionally calls $f$ an underlying ETF expense while elsewhere defining the leveraged fund fee; the stated prospectus source points to LETF expenses. Price versus NAV, split adjustments, dividend reinvestment, and the distinction between price-return and total-return series are not fully specified. Those omissions are material for fund-pair tracking.

Tracking error is actual normalized fund value minus modeled normalized value, $L_t/L_0-\widehat L_t/L_0$. It is a value-ratio difference, not the standard deviation of daily active returns. Tables report its mean and standard deviation as percentages. Observations from overlapping horizons are dependent; the paper gives descriptive errors, not dependence-adjusted tests of zero mean or confidence intervals for model accuracy.

## Reported empirical results

For double-long products, Table 3 includes QLD versus QQQQ mean error 0.04% with standard deviation 0.47%, SSO versus SPY −0.06% with 0.40%, and UYG versus IYF −0.22% with 0.74%. Not every fund is within one percentage point: UVT has mean 2.15% and standard deviation 1.29%; URE has 1.64% and 1.86%; DIG has −0.73% and 1.71%. The broad statement of generally small errors should retain these exceptions.

Short products are less tightly matched. Table 4 reports SDS mean −1.40%, standard deviation 2.66%; DXD −2.01%, 3.24%; and SKF +3.30%, 3.03%. Positive observed-minus-modeled error for SKF cannot be explained solely by introducing a positive borrow cost into the modeled price: that cost would lower the model prediction further. Omitted lending frictions may matter, but their sign and interaction with other tracking effects cannot be inferred from an unsigned attribution narrative alone.

Among triple-long funds, Table 5 gives FAS mean error 3.67% with standard deviation 2.08% and ERX 2.57% with 0.70%. Among triple-short funds, Table 6 gives FAZ −1.63% with 4.04% and ERY −1.41% with 1.01%. Financial-sector deviations are prominent, consistent with the exceptional market conditions, but the study does not isolate a causal contribution from regulation, borrow fees, volatility estimation, or differences in underlying implementation.

The evidence supports the identity as a useful explanation of major compounding behavior during this sample. It does not establish exact tracking, stable parameters across future market structures, or the tradability of a residual strategy. There is no held-out parameter-selection period or cost-adjusted arbitrage portfolio test.

## Dynamic replication using a leveraged fund

The desired payoff is $m(S_T/S_0-1)$ at a fixed horizon $T$, where $m$ is target notional. Rearranging the path identity gives

$
S_T/S_0=(L_T/L_0)^{1/\beta}e^{A(0,T)},\qquad
A(t,T)=\frac1\beta\int_t^T\left[\frac{\beta^2-\beta}{2}\sigma_s^2-\beta\lambda_s+(\beta-1)r+f\right]ds.
$

The authors treat that payoff as a derivative on the LETF and accumulated variance/carry state. In their stated pricing convention, neglecting borrow costs in the replication appendix and introducing underlying dividend yield $d$, they obtain

$
U_t=e^{-d(T-t)}m(L_t/L_0)^{1/\beta}e^{A(0,t)}e^{f(T-t)/\beta},\qquad
V_t=U_t-me^{-r(T-t)}.
$

The required *dollar amount* in the LETF is $D_t=L_t\partial V_t/\partial L_t=U_t/\beta$. The number of fund shares is $D_t/L_t$, and the remaining replication value is financed through cash. Confusing dollars with shares multiplies exposure by the fund price. For negative leverage, the target dollar holding has the opposite sign, which can require shorting the LETF itself.

The current volatility level drops out of the closed-form value, but accumulated variance remains through $A(0,t)$. This is the mechanism behind the claimed ability to hedge without an additional instrument for instantaneous volatility. It relies on the exact continuous-path linkage and the specified financing/dividend conventions, not on an empirical claim that volatility is irrelevant.

The appendix assumes a pricing-measure LETF drift $r-\beta d$, without the fee term in the physical linkage, and treats distributions separately. Those conventions must be reconciled before transplanting the derivative value into a market with a simultaneously traded underlying, fees, and borrow frictions. In the zero-fee, zero-borrow case the standard replication interpretation is cleanest. With nonzero fees, simply omitting them from one gain process while retaining them in the path payoff is not enough to establish a frictionless common pricing model. The source does not fully specify that market plumbing.

## Discrete hedge experiment and missing implementation choices

Tables 7–9 test double-long funds over all overlapping six-month periods in 2008, with $m=\beta$. Compare fixed rebalancing intervals of one, two, five, and fifteen business days with delta-error bands of 1%, 2%, 5%, and 10% of notional. The caption describes a band around zero net delta error; it should not be interpreted as keeping the target positive dollar holding itself near zero. A reproduction needs to declare when the actual holding is reset to the current target and how cash accrues between resets.

For SPY replication, Table 7 reports mean errors −0.92% with daily rebalancing, −1.55% every five days, and −1.19% at the 5% band. Table 8 gives corresponding standard deviations 0.27%, 0.39%, and 0.39%. For IYF, the corresponding means are −0.30%, −1.28%, and +0.01%, with standard deviations 1.10%, 2.01%, and 1.12%. These are replication discrepancies, not strategy alphas.

Table 9 shows that band-based trading frequency varies greatly. The 5% band averages about 40 business days between trades for SPY, nine for financials and materials, and seventeen for real estate. Fixed five-day rebalancing is a separate rule. Consequently the abstract's order-of-one-week characterization should not replace the actual band-dependent frequencies. “NR” at wider bands indicates no rebalance in the relevant calculation, rather than a measured finite interval.

The manuscript does not provide exact six-month day counts, initial cash treatment for every rolling window, adjusted-price conventions, intraday trigger execution, bid/ask costs, taxes, margin requirements, or executable borrow for inverse-fund hedges. No transaction-cost optimization chooses the bands. Reported tracking error should therefore be assessed jointly with the omitted trading and financing assumptions before concluding that weekly or less frequent replication is economically satisfactory.

## What to reproduce and what not to infer

Start with the daily self-financing exposure equation, verify financing and borrow signs, calculate the exact discrete product, and compare it with the variance identity using consistent units. Reconstruct the 56 fund pairs and their historical product definitions; current tickers and current leverage mandates need not reproduce the 2008–2009 sample. Separate NAV mechanics from market-price deviations and underlying-proxy mismatch.

For a hedge test, define a fixed horizon and target notional, keep a cash account, convert the target dollar delta into shares, and measure errors at each rolling horizon. Record overlapping-window dependence and compare gross tracking with cost-adjusted tracking. Preserve the original five-day variance convention before adding better estimators as separately labeled robustness work.

The strongest result is the path identity: daily leveraged exposure produces a power relation with a realized-variance and carry correction. The empirical tables show that it explains much of the observed divergence from static leverage, with significant exceptions. The dynamic hedge is a useful theoretical construction whose exactness depends on continuous rebalancing and coherent gain/carry assumptions. None of these results makes every buy-and-hold use inappropriate, or every short-LETF trade profitable; they show that the investor must match the instrument's reset mechanics to the intended horizon and exposure.
