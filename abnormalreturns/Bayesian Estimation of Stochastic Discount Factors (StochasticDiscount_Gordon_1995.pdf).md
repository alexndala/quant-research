# Bayesian Estimation of Stochastic Discount Factors

**Stephen Gordon, Lucie Samson, Benoît Carmichael · 1996 · *Journal of Business & Economic Statistics* 14(4), 412–420 · 9 pp. (+JSTOR cover and linked-citation pages) · Source file `Finance/StochasticDiscount_Gordon_1995.pdf` · Data: monthly CRSP NYSE value-weighted returns, 5 SIC sector portfolios, 3-month T-bill (Citibase FYGM3), per-capita nondurables+services consumption, 1969:1–1992:12 (T = 288)**

Source: [StochasticDiscount_Gordon_1995.pdf](../../Finance/StochasticDiscount_Gordon_1995.pdf). (The "1995" in the filename is not the publication year; the article was received January 1994, revised October 1995, published October 1996.)

## Claim / contribution

Hansen–Jagannathan (HJ) bounds use only the first two unconditional moments of the SDF, so they cannot say whether a candidate SDF moves *at the right times*. The authors posit a joint conditional lognormal density for the SDF and returns, impose the pricing restriction, and use MCMC to obtain the **marginal posterior of the realized SDF $M_{t+1}$ at each date**, integrating over parameter uncertainty. Candidate models are then judged by (i) the posterior probability that they satisfy the HJ bound and (ii) temporal measures of fit (correlation and RMSE against the inferred SDF path).

Headline: Epstein–Zin non-expected-utility (using the market return as wealth return) and Cochrane–Hansen habit persistence can both pass the HJ bound with probability > 0.5, but only Epstein–Zin tracks the inferred SDF (correlation ≈ 0.45 vs ≈ 0.05 for habit). Even the reciprocal market return $1/R_M$, which fails the HJ bound, fits the time series as well as Epstein–Zin. Consumption growth is almost uncorrelated with the inferred log-SDF (0.098).

## Setup

Pricing: $E_t[M_{t+1}R_{i,t+1}]=1$, gross real returns, $i=1,\dots,5$. With $m=\log M$, $r=\log R$:
$$
\begin{pmatrix}m_{t+1}\\ r_{t+1}\end{pmatrix}\Big|\,\mathcal F_t\sim N\!\left[\begin{pmatrix}\mu_t\\ \eta_t\end{pmatrix},\begin{pmatrix}\sigma_{mm}&\sigma_{mr}'\\ \sigma_{mr}&\Sigma_{rr}\end{pmatrix}\right],
$$
constant covariances, time-varying means. Lognormality is chosen for tractability, positivity of $M$ (no arbitrage), and prior evidence that it fits these data.

Pricing in logs: $\mu_t+\eta_{it}+\tfrac12(\sigma_{mm}+\sigma_{ii})+\sigma_{mi}=0$. A risk-free asset with known log return $r^f_{t+1}$ gives $\mu_t+\sigma_{mm}/2=-r^f_{t+1}$, hence
$$
\eta_{it}=r^f_{t+1}-\tfrac12\sigma_{ii}-\sigma_{mi}.
$$
Integrating out $m_{t+1}$, the likelihood for $\theta=\{\sigma_{mr},\Sigma_{rr}\}$ is
$$
r_{t+1}\mid r^f_{t+1},\theta\ \sim\ N\!\big(r^f_{t+1}\mathbf 1-\tfrac12\operatorname{diag}\Sigma_{rr}-\sigma_{mr},\ \Sigma_{rr}\big).
$$
$\sigma_{mm}$ drops out — it is not identified. $E_t[R_i]/R^f=\exp(-\sigma_{mi})$, so **negative $\sigma_{mi}$ = positive risk premium**.

## Estimation

**Gibbs/Metropolis-within-Gibbs over $\theta$.**
- $\sigma_{mr}\mid\Sigma$: linear-Gaussian regression of the adjusted excess log return on a constant; with prior $N(\tau,D^{-1})$ the conditional is $N(\bar\tau,\bar D^{-1})$, $\bar D=D+T\Sigma^{-1}$, $\bar\tau=\bar D^{-1}(D\tau+T\Sigma^{-1}\bar y)$, where $\bar y$ is the sample mean of the left-hand variable of eq. (8). Sign convention check for implementers: from the likelihood, $r^f_{t+1}\mathbf 1-r_{t+1}-\tfrac12\operatorname{diag}\Sigma=\sigma_{mr}-u_t$; if one instead defines $y_t=r_{t+1}-r^f_{t+1}\mathbf 1+\tfrac12\operatorname{diag}\Sigma$ then $y_t=-\sigma_{mr}+u_t$ and the posterior mean must use $-T\Sigma^{-1}\bar y$. Mixing conventions flips the sign of the risk premia.
- $\Sigma\mid\sigma_{mr}$: because $\operatorname{diag}\Sigma$ enters the mean, the conditional is *not* inverse-Wishart. Parameterize $\Sigma=K'K$ (upper Cholesky) and sample $K$ by random-walk Metropolis–Hastings from the kernel $\propto |K'K|^{-T/2}\exp[-\tfrac12\sum_t u_t'(K'K)^{-1}u_t]\,p(K)$, recomputing residuals $u_t$ as $\Sigma$ changes.

**SDF path.** Conditional on $\theta$ and $\sigma_{mm}$,
$$
m_{t+1}\mid r_{t+1},\theta\sim N\!\big(\mu_t+\sigma_{mr}'\Sigma^{-1}(r_{t+1}-\eta_t),\ \sigma_{mm}-\sigma_{mr}'\Sigma^{-1}\sigma_{mr}\big).
$$
Following Hansen–Jagannathan (1994), $p(\sigma_{mm}\mid\theta)$ is set degenerate at the **smallest value consistent with positive definiteness**, $\sigma_{mm}=\sigma_{mr}'\Sigma^{-1}\sigma_{mr}$; justification: models already produce SDFs that are too smooth, so a larger value would only worsen the problem. At that boundary the conditional variance is zero and
$$
m_{t+1}=-r^f_{t+1}-\tfrac12\sigma_{mr}'\Sigma^{-1}\sigma_{mr}+\sigma_{mr}'\Sigma^{-1}\big(r_{t+1}-r^f_{t+1}\mathbf 1+\tfrac12\operatorname{diag}\Sigma+\sigma_{mr}\big),\qquad M_{t+1}=e^{m_{t+1}},
$$
a log-linear function of returns (the analogue of HJ's minimum-variance SDF in the return span). All posterior dispersion in $M_{t+1}$ comes from uncertainty in $\theta$.

**Priors.**
- *Prior A* (informative, from Mehra–Prescott presample data): return s.d. ≈ 12% ± 2% annual (converted to monthly); pairwise correlations $N(0.75,0.1^2)$, truncated to positive-definite $\Sigma$; $\sigma_{mi}\sim N(-0.0056,0.002^2)$, matching an annual premium of ≈ 6% ± 2%. Sanity check: 1,000 draws from the prior imply an HJ lower bound on SDF s.d. with prior mean ≈ 0.19 and s.d. ≈ 0.08 at SDF means 0.996–0.999, in line with HJ's estimates.
- *Prior B:* flat on the Cholesky root, $D=0$, draws truncated so all $\sigma_{mi}<0$ (positive premia).
- *Prior C:* flat on both.

**Sampler.** Random-walk M–H per parameter in sequence, started at prior means, proposal s.d. = prior s.d.; convergence by visual inspection after 200–300 draws; 500 burn-in, 1,000 retained; acceptance ≈ 0.6 (min 0.4); Geweke numerical s.e. < 0.5% of the estimate for virtually all means. MATLAB, ≈ 1 s/iteration on a SPARCstation 5.

## Main results

**Parameters (Table 1).** Priors A and B give comparable posteriors; flat prior C yields posterior means of all $\sigma_{mi}$ that are positive — i.e. negative risk premia for every sector — which the authors deem implausible. Weaker priors push $\sigma_{mi}$ upward: prior information is doing real work in delivering plausible premia.

**SDF path (Fig. 1, prior A).** Posterior-mean path has sample mean 1.0631 and sample s.d. 0.2227; the average pointwise posterior s.d. is 0.1147 — the realized SDF is quite diffuse even under informative priors.

**Moments (Table 2; averages over 1,000 posterior paths, posterior s.d. in parentheses).** Prior A: mean 1.0631 (0.0346), s.d. 0.2484 (0.0608), skewness 0.7406 (0.2453), kurtosis 4.2297 (1.4966). Means exceed 1 under all priors; smaller $|\sigma_{mi}|$ (weaker priors) brings the mean closer to 1 and greatly reduces the s.d. Right skew is attributed to lognormality plus negative market surprises; fat tails are imprecisely estimated. (0.2484 vs 0.2227: the mean of path s.d.'s differs from the s.d. of the mean path, as expected.)

**Autocorrelation (Table 3).** Under prior A a small but significant persistence appears (of the type exploited by Backus–Zin 1994); under prior B no significant autocorrelation. Persistence of the inferred SDF is therefore prior-dependent.

**HJ-bound evaluation.** Separate model: returns iid lognormal, normal prior on log-mean (elements 0.07/12, precision based on 0.02 annual), inverse-Wishart prior with $\delta=30$ pseudo-observations (≈ 1/10 of the sample), conjugate Gibbs, 100 burn-in, 2,000 draws. For each draw compute the HJ bound $\sigma_{HJ}(\mu)$ from the implied gross-return moments; for candidate $X$ with sample mean $\bar x$, s.d. $s_X$, report $\hat P=\Pr[s_X>\sigma_{HJ}(\bar x)\mid\text{data}]$ — a Bayesian analogue of Cecchetti–Lam–Mark (1994).

Candidates ($\beta$ set to 3%/yr time preference):
- CAPM proxy $M=1/R_{M,t+1}$: $\hat P=0.02$.
- Power utility $\beta g_{t+1}^{-\gamma}$: $\hat P<0.001$ for $\gamma<100$.
- Abel (1990) catching up, $\beta g_{t+1}^{-\gamma}g_t^{\gamma-1}$: $\hat P<0.001$ for $\gamma<50$.
- Epstein–Zin: $M_{t+1}=\big[\beta g_{t+1}^{\rho-1}\big]^{\alpha/\rho}R_{M,t+1}^{(\alpha-\rho)/\rho}$, $\alpha<1$ risk aversion (lower = more averse), EIS $\delta=1/(1-\rho)$; grid $\alpha\in\{-0.9,\dots,0.9\}$ step 0.2, $\delta\in\{0.05,\dots,0.95\}$ step 0.05. Seven combinations give $\hat P>0.5$, all implying preference for late resolution of uncertainty.
- Habit persistence (Cochrane–Hansen 1992), with iid consumption growth so conditional expectations are replaced by sample means:
$$
M_{t+1}=\beta\,g_t^{-\gamma}\frac{(g_{t+1}-\lambda)^{-\gamma}-\beta\lambda\,g_{t+1}^{-\gamma}E_{t+1}(g_{t+2}-\lambda)^{-\gamma}}{(g_t-\lambda)^{-\gamma}-\beta\lambda\,g_t^{-\gamma}E_t(g_{t+1}-\lambda)^{-\gamma}};
$$
grid $\lambda\in\{0.1,\dots,0.7\}$, $\gamma\in\{2,4,\dots,20\}$; three combinations give $\hat P>0.5$.

**Epstein–Zin survivors (Table 4).**

| $\alpha$ | $\delta$ | Mean | S.d. | $\hat P$ | $\hat\phi$ (corr.) | $\hat\psi$ (RMSE) |
|---:|---:|---:|---:|---:|---:|---:|
| 0.3 | 0.90 | 0.9971 | 0.1861 | 0.689 | 0.4474 | 0.2470 |
| 0.5 | 0.80 | 0.9948 | 0.1474 | 0.524 | 0.4504 | 0.2368 |
| 0.5 | 0.85 | 0.9979 | 0.1937 | 0.639 | 0.4464 | 0.2497 |
| 0.7 | 0.75 | 0.9954 | 0.1528 | 0.546 | 0.4496 | 0.2379 |
| 0.7 | 0.80 | 0.9980 | 0.1918 | 0.598 | 0.4463 | 0.2490 |
| 0.9 | 0.70 | 0.9956 | 0.1528 | 0.523 | 0.4493 | 0.2378 |
| 0.9 | 0.75 | 0.9978 | 0.1861 | 0.571 | 0.4465 | 0.2470 |

**Habit survivors (Table 5):** $(\lambda,\gamma)=(0.4,20),(0.5,10),(0.5,12)$ with $\hat P$ = 0.622, 0.527, 0.577; correlations with the inferred SDF only ≈ 0.05 (0.0563, 0.0512, 0.0501) and RMSE ≈ 0.29–0.32 (0.3201, 0.2942, 0.3101) — similar to habit parameterizations that *fail* the bound. "Almost all of this extra variance is simply added to the mean squared error."

**Measures of fit.** $\hat\phi=N^{-1}\sum_j\phi(X,M^j)$, $\hat\psi=N^{-1}\sum_j\psi(X,M^j)$ over posterior draws $M^j$ (prior A; prior B qualitatively similar), with $\psi$ the root mean squared difference. Correlation of $\log M$ with $-\log(c_{t+1}/c_t)$: 0.0980 (A), 0.0471 (B). $1/R_M$: $\hat\phi=0.4575$, $\hat\psi=0.2412$ — same range as Epstein–Zin, despite $\hat P=0.02$.

## Robustness / caveats

- **Identification by assumption.** The inferred SDF is the minimum-variance log-linear SDF in the span of five sector returns under joint lognormality with constant covariances; any SDF plus orthogonal noise prices the same assets. It is a model-dependent benchmark, not "the" SDF.
- **Degenerate $\sigma_{mm}$.** Setting $\sigma_{mm}$ exactly at the bound makes the joint covariance singular (an infimum, strictly), and removes all within-$\theta$ noise from $M_{t+1}$.
- **Prior sensitivity** is first order: flat priors give negative premia; SDF mean, volatility and autocorrelation all move with the prior.
- **Risk-free asset.** The theory needs a real rate known at $t$; the empirical proxy deflates a nominal bill by realized nondurables+services inflation.
- **Two different models.** HJ probabilities come from an iid-returns model without the pricing restriction; fit measures use the restricted conditional model under prior A.
- **Correlation formula.** The printed $\phi(X,M)=T^{-1}\sum(X_t-\bar X)(M_t-\bar M)$ omits division by the two s.d.'s; with both s.d.'s ≈ 0.15–0.25, values ≈ 0.45 can only be correlations, so the normalization is implied.
- Single MCMC chain per prior, no seeds or full proposal scales reported; Geweke s.e. measures Monte Carlo precision, not convergence.

## Critique

- The fit comparison favors candidates built from returns: Epstein–Zin and $1/R_M$ contain the market return, which is highly correlated with the sector returns that define the inferred SDF. High $\hat\phi$ is partly mechanical; consumption-only models are at a structural disadvantage. The useful result is therefore the *negative* one: consumption-based SDFs that pass HJ do so by adding noise, not by co-moving with returns.
- $\hat P$ is a probability that a fixed candidate's sample moments clear an uncertain bound, not a posterior model probability; parameter grids searched on the same data inflate apparent success. The authors call their evaluation "fairly ad hoc" and suggest proper non-nested Bayesian model comparison on posterior SDF draws as the rigorous next step.
- Five broad sectors span little of the cross-section; the inferred SDF is close to a function of the aggregate market. Richer test assets (size/value portfolios) would change both the bound and the path.
- Constant conditional covariances rule out the time-varying volatility that is central to later SDF work.

## Relevance for practice

- **Diagnostic beyond HJ:** volatility-bound passes are cheap (just raise $\gamma$ or add habit); demand that a candidate SDF *co-moves* with a return-implied SDF. The same logic applies to any factor model: check time-series alignment of the implied kernel, not just its volatility or Sharpe-ratio bound.
- **Bayesian template:** integrate parameter uncertainty into derived quantities (SDF paths, HJ bounds) instead of plugging in point estimates; posterior draws of the bound give a natural pass probability.
- **Market-integration use:** comparing inferred SDFs across markets tests integration without committing to a structural model (suggested by the authors).
- **For quant investing:** no direct signal. The practical message is that consumption-based kernels carry almost no information about monthly return fluctuations (corr ≈ 0.05–0.10), while market-return-based kernels capture the bulk; the minimum-variance SDF is essentially a tilted market/sector portfolio, and its estimates are highly sensitive to premium priors — the same estimation-risk problem that afflicts mean–variance weights.
