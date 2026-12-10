# Biases in Computed Returns: An Application to the Size Effect

**Marshall E. Blume, Robert F. Stambaugh · 1983 · *Journal of Financial Economics* 12, 387–404 · 18 pp. · Source file `Finance/Biases in Computed Returns- an application to size effect.pdf` ([PDF](../../Finance/Biases%20in%20Computed%20Returns-%20an%20application%20to%20size%20effect.pdf)) · Data: CRSP daily NYSE + AMEX, 1963–1980; one-day NYSE closing bid/ask quotes (Fitch), 13 Dec 1973**

*Scanned PDF; the text extract drops minus signs in the tables, so the numbers below were checked against the page images. This is distinct from Banz's (1981) original size-effect paper.*

## Claim / contribution

- Closing prices bounce between bid and ask. Noise with mean zero in prices produces **upward-biased simple returns**, because the noisy previous price sits in the denominator (Jensen). The bias is about the variance of the relative price error, which is roughly the squared relative *half*-spread.
- An arithmetic cross-sectional average of daily returns is a **daily-rebalanced equal-weight portfolio**, and it keeps the full average single-stock bias. A **buy-and-hold** portfolio aggregates prices before dividing, which diversifies the bias away.
- Redone with buy-and-hold returns, the daily size effect (smallest minus largest decile) falls from **0.105% to 0.051% per day**. All of the remaining full-year effect comes from January: Feb–Dec is −0.005%/day.
- Across price × size cells, the rebalanced-minus-buy-and-hold gap depends on **share price, not market cap**. That pattern is what a percentage-spread mechanism predicts.

## Model

**Price noise.** True price $P_{i,t}$, recorded close $\hat P_{i,t}=(1+\delta_{i,t})P_{i,t}$ (equivalently $\hat P=P+\varepsilon$). Assume $E\delta=0$, $\delta$ independent over time, and $\delta$ independent of true prices. Then
$$1+\hat r_{i,t}=\frac{1+\delta_{i,t}}{1+\delta_{i,t-1}}(1+r_{i,t}),\qquad E\hat r_{i,t}=E\!\left[\frac{1+\delta_{i,t}}{1+\delta_{i,t-1}}\right](1+Er_{i,t})-1>Er_{i,t}.$$
Expanding $E[1/(1+\delta)]=E[1-\delta+\delta^2-\dots]\approx1+\sigma^2(\delta)$, which requires $-1<\delta<1$, gives
$$E\hat r_{i,t}\approx Er_{i,t}+\sigma^2(\delta_{i,t-1}).$$
If the odd moments of order 3 and above are zero, $\sigma^2(\delta)$ is a **lower bound** on the bias.

**Bid/ask case.** If the close is the bid or the ask with probability ½ each, then $P=(P_A+P_B)/2$ and $\delta=\pm s$ with $s=(P_A-P_B)/(P_A+P_B)$. So
$$\sigma^2(\delta)=\left(\frac{P_A-P_B}{P_A+P_B}\right)^2 .$$
The exact multiplier is $1/(1-s^2)$.

**Magnitudes (§2.3).** Smallest-decile stocks average about \$5 and a computed daily return of 0.141%. For 332 NYSE stocks with bids under \$8 on 13 Dec 1973 (mean mid \$5.09), the average $s^2$ is **0.051%/day**. For top-decile NYSE stocks with full spreads of about 0.7% (Stoll–Whaley), $s^2\approx0.001\%$.

**Non-synchronous trading (fn. 9)** also biases simple returns upward, but the effect is negligible. With drift $\alpha=1.4\times10^{-3}$/day and a non-trading length $s\in\{0,1\}$ equally likely, the bias is $\alpha^2\sigma^2(s)=4.9\times10^{-7}$, more than 1,000× smaller than the bid–ask bias. Log returns are unbiased under either mechanism, because the errors telescope. The footnote prints this expectation as "= 1" where it should be 0.

**Rebalanced vs buy-and-hold.** With $\bar{\ }$ denoting a cross-sectional average:
$$E\hat r_{RB}\approx Er_{RB}+\overline{\sigma^2(\varepsilon_{i,t-1}/P_{i,t-1})},\qquad E\hat r_{BH}\approx Er_{BH}+\sigma^2(\bar\varepsilon_{t-1}/\bar P_{t-1}).$$
The rebalanced bias is an *average of variances*; the buy-and-hold bias is the *variance of an average*. With independent bid/ask draws across 100 stocks, the buy-and-hold bias is about 1/100 of the individual bias. In covariance form, $E\hat r=\sum_iE w_i\,E\hat r_i+\sum_i\operatorname{cov}(w_i,\hat r_i)$. Buy-and-hold weights contain $\varepsilon_{i,t-1}$ in the numerator, which gives a negative covariance that offsets the denominator bias. Any portfolio whose weights are uncorrelated with contemporaneous computed returns (rebalanced, or more generally fixed weights) keeps the full bias. Then
$$E(\hat r_{RB}-\hat r_{BH})\approx E(r_{RB}-r_{BH})+\Big[\overline{\sigma^2(\varepsilon_i/P_i)}-\sigma^2(\bar\varepsilon/\bar P)\Big].$$
Since $E(r_{RB}-r_{BH})\le0$ (buy-and-hold overweights the high-expected-return names), the observed gap is a **lower bound** on the average individual bias. The bound is tightest for large portfolios with homogeneous expected returns. The gap scales as $(1-1/N)$, so with identical stocks a 100-stock portfolio's gap is only about 10% larger than a 10-stock portfolio's.

## Setup (empirics)

- **Size portfolios.** Same as Reinganum (1983). Each January, all CRSP daily NYSE/AMEX firms with prior year-end price *and* shares outstanding are ranked on year-end market value into 10 equal-count deciles. There are 1,456 firms in 1963 and up to 2,583 in 1976. Missing share counts drop small firms disproportionately.
- **Two return series per decile-year,** both starting equal-weighted at year start. (i) **Rebalanced** daily to equal weights at closing prices, with dividends spread equally across issues. (ii) **Buy-and-hold** for the calendar year, with dividends reinvested in the paying stock on the ex-date. Delisted stocks are sold at the last CRSP price; in buy-and-hold the proceeds are reinvested pro rata to current weights. No transaction costs.
- Initial buy-and-hold weights use *quoted* prices, so day 1 carries the full bias (fn. 16, judged negligible). $t$-statistics come from the differenced daily series, which accounts for the dependence between the two strategies.

## Main results

**Table 1: average daily % returns, smallest minus largest decile ($t$).**

| | 1963–68 | 1969–74 | 1975–80 | 1963–80 |
|---|---:|---:|---:|---:|
| Rebalanced | 0.138 (10.28) | 0.014 (0.65) | 0.165 (7.83) | **0.105 (9.67)** |
| Buy-and-hold | 0.125 (8.50) | −0.045 (−2.22) | 0.073 (3.42) | **0.051 (4.60)** |
| Rebalanced − BH, smallest decile | 0.015 (3.31) | 0.059 (13.94) | 0.093 (24.10) | **0.056 (22.65)** |
| Rebalanced − BH, largest decile | 0.001 (2.14) | 0.001 (0.75) | 0.001 (1.05) | 0.001 (2.00) |

- Over 1963–80 the rebalanced-minus-BH gap falls monotonically with size (0.056, 0.028, 0.016, 0.011, 0.008, 0.003, 0.004, 0.003, 0.002, 0.001). The smallest decile's gap is over 50× the largest's.
- The empirical small-decile gap (0.056) is close to the one-day quote-based estimate (0.051).
- In 1969–74 the buy-and-hold size effect **reverses**: large beats small by 0.045%/day. With rebalancing it only shrinks to 0.014.
- The small-decile gap **grows across subperiods**, from 0.015 to 0.059 to 0.093. The paper does not comment on this. It suggests that low-priced, wide-spread stocks made up a growing share of the bottom decile over the sample.

**Table 2: seasonality, smallest minus largest, average daily % ($t$).**

| | Jan | Feb | Apr | Oct | Nov | Feb–Dec |
|---|---:|---:|---:|---:|---:|---:|
| Buy-and-hold | **0.649 (12.00)** | 0.136 (3.39) | −0.051 (−1.68) | −0.118 (−2.84) | −0.100 (−2.63) | **−0.005 (−0.47)** |
| BH, Dimson-adjusted α | 0.544 (9.95) | 0.120 (3.08) | −0.069 (−2.61) | −0.108 (−2.98) | −0.090 (−2.55) | −0.006 (−0.64) |
| Rebalanced | 0.704 (13.14) | 0.204 (5.09) | 0.010 (0.32) | −0.058 (−1.47) | −0.045 (−1.25) | 0.050 (4.77) |

- Buy-and-hold January daily means are 0.731 for the smallest decile and 0.082 for the largest. In Feb–Dec the smallest decile earns 0.026, the **lowest of all ten** deciles, against 0.030 for the largest.
- The rebalanced-minus-BH difference in the size spread is about 0.05%/day **in every month** (0.035–0.068). That is what a seasonally stationary bid–ask bias would produce, so the bias does not drive the January effect itself.
- The full-year BH effect (0.051) is about 1/12 of January's (0.649). The January effect ranges from 0.429 (1963–68) to 0.815 (1975–80), with every subperiod $t\ge6.40$. The Feb–Dec effect is unstable: 0.096 ($t=6.45$), −0.113 ($t=-6.13$) and 0.0041 ($t=0.20$) by subperiod.
- July formation dates (same year-end ranks) give "virtually identical" seasonality (fn. 18).

**Risk adjustment.** Dimson (1979) aggregated-coefficient regression of $R_S-R_L$ on S&P 500 excess returns at leads/lags $k=-15,\dots,5$. The one-month T-bill rate is held constant within each month. It shrinks the size effect only slightly.

**Table 3: price vs size.** Each size decile is split by prior year-end price: <\$2, 2–5, 5–10, 10–15, 15–20. Stocks ≥\$20 are dropped, since the price–spread link is concentrated in low-priced stocks (Demsetz; Branch–Freed). Only cells with ≥10 stocks are used. Rebalanced-minus-BH gaps, % per day:

| Price | Decile 1 | Decile 2 | Decile 5 | Decile 10 |
|---|---:|---:|---:|---:|
| <\$2 | 0.1412 | 0.1360 | 0.0987 | – |
| \$2–5 | 0.0378 | 0.0454 | 0.0391 | – |
| \$5–10 | 0.0182 | 0.0195 | 0.0106 | – |
| \$10–15 | 0.0075 | 0.0099 | 0.0075 | 0.0060 |
| \$15–20 | 0.0027 | 0.0008 | 0.0057 | 0.0038 |

- The gaps barely overlap across price classes. Of 61 cell-years at \$2–5, 58 lie below the smallest of the 26 cell-years under \$2.
- Pooled cell-year regression (428 cells) on 4 price dummies, 9 size dummies and 17 year dummies: price $F_{4,397}=394.84$, size $F_{9,397}=0.34$, year $F_{17,397}=7.89$. The year effects show no trend (corr. with time −0.028).
- So the "small-firm" bias is really a **low-price** bias. The authors note this "does not preclude other explanations".

## Robustness / caveats

- The noise model is stylized: δ is i.i.d. over time, independent of the true price, and independent across stocks. Correlated bid/ask states across stocks (e.g. market-wide order imbalance at the close) would not diversify away in buy-and-hold. Serially correlated states would break the telescoping.
- Buy-and-hold is not a clean "true return". Weights drift toward winners over the year, and the authors only bound $E(r_{RB}-r_{BH})\le0$. In December a "small-firm" BH portfolio is no longer equal-weighted. Delisted stocks are sold at the last price, which omits delisting losses.
- The spread estimate uses one day and NYSE only. AMEX microcaps, likely wider, are not quoted.
- Classical daily $t$-tests are used, with no correction for heteroskedasticity or for the turn-of-year clustering in the data.

## Critique

- The core contribution is lasting and correct: *how you aggregate* is part of the return. Daily equal-weight rebalancing is an implicit, cost-free trading strategy that harvests bid–ask bounce. The paper's own Table 1 shows that roughly half of the reported microcap premium came from this.
- The paper rules out the bias as the source of January's excess return (the gap is flat across months), but its i.i.d. δ assumption cannot capture a *systematic* bid-to-ask shift at the turn of the year, with closes at the bid in late December and at the ask in early January. Later work (Keim 1989) pursued exactly that. So "the January effect survives" is conditional on the noise being seasonally stationary.
- The 1969–74 reversal and the unstable Feb–Dec effect show that, after the correction, the size effect outside January is not a reliable premium in this sample.
- Minor errors and gaps: the log-return footnote typo ("= 1"); the §4 text lists four price classes but Table 3 has five; the reasons for the rising small-decile bias are not discussed.

## Relevance for practice

- **Backtests.** Any equal-weighted, frequently rebalanced portfolio of low-priced or illiquid names built from closing prices has an upward bias of roughly $\overline{s^2}$ per rebalance period. For the 1963–80 smallest decile that is about 0.05%/day, or about 14%/yr if summed over roughly 250 trading days (our arithmetic, not the paper's). Fixes: use buy-and-hold or prior-gross-return weights within the holding period, midquote prices, a price filter (the bias is concentrated below \$5), or a one-day skip between signal and return.
- **Diagnostics.** Compare rebalanced vs buy-and-hold (or value-weighted) versions of the same portfolio. A gap that scales with $1/P$ or with spread signals measurement bias, not alpha. The gap is a lower bound on the average single-stock bias.
- **Execution.** Even the unbiased buy-and-hold premium is a quote-midpoint concept. A strategy that crosses the spread pays roughly $2s$ per round trip on top of it.
- **Related.** Roll (1983, same JFE issue), compounded vs arithmetic means and the small-firm premium. Keim (1983) and Reinganum (1983), January seasonality. Stoll–Whaley (1983), transaction costs and the size effect. Scholes–Williams (1977) and Dimson (1979), non-synchronous trading and beta.
