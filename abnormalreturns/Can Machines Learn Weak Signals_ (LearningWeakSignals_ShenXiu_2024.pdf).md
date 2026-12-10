# Can Machines Learn Weak Signals?

**Zhouyu Shen, Dacheng Xiu · 2024 (manuscript Feb 11, 2024; BFI cover March 2024) · Becker Friedman Institute Working Paper No. 2024-29, SSRN 4722678 · 96 pp. (44 pp. main text + appendices A–D) · Source file `Finance/LearningWeakSignals_ShenXiu_2024.pdf` ([PDF](../../Finance/LearningWeakSignals_ShenXiu_2024.pdf)) · Data: simulations ($n=p=200$ or $2{,}000$); six empirical datasets: Welch–Goyal equity premium, Gu–Kelly–Xiu 920-characteristic CRSP panel (1957–2021), FRED-MD industrial production, Barro–Lee growth, Donohue–Levitt crime, eminent-domain takings**

*Printed page numbers are two below PDF page numbers.*

## Claim / contribution

- **Weak signals** are defined as a regime where the zero forecast is first-order **Bayes-optimal**: $\|\beta_0\|^2\asymp\tau\to0$ with $p/n\to c_0\in(0,\infty]$. In that regime zero, ridge and Lasso all reach the same leading-order risk, so the comparison has to be made at a higher order ("precise error analysis").
- At that higher order, **ridge with a well-chosen penalty strictly beats zero**. Lasso, OLS and ridgeless (minimum-norm interpolation) do not beat zero for **any** penalty. This holds even under spike-and-slab DGPs where half or more of the coefficients are exactly zero, so the problem is signal weakness, not lack of sparsity.
- K-fold CV recovers the optimal ridge penalty (iid case). The OOS $R^2$ of optimal ridge is about the **square** of population $R^2$, scaled by $n/p$.
- Simulations: random forest (dense) beats GBRT (sparse, "$\ell_1$-like"); NNs with $\ell_2$ or early stopping beat NNs with $\ell_1$.
- Six empirical datasets: dense methods (ridge, RF, NN-$\ell_2$) generally beat their sparse counterparts. The authors' reading of Giannone–Lenza–Primiceri's "illusion of sparsity" is that weak signals, not necessarily density, are what defeat Lasso. A ridge-over-Lasso ranking therefore **says nothing about whether the true DGP is sparse**.

## Setup

**DGP.** $y=X\beta_0+\varepsilon$, $X=\Sigma_1^{1/2}Z\Sigma_2^{1/2}$ with $Z$ iid $N(0,1)$. $\Sigma_1$ ($n\times n$) captures time-series dependence and heteroskedasticity across rows; $\Sigma_2$ ($p\times p$) is predictor covariance; both have eigenvalues bounded away from 0 and ∞. Noise is $\varepsilon=\Sigma_\varepsilon^{1/2}z$, with $z$ iid, mean 0, variance 1 and finite fourth moment. Coefficients are random: $\beta_0=\sqrt{\tau/p}\,b_0$, with $b_0$ iid from any centered sub-exponential prior $F$ with variance $\sigma_\beta^2$ (spike-and-slab allowed). Gaussian $X$ is needed for Gordon's inequality / CGMT.

**Regime (Assumption 4):** $\tau\to0$, $p/n\to c_0\in(0,\infty]$, $\tau p(\log p)^4/n\to0$, $n\tau p^{-2/3}(\log p)^{-4}\to\infty$. So $p$ must be at least proportional to $n$, which forces $n\tau/p\to0$.

**Trace constants (Assumption 5):** $\tfrac1n\mathrm{tr}\Sigma_1\to1$, $\tfrac1p\mathrm{tr}\Sigma_2\to\sigma_x^2$, $\tfrac1n\mathrm{tr}\Sigma_\varepsilon\to\sigma_\varepsilon^2$, $\theta_1=\lim\mathrm{tr}(\Sigma_\varepsilon\Sigma_1)/(n\sigma_\varepsilon^2)$, $\theta_2=\lim\mathrm{tr}(\Sigma_2^2)/(p\sigma_x^4)$, plus $\theta_3,\theta_4$ with rate conditions. Appendix D verifies these for stationary processes with exponentially decaying autocorrelation.

**Estimators.**
$$\hat\beta_r=\arg\min_\beta \tfrac1n\|y-X\beta\|^2+\tfrac{p\lambda_n}{n}\|\beta\|^2,\qquad \hat\beta_l=\arg\min_\beta \tfrac1n\|y-X\beta\|^2+\tfrac{\lambda_n}{\sqrt n}\|\beta\|_1 .$$
Ridgeless is $\arg\min\|\beta\|$ s.t. $X\beta=y$ (OLS when $p\le n$).

**Loss.** Bayes risk $R(\hat\beta,F)=E_F\|\Sigma_2^{1/2}(\hat\beta-\beta_0)\|^2$ (excess over $\sigma_\varepsilon^2$). The zoomed-in relative error versus zero is
$$\Delta(\hat\beta)=\frac{p}{n\tau^2}\Big(\|\Sigma_2^{1/2}(\hat\beta-\beta_0)\|^2-\|\Sigma_2^{1/2}\beta_0\|^2\Big),$$
and $\Delta<0$ w.p.→1 means the estimator beats zero. The scaling shows that any improvement is of order $n\tau^2/p$, against signal variance of order $\tau$. **The share of explainable variance that any method can capture is therefore $O(n\tau/p)\to0$.** This is the core of the "weak" definition.

## Main results (theory)

| Result | Statement |
|---|---|
| **Thm 1** (needs Gaussian $\varepsilon$) | Zero is asymptotically optimal: $R(0,F)/R(F)\to1$ for every $F$ in the class. |
| **Thm 2** (ridge, $\lambda_n=\lambda/\tau$) | $\Delta(\hat\beta_r)\xrightarrow{P}\alpha^*=2\theta_2\sigma_x^4\big(\tfrac{\sigma_\varepsilon^2\theta_1}{2\lambda^2}-\tfrac{\sigma_\beta^2}{\lambda}\big)$ |
| **Cor 1** (ridgeless) | $\Delta(\hat\beta_r(0))\xrightarrow{P}\infty$; any other linear interpolator, e.g. min-$\ell_1$, has an even larger norm. |
| **Thm 3** (K-fold CV, $\Sigma_1=I$, $\Sigma_\varepsilon=\sigma_\varepsilon^2I$, sub-exp. noise) | $\tau\hat\lambda_n^{CV}\xrightarrow{P}\sigma_\varepsilon^2/\sigma_\beta^2$; no knowledge of $\tau$ needed. |
| **Thm 4** (Lasso) | With $\lambda_n$ set by $\tfrac{p}{n^2\tau^2}E_{U\sim N(0,\Sigma_2)}\|(2\sigma_\varepsilon\sqrt{\theta_1}|U|-\lambda_n)_+\|^2=C_\lambda$, w.p.→1 $c_\alpha\le\Delta(\hat\beta_l)\le C_\alpha$. Here $c_\alpha,C_\alpha$ are the two roots of $x-\sqrt{2C_\lambda x/c_2}=-C_\lambda/(100C_2)$, both $\ge0$. They →∞ as $\lambda_n\to0$ and →0⁺ as $\lambda_n\to\infty$. |
| **Prop 1** (OOS $R^2$, Thm 3 setting, $n_{oos}n^2\tau^2/p^2\to\infty$) | $R^2_{oos}(\hat\beta_r(\lambda^{opt}))=\tfrac{n}{p}\theta_2(R^2)^2(1+o_P(1))$, with $R^2=\tau\sigma_x^2\sigma_\beta^2/(\tau\sigma_x^2\sigma_\beta^2+\sigma_\varepsilon^2)$. |
| **Thm 5** (benchmark $W$, $\dim W=d=o(n^2\tau/p)$, $X=W\eta_0+U$) | Ridge on $M_Wy$ vs $M_WX$, added to the OLS benchmark, improves on the benchmark by the same $\alpha^*$ at the same scale. |

**Reading Thm 2.**
- $\alpha^*<0$ iff $\lambda>\sigma_\varepsilon^2\theta_1/(2\sigma_\beta^2)$. The minimum is at $\lambda^{opt}=\sigma_\varepsilon^2\theta_1/\sigma_\beta^2$, where $\alpha^*_{\min}=-\theta_2\sigma_x^4\sigma_\beta^4/(\sigma_\varepsilon^2\theta_1)$ (follows directly from the formula; not printed in the paper). As $\lambda\to\infty$, $\alpha^*\to0^-$: heavy shrinkage never hurts relative to zero. Figure 3 sets all constants to 1, so $\alpha^*=1/\lambda^2-2/\lambda$.
- **Own insight:** with $\theta_1=1$, $\lambda_n^{opt}=\sigma_\varepsilon^2/(\tau\sigma_\beta^2)$ is exactly the posterior-mean penalty under a **Gaussian** prior $\beta_j\sim N(0,\tau\sigma_\beta^2/p)$. Ridge is the best *linear* rule for any prior with that variance, and in the weak regime only the prior's second moment shows up in the limit. That is why spike-and-slab sparsity in the DGP buys Lasso nothing.

**Mechanism (Lasso).** Lasso selects the few covariates with the largest *noise* realizations and discards the diffuse aggregate signal. At large penalties it returns exactly zero.
- Footnote 10 claims elastic net cannot beat ridge (proof "omitted", for $\Sigma_2=I$ only).
- Earlier small-signal Taylor arguments (Wang et al. 2020) are criticized for interchanging limits.

**Proof technology** (Appendix C). For ridge: localization, square-loss duality, CGMT reduction to a scalar saddle problem, and concentration of quadratic forms. The CV proof bounds the penalty away from zero and controls the validation objective uniformly. Lasso gets only bounds, via soft-thresholding in the auxiliary problem, not an exact risk curve.

## Main results (simulations)

**Linear design.**
- Setup: $(\Sigma_1)_{ij}=2^{-|i-j|}$; $\Sigma_\varepsilon$ diagonal $U(0.5,1.5)$; $\Sigma_2$ with $U(0.5,1.5)$ eigenvalues and random eigenvectors. This gives $\theta_1=1$, $\theta_2=13/12$, $\theta_3=\theta_4=5/3$.
- $p/n=1$, $b_0\sim q\delta_0+(1-q)N(0,(1-q)^{-1})$ with $q=0.5$, $\tau=n^{-0.3}/4$, so population $R^2$ is 4.9% ($n=200$) or 2.5% ($n=2{,}000$). 1,000 replications.
- Ridge at $\lambda=0.5,1,2$ has theoretical centers $\alpha^*=0,\,-13/12,\,-13/16$. Histograms concentrate on these as $n$ grows, and at $\lambda=1$ almost all mass is $<0$.
- Lasso at $C_\lambda\in\{50,5,0.5\}$ lies mostly inside $[c_\alpha,C_\alpha]$ and is positive in almost all large-$n$ samples.

**OOS $R^2$ (Fig. 6).** With $n=p=2{,}000$ and population $R^2$ from 0.5% to 10%, mean $R^2_{oos}$ tracks $\theta_2(R^2)^2$ closely at small $R^2$. For example, population $R^2=2.5\%$ implies $R^2_{oos}\approx0.07\%$.

**Trees** (results for linear inputs; trees are invariant to the monotone transform):

| Population $R^2$ | RF vs zero | GBRT vs zero | Active vars RF / GBRT (of 2,000) |
|---|---|---|---|
| 2.5% | does not beat zero | does not beat zero | 1999.5 / 28.8 |
| 10% | beats zero | struggles | 1999.7 / 64.6 |
| 40% | clearly beats zero | beats zero in most samples | 2000 / 1736.5 |

Tuning: RF uses 500 trees, depth 5–50 and tuned feature subsampling. GBRT uses depth 1–6, learning rate 0.001–0.5, ≤100 trees at 2.5–10% and up to 10,000 at 40%. GBRT also has higher variance. The authors link boosting's sparsity to the boosting/Lasso-path connection (Efron et al. 2004).

**NNs** ($y=\sum_j\beta_jf(Z_{ij})+\varepsilon$, $Z=f^{-1}(X)$, with $f$ = tan, cube, sinh). The network has one hidden layer of 32 units and is trained by plain SGD with batch 200; learning rate and epochs are tuned jointly. $\ell_2$ and early stopping put most mass below zero; $\ell_1$ is clearly worse.

## Main results (empirics)

Table 1 reports $R^2_{oos}$ in %, with standard deviations across random splits in parentheses. Benchmarks are:
- Finance 1: expanding historical mean.
- Finance 2: zero.
- Macro 1a, Macro 2 and Micro 2a: intercept.
- Macro 1b: AIC-selected AR, with ML methods fitted to the AR residuals.
- Micro 1: the Giannone et al. benchmark.
- Micro 2b: intercept + no-case dummy + number of appellate takings decisions.

| Dataset | Ridge | Lasso | OLS/Ridgeless | RF | GBRT | NN($\ell_2$) | NN($\ell_1$) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Fin 1: annual equity premium, 16 predictors, test 1965–2021 | 0.80 | −12.19 | −81.08 | −1.08 | −14.21 | 0.30 | −10.77 |
| Fin 2: monthly stock returns, 920 chars, test 1987–2021 | 0.19 | 0.10 | −1.25 | 0.08 | −0.30 | **0.26** | 0.14 |
| Macro 1a: IP growth, 119 FRED-MD, vs intercept | 15.29 | 15.40 | −1375 | **24.39** | 16.44 | 16.94 | 19.09 |
| Macro 1b: IP growth vs AR | 3.49 | 3.69 | −2939 | **8.01** | 1.11 | 7.09 | 5.39 |
| Macro 2: growth, 90 countries | 6.58 (4.83) | −14.58 (43.74) | −837 | **9.67** (9.33) | 1.28 | 4.00 | 1.92 |
| Micro 1: state murder rates | 0.48 (0.84) | −1.01 | −13198 | −10.25 | −5.07 | **0.49** (0.27) | −6.77 |
| Micro 2a: takings, vs intercept | 26.27 (7.50) | 20.37 | −12729 | **27.63** | 16.44 | 23.87 | 23.37 |
| Micro 2b: takings, vs 3-var benchmark | 1.89 (3.09) | −3.43 | −14724 | 0.72 | −6.45 | **3.16** (4.52) | −1.73 |

- **Fin 2 portfolios.** Monthly equal-weighted long top / short bottom predicted-return decile (no costs): Sharpe NN($\ell_2$) 2.13, ridge 1.64, NN($\ell_1$) 1.55, GBRT 0.80.
- **Fin 1.** The most important variables for ridge and NN($\ell_2$) are equity issuance (eqis), then d/p. The NN has 72 parameters on 17–73 observations.
- **Macro 2.** Excluding a few extreme draws, Lasso's $R^2_{oos}$ is −0.56%. Black-market premium is the top variable in every model, the same variable Belloni et al.'s square-root Lasso picks. Forcing log initial GDP (the Solow prediction) into the benchmark makes all models worse.
- **Splits.** Fin 1 uses 57 expanding annual refits. Fin 2 uses 35 annual refits with **2-fold CV** and narrow fixed grids ($\log\lambda\in[6,7]$ for ridge, $[-3.4,-2.4]$ for Lasso). Macro 1 uses 45 annual refits (Feb 1960–Dec 2019). Macro 2 uses 100 random half-splits. Micro 1 has 104 time × state splits; Micro 2 has 100 time × circuit splits.
- **Tuning.** Ridge and Lasso elsewhere use glmnet's default 10-fold CV. NN hidden width is about √(inputs).
- **Variable importance** (Fig. 10) is the drop in $R^2_{oos}$ from zeroing one standardized feature. It shows dense weights for the winning member of each pair.

## Robustness / caveats

- **Appendix A stress tests** use ridge $\lambda=1$ and Lasso $C_\lambda=5$.
  - (I) More zeros: Lasso improves and some draws beat zero, but ridge still beats zero in nearly all draws.
  - (II) A changed $p/n$: modest gains.
  - (III) $t_4$ covariates plus heteroskedastic noise $\propto\exp(\alpha X_i^\top\delta/\cdot)$ with $\alpha=0.5$: results close to baseline.
- **Gaussianity is load-bearing in the proofs.** Thm 1 needs Gaussian noise and all theorems need Gaussian $X$. Universality is argued from simulations only.
- **The CV theorem is iid only.** The empirical work uses glmnet's 10-fold CV inside expanding windows on autocorrelated macro and finance series.
- **Internal inconsistencies** (checked against the PDF):
  - Eq. 17 prints the scaling $pn^{-1}\tau^{2}$; consistency with Eq. 8 and Thm 2 requires $pn^{-1}\tau^{-2}$.
  - Macro 1a text says ML $R^2_{oos}$ ranges over 14.13–24.15% and OLS is "−16"; Table 1 shows 15.29–24.39 and −1375.
  - Micro 2b text gives RF 0.47%; the table gives 0.72%.
  - Appendix A prose raises zeros to 90%, but the caption sets $q=0.1$, which means 10% zeros under the paper's own notation.
  - Prose says Case II *reduces* $p/n$ (fewer predictors), but the caption sets $n/p=0.5$, i.e. $p=2n$.
  - "Sinh" is printed as $(e^x+e^{-x})/2$, which is cosh and not invertible.
  - Fig. 6 text sets $n_{oos}=\lfloor\tau^{-3}\rfloor$; the caption says 60,000.
  - The Fin 1 NN {16,4,1} has 73 parameters, not 72.
  - Feature counts in Appendix Table B1 (61, 297, 217/215 inputs) differ from the text (62, 284, 138 covariates).

## Critique

- **The theory and the headline empirical case live in different regimes.** Assumption 4 needs $p/n$ bounded away from 0. Fin 2 has millions of stock-months against 920 predictors, so $n\gg p$. There Lasso does beat zero (0.10%), which the theory says cannot happen in the weak regime. Lasso also edges ridge in Macro 1a/1b. The evidence is "dense ≥ sparse more often than not", not a uniform confirmation.
- **No formal forecast comparison.** There are no Diebold–Mariano or Clark–West tests. The split-level standard deviations are large relative to means (Micro 1 ridge 0.48 ± 0.84; Micro 2b ridge 1.89 ± 3.09; Macro 2 Lasso ± 43.74). The OLS numbers (−13,198%) mostly reflect $p\approx n$ blow-ups.
- **The definition of weak is generous to ridge.** It assumes iid coefficients with a common variance, i.e. homogeneous tiny effects, where $\ell_2$ shrinkage is near-Bayes by construction. With a few moderate signals plus many tiny ones (mixed strength), Thm 5 needs the strong ones to be known ex ante as $W$. Choosing $W$ from the data is left to future work.
- **Prop 1 is the most useful practical result:** a small $R^2_{oos}$ is a second-order statistic. With $n=p$ and $\theta_2=1$, an $R^2_{oos}$ of 0.19% corresponds to a population $R^2$ of roughly $\sqrt{0.0019}\approx4\%$ (own calculation). The mapping assumes iid data and a stable DGP, so it cannot be applied literally to Fin 2's panel.
- The NN results use deliberately crippled training (plain SGD, no Adam, batch-norm or ensembling). They isolate the regularizer but say little about state-of-the-art NN performance.

## Relevance for practice

- **Return prediction:** default to $\ell_2$-type shrinkage, i.e. ridge, NN weight decay, early stopping, or RF over GBRT, when per-feature signals are tiny. Lasso and boosting will discard a diffuse aggregate signal. Never run ridgeless or interpolating linear models on weak-signal targets.
- **Penalties diverge like $1/\tau$.** Search grids should extend far into heavy shrinkage, and a selected penalty at the grid edge is a red flag.
- **Benchmark design:** fit strong, theory-motivated predictors (intercept, AR lags, known factors) unpenalized. Then ridge the residualized features ($M_WX$ on $M_Wy$), projecting on training data only, including inside CV folds (Thm 5).
- **Interpreting small OOS $R^2$:** values like 0.2% for monthly stock returns are consistent with a population $R^2$ an order of magnitude larger and still support a high-Sharpe long–short decile spread (1.64–2.13 here, before costs, equal-weighted, so tilted to small caps).
- **Model diagnosis:** ridge beating Lasso is evidence of weak signals, not of a dense DGP. Don't use it to argue about economic sparsity or for variable selection.
- **Related:** Gu–Kelly–Xiu (2020) supplies the Fin 2 data and design. Giannone–Lenza–Primiceri (2022) supplies five of the datasets and the sparsity debate. See also [[Deep Learning Statistical Arbitrage (DeepLearningStatisticalArbitrage_GujarroPelgerZanotti.pdf)]] for ML return prediction in this vault.
