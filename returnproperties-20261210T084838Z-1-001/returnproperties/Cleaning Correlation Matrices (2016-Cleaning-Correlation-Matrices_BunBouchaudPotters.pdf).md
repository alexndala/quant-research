# Cleaning Correlation Matrices

**Joël Bun, Jean-Philippe Bouchaud, Marc Potters · 2016 · *Risk* (Risk.net, April 2016, "Cutting edge: Portfolio management", pp. 54–58) · Source file `Finance/2016-Cleaning-Correlation-Matrices_BunBouchaudPotters.pdf` · Data: daily returns of the 500 most liquid stocks in the US (S&P 500, 1966–2012), Japan (TOPIX, 1993–2015) and Europe (Bloomberg European 500, 1996–2015)**

## Claim / contribution
- A short review of five ways to clean a sample correlation matrix when $q=N/T=O(1)$.
- The authors promote a *debiased rotationally invariant estimator* (RIE). It builds on Ledoit–Péché (2011) and Bun–Knowles (2016).
- The RIE keeps the sample eigenvectors and replaces each eigenvalue with an observable estimate of the "oracle" value $\langle u_k, C u_k\rangle$.
- Empirical claim: the debiased RIE gives the lowest out-of-sample (OOS) Markowitz risk in 11 of 12 strategy × region cells. The exception is the minimum-variance portfolio in Japan, where Ledoit–Wolf linear shrinkage wins.

## Setup
**Standardisation (correlations only, not volatilities).**
1. Demean each asset.
2. Divide by a daily vol estimate, $\tilde r_{it}=r_{it}/\hat\sigma_{it}$. Any vol model works (GARCH, FIGARCH, implied vol). The paper uses the cross-sectional daily vol $\hat\sigma_{it}=\sqrt{\sum_j r_{jt}^2}$ to remove much of the vol non-stationarity.
3. Divide by each series' sample vol: $X_{it}=\tilde r_{it}/\sigma_i$.

The paper says this cross-sectional normalisation acts as a proxy for a robust (fat-tail-resistant) covariance estimator (Couillet–Kammoun–Pascal 2016). The Marčenko–Pastur (MP) results do not require Gaussian returns.

**Sample estimator.** $E=\frac1T XX^\top=\sum_{k=1}^N \lambda_k u_k u_k^\top$, with $\lambda_1>\dots>\lambda_N>0$. When $q\to0$, $E\to C$. When $q=O(1)$, the spectrum of $E$ is a broadened version of that of $C$ (MP). Small eigenvalues are too small and large ones too large. Markowitz overweights low-variance modes, so it loads on the noisiest directions.

## The five cleaning recipes
$\Xi$ is the cleaned estimator; $\alpha\in[0,1]$ is a tuning parameter.

| # | Method | Formula | Paper's verdict |
|---|---|---|---|
| 1 | Basic linear shrinkage (Haff 1980) | $\Xi=\alpha E+(1-\alpha)I_N$ | Kept. Heuristic diversification control. |
| 2 | Advanced linear shrinkage (Ledoit–Wolf 2003) | $\Xi=\alpha E+(1-\alpha)[(1-\rho)I_N+\rho ee^\top]$, $\rho$ = average correlation | Dropped. Performs like (1) (LW 2014). |
| 3 | Eigenvalue clipping (Bouchaud–Potters 2011) | Keep top $\lceil N\alpha\rceil$ eigenvalues; set the rest to a constant that preserves $\mathrm{Tr}\,\Xi=N$ | Kept. $\alpha$ set by the MP upper edge $(1+\sqrt q)^2$. Flaw: large eigenvalues stay overestimated. |
| 4 | Eigenvalue substitution | Replace $\lambda_k$ by true eigenvalues obtained by inverting the MP equation | Dropped. Numerically unstable; needs a parametric spectrum or priors (El Karoui 2008); ignores eigenvector noise. |
| 5 | RIE (Ledoit–Péché 2011; Bun–Knowles 2016) | Keep $u_k$; shrink $\lambda_k$ nonlinearly (below) | Kept; the recommended method. |

The authors also exclude the Ledoit–Wolf (2014) nonlinear-shrinkage algorithm. Their reasons: it needs heavy numerics with $O(N)$ fitted parameters, and its quantile representation rules out outliers a priori.

## Key equations
**RIE (eq. 7).**
$$
\xi_k^{\rm RIE}=\frac{\lambda_k}{\lvert 1-q+q z_k s(z_k)\rvert^2},\qquad s(z)=\tfrac1N\mathrm{tr}(zI_N-E)^{-1},\qquad z_k=\lambda_k-i\eta .
$$
**Oracle (eq. 8).** If $C$ were known but the estimate had to live in the eigenbasis of $E$, the best eigenvalues would be $\xi_k^{\rm ora}=\langle u_k,Cu_k\rangle$. Bun–Knowles show $|\xi_k^{\rm RIE}-\langle u_k,Cu_k\rangle|=O(T^{-1/2})$ for all $k$ when $q=O(1)$ (eq. 9). So the RIE is an observable oracle.

**Choice of $\eta$.** $\eta$ must be small but satisfy $N\eta\gg1$; the paper uses $\eta=N^{-1/2}$. For $N=400$ this gives $\eta=0.05$. That is not small, and it biases small eigenvalues downward.

**Debiasing (eq. 10).** $\hat\xi_k=\xi_k^{\rm RIE}\cdot\max(1,\Gamma_k)$. So $\hat\xi_k\ge\xi_k^{\rm RIE}$. This fixes a systematic downward bias in $\mathrm{Tr}\,\Xi^{\rm RIE}$. The correction is calibrated for stock markets. Futures, with near-duplicate contracts (e.g., two maturities of one underlying), have very small true eigenvalues and need a more sophisticated regulariser (Bun–Bouchaud–Potters 2016, long paper).

**Box 1: full algorithm.** Inputs: $\{\lambda_k\}$, $q=N/T$, $z_k=\lambda_k-i/\sqrt N$.
1. $\xi_k^{\rm RIE}=\lambda_k/|1-q+qz_k s_k(z_k)|^2$, with the leave-one-out sum $s_k(z_k)=\frac1N\sum_{j\ne k}(z_k-\lambda_j)^{-1}$.
2. $\Gamma_k=\sigma^2\,|1-q+qz_k g_{\rm mp}(z_k)|^2/\lambda_k$, where $g_{\rm mp}$ is the Stieltjes transform of a rescaled MP density:
$$
g_{\rm mp}(z)=\frac{z+\sigma^2(q-1)-\sqrt{z-\lambda_N}\sqrt{z-\lambda_+}}{2qz\sigma^2},\quad \lambda_+=\lambda_N\Big(\frac{1+\sqrt q}{1-\sqrt q}\Big)^2,\quad \sigma^2=\frac{\lambda_N}{(1-\sqrt q)^2},
$$
and $\lambda_N$ is the smallest empirical eigenvalue. The MP density is thus fitted so that its lower edge sits on $\lambda_N$.
3. $\hat\xi_k=\Gamma_k\xi_k^{\rm RIE}$ if $\Gamma_k>1$, else $\xi_k^{\rm RIE}$ (eq. 20, identical to eq. 10).

Intuition (own note): $\Gamma_k$ is the ratio of what the RIE formula returns for a pure-noise MP spectrum to the value it should return. Dividing out this finite-$\eta$ distortion is a self-calibration on null data.

The rotational-invariance assumption (no prior on eigenvectors) is false for the market mode and probably for sector spikes. The authors call it a reasonable baseline for the bulk (footnote 2; see Monasson–Villamaina 2015 for refinements).

## Empirical test of the oracle
- Oracle eigenvalues equal the true risk of eigenportfolios. So they can be proxied by realised OOS variance (Pafka–Kondor 2003).
- Split the sample into $n=\lfloor (T_{\rm tot}-T-1)/T_{\rm out}\rfloor$ non-overlapping OOS blocks (eq. 11). Then $\xi_i^{\rm ora}\approx\frac1n\sum_j R^2(t_j,u_i)$, with $R^2(t,w)=\frac1{T_{\rm out}}\sum_{\tau=t+1}^{t+T_{\rm out}}(\sum_i w_iX_{i\tau})^2$ (eqs. 12–13). By construction $\sum_i R^2(t,u_i)=N$.
- Parameters: $T=1000$ (4 years), so $q=0.5$; $T_{\rm out}=60$ (3 months).
- **Figure 1 (US):** the debiased RIE tracks the average realised eigenportfolio risk very closely, especially where eigenvalues are dense. With $q_{\rm eff}=0.55>q$ the fit is nearly perfect. The authors attribute this to return autocorrelation, which widens the spectrum of $E$ (Burda–Jurkiewicz–Wacław 2005). Calibrating $q_{\rm eff}$ is left for future work. They report similar agreement in Japan and Europe (in the long paper).
- **Figure 2 (shrinkage functions $\xi(\lambda)$):** clipping at the MP edge estimates intermediate eigenvalues well. It misses the convex shape of the optimal map at large $\lambda$ and overestimates the top eigenvalues. Linear shrinkage (drawn with $\alpha=0.5$) is a straight line, so no $\alpha$ can match the nonlinear oracle curve.

## Portfolio tests
Weights: $w=\hat\Sigma^{-1}g/(g^\top\hat\Sigma^{-1}g)$ (eq. 14), with $\hat\Sigma_{ij}=\hat\sigma_i\hat\sigma_j\Xi_{ij}$. Returns are vol-normalised, so the test isolates correlation quality and is immune to overall OOS vol shifts.

Predictors $g$ (normalisation $\mathcal N=\sqrt N$ so that $w_i=O(N^{-1})$):
1. Minimum variance: $g_i=1$.
2. Omniscient: $g_i=\mathcal N\,\tilde r_{i,t}(T_{\rm out})$, the realised next-period normalised return.
3. Mean reversion: $g_i=-\mathcal N\,\tilde r_{it}$ (last day's return).
4. Random long–short: $g=\mathcal N v$, $v$ uniform on the unit sphere.

Benchmarks: LW (2003) linear shrinkage with data-estimated $\alpha$; clipping at the MP edge; identity ($\alpha=0$); raw in-sample $E$ ($\alpha=1$).

### Table A: annualised OOS vol (%), $T=1000$, $T_{\rm out}=60$ (standard errors in brackets)

| Strategy | Method | US | Japan | Europe |
|---|---|---|---|---|
| Min variance | RIE | **10.4** (0.12) | 30.0 (2.9) | **13.2** (0.12) |
| | Clipping MP | 10.6 (0.12) | 30.4 (2.9) | 13.6 (0.12) |
| | Linear LW | 10.5 (0.12) | **29.5** (2.9) | 13.2 (0.13) |
| | Identity | 15.0 (0.25) | 31.6 (2.92) | 20.1 (0.25) |
| | In sample | 11.6 (0.13) | 32.3 (2.95) | 14.6 (0.2) |
| Omniscient | RIE | **10.9** (0.15) | **12.1** (0.18) | **9.38** (0.18) |
| | Clipping MP | 11.1 (0.15) | 12.5 (0.2) | 11.1 (0.21) |
| | Linear LW | 11.1 (0.16) | 12.2 (0.18) | 11.1 (0.22) |
| | Identity | 17.3 (0.24) | 19.4 (0.31) | 17.7 (0.34) |
| | In sample | 13.4 (0.25) | 14.9 (0.28) | 12.1 (0.28) |
| Mean reversion | RIE | **7.97** (0.14) | **11.2** (0.20) | **7.85** (0.06) |
| | Clipping MP | 8.11 (0.14) | 11.3 (0.21) | 9.35 (0.09) |
| | Linear LW | 8.13 (0.14) | 11.3 (0.20) | 9.26 (0.09) |
| | Identity | 17.7 (0.23) | 24.0 (0.4) | 23.5 (0.2) |
| | In sample | 9.75 (0.28) | 15.4 (0.3) | 9.65 (0.11) |
| Random | RIE | **1.30** (8e-4) | **1.50** (1e-3) | **1.23** (1e-3) |
| | Clipping MP | 1.31 (8e-4) | 1.55 (1e-3) | 1.32 (1e-3) |
| | Linear LW | 1.32 (8e-4) | 1.61 (1e-3) | 1.27 (1e-3) |
| | Identity | 1.56 (2e-3) | 1.86 (2e-3) | 1.69 (2e-3) |
| | In sample | 1.69 (1e-3) | 2.00 (2e-3) | 2.7 (0.01) |

Readings:
- Raw $E$ is always worse than any cleaned estimator, even with 4 years of data.
- RIE vs the best competitor is often small in the US (e.g., min-var 10.4 vs 10.5). It is large in Europe (omniscient 9.38 vs 11.1; mean reversion 7.85 vs 9.26, about −15%).
- US mean reversion: RIE 7.97 vs raw 9.75 (−18%) vs identity 17.7 (−55%).
- The authors say results are statistically significant everywhere except perhaps Japan min-var. There the standard errors (~2.9) dwarf the differences.

### Table B: mean-reversion OOS vol (%) vs $N$, $q=0.5$

| Region | Method | N=100 | 200 | 300 | 400 |
|---|---|---|---|---|---|
| US | RIE | **21.9** | **11.7** | **10.0** | **8.51** |
| | Clipping MP | 22.0 | 11.9 | 10.1 | 8.62 |
| | Linear LW | 22.6 | 12.1 | 10.3 | 8.74 |
| | Identity | 43.2 | 27.3 | 21.1 | 19.3 |
| | In sample | 30.0 | 15.7 | 13.5 | 11.4 |
| Japan | RIE | 24.5 | **13.8** | **12.5** | **10.5** |
| | Clipping MP | **24.4** | 14.1 | 13.0 | 10.9 |
| | Linear LW | 25.5 | 14.1 | 12.7 | 10.7 |
| | Identity | 64.0 | 43.9 | 41.3 | 33.6 |
| | In sample | 31.7 | 18.5 | 15.8 | 13.0 |
| Europe | RIE | **26.3** | **15.4** | **10.1** | **7.1** |
| | Clipping MP | 27.1 | 15.6 | 10.1 | 7.5 |
| | Linear LW | 27.2 | 15.9 | 10.2 | 7.5 |
| | Identity | 65.8 | 41.4 | 31.9 | 28.0 |
| | In sample | 34.7 | 20.0 | 11.3 | 8.0 |

RIE is best or tied in 11 of 12 cells. Clipping is marginally better for Japan at $N=100$ and ties at Europe $N=300$. The gap to raw $E$ shrinks with $N$ in relative terms but stays material. For the other strategies, the paper says results fluctuate at $N=100$ and match Table A for $N\ge200$ (details in the long paper).

## Limitations and critique
From the paper:
- Rotational invariance is wrong for the market mode and sector spikes.
- The debiasing in eq. 10 is a heuristic, tuned for equities; futures need something else.
- Stationarity of $C$ between training and test is assumed. Modelling the genuine time evolution of $C$ is flagged as future work.
- $q_{\rm eff}$ (autocorrelation) is not calibrated.

Own critique and inconsistencies in the manuscript:
- The standfirst claims that "risk-adjusted returns" also improve. Only realised risk is reported; no return or Sharpe figures appear.
- Figure 1's caption says US data run "from 1970 to 2012"; the text says 1966–2012.
- The RIE is defined with the full trace $s(z)$ in eq. 7 but with a leave-one-out sum $s_k$ in Box 1 (eq. 16). The difference is $O(1/N)$ except near $z_k$, where it matters numerically. The text does not comment.
- Figure 2 shows linear shrinkage with a fixed $\alpha=0.5$, while the tables use LW's estimated $\alpha$. The figure is illustrative and not the competitor actually tested.
- Table A ($N=500$) and Table B ($N\le400$) cannot be compared directly. US mean reversion is 7.97% at $N=500$ and 8.51% at $N=400$.
- Japan min-var vols (~30%) and their standard errors (~2.9) are an order of magnitude off the other cells. This suggests a few extreme episodes dominate. The paper does not explain it.
- No transaction costs, turnover, or weight-concentration statistics are reported. The test is a pure risk-forecast test.
- No comparison with factor-model covariances, which is what most practitioners actually use.
- Venue: this is a short practitioner note. Proofs and extended tests are deferred to Bun–Knowles (2016) and Bun–Bouchaud–Potters (2016), both "in preparation" at the time.

## Practical relevance for a quant PM
- Never feed raw $E$ into an optimizer at $q\sim0.5$. Even crude cleaning (identity is the exception) cuts OOS risk materially.
- The debiased RIE is cheap: one eigendecomposition plus $O(N^2)$ complex arithmetic. No cross-validation is needed. Box 1 is directly implementable.
- Gains over LW or MP clipping are largest for signal-driven portfolios (mean reversion, omniscient). These load on low-eigenvalue directions, where eigenvalue errors matter most. For min-var in the US the gain is marginal.
- Clean correlations and vols separately. Use your preferred vol model for $\hat\sigma_{it}$, then apply the RIE to the vol-normalised returns.
- Own suggestions (not tested in the paper): a slightly inflated $q_{\rm eff}$ may help when returns are autocorrelated. Consider a structured treatment of the market mode, since the rotational-invariance assumption is weakest there. Report turnover alongside OOS risk before adopting.
