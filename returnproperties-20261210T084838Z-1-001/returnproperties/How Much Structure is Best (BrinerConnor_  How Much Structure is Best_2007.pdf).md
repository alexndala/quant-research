# How Much Structure is Best? A Comparison of Market Model, Factor Model, and Unstructured Equity Covariance Matrices

**Beat G. Briner (MSCI Barra) & Gregory Connor (LSE) · working paper, version 25 July 2007 · Source file `Finance/BrinerConnor_  How Much Structure is Best_2007.pdf` · Simulation (200 assets, 11-factor DGP) + daily UK FTSE All-Share stocks 1997–2006 (485–684 names with ≥900 successive daily returns)**

*Extraction note: the PDF uses Type-3 fonts and `pdftotext` returns garbage; text was recovered by OCR (tesseract). Table 1 was re-OCR'd at 400 dpi; all table numbers below were read from that pass.*

## Claim / contribution

- Covariance estimation trades **specification error (bias)** against **estimation variance (noise)**. More structure means fewer parameters, less noise, more bias.
- A simulation shows that a *somewhat misspecified* structured model beats a *correctly specified* unstructured one for all but very long samples.
- On UK data, for 1–6 month risk forecasts of concentrated and beta-hedged portfolios, a **moderately structured fundamental factor model** (Barra UKE7S) performs best. The **market model** fails through specification error. A **fast (22-day half-life) asset-by-asset matrix** fails through noise.
- Correcting daily covariances for **serial correlation** when scaling to monthly is first-order: ignoring it creates errors larger than the structure effects being studied.
- Noisy unstructured matrices produce **excessive hedge turnover**.

## Setup

### Univariate illustration (Section 2.1)

Market model $r_i(t)=\alpha_i+\beta_i r_m(t)+\epsilon_i(t)$. Compare the OLS/ML beta $\hat\beta_i^{ML}$ with the fully restricted estimator $\hat\beta_i^{R}\equiv 1$. For any estimator,
$$\mathbb E[(\hat\beta^X-\beta)^2]=(\Delta^X)^2+(\Gamma^X)^2,$$
specification error squared plus estimation variance. $\hat\beta^R$ has zero variance but is inconsistent. Figure 1: for 480 UK stocks, betas from 12 monthly returns in 2003 forecasting the next year, RMS error averages **0.94 for ML vs 0.69 for $\beta\equiv1$**. Bayesian reading: if the cross-sectional dispersion of true betas is small relative to the ML sampling variance, the prior wins.

### Three estimators (Section 2.2)

| Model | Form | Parameters |
|---|---|---|
| Asset-by-asset | $C^{AA}=\frac1T R'R$ | $n(n+1)/2$ |
| Market model | $C^{MM}=\beta\beta'\,\mathrm{var}(r_m)+\mathrm{Diag}(\mathrm{var}(\epsilon_i))$ | $2n+1$ |
| Factor model | $C^{FM}=BC_FB'+C_\epsilon$, $C_\epsilon$ diagonal, $B$ ($n\times k$) fixed from fundamentals | depends on $k$ |

Portfolio risk $\hat\sigma_w=(w'\hat Cw)^{1/2}$, with $\mathbb E[(\hat\sigma_w-\sigma_w)^2]=\Delta_w^2+\Gamma_w^2$. Both terms depend on $w$, so models must be tested on many portfolio types (diversified, industry-concentrated, style-tilted).

EWMA weights $w_t=\lambda^{t-1}$, $t=1,\dots,T$, give effective sample size (eq. 12)
$$T_{\mathrm{eff}}=\frac{1-\lambda^T}{1-\lambda}.$$
With $T=900$: half-life 22 days ($\lambda=0.97$) gives $T_{\mathrm{eff}}\approx32$; half-life 180 days gives $T_{\mathrm{eff}}\approx252$.

### Simulation (Section 3)

- True DGP: $r_i=\beta_{im}f_m+\beta_{ij}f_j+\epsilon_i$, $n=200$ assets, 10 industries (one per asset) plus market.
- Factors independent normal, 17% annual vol. Betas $\sim N(1,0.10^2)$ (dispersion set deliberately high so that model (d) is materially misspecified). Specific vol 34% annual, i.i.d.
- Samples: 12 monthly, 60 monthly, 250, 500, 2500 daily (250 days/year).
- Estimators: (a) asset-by-asset; (b) true 11-factor with time-series betas; (c) market model; (d) 11-factor with 0/1 betas (correct factors and industries, wrong loadings).
- Loss: Frobenius norm $\|\hat C-C\|_F$, averaged over 100 runs (Ledoit–Wolf 2003). Interpretable as the typical element-wise error s.d.

### Empirical design (Section 4)

| Model | Structure | Half-life |
|---|---|---|
| Factor Model (Barra UKE7S) | 43 industries + 11 styles (size, momentum, volatility, trading activity, leverage, value, yield, foreign sensitivity, growth, midcap indicator, non-estimation-universe indicator); structural specific-risk model | 90d variances, 180d correlations |
| Slow Asset Model | unstructured EWMA, 900 days, returns truncated at ±20% | 90d / 180d |
| Fast Asset Model | unstructured EWMA (RiskMetrics $\lambda=0.97$) | 22d |
| Market Model | betas $\hat\beta_i=\mathrm{cov}(r_i,r_m)/\mathrm{var}(r_m)$ taken **from the Slow Asset matrix**; specific variances calibrated so total variances equal Slow Asset's | 90d / 180d |

The Market Model is thus "maximum structure imposed on the Slow Asset matrix". Same-half-life design isolates structure from responsiveness. Market = cap-weighted universe. Matrices re-estimated monthly; horizon 1–6 months.

Daily to monthly scaling (Newey–West, eq. 20), $n=21$, lags $l\le5$:
$$C^{(m)}=n\Big[C^{(0)}+\sum_{l=1}^{n-1}\Big(1-\tfrac{l}{n}\Big)\big(C^{(l)}+C^{(l)\prime}\big)\Big].$$

Test portfolios (all equally weighted):

| Group | # assets | # portfolios |
|---|---|---|
| Random | 30 | 100 |
| Industry (Barra scheme, industries with ≥6 names throughout) | 7–98 | 19 |
| Style (top/bottom decile on 9 of 11 Barra styles) | 48–69 | 18 |

Bias statistic: $b_p=\mathrm{sd}(z_p(t))$, $z_p(t)=r_p(t)/\hat\sigma_p(t-1)$. Under correct, constant risk and normality, $b_p\approx N(1,1/(2h))$, so the 95% band is $1\pm\sqrt{2/h}$ ($h$ = number of months; about $\pm0.13$ for 10 years). One-sided clustering signals bias; spread on both sides signals noise. August 1998 and September 2001 are excluded from bias tests.

## Main results

**Simulation (Figure 2).** With 1 year of monthly data both misspecified models (c), (d) beat both correct models. The 0/1 model (d) is best at every sample size except 10 years of daily data, where the specification error of (c) and (d) finally dominates. Figure 2 gives no tabulated values (errors range up to about $4.5\times10^{-3}$).

**Market portfolio (Figure 3).** All four models forecast market vol reasonably. Slow, Market and Factor behave alike and lag the early-2003 vol drop; Factor tracks the 2002 peak slightly better. Fast tracks the 2003 drop but overshoots in 1999 and 2002.

**Bias tests, 1-month, full 10 years (Figure 4).** Factor and Slow Asset: no significant bias (≤5% of portfolios outside the band). Market and Fast: under-forecast risk for a sizable fraction of portfolios; worse for industry/style than random portfolios.

**Sliding 2-year bias (Figure 5, random portfolios).** Factor and Slow are best most of the time; Factor slightly better in 1999 and 2005. Both over-forecast in late 2000 and early 2005. Fast and Market heavily under-forecast in 1999 and 2003 but do well in 2005.

**6-month horizon (Figure 6).** Factor stays unbiased on the 37 industry/style portfolios. Slow under-forecasts 6 of 37. On random portfolios both are accurate. The authors conclude the long-horizon advantage comes from using the model's native factors, and argue for using the same model for construction and risk control.

**Serial correlation (Figure 7).** With $\sqrt{\text{time}}$ scaling the Slow Asset Model loses all its accuracy, and Slow and Fast become equally bad. Ignoring autocorrelation costs more than a tiny effective sample. Same for Market Model and random portfolios (not shown). The Factor Model already corrects internally; that correction was not reversed.

**Beta hedges: ex-post betas (Table 1, monthly regressions 1997–2006; ideal = 0).**

| Group | Model | Avg $\beta$ | RMS | Min | Max |
|---|---|---|---|---|---|
| Industry | Factor | −0.013 | **0.121** | −0.264 | 0.233 |
| | Slow Asset | −0.017 | 0.136 | −0.367 | 0.214 |
| | Fast Asset | 0.049 | 0.163 | −0.327 | 0.319 |
| | Market | 0.133 | 0.189 | −0.311 | 0.310 |
| Style | Factor | 0.036 | **0.112** | −0.188 | 0.268 |
| | Slow Asset | 0.043 | 0.125 | −0.274 | 0.244 |
| | Fast Asset | 0.089 | 0.160 | −0.214 | 0.348 |
| | Market | 0.053 | 0.129 | −0.282 | 0.283 |
| Random | Factor | −0.053 | **0.267** | −0.305 | 0.241 |
| | Slow Asset | −0.054 | 0.287 | −0.356 | 0.216 |
| | Fast Asset | −0.029 | 0.293 | −0.439 | 0.288 |
| | Market | −0.032 | 0.296 | −0.469 | 0.256 |

- Factor has the smallest RMS in every group. The Market Model under-hedges industry portfolios (avg +0.133), consistent with its risk under-forecast.
- On styles, Market beats Fast. On random portfolios Fast and Market have the smallest average betas but the worst extremes.
- All models over-hedge Pharma and Top10 Momentum (Figure 8).
- Differences between models are small relative to the simulation.

**Beta hedges: turnover (Table 2, average monthly fraction of portfolio traded).**

| Model | Industry | Style | Random |
|---|---|---|---|
| Factor | 3.27% | 9.97% | 2.57% |
| Slow Asset | 3.28% | 10.09% | 2.55% |
| Fast Asset | 8.13% | 12.83% | 5.78% |
| Market | 2.20% | 10.12% | 2.50% |

Fast turnover is always highest: 3.7× Market on industry portfolios. Market is lowest on industry portfolios but buys that with worse betas. Factor ≈ Slow on turnover, so Factor's better hedges give it the edge. Style turnover is higher for every model because decile membership changes monthly.

## Robustness / extensions

- Results hold for long-only and beta-hedged portfolios (hedged bias tests not shown; same pattern).
- Multiple look-back windows are used for bias tests: a single full-sample statistic can hide offsetting periods of under- and over-forecasting.
- The paper explains why the unstructured Fast model shows *bias*. With time-varying true variance, e.g. $\sigma^2(t)=\sigma_0^2+\gamma t$, a trailing equal-weighted estimate on $[t-h,t-1]$ lags the truth and under-forecasts by an amount of order $\gamma h$ (half the window drift for an equal-weighted window; the exact expression is not legible in the OCR). So non-stationarity produces one-sided tails even without misspecification.
- Literature context from the paper: Elton–Gruber constant correlation; Chan–Karceski–Lakonishok (1999); Ledoit–Wolf shrinkage; Jagannathan–Ma (2003) constraints as shrinkage; RMT eigenvalue clipping. The authors object to shrinkage because the posterior does not exactly have the prior's structure, so it cannot be used for factor-based attribution. They object to RMT because it filters correlations only, not variances.

## Limitations and critique

- *Own critique:* one market (UK), one decade, and one commercial model built by the first author's employer. "Factor model" here means UKE7S, including its structural specific-risk model and its own serial-correlation treatment. Structure is not the only difference.
- *Own critique:* shrinkage, statistical/PCA factor models and RMT are discussed but never tested, so the paper cannot show that fundamental structure beats other variance-reduction methods.
- *Own critique:* requiring ≥900 successive daily returns gives a survivor-biased, liquid universe. The authors acknowledge that missing data would hurt the asset-by-asset model in practice, so the real-world case is likely worse for it.
- *Own critique:* the Fast Asset matrix ($T_{\mathrm{eff}}\approx32$, $n\approx500$–$680$) is rank-deficient. It is usable for betas and portfolio variances but would be unusable in an optimizer. That application is not studied.
- *Own critique:* style and industry test portfolios use the Barra classification. The authors acknowledge the home advantage for styles. Random portfolios, the neutral test, separate the models least (RMS 0.267–0.296).
- Ex-post betas also contain sampling noise from the evaluation period. The paper gives no standard errors for Table 1, so small RMS differences may not be significant.
- Two crisis months are excluded from bias tests. That flatters all models in tail periods.
- The simulation DGP has an exact low-rank factor structure with i.i.d. normal residuals, which favors structured estimators by construction.
- Minor manuscript issues: a typo ("aset-by-asset"); Figure 2 has no numeric table, so the size of the simulation gaps cannot be read off precisely; the Market Model is not the classical time-series-regression market model of Section 2 but a projection of the Slow Asset matrix, so the empirical "market model" differs from the simulated one.

## Practical relevance for a quant PM

- For $n$ in the hundreds and realistic histories, use a moderately structured factor model, not a short-half-life sample covariance. RiskMetrics $\lambda=0.97$ with $T_{\mathrm{eff}}\approx32$ is far too noisy for cross-sectional risk.
- A single-index model under-forecasts risk and under-hedges industry-concentrated books (avg ex-post beta +0.13).
- Never scale daily covariances by $\sqrt{21}$. Include lagged covariances (5 lags, Bartlett weights). This matters more than the choice of structure.
- When comparing models, match half-lives. Otherwise structure is confounded with effective sample size.
- Use hedge turnover as a noise diagnostic: 8.1% vs 3.3% per month on industry hedges is a direct transaction-cost penalty.
- Run bias tests on several portfolio families and rolling windows, against the $1\pm\sqrt{2/h}$ band.
- Using the same factor model for construction and risk control helps at longer horizons when portfolios are built on that model's factors.
- An unstructured matrix is defensible only for small $n$ with long clean histories.
