# Mean Reversion across National Stock Markets and Parametric Contrarian Investment Strategies

**Ronald Balvers, Yangru Wu, Erik Gilliland · 2000 · *Journal of Finance* 55(2), April 2000, pp. 745–772 · Source file `Finance/InvestmentMeanReversion_BalversWuGilliland_2000.pdf` · Data: annual MSCI dollar total-return indices, 18 countries + World, 1969–1996 (28 price obs.); IMF IFS share prices, 11 countries, 1949–1997**

## Claim / contribution

- Univariate tests of long-horizon mean reversion lack power because samples are short. Pooling 18 national indices in a panel, with a common reversion speed, restores power.
- Testing prices *relative to a reference index* avoids specifying a fundamental value (e.g., dividend–price ratio).
- Result: relative national index prices are stationary. Median-unbiased speed of reversion $\lambda\approx 0.18$–$0.20$ per year, half-life 3–3.5 years.
- A "parametric contrarian" rule built from rolling panel estimates beats buy-and-hold, a random-walk rule and the DeBondt–Thaler (1985) contrarian rule, 1979–1996.
- Illustration in the paper: a 10% accumulated return deficit vs the world implies an expected relative surplus of about 5% over the next 3–3.5 years.

## Setup

**Mean reversion to a fundamental.** With $P^i_t$ the log index (dividends reinvested) and $P^{*i}_t$ an unobserved fundamental:
$$P^i_{t+1}-P^i_t = a^i + \lambda^i\,(P^{*i}_{t+1}-P^i_t) + \varepsilon^i_{t+1}, \qquad 0<\lambda^i<1 .$$

**Identifying assumptions.**
1. Common speed: $\lambda^i=\lambda$ for all $i$.
2. Fundamentals differ from the reference $r$ by a stationary gap: $P^{*i}_t = P^{*r}_t + z^i + \eta^i_t$. Motivated by absolute GDP-per-capita convergence among OECD countries (Barro and Sala-i-Martin 1995).

**Estimating equation** (subtract the reference country's equation; Dickey–Fuller form in $P^i-P^r$):
$$R^i_{t+1}-R^r_{t+1} = a_i - \lambda\,(P^i_t-P^r_t) + \sum_{j=1}^{k}\phi_{ji}\,(R^i_{t+1-j}-R^r_{t+1-j}) + v^i_{t+1}. \tag{4}$$
$P^i_t-P^r_t$ is, up to a constant, the accumulated return differential. $H_0:\lambda=0$ vs $H_1:\lambda>0$. This imposes a $[1,-1]$ cointegrating vector a priori.

**Estimation and inference.**
- Panel estimated by SUR across 18 (world reference) or 17 (US reference) countries. SBC (and AIC) choose $k=1$; results insensitive up to $k=3$.
- Statistics: $z_\lambda = T\hat\lambda$ and $t_\lambda=\hat\lambda/s(\hat\lambda)$. Both are nonstandard under $H_0$. p-values come from 5,000 Monte Carlo panels of random walks with the historical cross-country innovation covariance.
- $\hat\lambda$ is biased upward in small samples. A median-unbiased $\lambda$ and 90% CI are obtained by simulating over a grid $\lambda\in[0,0.5]$ (step 0.01) and inverting the median and 5/95% quantiles.
- Half-life $=\ln(1/2)/\ln(1-\lambda)$.
- Univariate ADF benchmark: $k=T^{1/3}=3$ (Said–Dickey), Fuller critical values.

**Data.** MSCI end-of-year value-weighted indices with gross dividends, in USD (16 OECD countries + Hong Kong and Singapore). Annual frequency chosen to avoid seasonality (January), because power depends on time span rather than frequency (Perron), and to avoid MSCI's continuous-dividend accounting issue. US T-bill (IFS line 60) as risk-free rate.

**Table I (1970–1996 annual returns).** Mean returns range from 5.8% (Italy) to 19.3% (Hong Kong). Volatility from 15.3% (US) to 42.5% (Hong Kong). World beta from 0.37 (Norway) to 1.89 (Hong Kong). World: mean 11.2%, s.d. 15.5%. Jarque–Bera does not reject normality of relative returns for most countries (rejections vs world: Belgium at 1%, Norway at 5%). Correlations of returns relative to the world range from 0.79 (Germany–Switzerland) to −0.73 (US–Japan). 43 of 153 are significant at 10%, which motivates SUR.

## Main results

**Univariate ADF (Table II).** With the world reference, $H_0$ is rejected at 5% only for Denmark ($t=3.763$, also 1%) and Germany (3.151). With the US reference, add Norway (4.710). Critical values: 2.63 / 3.00 / 3.75 at 10/5/1%.

**Panel tests (Table III).**

| | World reference | US reference |
|---|---|---|
| Point $\hat\lambda$ | 0.274 | 0.292 |
| $z_\lambda$ (p) | 7.407 (0.002) | 7.894 (0.000) |
| $t_\lambda$ (p) | 11.431 (0.044) | 11.277 (0.022) |
| Median-unbiased $\lambda$ | 0.182 | 0.202 |
| 90% CI | [0.110, 0.250] | [0.135, 0.270] |
| Half-life (years) | 3.5 | 3.1 |

- With Australia, Germany or Japan as reference (not tabulated): half-lives 3.1, 2.7, 2.7 years.
- Comparison: Cutler, Poterba and Summers (1991), using log dividend–price as the fundamental for 13 of these countries, find $\lambda\approx 0.14$ on average (0.16 pooled), half-life 4.0–4.6 years. The authors attribute their faster reversion partly to not having to proxy $P^*$; a mis-measured fundamental biases $\lambda$ downward.

**Power (Table IV, 5,000 reps, $T=28$).** Power at 5% nominal size:

| True $\lambda$ | 0.150 | 0.100 | 0.050 | 0.182 |
|---|---|---|---|---|
| Panel $z_\lambda$ | 0.998 | 0.932 | 0.554 | 1.000 |
| Panel $t_\lambda$ | 0.901 | 0.593 | 0.265 | 0.980 |
| Univariate $z_\lambda$ | 0.162 | 0.118 | 0.080 | 0.194 |
| Univariate $t_\lambda$ | 0.092 | 0.074 | 0.062 | 0.110 |

- $z_\lambda$ dominates $t_\lambda$ everywhere. Panel power at $\lambda=0.182$ is 0.999 even at 1% size.
- With $T=70$ (sample starting in 1926), univariate power at $\lambda=0.182$ would still be only 67.2% ($z_\lambda$) and 46.6% ($t_\lambda$).

## Robustness / extensions

**Table V** (world reference except (6), (8), (9), which use the US):

| Specification | Point $\hat\lambda$ | $z_\lambda$ p | $t_\lambda$ p | Med.-unbiased $\lambda$ [90% CI] | Half-life |
|---|---|---|---|---|---|
| (1) OLS (diagonal covariance) | 0.235 | 0.000 | 0.000 | 0.140 [0.062, 0.203] | 4.6 |
| (2) Excl. US | 0.267 | 0.001 | 0.030 | 0.174 [0.094, 0.227] | 3.6 |
| (3) Excl. Japan | 0.280 | 0.000 | 0.030 | 0.187 [0.109, 0.256] | 3.3 |
| (4) OECD only | 0.241 | 0.008 | 0.051 | 0.143 [0.063, 0.215] | 4.5 |
| (5) Excl. Denmark, Germany | 0.251 | 0.004 | 0.033 | 0.145 [0.072, 0.224] | 4.1 |
| (6) Local-currency real returns | 0.294 | 0.000 | 0.056 | 0.204 [0.125, 0.268] | 3.0 |
| (7) Post–Bretton Woods | 0.311 | 0.001 | 0.030 | 0.198 [0.127, 0.275] | 3.1 |
| (8) IFS 1949–97, 11 countries | 0.140 | 0.006 | 0.001 | 0.090 [0.029, 0.133] | 7.3 |
| (9) IFS + 1973 intercept dummies | 0.291 | 0.000 | 0.000 | 0.195 [0.120, 0.261] | 3.2 |

- (6): reversion survives in local real returns, so it is not just real-exchange-rate mean reversion.
- (8)–(9): the long IFS sample (price-only, period-average indices) gives slow reversion unless a post-1973 level shift per country is allowed.

**Parametric contrarian strategies (Table VI).** Estimate (4) by OLS on data up to $t_0$ (OLS because SUR needs $T\ge N$ early on). Forecast next-year returns. Max1 = 100% in the highest-forecast country; Max3 = equal weight in top 3; Min defined symmetrically. Re-estimate yearly. $t_0=1978$, so the forecast period is 1979–1996 (18 years). Random walk (RW) rule = same model with $\lambda=0$ (picks past winners via drift). DeBondt–Thaler (DT) = buy the 3-year loser(s), short the 3-year winner(s), held 3 years, nonoverlapping.

| Strategy | Mean | $\beta_{World}$ | Sharpe |
|---|---|---|---|
| Buy & hold World | 0.137 | 1.000 | 0.447 |
| Buy & hold US | 0.150 | 0.602 | 0.644 |
| Buy & hold EW 18 | 0.142 | 1.090 | 0.393 |
| Rolling panel Max1 | **0.207** | 1.336 | 0.485 |
| Rolling panel Max1−Min1 | **0.090*** | −0.118 | 0.425 |
| Rolling panel Max3 | 0.198 | 1.256 | 0.549 |
| Rolling panel Max3−Min3 | **0.084**** | 0.008 | 0.579 |
| RW Max1 / Max1−Min1 | 0.093 / −0.036 | 0.814 / −0.407 | 0.066 / −0.120 |
| RW Max3 / Max3−Min3 | 0.128 / −0.021 | 0.910 / −0.235 | 0.322 / −0.125 |
| DT Max1 / Max1−Min1 | 0.135 / 0.061 | 0.983 / −0.137 | 0.329 / 0.230 |
| DT Max3 / Max3−Min3 | 0.121 / 0.039 | 0.953 / −0.310 | 0.266 / 0.244 |

\* / \*\* significant at 5% / 1% (tested only for Max−Min). Sharpe for Max−Min does not subtract the risk-free rate.

- Max1 (20.7%) beats the ex-post best single-country buy-and-hold (Hong Kong, 19.9%). Excess over World 7.0%, $t=1.37$, one-sided $p=0.094$.
- Max1−Min1: 9.0%, $t=1.80$, $p=0.044$.
- Panel Max1 beats DT Max1 by 7.2% ($t=1.29$, $p=0.107$). Panel Max1−Min1 vs DT (9.0% vs 6.1%) is not significantly different.
- RW rules lose, consistent with reversion rather than continuation at annual horizons.
- With full-sample (look-ahead) parameters: Max1 23.3%, Max1−Min1 20.5% ($t=3.33$).
- Figures 1–2, $t_0$ from 1974 to 1992: panel Max1 beats DT, RW and World for every start year. Premium over DT ranges from 3.8% (start 1976) to 11.5% (start 1991), typically 6–10%. Max1−Min1 beats DT, often by 4–5%, for all but three start years.
- Turnover: Max1 switches countries only nine times in 18 years.
- Risk: beta explains little. With a 4.3% world equity premium, Max1's extra beta of 0.34 explains about 1.4% of its 7.0% excess return (≈20%). Max1−Min1 has slightly negative beta. But Max1's Sharpe (0.485) is below the US buy-and-hold (0.644). The authors link the returns to stand-alone country risk and home bias.

**Explanations discussed (Section VI).** Leverage changes after losses (Chan; Ball–Kothari), size (Zarowin; Richards), microstructure of low-priced stocks, overreaction by positive-feedback traders (DeLong et al.), and an "investor-base broadening" story: foreign buying after good news first pushes prices up, then lowers required returns, which could produce short-run continuation and long-run reversion. Not tested.

## Limitations and critique

*(Unless attributed to the authors, these are my observations.)*

- **Tiny effective samples.** 27 annual returns per country. Strategy evaluation uses 18 forecast years. The Max1 premium over World is only significant at 10% one-sided. The authors themselves say the strategies "should not necessarily be viewed as profitable investment strategies in practice."
- **Panel power is overstated by the power study.** Table IV simulates *independent* N(0,1) series and uses a diagonal covariance. Actual relative returns are cross-correlated (43/153 significant), which reduces the effective cross-section. The authors acknowledge the covariance under the alternative is unknown.
- **SUR vs OLS gap.** SUR uses an $18\times18$ covariance estimated from 28 observations. OLS gives a lower median-unbiased $\lambda$ (0.140, half-life 4.6 years). The strategies use OLS, not the SUR model tested in Table III. The $t_\lambda$ values (≈11) carry p-values of only 0.02–0.05, so SUR standard errors in this setting are badly understated and the simulated null distribution is doing all the work.
- **Common $\lambda$ and $[1,-1]$ cointegration imposed.** The test rejects "no reversion in all countries," not reversion in each. A few countries with strong reversion could drive it, though excluding Denmark and Germany does not kill the result.
- **Stationarity rests on growth convergence.** This is plausible for OECD economies but less for Hong Kong and Singapore. A permanent divergence (e.g., Japan after 1990, just inside the sample) would violate it.
- **Structural breaks matter.** The IFS half-life of 7.3 years becomes 3.2 years only after adding country-specific post-1973 intercept dummies. This is a specification choice that helps the result.
- **Simulation detail inconsistency.** Table notes say the bias correction uses 5,000 replications; the Appendix says 1,000 per grid point for the bias distribution. The null simulation is described for random walks, without the lagged-difference term chosen by SBC.
- **Strategy rules differ in holding period.** DT holds 3-year nonoverlapping portfolios; the panel rule rebalances yearly. Part of the comparison may reflect timing rather than better use of information.
- **No transaction costs, no FX hedging analysis for the strategies.** Dollar returns mix equity and currency. Concentrated single-country bets (Max1) have high stand-alone risk.
- **Sample ends in 1996.** No out-of-sample evidence after publication in the paper.

## Practical relevance for a quant PM

- Country-level relative value: a slow, cheap signal. The model forecast is essentially $\hat a_i - \lambda(P^i_t-P^r_t)$ plus a lag term. With $\lambda\approx0.15$–$0.20$, about 15–20% of the relative price gap is expected to close per year.
- Horizon matters: at annual horizons past relative performance predicts *reversal*. This is different from 12-month cross-country momentum at monthly rebalancing; do not combine them without accounting for horizon.
- Estimate reversion speed in a pooled panel with bias correction, not country by country. Report OLS and SUR (or a shrunk covariance) versions; expect the OLS speed to be lower.
- Prefer diversified implementations (Max3, Max3−Min3 had higher Sharpe than Max1) and beta-neutral long–short versions. Hedge world beta if the goal is the reversion premium.
- Check in local real terms and with break dummies before trusting a half-life. Re-estimate on post-1996 data; the evidence here is 18 years of out-of-sample forecasts with marginal significance.
