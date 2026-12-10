# Asset Pricing Models and Financial Market Anomalies

**Doron Avramov, Tarun Chordia · 2006 · *Review of Financial Studies* 19(3), 1001–1040 (doi:10.1093/rfs/hhj025) · 40 pp. · Source file `Finance/AssetAnomalies_AvramovChordia_2006.pdf` · Data: CRSP/Compustat NYSE-AMEX-NASDAQ common stocks, July 1964–Dec 2001 (450 months; NASDAQ from Jan 1983), 7,875 stocks, avg 2,871/month**

Source: [AssetAnomalies_AvramovChordia_2006.pdf](../../Finance/AssetAnomalies_AvramovChordia_2006.pdf).

## Claim / contribution

A security-level test of whether conditional factor models explain the size, value, turnover (liquidity) and momentum effects. Betas of each stock vary with its own size and book-to-market *and* with the business cycle (default spread). Risk-adjusted returns are then regressed cross-sectionally on characteristics; under exact pricing the characteristic slopes should be zero.

Findings:
1. Constant-beta CAPM, CCAPM, Fama–French (FF3), and their augmented versions fail on all anomalies.
2. **Conditional FF3 with betas scaled by Size, BM and the default spread absorbs the size and value effects** in individual stocks (supporting a risk-based reading versus Daniel–Titman).
3. **Turnover and momentum survive every model**, including FF3 + Pástor–Stambaugh liquidity + WML with betas also scaled by turnover and past return.
4. **Momentum disappears only when alpha is allowed to vary with macro variables**: momentum is a business-cycle-related *mispricing* component, not explained by any tested risk model. Turnover's effect gets *stronger* after this adjustment.

Methodological novelty (per the authors): first cross-sectional test on single stocks with betas depending jointly on firm characteristics and macro state — previous work (Ferson–Harvey) did one or the other, and on portfolios. Individual stocks avoid portfolio-formation data snooping (Lo–MacKinlay) and information loss.

## Setup

**Conditional pricing (eqs. 1–3).** $R_{jt}=E_{t-1}R_{jt}+\sum_k\beta_{jk,t-1}f_{kt}+e_{jt}$ with exact pricing $E_{t-1}R_{jt}-R_{Ft}=\sum_k\beta_{jk,t-1}\lambda_{k,t-1}$. With traded factors $F_{kt}=f_{kt}+\lambda_{k,t-1}$, the risk-adjusted return is
$$
R^*_{jt}=R_{jt}-R_{Ft}-\sum_k\hat\beta_{jk,t-1}F_{kt}.
$$
This assumes the zero-beta rate equals $R_F$ and factor premia equal factor excess returns — hence non-traded factors (labor income, consumption) must be replaced by mimicking portfolios.

**Beta law (eq. 7)** for one factor and state variable $z$ (default spread):
$$
\beta_{j,t-1}=b_{j1}+b_{j2}z_{t-1}+(b_{j3}+b_{j4}z_{t-1})\,\mathrm{Size}_{j,t-1}+(b_{j5}+b_{j6}z_{t-1})\,\mathrm{BM}_{j,t-1},
$$
motivated by Gomes–Kogan–Zhang (2003): size proxies growth-option risk, BM risk of assets in place. First pass (eq. 8), per stock, full sample, OLS:
$$
r_{jt}=\alpha_j+b_{j1}r_{mt}+b_{j2}z_{t-1}r_{mt}+b_{j3}\mathrm{Size}_{j,t-1}r_{mt}+b_{j4}z_{t-1}\mathrm{Size}_{j,t-1}r_{mt}+b_{j5}\mathrm{BM}_{j,t-1}r_{mt}+b_{j6}z_{t-1}\mathrm{BM}_{j,t-1}r_{mt}+u_{jt},
$$
with interaction blocks per factor in multifactor models. Then $R^*_{jt}=\hat\alpha_j+\hat u_{jt}$ (intercept retained). Four nested specs in every table: unscaled; Size+BM; def only; (Size+BM)×def. Because $\mathrm{Size}_j$, $\mathrm{BM}_j$ are firm-specific, these scaled terms are **not** extra common factors (unlike Shanken/Ferson–Harvey/Lettau–Ludvigson scaling).

**Second pass (eqs. 4–5).** Monthly $R^*_{jt}=c_{0t}+\sum_m c_{mt}Z_{mj,t-1}+e_{jt}$, $\hat c_t=(Z'Z)^{-1}Z'R^*_t$, Fama–MacBeth averages. Using $R^*$ (BCS 1998; Shanken 1992) addresses errors-in-variables from estimated betas on the RHS. $t$-stats: Shanken correction (homoskedastic) and Jagannathan–Wang (1998) correction (heteroskedastic); JW $t$'s are typically *larger* in absolute value. JW (1998) also show that under misspecification characteristic $t$-stats diverge, which justifies the test.

**Characteristics** (cross-sectionally demeaned, lagged two months): SIZE = log market cap ($bn); BM = log book-to-market (Dec $t-1$ accounting matched July $t$–June $t+1$; winsorized at 0.5/99.5%); NYTURN and NASDTURN = log turnover separately for NYSE-AMEX and NASDAQ (NASDAQ volume inflated by interdealer trades); RET2-3, RET4-6, RET7-12 = cumulative returns over months $t-2..t-3$, etc. (skip month); NASDAQ dummy. All coefficients ×100.

**Screens.** Current and prior 36 months of returns, size and turnover at $t-2$, Compustat BM; first two Compustat years dropped (survival bias). Quarterly tests need ≥36 obs. Robust to 20–72-month minimum histories (72 matters for the most general spec).

**Factor menus.** CAPM; FF3; FF3 + traded Pástor–Stambaugh liquidity proxy (VW high-minus-low liquidity-beta stocks, not the non-traded innovation); FF3 + WML (Ken French); Jagannathan–Wang-style market + labor-income growth, $R^{\text{labor}}_t=(L_{t-1}+L_{t-2})/(L_{t-2}+L_{t-3})$, $L$ = NIPA personal income minus dividends per capita; linear CCAPM (quarterly, 150 quarters 1964:Q3–2001:Q4); FF3 + liquidity + WML. Mimicking portfolios (eqs. 9–10): $f_t=a+b'B_t(+c'z_{t-1})+\epsilon_t$, mimicker $=\hat a+\hat b'B_t$; base assets = six FF size/BM portfolios, BAA–AAA return spread, long Treasury–T-bill spread (Lamont 2001; Vassalou 2002).

**Descriptives (Table 1).** Mean monthly excess return 0.85% (NYSE-AMEX 0.76%); mean cap $0.87bn ($1.38bn); turnover NYSE-AMEX mean 4.40% / median 2.94%, NASDAQ 8.73% / 4.58%; mean BM 1.43 (1.46). Raw excess-return FM regression: SIZE −0.164 ($t$=3.51), BM 0.177 (3.35), NYTURN −0.092 (1.82), NASDTURN −0.111 (1.26), RET2-3 0.526 (1.86), RET4-6 0.705 (3.01), RET7-12 0.846 (6.07); $\bar R^2$ 5.18% (NYSE-AMEX 5.59%).

## Main results

All numbers: full sample (NYSE-AMEX+NASDAQ), monthly, JW-corrected $t$ in brackets unless noted. The text layer drops minus signs; signs below follow the paper's discussion (size, turnover negative; BM, momentum positive); where the sign of an insignificant coefficient cannot be recovered, the magnitude is shown as $|\cdot|$.

**CAPM (Table 2).** Nothing is absorbed. Unscaled → fully scaled: SIZE −0.155 [3.34] → −0.141 [3.14]; BM 0.183 [3.80] → 0.136 [3.02]; NYTURN −0.124 → −0.113 [3.22]; NASDTURN −0.187 [2.84] → −0.187 [2.60]; RET7-12 0.822 [6.44] → 0.858 [7.25]. $\bar R^2$ 4.42% → 4.26%. Scaling market beta by Size/BM does *not* mechanically remove the Size/BM slopes.

**FF3 (Table 3) — the main result.**

| | Unscaled | Size+BM | def | (Size+BM)·def |
|---|---:|---:|---:|---:|
| SIZE | −0.099 [3.74] | −0.065 [2.44] | −0.086 [3.14] | −0.047 [1.93] |
| BM | 0.096 [2.88] | 0.052 [1.76] | 0.069 [2.25] | 0.008 [0.31] |
| NYTURN | −0.123 [3.62] | −0.113 [3.52] | −0.122 [3.60] | −0.115 [4.08] |
| NASDTURN | −0.106 [2.39] | −0.083 [1.86] | −0.099 [2.04] | −0.087 [2.07] |
| RET2-3 | 0.639 [2.75] | 0.834 [3.76] | 0.557 [2.40] | 0.859 [3.78] |
| RET4-6 | 0.755 [4.45] | 0.880 [5.62] | 0.755 [4.75] | 0.902 [5.77] |
| RET7-12 | 0.742 [5.95] | 0.796 [7.17] | 0.716 [5.82] | 0.768 [7.38] |
| $\bar R^2$ (%) | 2.43 | 2.25 | 2.38 | 2.23 |

Unscaled FF3 already halves the CAPM $\bar R^2$ (4.42 → 2.43). Default spread alone does little; firm-level scaling does the work. NYSE-AMEX only: fully scaled SIZE |0.012| [0.63], BM 0.003 [0.12], $\bar R^2$ 2.62 → 2.26%, while momentum and turnover become *larger* (RET7-12 0.972 [8.53], NYTURN −0.143 [5.06]). Conditioning FF3 betas on past 12-month return instead of Size/BM does *not* capture size/value (unreported).

**Beta dynamics (Fig. 1).** Average conditional MKT, SMB, HML loadings vary substantially; correlation with an NBER recession dummy is 0.19 (MKT beta) and 0.30 (SMB beta), both significant — betas rise in recessions.

**FF3 + liquidity (Table 4).** Unscaled $\bar R^2$ unchanged at 2.43; fully scaled 2.03%. Turnover slopes are *larger* than without the factor: NYTURN −0.109 [4.38], NASDTURN −0.119 [3.76]; RET2-3/4-6/7-12 0.783 [3.40], 0.983 [6.42], 0.776 [8.20]. A liquidity-risk factor does not price a liquidity-level characteristic; a high-minus-low turnover factor did worse (footnote).

**FF3 + WML (Table 5).** Fully scaled: RET2-3 0.754 [3.21], RET4-6 0.717 [5.31], RET7-12 0.666 [6.72]; SIZE |0.015| [0.67], BM 0.000 [0.01]; NYTURN −0.108 [3.96]; NASDTURN loses significance (even unscaled, 0.048 [1.02]); $\bar R^2$ 2.06%. Holding WML exposure does not remove characteristic momentum. (NYSE-AMEX fully scaled column shows large Shanken-vs-JW discrepancies, e.g. RET2-3 1.033 with $t$=1.84 Shanken vs 3.50 JW.)

**Labor-income model (Table 6).** Worse than FF3: fully scaled SIZE −0.106 [2.65], BM 0.137 [3.33], $\bar R^2$ 3.99% (unscaled 4.20%). On NYSE-AMEX, scaling absorbs size (SIZE [1.55]) but not value (BM 0.147 [3.61]).

**CCAPM (Table 7, quarterly).** Fails badly: $\bar R^2$ 18.12/18.98/14.90/17.40%; size effect *reverses* (positive, $t$≈19–27), BM, turnover and momentum all strongly significant. Scaling by Lettau–Ludvigson $cay$ (unreported) does not help at the stock level, in contrast to their 25-portfolio results; footnote notes $cay$ predictive power relies on look-ahead in its construction.

**Most general model (Table 8).** FF3 + liquidity + WML, loadings scaled by Size, BM, turnover, 12-month return and their interactions with def (up to 10 terms per factor). Lowest $\bar R^2$ of all, 1.55%; |SIZE| 0.008 [0.50], |BM| 0.026 [1.27]; but NYTURN −0.079 [3.98], RET2-3 0.772 [4.15], RET4-6 0.669 [6.04], RET7-12 0.542 [7.34]; NASDTURN −0.043 [1.89]. Setting $X=Z$ (all characteristics in beta, unreported) gives the same conclusion.

**Time-varying alpha (eq. 11, Table 9).** First pass adds $\alpha_{j1}'BC_{t-1}$, with BC = dividend yield, default spread, term spread, 3-month T-bill yield, to conditional FF3. Dependent variable becomes $\hat\alpha_{j0}+\hat u_{jt}$, i.e. mispricing purged of its business-cycle component.

| Fully scaled column | Coef | JW $t$ |
|---|---:|---:|
| RET2-3 | −0.423 | 1.21 |
| RET4-6 | −0.095 | 0.40 |
| RET7-12 | 0.370 | 1.89 |
| SIZE | −0.285 | 10.36 |
| BM | −0.175 | 4.29 |
| NYTURN | −0.311 | 10.05 |
| NASDTURN | −0.787 | 15.79 |
| $\bar R^2$ | 2.37% | |

Momentum is gone (RET2-3 is significantly *negative* in the Size+BM and def-only columns, e.g. −0.694 [2.06]). Turnover slopes are more than 2× (NYSE) and 8× (NASDAQ) their Table 3 values; BM flips to negative (value premium is business-cycle related, cf. Liew–Vassalou). Using the default spread alone removes RET2-3 and RET4-6 but RET7-12 stays positive though less significant. Reported robust (qualitatively, untabulated) to quarterly frequency, NYSE-AMEX only, CAPM and FF3+liquidity. Authors' reading: momentum payoffs vary with the business cycle — possibly an undiscovered macro risk factor — but explicitly "this in itself does not suggest that momentum is explained within a rational asset pricing model"; liquidity is more a trading/market-design phenomenon.

## Robustness / caveats

- **Look-ahead:** first-pass betas are estimated on each stock's full sample; authors cite Fama–French (1992) and "a handful of random cases" as evidence this doesn't matter — not a systematic out-of-sample check.
- Many robustness claims are untabulated: other predictors (dividend yield, term spread, T-bill) instead of default spread, $cay$ scaling, alternative mimicking-portfolio base assets incl. industries, $X=Z$, NYSE-AMEX for Tables 8–9.
- Default spread is described as BBB–AAA *yield* (table notes) vs Moody's BAA–AAA in prose; the base-asset default *return* spread is a different series.
- "Explained" means failing a 5% test: conditional FF3 SIZE still has $t$=1.93 (Shanken 1.80). Low $\bar R^2$ does not exclude constant pricing errors unrelated to the characteristics (the authors say so).
- Mimicking portfolios add estimation error; failures of labor-income and CCAPM models are joint tests of the model and the spanning quality of eight base assets.
- Table notes cite Shanken (1990) for the standard-error correction while the text cites Shanken (1992); the introduction says the sample starts August 1964 vs July 1964 in the data section and tables.

## Critique

- $\bar R^2$ comparisons across models are informal: the dependent variable changes with each first-pass model, so both numerator and denominator move.
- The flexible beta law (6 coefficients per factor, more in Table 8) fitted on full histories gives the first pass much room to absorb characteristic-related return variation in-sample; that conditional FF3 still cannot touch momentum while it can absorb size/value is the informative contrast. Conversely, the CAPM result shows the scaling is not mechanically sufficient.
- Table 9 subtracts a fitted, macro-predictable alpha; it relocates momentum into a *predictable mispricing* component rather than explaining it. Size, BM and turnover slopes simultaneously become much larger, so Table 9 is a decomposition, not a better pricing model.
- The liquidity test pits a liquidity-*risk* factor against a liquidity-*level* characteristic (acknowledged); turnover also proxies for other things (attention, disagreement).
- Sign information is lost in the PDF text layer; any automated extraction of these tables needs visual verification.

## Relevance for practice

- **Factor exposure ≠ characteristic exposure.** A portfolio neutral to WML (or to a liquidity factor) still carries characteristic momentum and turnover premia. Risk models built on factor loadings will not neutralize characteristic-based alpha; characteristic-based neutralization and loading-based neutralization are different operations.
- **Conditional betas matter for size/value attribution.** Letting loadings depend on firm Size/BM and the credit spread (betas, especially MKT and SMB, rise in recessions) removes much of what looks like size/value alpha under static FF3 — relevant for performance attribution and for not paying "alpha" fees for conditional beta.
- **Momentum timing.** Momentum's residual premium co-moves with dividend yield, default/term spreads and the T-bill yield; this supports macro-conditioned momentum exposure (the companion Avramov–Chordia 2006 JFE "Predicting Stock Returns" paper builds portfolios on exactly this). Use point-in-time macro data; the paper itself is in-sample.
- **Turnover/illiquidity** remains a robust negative predictor unrelated to the cycle — but no transaction-cost analysis is provided, and low-turnover premia are costly to harvest.
- **Testing template:** BCS-style two-pass with risk-adjusted returns, demeaned lagged characteristics, Shanken and JW corrections — a reusable recipe for testing whether a new signal survives a given risk model at the stock level.
