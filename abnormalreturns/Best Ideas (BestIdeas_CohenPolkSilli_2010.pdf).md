# Best Ideas

**Randolph B. Cohen, Christopher Polk, Bernhard Silli · 2010 (working paper; first draft Nov 2005, this draft May 1, 2010) · unpublished draft · 54 pp. · Source file `Finance/BestIdeas_CohenPolkSilli_2010.pdf` ([PDF](../../Finance/BestIdeas_CohenPolkSilli_2010.pdf)) · Data: Thomson Reuters US equity mutual fund holdings 1984–2007, CRSP NYSE/AMEX/NASDAQ returns, monthly test returns Jan 1985–Dec 2007**

*The library also holds `BestIdeas_CohenPolkSilli_2009.pdf`, an earlier version of the same paper. Printed page numbers are two below PDF page numbers.*

## Claim / contribution

- Use portfolio weights to back out each manager's highest-conviction stock, the "best idea". These stocks beat the market and the rest of the same manager's holdings by about **1.2–2.6% per quarter**, depending on the benchmark (this is three times the monthly alphas, 0.40–0.88%). The rest of the portfolio shows no significant outperformance.
- The outperformance does not reverse within 12 months. It is concentrated in **illiquid** and **unpopular** (few other managers hold them with conviction) stocks, and in best ideas of **concentrated** funds.
- Interpretation: managers *can* pick stocks. Fund-level underperformance comes from **over-diversification** driven by asset gathering (Berk–Green), regulation and litigation risk, manager career risk, and investors who judge funds by standalone Sharpe ratios or Morningstar ratings. A stylized decentralized-allocation model argues investors would gain if managers concentrated more.
- The test is of manager information **at the true holdings date**. It is not an outsider's public-filing strategy, and no fees or trading costs are deducted.

## Setup

**Reverse-engineering conviction.** A mean–variance manager solves $\max_{w}\,w^\top\mu-\frac{k}{2}w^\top\Omega w$, so $\mu_f=k\Omega w_f$. With the same $k$ for the market, $\mu_M=k\Omega w_M$, the manager's subjective CAPM alpha vector is
$$\alpha_f=\mu_f-\mu_M=k\,\Omega\,(w_f-w_M).$$
A single-factor covariance $\Omega=D+\sigma_M^2\beta\beta^\top$ with $D=\operatorname{diag}(\sigma^2_{\epsilon,i})$, together with the assumption that the fund's beta equals the market's ($\beta^\top(w_f-w_M)=0$), gives
$$\alpha_{if}^{\text{market}}=k\,\sigma^2_{\epsilon,i}\,(w_{if}-w_{iM}),\qquad \text{best}_f=\arg\max_i \alpha_{if}.$$
A given overweight therefore signals more conviction in a high-idiosyncratic-*variance* stock. Figure 2 shows that a 2% tilt in 2000 counts as more conviction than a 2% tilt in 1997, because idiosyncratic volatility rose in between.

**Four scores.** (1) *market alpha* $\sigma^2_{\epsilon,i}(w_{if}-w_{iM})$; (2) *portfolio alpha* $\sigma^2_{\epsilon,i}(w_{if}-w_{ifV})$, where $w_{ifV}=MC_i/\sum_{j\in H_f}MC_j$ is the value weight among the stocks the fund holds. The authors motivate (2) with a manager who picks a "good" set $G$ and then maximizes Sharpe long-only within $G$; for that manager the portfolio score recovers the subjective alpha ranking. (3)–(4) are the raw *market tilt* and *portfolio tilt*, without the variance multiplier. $\sigma^2_{\epsilon,i}$ is the "most recent estimate" of CAPM residual variance. **The estimation window and frequency are not specified**, which is a material gap for replication because the score multiplies this estimate directly.

**Selection.** Take the maximum score within each fund, then keep only funds whose maximum is in the **top 25%** across funds each quarter (to drop closet indexers). This is not the same as taking the top quartile of all pooled positions.

**Sample.** US domestic equity funds with TNA above \$5m and at least 5 holdings; index, tax-managed and international funds excluded; holdings disclosed within the past 6 months. The sample grows from 421 funds (\$56bn) at end-1984 to 1,348 funds (\$2.54tn) at end-2007, peaking at 2,305 in 1998–99. Mean holdings rise from 50 to 111. Held stocks sit on average in market-cap decile 7.5–8.3.

**Portfolios.** Rebalance on the first day of each quarter and hold for the quarter, recording monthly returns. Each manager gets equal weight, so a stock that is the best idea of two managers gets double weight. Weighting unique names equally, by market cap, or by dollars in the best idea is reported only as "qualitatively similar". Overlap is limited (Fig. 1): about 62% of best ideas belong to only one manager, under 18% to two, about 8% to three, and under 7% to more than five.

**Benchmarks.** (i) Excess return over T-bills. (ii) DGTW characteristic-adjusted return (size/BM/momentum-matched portfolio subtracted stock by stock). (iii) **Best-minus-rest** spread per manager:
$$BMR_{ft}=R_{i_f,t}-\sum_{j\in H_f\setminus i_f}\frac{w_{jf}}{1-w_{i_ff}}R_{jt}.$$
The text says these spreads are aggregated by dollars in the best idea; the Table 2 caption says equal dollar per manager. Each return series is regressed on Carhart's four factors and on a **six-factor** model that adds IDI (value-weighted high-minus-low idiosyncratic-volatility portfolio, following Ang–Hodrick–Xing–Zhang) and STREV (short-term reversal):
$$r_t=\alpha_6+b\,MKT_t+s\,SMB_t+h\,HML_t+m\,MOM_t+i\,IDI_t+r\,STREV_t+\varepsilon_t .$$

## Main results

**Table 2 (top-25% conviction; monthly %, $t$ in parentheses).**

| Test portfolio | Mean | $\alpha_4$ | $\alpha_6$ |
|---|---:|---:|---:|
| Market-alpha best ideas $-\,r_f$ | 1.23 | 0.40 (1.86) | 0.82 (4.38) |
| Portfolio-alpha best ideas $-\,r_f$ | 1.36 | 0.53 (2.85) | 0.87 (5.15) |
| Market-alpha, DGTW-adjusted | 0.65 | 0.53 (2.71) | 0.83 (4.42) |
| Portfolio-alpha, DGTW-adjusted | 0.72 | 0.64 (3.69) | 0.88 (5.11) |
| Market-alpha best-minus-rest | 0.39 | 0.34 (1.61) | 0.79 (4.49) |
| Portfolio-alpha best-minus-rest | 0.55 | 0.48 (2.68) | 0.85 (5.44) |

- **Exposures.** Long-only baskets: $\beta\approx1.23$, SMB 0.19 / 0.42, HML −0.49 / −0.48, MOM 0.27 / 0.23, IDI 0.46 / 0.37. Best ideas are small, high-beta, volatile, growth stocks with recent strength. The best-minus-rest spreads still have $\beta=0.10$, HML ≈ −0.4, MOM ≈ 0.3 and IDI 0.37–0.48, so they are **not** style-neutral despite the paper calling them that.
- **Why $\alpha_6\gg\alpha_4$.** High-IVOL stocks underperform, and the score deliberately loads on IVOL, so controlling for IDI roughly doubles alpha. The headline magnitude therefore depends on the benchmark. The market-score four-factor alpha ($t=1.86$) is not significant at 5%.
- **Conviction cutoff (Table 3).** All managers: $\alpha_6$ = 0.45% / 0.36% ($t$ 3.44 / 3.15), $\alpha_4$ = 0.18% / 0.20% ($t$ 1.23 / 1.66). Top 50%: $\alpha_6$ = 0.64% / 0.64%. Top 5%: $\alpha_6$ = 1.01% / 1.17% ($t$ 3.62 / 4.37), $\alpha_4$ = 0.54% / 0.76%. Alpha rises with conviction strength.
- **No variance multiplier (Table 3D, top 25%).** Market tilt: $\alpha_4$ 0.15% ($t$ 1.59), $\alpha_6$ 0.19% ($t$ 1.99). Portfolio tilt: 0.31% (3.29), 0.32% (3.34). The signal survives but is much weaker, so most of the magnitude comes from the risk-weighted score.
- **Rank decay.** Top-3 and top-5 ideas (Table 4, weighted within fund by position size): $\alpha_6$ 0.41% / 0.45% and 0.30% / 0.33%, with $\alpha_4$ insignificant (0.02–0.18%). Figure 3 (managers holding at least 20 names) shows $\alpha_6$ declining monotonically from the 1st to the 5th idea and then the 10th. Table 4 is titled "best-minus-rest", but the regressions are long-only excess returns with $\beta\approx1.24$.
- **Persistence.** Six-factor buy-and-hold CAR keeps rising for 12 months, ending slightly above 10% for the variance-weighted scores (Fig. 4), against roughly flat for all fund holdings.
- **Liquidity (Table 5A).** Above-median bid–ask spread (illiquid) best ideas: $\alpha_6$ 1.00% / 1.07% ($t$ 3.88 / 4.59). Liquid: 0.26% / 0.20% (insignificant). The illiquid group's $\alpha_4$ is only 0.38% / 0.50%. Controls for Pástor–Stambaugh and Sadka liquidity factors are claimed but not shown.
- **Popularity (Table 5B).** Popularity is each stock's within-fund percentile score rank summed across managers, so it mixes breadth of ownership with conviction. Below-median popularity: $\alpha_6$ 1.01% under both scores ($t$ 4.27 / 4.95). Above median: 0.24% ($t$ 0.77) / 0.54% (1.68). This fits the view that information is a strategic substitute.
- **Fund characteristics (Table 6).** Concentration terciles (normalized Herfindahl): $\alpha_6$ 0.42% / 0.46% (high) vs 0.10% / 0.12% (low). The text says this split uses the full universe, while the caption says top 25%. Fund-size terciles: small 0.86% / 0.89% vs big 0.80% / 0.83%. That difference is small and no difference test is reported.
- **Why hold the rest? (Table 7).** Rank the non-best holdings by past correlation with the best idea. Most-correlated minus least-correlated quintile earns $\alpha_6$ 0.45% / 0.31% ($t$ 3.18 / 2.96); $\alpha_4$ is insignificant. Low-correlation names look like diversifiers held at lower expected alpha. The correlation window is unspecified, and the motive is inferred, not tested.

## Decentralized-allocation argument (Section 6)

- **Example 1.** $E[R_M]=7\%$, $E[R_X]=2\%$, $E[R_Y]=1\%$, all uncorrelated with equal volatility, $r_f=0$. The global optimum is 70/20/10, and a manager holding X and Y at 2/3 : 1/3 is consistent with it when the client gives that manager 30%. If the client caps the manager at 20%, the optimal split becomes 4/5 in X (16% of wealth). At 10%, it is 11/10 in X and −1/10 in Y; long-only, it is 100% in X.
- **Example 2.** $N$ managers, each mixing a unit-beta idea (4% alpha, 40% volatility, independent residuals) with the market (6% premium, 15% volatility):
$$E[R]=0.06+0.04w,\quad \operatorname{Var}(R)=0.15^2+\frac{w^2(0.40^2-0.15^2)}{N}\;\Rightarrow\; w^*=\frac{0.04\cdot0.15^2}{0.06\,(0.40^2-0.15^2)}N\approx0.109N .$$
- **Arithmetic inconsistency in the paper.** The paper reports about 11%, 47% and 468% for $N=1,5,50$. Only the 11% follows from 40% *total* volatility. The 47% and 468% correspond to treating 40% as *residual* volatility ($w^*=0.09375N$); the consistent values are 54.5% and 545%. The Sharpe ratios for $N=50$ (myopic 0.4, no market short 0.6, optimum 0.8) do match the total-volatility case (≈0.43 / 0.63 / 0.86). The qualitative point survives: independent ideas spread across many managers justify far more concentration within each sleeve than a single manager's own Sharpe-ratio optimum.
- The paper notes that observed best-idea overweights are mostly below 11% (Fig. 2). It offers four over-diversification explanations: regulatory/legal, price impact and asset gathering, manager risk aversion, and investor narrow framing (Morningstar). The empirical tests do not separate these channels.

## Robustness / caveats

- **Timing.** Ideas are formed at the true holdings date, before public release. Footnote 2 claims (unshown) profitability when using public-release dates and points to Figure 5, but Figure 5 is the stylized allocation example.
- **No costs.** Alpha is concentrated in illiquid, high-IVOL, high-spread names, exactly where trading costs and model misspecification are largest.
- **Benchmark dependence.** $\alpha_4$ is often insignificant (all-manager, top-3/5, more-liquid, Table 7). The headline results lean on the IDI factor.
- **Theory to practice.** Homogeneous risk aversion is claimed to be "without loss of generality" because only ranks matter. That holds for a common scalar $k$. With $k_f\neq k_M$, $\alpha_f=k_f\Omega w_f-k_M\Omega w_M$, which is not proportional to the tilt, so ranks can change. Long-only constraints, mandates, non-unit betas and multifactor risk also break the exact inverse-optimization mapping, so the scores are best treated as heuristics.
- **Reproducibility gaps.** Unspecified residual-variance window; handling of stale holdings, ties and delistings; spread weighting (text vs caption); the "increasing position" variant is mentioned but never reported; HAC choices are not given; many specifications are run with no multiple-testing adjustment; "manager" is a fund portfolio, not a tracked individual.

## Critique

- Strong within-manager design: best vs rest nets out much of manager style. However, the Table 2 spreads keep material MOM, HML and IDI loadings, so "style-neutral" overstates it.
- The jump from $\alpha_4$ to $\alpha_6$ is economically sensible but tells you that a large part of the edge is "high-IVOL stocks chosen by managers do *not* suffer the IVOL discount". That is a narrower statement than "managers pick stocks".
- Fund-size heterogeneity is weak (0.86 vs 0.80). The concentration result relies on an ambiguously defined sample.
- The welfare argument is normative and conditional on known alphas and independent residuals. Correlated manager errors and alpha decay with capital would shrink the implied 545% sleeves dramatically.

## Relevance for practice

- **Signal.** $\sigma^2_{\epsilon,i}\,(w_{if}-w_{ifV})$ is a cheap holdings-based conviction signal: take each fund's top position, keep the top quartile of conviction, and tilt toward names few other funds hold with conviction and toward illiquid names. Implemented on 13F/N-PORT data, it must use **public filing dates**, not holdings dates, and be measured against a six-factor or DGTW benchmark. Expect the edge to sit in small, illiquid, high-IVOL names with high costs.
- **Allocators.** Prefer concentrated funds, or ask managers for best-idea sleeves when your allocation to each manager is small. Judge managers by their marginal contribution, not standalone Sharpe.
- **Related work.** Pomorski (2009) on same-family best-idea trades, Cremers–Petajisto Active Share, Verbeek–Wang (2013) copycats, and Agarwal–Jiang–Tang–Yang (2013) confidential holdings (also in `Finance/`).
