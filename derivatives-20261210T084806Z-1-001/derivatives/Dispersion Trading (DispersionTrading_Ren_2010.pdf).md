# Dispersion Trading

**Source** · Yong Ren, “Dispersion Trading,” two-page technical reference entry. [Finance/DispersionTrading_Ren_2010.pdf](../../Finance/DispersionTrading_Ren_2010.pdf). The year 2010 comes from the library filename. The local copy shows the title and author but no publication date.

## Why this matters

An equity index can appear expensive in volatility even if its constituents have individually reasonable option prices. Index variance contains both weighted single-stock variance and covariance. Selling the index and buying selected constituents isolates part of that difference. Ren provides the relevant decomposition, a correlation estimate that can be inferred from options or swaps, and two ways of sizing the trade. The economics of the trade depend on which exposures the implementation offsets and the price paid for joint equity-market stress.

## Index variance and two correlation measures

Equations (1)–(4) use a fixed linear basket. Let $X_i$ be the variable on which the variance is calculated, and $X_I=\sum_i w_i X_i$ with nonnegative constant weights. Write $a_i=w_i\sigma_i$ for weighted standalone volatility. Define

$
A=\sum_i a_i^2,\qquad
B=2\sum_{i<j}a_i a_j,\qquad
\sigma_I^2=A+2\sum_{i<j}\rho_{ij}a_i a_j.
$

With at least two positive $a_i$, the equicorrelation that reproduces the basket variance is $\bar\rho=(\sigma_I^2-A)/B$. This is the $a_i a_j$-weighted average of distinct-pair correlations in Equation (7). Stocks with small index weights or low volatilities have little influence even if there are many of them. If a portfolio has just one effective constituent, $B$ is zero and the off-diagonal average is unidentified.

Equation (8) proposes the simpler $\widetilde\rho=\sigma_I^2/(\sum_i a_i)^2$. With $h=A/(A+B)$ the difference has an exact expression.

$
\widetilde\rho=h+(1-h)\bar\rho,\qquad
\widetilde\rho-\bar\rho=h(1-\bar\rho).
$

Thus the proxy includes self-correlations of one and moves upward as effective concentration increases. When all $a_i$ are equal, $h=1/n$. A large nominal number of names alone gives no approximation guarantee. Equation (9) also requires diagonals to be small relative to actual index variance. Even a diversified index can violate that approximation when distinct-pair covariances are near zero or strongly negative. The exact proxy error above uses a different denominator and makes these distinctions explicit.

Ren gives two measures of dispersion. The first is $D_1=\sqrt{(\sum_i a_i)^2-\sigma_I^2}=\sqrt{B(1-\bar\rho)}$. The second is $D_2=\sum_i a_i-\sigma_I$. Both vanish when all relevant pairs have correlation one and are increasing as weighted correlation falls, if constituent volatilities stay fixed. In decimal annualized units, two equal-weight names each with volatility 0.20 and correlation 0.50 have $A=0.02$, $B=0.02$, $\sigma_I^2=0.03$, $\widetilde\rho=0.75$ and $\bar\rho=0.50$. The proxy differs by 25 correlation points. The dispersion measures are about 0.10 and 0.0268 in volatility units. This example is derived from the formulas.

## Connecting the calculation to contracts

The entry writes sample variances of levels with constant weights. For variance-swap replication the objects should be returns sampled by the contract. If using synchronized simple returns of a self-financing basket, the weights are the beginning-of-interval value weights, and the linear decomposition holds interval by interval. Log returns of an index are only approximately weighted sums of constituent log returns. Drift in weights, actions and changes in membership therefore matter. Align trading dates, observation timestamps, annualization, and index- and name-level ex-dividend or price-return conventions before using the decomposition. The contracts' actual variance often uses squared log returns without demeaning. The sample covariance formulas can be applied to uncentered second moments if all legs use the same convention, but then the implied decomposition concerns those moments. One should neither mix settlement variance with centered covariance estimates nor assume unchanged weights through settlement.

The simplest variance leg with strike $K_i$ in variance units and variance notional $N_i$ earns $N_i(RV_i-K_i)$. At equal maturity with index notional $N_I$ sold, a squared-weight hedge sets long $N_i=N_Iw_i^2$. For a constant-weight linear return identity write $C_R=RV_I-\sum_iw_i^2RV_i$ and $C_K=K_I-\sum_iw_i^2K_i$. Algebra gives

$
\Pi=N_I(C_K-C_R).
$

This derivation extends the entry’s description. It shows why even a trade that cancels single-name variance terms is short realized covariance, where realized volatility and correlation jointly enter. It only resembles a pure correlation swap after suitable adjustment of volatility exposure. If $K$ is an official volatility strike it must be squared after converting units. Match contract dates and convert currency before comparing P&L. Gross swap payoffs do not account for the bid–offer, margin, funding or omitted constituents.

An alternative sets net vega to zero for a **specified shock**. Under a common additive shift of the volatility inputs the first-order constraint is $\sum_i N_i \sigma_i=N_I\sigma_I$ when the swap marked strike is described by $K=\sigma^2$, all pricing factors are aligned and the shock applies equally to each volatility. Use actual price dollar vegas when hedging vanilla options. This leaves sensitivity to nonlinear volatility changes, differences across names, and correlation. Premium neutrality means offsetting the initial option prices with opposite signs; the corresponding exposures generally differ from vega neutrality. Delta-hedged options also introduce discrete hedging, smile and jumps. A concentrated proxy basket may be affordable to trade but changes index coverage and can leave an unhedged sector or single-name shock. Ren gives candidate selection by index weight, price of volatility, expected dispersion and fundamentals. The entry reports no estimation window, data, tenor, costs or statistically evaluated ranking rule for proxies.

## Interpretation

With like-for-like implied square roots of variance, the same relationship yields a strike-implied equicorrelation. It is a scalar consistent with those leg prices and the weight assumption. A single option near the money can reflect smile sampling, while variance-swap quotes refer to an entire payoff construction. Mixing them can give a scalar inconsistent with any common joint return model. The entry's historical claim that realized correlation often falls short of implied correlation is qualitative. Greater demand for index hedges and very high correlations in stress offer economic interpretations. The premium can compensate for losses in crash states or for financing costs. The two-page source contains no sample statistics. A backtest would have to record simultaneous executable swap or option marks, size consistently, track realized settlement including delistings and basket changes, and report separate outcomes in market drawdowns. The central replication check is whether the cash-flow P&L reconciles to covariance, residual volatility and trading costs under the chosen weights.
