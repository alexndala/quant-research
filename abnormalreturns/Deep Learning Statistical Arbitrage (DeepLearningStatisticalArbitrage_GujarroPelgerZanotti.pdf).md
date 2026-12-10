# Deep Learning Statistical Arbitrage

**Jorge Guijarro-Ordonez, Markus Pelger, Greg Zanotti · 2024 (working paper; draft Jan 9, 2024, first draft Mar 15, 2019; SSRN 3862004) · unpublished draft · 75 pp. · Source file `Finance/DeepLearningStatisticalArbitrage_GujarroPelgerZanotti.pdf` ([PDF](../../Finance/DeepLearningStatisticalArbitrage_GujarroPelgerZanotti.pdf)) · Data: CRSP daily returns 1978–2016 for roughly the 550 largest US stocks; 46 characteristics from Chen–Pelger–Zhu (2022); residuals from 1998, out-of-sample trading Jan 2002–Dec 2016**

*The filename misspells the first author ("Gujarro"). Printed page numbers are one below PDF page numbers.*

## Claim / contribution

- **Framework.** Any stat-arb strategy splits into three parts: (1) *arbitrage portfolios*, the residuals of a factor model, each one a stock against a factor-mimicking basket; (2) a *signal* $\theta$, a time-series map of each residual's recent price path; (3) an *allocation* $g$ from signal to weight. The authors estimate $\theta$ and $g$ **jointly**, pooled across all residuals, by maximizing the portfolio's out-of-sample-style Sharpe ratio rather than a prediction loss.
- **Model.** IPCA residuals feed a CNN plus Transformer filter and then a feedforward allocation. On IPCA-5 residuals the gross out-of-sample Sharpe is **4.16** (mean 8.7%, volatility 2.1% at unit gross exposure). That is about **2×** Fourier+FFN (1.90) and **4×** the Avellaneda–Lee / Yeo–Papanicolaou OU-threshold rule (0.97).
- **What matters.** The **signal extractor dominates**. Once $K\approx5$, the factor model hardly matters: FF5 3.21, PCA5 3.36, IPCA5 4.16. A flexible allocation on a poor signal does not help (OU+FFN ≤ OU threshold). An FFN on the raw path does not help either: 1.55 against 4.16.
- **Economics.** Profits are almost orthogonal to FF5 plus momentum and both reversal factors ($\alpha\approx\mu$, $R^2$ 1–10%) and to the IPCA factors ($R^2=0.02$). Half the Sharpe ratio decays within about a week. With **5 bp transaction cost and 1 bp/day short-holding cost** built into training, net Sharpe falls to **0.94–1.24** (IPCA).

## Setup

**Residual portfolios.** With $R_{n,t}=\beta_{n,t-1}^\top F_t+\epsilon_{n,t}$ and traded or mimicking factors $F_t=w_{t-1}^{F\top}R_t$,
$$\epsilon_t=\big(I-\beta_{t-1}w_{t-1}^{F\top}\big)R_t=\Phi_{t-1}R_t ,$$
so each residual is a tradable long-short portfolio. All estimates are rolling and out of sample.
- **Fama–French** ($K=1,3,5,8$): CAPM; FF3; FF5; FF5 plus momentum, short-term reversal and long-term reversal. Betas come from 60-day rolling regressions.
- **PCA** ($K=1,\dots,15$): factors from the 252-day correlation matrix (as in Avellaneda–Lee), betas from 60-day regressions.
- **IPCA** ($K=1,\dots,15$): $\beta_{t-1}=Z_{t-1}\Gamma$ on rank-transformed lagged characteristics. $\Gamma$ is re-estimated **annually on 240 months** of monthly data, so no per-stock daily beta regression is needed.
- $K=0$ means trading raw excess returns.

**Universe.** Stocks with prior-month market cap above 0.01% of total market cap (the Kozak–Nagel–Santosh filter), about 550 names, roughly the S&P 500. Each rolling window drops at most 2% of names for missing data. About 0.1% of stock-days are skipped because the next-day return is missing.

**Signal input.** The cumulative residual path over $L=30$ days, $x=\big(\epsilon_{t-30},\ \epsilon_{t-30}+\epsilon_{t-29},\ \dots,\ \sum_{l=1}^{30}\epsilon_{t-30-1+l}\big)$, re-anchored in every window.

**Objective.** Residual weights $v_{t-1}=g(\theta(x))$ map to stock weights $w^R_{t-1}=\Phi_{t-1}^\top v_{t-1}/\|\Phi_{t-1}^\top v_{t-1}\|_1$. Training then solves
$$\max_{g,\theta}\ \frac{E[w^{R\top}_{t-1}R_t]}{\sqrt{\operatorname{Var}(w^{R\top}_{t-1}R_t)}}\quad\text{or}\quad \max_{g,\theta}\ E[\cdot]-\gamma\operatorname{Var}(\cdot),\ \gamma=1 .$$
The L1 normalization is the only leverage control. There is no dollar-neutrality or position cap.

**Signal and allocation models.**

| Model | Signal $\theta$ | Allocation $g$ |
|---|---|---|
| OU + threshold | AR(1) on $x$: $\hat\kappa=-\log\hat b$, $\hat\mu=\hat a/(1-\hat b)$, $\hat\sigma/\sqrt{2\hat\kappa}=\sqrt{\hat\sigma_e^2/(1-\hat b^2)}$, plus $R^2$ | Short if $(x_L-\hat\mu)/(\hat\sigma/\sqrt{2\hat\kappa})>1.25$, long if $<-1.25$, only when $R^2>0.25$ (chosen from {1, 1.25, 1.5} × {0.25, 0.5, 0.75}) |
| Fourier + FFN | 30 real FFT coefficients (an invertible change of basis) | FFN with layers 16-8-4, ReLU, dropout 0.25 |
| FFN (ablation) | raw $x$ | same FFN |
| OU + FFN (ablation) | 4-dimensional OU signal | FFN with layers 4-4-4, sigmoid |
| **CNN + Transformer** | 2-layer 1-D CNN with $D=8$ filters, kernel 2 (3-day receptive field), instance normalization and an input skip connection. Then a 1-layer transformer with $H=4$ heads of dimension 2, where only the last position's query attends: $h_i=\sum_l \alpha_{i,l}V_{l,i}$, $\alpha_{i,\cdot}=\text{softmax}(K_L\cdot Q_\cdot)$ | Position-wise FFN (hidden width 16, dropout 0.25) on $h_L\in\mathbb R^8$ |

**Training.** A rolling 1,000-day window, re-estimated every 125 days, split into eight consecutive 125-day batches. Adam with learning rate 0.001, 100 epochs, PyTorch. A full run takes under 7 hours on two Titan V GPUs. Hyperparameters were chosen on 1998–2001 IPCA-5 residuals (train 750 days, validate 250 days). All 16 grid points gave validation Sharpe 3.5–4.2, and the most parsimonious was kept (Table A.III). Annualization: $\mu=252\bar r$, $\sigma=\sqrt{252}\,\text{sd}(r)$.

## Main results

**Table 1 (gross, Sharpe objective, 2002–2016).**

| | FF SR / μ / σ | PCA SR / μ / σ | IPCA SR / μ / σ |
|---|---|---|---|
| $K=0$ (raw returns), CNN+Trans | 1.64 / 13.7% / 8.4% | same | same |
| CNN+Trans, $K=1$ | **3.68** / 7.2% / 2.0% | 2.74 / 15.2% / 5.5% | 3.22 / 8.7% / 2.7% |
| CNN+Trans, $K=5$ | 3.21 / 4.6% / 1.4% | 3.36 / 14.3% / 4.2% | **4.16 / 8.7% / 2.1%** |
| CNN+Trans, $K=15$ | n/a | 2.30 / 7.6% / 3.3% | 4.17 / 8.4% / 2.0% |
| Fourier+FFN, $K=5$ | 1.66 / 3.1% / 1.8% | 1.98 / 12.4% / 6.3% | 1.90 / 7.7% / 4.1% |
| OU+Thresh, $K=5$ | 0.38 / 0.9% / 2.3% | 0.73 / 4.4% / 6.1% | 0.97 / 3.8% / 4.0% |
| FFN on raw path, $K=5$ (Table A.IX) | 1.32 / 2.3% / 1.7% | 1.42 / 9.8% / 6.9% | 1.55 / 7.3% / 4.7% |
| OU+FFN, $K=5$ (Table A.IX) | 0.17 / 0.2% / 1.2% | 0.68 / 4.7% / 7.0% | 0.66 / 4.2% / 6.3% |

- **CNN+Trans gains come from lower volatility.** Its mean is close to Fourier+FFN's (IPCA5 8.7% vs 7.7%), but its volatility is half (2.1% vs 4.1%).
- **Factor-model choice.** On FF residuals, *more* factors lower Sharpe (3.68 at $K=1$ to 2.49 at $K=8$), and PCA peaks at $K=3$. Only IPCA is flat to rising. PCA residual strategies carry much higher mean and volatility at the same gross exposure.
- **Alphas (Table 2, FF8 regression).** IPCA5: $\alpha=8.3\%$, $t_\alpha=16$, $R^2=3.9\%$. PCA5: 14.1% ($t=13$, $R^2=1.3\%$). FF5: 4.5% ($t=12$, $R^2=2.3\%$). On raw returns, $\alpha=11.6\%$ ($t=6.4$) with $R^2=30.3\%$. OU+Thresh alphas are not significant at 1% on FF and PCA residuals. $t_\mu\approx \text{SR}\sqrt{15}$ throughout, consistent with i.i.d. daily returns; no HAC adjustment is mentioned.
- **Mean-variance objective (Tables 3–4, $\gamma=1$).** CNN+Trans PCA5 earns 19.6% at 7.1% volatility (SR 2.75); IPCA5 earns 18.2% at 5.7% (SR 3.21; $\alpha=16.7\%$, $t=12$, $R^2=16\%$). Under this objective Fourier+FFN becomes unstable: on PCA residuals volatility runs as high as 93% ($K=3$) and SR 0.34–0.67.
- **Unconditional residual means (Tables A.VI–VII).** An equal-weighted residual portfolio earns ≤1% per year once $K\ge3$. PCA residuals show small but significant FF8 alphas (0.4–0.7%, $t$ 3.8–4.5). The EW IPCA residual portfolio has an FF8 $R^2$ of **84–89%**, so IPCA on large caps leaves a large FF-type common component in its residuals.
- **Diversification (Table A.VIII).** Correlations are 0.2–0.45 across factor families and up to 0.84 within IPCA ($K=5$ vs 10). An ex post mean-variance blend of FF5, PCA5 and IPCA5 (weights about 0.15 / 0.15 / 0.7) reaches SR 4.52. That blend is in-sample.
- **Stability.** A 60-day lookback gives IPCA5 3.90 and IPCA15 4.24 (Table 5). Training once and freezing the model gives IPCA5 2.09 for a 4-year fit and 2.64 for an 8-year fit (Table 7), still above rolling Fourier/OU. Architecture perturbations give IPCA5 3.77–4.35 (Table A.V). Figure 5: the CNN+Trans equity curves are nearly monotone, and the 2007 quant quake and the 2011–12 quant drawdown are barely visible.
- **Trading frictions (Table 9 / A.X; trained on returns net of $0.0005\|w_{t-1}-w_{t-2}\|_1+0.0001\|\min(w_{t-1},0)\|_1$):**

| $K$ | IPCA SR / μ / σ (Sharpe obj.) | IPCA SR (MV obj.) | PCA SR / μ / σ (Sharpe obj.) |
|---|---|---|---|
| 0 | 0.52 / 8.5% / 16.3% | 0.22 | 0.52 / 8.5% / 16.3% |
| 3 | **1.24** / 6.6% / 5.4% | 1.16 | 0.90 / 5.7% / 6.3% |
| 5 | 1.11 / 5.5% / 5.0% | 1.02 | 0.81 / 4.5% / 5.6% |
| 10 | 0.98 / 5.1% / 5.2% | 1.04 | −0.08 / −0.4% / 4.8% |
| 15 | 0.94 / 4.8% / 5.1% | 1.02 | **−0.87** / −3.7% / 4.3% |

  FF residuals are excluded because the French-library factors are traded in a broader universe. In training, the lagged allocation is fed in as an input and approximated by the previous epoch's output. Evaluation is computed exactly and sequentially.
- **Turnover and shorts (Figs 6–7).** Without the penalty, daily turnover $\|\Delta w\|_1$ stays around **1.0–1.3** for the whole sample. With the penalty it falls from about 0.9 (2002) to about 0.2–0.3 (2016). The short share of gross exposure stays near 0.5 without the penalty. With it, the short share drifts from 0.5 to about **0.33** by 2016, rising temporarily in 2008 and late 2015.
- **Concentration (Figs 8–9).** Weights look roughly normal, mostly within ±0.5%, and track industry population shares to within 20%. Keeping only the top $p$ of $|w^R|$: SR ≈3.2 at 20%, **≈2 at 10%**, ≈1.3 at 5% (about 25 stocks, mean about 14%), ≈0.6 at 1%. Sparsifying residual weights instead keeps a similar Sharpe with about 2× the mean.
- **Simple reversal benchmark (Fig. 11).** A 20/80 quintile sort on lagged IPCA5 residuals reaches SR ≤0.3, best at 1–2-week lags.
- **Persistence (Fig. 12).** Holding the daily weights for $B$ days in overlapping books gives a Sharpe half-life of about 7 days, SR >1 at 22 days, and about 1.5 when retrained for that horizon. Non-overlapping books give SR about 0.5 at 22 days.
- **Interpretation (Sec. 3.15, model frozen after 8 years).** CNN filters resemble up-trends, down-trends and reversals; the flat filter carries negligible gradient. Head 4 ("negative reversal") fires on recent troughs, focusing on the last ~10 days. Head 3 ("early reversal") fires on peaks early in the window. So the policy reacts fast to down-moves and slowly to up-moves ("escalator up, elevator down"). Gradient importance is spread over all of the first 27 days and is higher for the most recent 14.

## Robustness / caveats

- **The gross table is not tradeable.** My arithmetic: unpenalized turnover of about 1.1/day at 5 bp costs about $0.0005\times1.1\times252\approx14\%$ a year, against an 8.7% gross mean. So the headline 4.16 strategy would **lose money net**; its break-even cost is about 3 bp per unit turnover. The economically relevant number is the separately trained friction-aware **SR ≈1.1**, i.e. 5.5% a year at 5% volatility.
- **The net strategy drifts net long.** With a short share of about 0.33, net exposure is roughly +0.33 of gross by 2016. **No factor regression is reported for the friction-aware strategies**, so part of the post-2009 net return could be market beta. The orthogonality claims apply only to the gross strategies.
- **Net performance is episodic.** Figure A.7 (IPCA5, net) goes from 1.0 to about 1.35 in 2002–04, is flat 2004–08, jumps in 2009–10, and is flat to down after 2014. This conflicts with the conclusion's "non-declining profitability over time". Appendix C.8 itself reports falling residual volatility and argues that profits are approaching the limits of arbitrage after costs.
- **Execution timing.** Weights use residuals through the $t-1$ close and earn the close-to-close return $t-1\to t$. That implicitly assumes execution at the very close that formed the signal, with no delay test. Fig. 12 suggests the edge is extremely short-lived. From the plot (approximate), the overlapping mean falls from 8.7% at $B=1$ to about 6% at $B=2$, which implies weights lagged one day earn only about 3–4% a year. A one-day delay could remove more than half of the gross mean, and bid–ask bounce in CRSP closes would inflate exactly this lag-0 component.
- **Cost model is thin.** Costs are flat 5 bp and 1 bp/day for every stock and date: no market impact, no spread variation (2002 large-cap spreads were far wider than 2016), no hard-to-borrow names, no locate failures. Factor-hedge legs are not re-optimized for cost. The authors list four reasons why their net numbers are a lower bound. The missing impact and time variation push the other way.
- **Sample.** It ends December 2016, with no 2017–2023 out-of-sample period, despite the 2024 draft date. Delisting returns are not discussed. The universe is reselected monthly from the prior month's cap, which is fine.
- **Mild selection.** Hyperparameters were tuned on IPCA-5, which is also the headline cell. Table A.IV's alternative networks are described as "best performing … on 2002–2016", i.e. picked on the test period. They are only used for robustness, but the wording is a red flag. Many $K$ × family × model cells are reported with no multiple-testing adjustment. However, $t$-stats of 12–16 would survive any reasonable correction.
- **Small inconsistencies.** The main text calls attention "scaled dot-product" but the appendix formula is unscaled. The intro's "20% mean while respecting short-selling constraints" really refers to the L1 leverage normalization under the MV objective; there is no short-sale constraint. The OU mapping needs $0<\hat b<1$, while the paper states only $b<1$.

## Critique

- **The decomposition is useful; the attribution is weaker than claimed.** The CNN+Trans model differs from Fourier+FFN in architecture, parameter count, normalization *and* training dynamics, so "the signal is what matters" is shown only for these specific baselines. The cleanest evidence is the ablation: an FFN on the raw path (1.55) loses to the same FFN on FFT coefficients (1.90). An invertible change of basis helps a small network, which says more about sample efficiency than about economic signal.
- **Low volatility drives the Sharpe.** SR 4 comes from 2% volatility on unit gross exposure with 8.7% mean, which is a very diversified daily reversal-and-trend book across about 550 names. Volatility that low is exactly what makes the strategy cost-sensitive. Stated another way, the gross alpha per unit turnover is about 3 bp.
- **What the model learns.** Interpretation (fast reaction to recent troughs, Sharpe half-life of about a week, mean concentrated at lag 0–2) points to an enriched **short-term residual reversal** with trend conditioning, consistent with liquidity provision. A naive residual quintile sort gets only SR 0.3, so the nonlinearity and the joint cross-sectional normalization add real value. Even so, the economic source is the classic residual-reversal and liquidity-provision trade (Avellaneda–Lee), not a new anomaly.
- **IPCA's edge may partly be a hedge artifact.** EW IPCA residuals load 85–89% on FF8 factors, and the CNN+Trans IPCA strategies have higher FF8 $R^2$ (4–10%) than the FF and PCA versions. The "best" residual definition is therefore the *least* factor-clean one. The ranking FF8 < FF1 on FF residuals also hints that over-hedging with noisy 60-day betas destroys signal.
- **The paper's own story is about the past.** Falling residual volatility, the net equity curve and turnover collapsing to about 0.25/day all suggest the opportunity in mega-caps was largely gone by 2014–16.

## Relevance for practice

- **Architecture template.** Pool one policy across residuals; feed cumulative-residual windows; optimize Sharpe directly with costs *inside* the loss and the lagged position as an input. This is a reusable, cheap design (hours on old GPUs). Instance-normalizing each window makes it scale-free across names.
- **Run it net from the start.** Train with costs, check delay-1 and delay-2 execution, use stock-specific spread and borrow models, and regress the *net* strategy on factors, including the market. Expect large-cap net Sharpe around 1, not 4, with returns concentrated in high-dispersion regimes (2008–10).
- **Residual choice.** Use a handful of factors ($K\approx3$–5). PCA residuals give higher mean and volatility, IPCA the smoothest returns. Blending families diversifies (correlations 0.2–0.45), but weight the blend out of sample.
- **Sparsity.** Trading only the top 10–20% of weights keeps SR 2–3 gross. Combined with cost-aware training, that is the obvious route to capacity and lower costs, though the paper does not test it net.
- **Related.** Avellaneda–Lee (2010), Yeo–Papanicolaou (2017), Kelly–Pruitt–Su IPCA (2019), Chen–Pelger–Zhu (2022) on deep SDFs, He et al. (2022) on residual reversal sorts, Krauss et al. (2017), Gatev–Goetzmann–Rouwenhorst (2006) on pairs trading. In the vault, compare the weak-signal/ML-prediction view in [Can Machines Learn Weak Signals?](<Can Machines Learn Weak Signals? (LearningWeakSignals_ShenXiu_2024.pdf).md>).
