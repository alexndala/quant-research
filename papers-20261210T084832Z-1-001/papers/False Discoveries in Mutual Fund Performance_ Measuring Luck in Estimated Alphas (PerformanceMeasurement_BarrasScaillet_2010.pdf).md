# False Discoveries in Mutual Fund Performance: Measuring Luck in Estimated Alphas

Laurent Barras, Olivier Scaillet, and Russ Wermers. *The Journal of Finance* 65(1), February 2010, pp. 179–216. DOI: 10.1111/j.1540-6261.2009.01527.x. [Local source PDF](<../../Finance/PerformanceMeasurement_BarrasScaillet_2010.pdf>). All 38 pages were read and central figures and tables visually inspected. The [author-hosted April 2009 version](https://scaillet.ch/pdfs/FDR.pdf) includes the matching supplementary appendix; its appendix pages 1–26 were read in full, with numerical estimation and simulation tables inspected. Published article numbers govern main-text results below; appendix references refer to that author version.

## Why this matters

When thousands of funds are tested, a positive alpha with a conventional p-value is not enough to establish skill. Even if every fund has zero true alpha, some will look exceptional. Conversely, assuming every fund has zero alpha and attributing every extreme estimate to luck can conceal actual performance. This paper estimates how much of the fund population is consistent with zero alpha, then uses that estimate to subtract expected lucky and unlucky discoveries from the observed tails.

Its contribution is an application and directional extension of false-discovery methods to fund performance. It estimates population proportions and tail composition rather than identifying each fund's true type with certainty. A fund-selection exercise then changes the size of the selected positive tail as its estimated contamination changes. The approach does not require inversion of a thousands-by-thousands residual covariance matrix.

The empirical result is asymmetric. In the 1975–2006 sample, long-run positive net alpha is very rare after the luck adjustment, while a substantial minority has negative alpha. Short five-year records contain somewhat more positive performance. The results concern a particular factor model, fund population, horizon, and cost definition. They should not be converted into a timeless probability that any contemporary active manager has skill.

## Statistical objects and the three-group mixture

There are $M$ funds with true regression intercepts $\alpha_i$. Let $\pi_0$ be the population fraction with zero alpha, $\pi_A^-$ the fraction with negative alpha, and $\pi_A^+$ the fraction with positive alpha; these sum to one. In the main analysis, alpha is net of fund expenses and trading costs but excludes loads and investor taxes. “Unskilled” means unable to generate a positive investor surplus after those costs, not necessarily an absence of any forecasting ability.

Each fund has an estimated alpha, its standard error, a t-statistic $t_i$, and a two-sided equal-tail p-value $p_i$. At significance level $\gamma$, define observed proportions, expressed relative to all $M$ funds,

$
\hat S_\gamma^+=\frac1M\sum_i\mathbf1\{p_i<\gamma,\hat\alpha_i>0\},\qquad \hat S_\gamma^-=\frac1M\sum_i\mathbf1\{p_i<\gamma,\hat\alpha_i<0\}.
$

For a correctly calibrated zero-alpha test, the chance of falling into either rejection tail is $\gamma/2$. The expected all-population proportion of lucky null funds in the positive tail is therefore $\pi_0\gamma/2$, and the unlucky proportion in the negative tail is the same. The estimated non-null tail fractions are

$
\hat T_\gamma^+=\hat S_\gamma^+-\hat\pi_0\gamma/2,\qquad \hat T_\gamma^-=\hat S_\gamma^--\hat\pi_0\gamma/2.
$

These are tail counts after a null correction, not an individualized posterior for every selected fund. The paper neglects positive-alpha alternatives that land significantly in the negative tail and negative-alpha alternatives that land significantly in the positive tail. Their probability is negligible in its illustrative strong-signal calibration; this is an approximation that need not be negligible for every alternative distribution.

The difference between a population fraction and a fraction within a tail is essential. If 3% of all funds are selected and 1.5% of all funds are estimated lucky members of that selection, estimated contamination is 50%, not 1.5%. Likewise, a small positive-alpha population fraction can still be concentrated enough in the extreme tail to support useful selection.

## Estimating the null proportion and its power limitation

Zero-alpha p-values are uniform on $[0,1]$ when tests are calibrated. Strong nonzero alphas tend to produce small p-values. For a threshold $\lambda$, count $W(\lambda)=\#\{i:p_i>\lambda\}$ and estimate

$
\hat\pi_0(\lambda)=\frac{W(\lambda)}{M(1-\lambda)}.
$

The high-p-value region estimates the height of the uniform null component. The method does not require a parametric distribution for positive and negative alphas, but it does rely on alternatives contributing little to that region. A small $\lambda$ risks alternative contamination; a large $\lambda$ leaves few observations and increases variance.

The limitation follows directly from the mixture identity. If $G_A$ is the p-value distribution among non-null funds, then

$
E[\hat\pi_0(\lambda)]=\pi_0+(1-\pi_0)\frac{1-G_A(\lambda)}{1-\lambda}.
$

Weak nonzero alphas can therefore be counted as null-like. This upward null-proportion bias leads to conservative non-null estimates and can make an economically small positive-alpha population difficult to detect. The formula is a deduction from the paper's mixture model, not an additional empirical estimate. The article itself recognizes this issue when adding expenses back: low signal-to-noise makes the null and alternative t-distributions hard to distinguish.

Accordingly, the estimated 75.4% zero-alpha share should be interpreted within this testing and identification framework. It is not a direct observation that 75.4% of managers have an economically exact zero intercept. Nor does a nonsignificant individual alpha establish zero skill. Calibrated tests, adequate power, and sufficiently weak cross-sectional dependence are conditions for the proposed population interpretation.

## Exact threshold selection from the supplementary appendix

Appendix A specifies the otherwise easy-to-miss tuning steps. Evaluate $\lambda\in\{0.30,0.35,\ldots,0.70\}$. Resample the $M$-vector of fund p-values with replacement 1,000 times and compute $\hat\pi_0^b(\lambda)$ on every draw. Use the smallest original-sample $\hat\pi_0(\lambda)$ as a plug-in target and select the $\lambda$ minimizing

$
\widehat{\mathrm{MSE}}(\lambda)=\frac1{1000}\sum_{b=1}^{1000}\left[\hat\pi_0^b(\lambda)-\min_{\lambda'}\hat\pi_0(\lambda')\right]^2.
$

This estimates MSE against a data-based proxy for the unknown true null proportion; it is not an oracle MSE. Fixed $\lambda=0.5$ or 0.6 gives similar estimates in the authors' illustrated calibrations, but that robustness is not guaranteed for arbitrary low-power alternatives.

For total positive and negative population proportions, evaluate corrected tail estimates on $\gamma\in\{0.30,0.35,\ldots,0.50\}$. For each sign, use 1,000 p-value bootstrap draws and minimize squared deviation from that sign's maximum original-sample corrected estimate over the gamma grid. Compare the minimized MSEs for the two signs. Retain the estimate from the lower-MSE sign and set the other sign's population share by the adding-up restriction $1-\hat\pi_0$. This last step is part of the actual estimator, not merely a cosmetic normalization.

At finite gamma, $\hat T_\gamma^\pm$ identifies detected alternatives rather than all alternatives. Choosing a sufficiently permissive gamma is intended to capture most of the alternative mass. It cannot solve fundamentally low testing power. Boundary handling, such as clipping a negative share or a null share above one, must be explicit in any independent implementation; the appendix does not give a complete executable convention for every such case.

For a fixed lambda under independence, writing $q=\Pr(p>\lambda)$ gives $\operatorname{Var}(\hat\pi_0)=q(1-q)/[M(1-\lambda)^2]$. At $M=2,076$, $\pi_0=0.75$, and $\lambda=0.6$, null-dominated $q=0.30$ gives a standard deviation near 2.5 percentage points. Appendix A derives standard deviations for the tail corrections including their covariance with the null estimate. Reusing these independence-style formulas under strong residual commonality is not automatically valid.

## Factor model, bootstrap p-values, and data construction

The baseline is Carhart's four-factor monthly excess-return regression:

$
r_{i,t}=\alpha_i+b_i r_{m,t}+s_i\mathrm{SMB}_t+h_i\mathrm{HML}_t+m_i\mathrm{MOM}_t+\epsilon_{i,t}.
$

The market is the CRSP NYSE/Amex/Nasdaq value-weighted portfolio; factor-mimicking portfolios come from Kenneth French's data. The risk-free proxy is the beginning-of-month 30-day Treasury-bill yield. Alpha standard errors use Newey–West heteroskedasticity/autocorrelation adjustment. The PDF does not specify every bandwidth and finite-sample scaling choice, so exact reproduction needs those settings documented separately.

A conditional robustness model adds products of the market excess return with four demeaned lagged instruments: one-month bill yield, CRSP dividend yield, ten-year minus three-month Treasury spread, and Baa-minus-Aaa yield spread. Only the market loading varies with these instruments in the displayed model. The notation is $z_{t-1}$ even though one prose sentence says end of month $t$; the intended conditioning convention is lagged public information. Full-sample demeaning is an evaluation convention, not a live signal-calibration protocol.

Individual alpha p-values use 1,000 residual-only bootstrap replications. Fit the factor model, resample estimated residuals with replacement, impose zero alpha by generating returns from the fitted factor component plus resampled residuals, refit, and recompute the studentized alpha. The appendix gives the equal-tail p-value for potentially asymmetric bootstrap distributions:

$
\hat p_i=2\min\left\{\frac1Q\sum_q\mathbf1(t_i^{*q}>t_i),\frac1Q\sum_q\mathbf1(t_i^{*q}<t_i)\right\},\qquad Q=1000.
$

This differs from counting bootstrap absolute t-statistics beyond the observed absolute statistic when the null distribution is asymmetric. Finite bootstrap draws also discretize p-values; the exact strict-inequality and zero-p-value convention should be recorded. The paper reports a block-bootstrap robustness with block length $T^{1/5}$ and little change, after checking individual residual heteroskedasticity, autocorrelation, and ARCH. It does not supply random seeds or all code needed for a bitwise replication.

CRSP returns run January 1975–December 2006. Share-class net returns are weighted by beginning-of-month class assets. Fund objectives come from Thomson/CDA through MFLINKs because of better historical consistency. Missing objectives are carried forward. The final sample has 2,076 domestic active open-end equity funds with at least 60 monthly returns, which need not be consecutive. After a missing return, delete the next observation because CRSP can report a cumulative return over the gap. A 36-month minimum reportedly gives similar conclusions, but requiring a long record can still alter the selected population even in an initially survivorship-free database.

There are 1,304 growth, 388 aggressive-growth, and 384 growth-and-income funds. A category assignment requires at least 60 months in that objective. The paper does not provide a complete list of historical fund identifiers or original data vintages. Sample replication must therefore reconcile share classes, objective histories, missing-return treatment, and eligible record lengths before interpreting differences in estimated shares.

## Dependence and the simulations

The procedure uses marginal fund p-values, but that does not make it immune to arbitrary dependence. If all zero-alpha funds have perfectly correlated residuals, their p-values can coincide, and a large cross-section supplies almost no extra information about the null histogram. The paper explicitly acknowledges this counterexample. Consistency depends on a sufficiently informative cross-sectional average, not merely a large nominal number of funds.

Observed average pairwise four-factor residual correlation is 0.08. Fifteen percent of fund pairs have no overlapping observations; average overlap is reported around 55%. The author appendix operationalizes a dependence scenario using 898 funds with complete 2002–2006 records, estimates their residual covariance, and adds 502 independent funds to obtain 1,400. This is a calibration device for overlap and heterogeneity, not a proof that missing observations make every noncontemporaneous pair independent economically.

The Monte Carlo generates 384 monthly observations for 1,400 funds. Four Gaussian factor returns have empirical covariance; empirical factor loadings are used. Independent-case residual standard deviation is 0.021 monthly. Assign 75% zero alpha, 23% annual alpha -3.2%, and 2% annual alpha +3.8%; noncentral t means are approximately -2.5 and +3. Run 1,000 simulations. The simulated null p-values use Student distributions with $T-5$ degrees of freedom, unlike the empirical residual bootstrap.

Appendix Tables AI–AII show approximately unbiased shares in this strong-signal design. Under independence, the estimated positive-alpha share averages 2.0%, with a 90% interval 0.3–3.8%. With the calibrated dependence it averages 1.9%, interval 0.0–6.5%. The null-share interval widens from 71.7–78.6% to 69.5–80.8%. Those numbers qualify broad claims that dependencies have no effect: point estimates remain good in the tested design, while uncertainty can materially widen for the rare skilled group. Further block and residual-factor designs are described but not fully tabulated.

## Long-term and five-year findings

The equally weighted all-fund portfolio has annualized four-factor alpha -0.48%, p=0.12, market beta 0.95, and adjusted $R^2=98.0\%$. The conditional counterpart is -0.60%, p=0.09. These portfolio estimates are not the same object as averaging lifetime intercepts across funds with different histories.

Table II's lifetime decomposition is 75.4% null-like, standard deviation 2.5 points; 24.0% negative, standard deviation 2.3; and 0.6% positive, standard deviation 0.8. The positive estimate is statistically indistinguishable from zero. The corresponding displayed counts are 1,565, 499, and 12. They are estimated category sizes, not an identified list of which twelve funds truly have positive alpha.

The tail calculation makes the adjustment tangible. At two-sided gamma 0.05, 2.2% of all funds lie in the positive significant tail; 1.9% are estimated lucky nulls and only 0.3% detected positive alternatives. At gamma 0.20, the positive tail grows to 8.2%, of which 7.6% is null contamination and 0.6% detected positive alternatives. By contrast, the negative tail at gamma 0.05 contains 11.7% of all funds, with 1.9% unlucky nulls and 9.8% detected negative alternatives. Raw right-tail annual alpha estimates of 4.8–6.5% are subject to selection and luck; they are not unbiased forecasts of the selected funds' future returns.

For short-term performance, partition 1977–2006 into six nonoverlapping five-year intervals and retain complete 60-month fund records in each. Pool the resulting 3,311 fund-period records as separate observations. Estimated shares are 72.2% null-like, 25.4% negative, and 2.4% positive, standard deviations 2.0, 1.7, and 0.7 points. The positive count is 80 fund-periods, not 80 distinct managers. Repeated appearances of the same fund introduce additional dependence beyond a simple independent-record interpretation.

At gamma 0.05, the short-horizon positive tail is 3.5% of records, with 1.8% lucky and 1.7% detected positive alternatives. At gamma 0.10, corrected positive mass is already 2.3%, near the 2.4% population estimate. This motivates selecting the extreme positive tail rather than fixing a broad decile. The statement that all right-tail funds are skilled would still be false: approximately half of even the 5% significance positive tail is estimated lucky.

## Changes over time, fees, and model sensitivity

Annual expanding-history estimates from end-1989 through end-2006 show the positive share declining from 14.4% to 0.6%, and the negative share rising from 9.2% to 24.0%. The universe expands from 427 to 2,076 eligible funds. This combines entry, longer records, and changing performance of older funds; it is not a fixed-universe causal estimate of competition's effect. Competing explanations include industry growth, improved market efficiency, fund scale, and manager departures.

Size and age sorts show larger negative-alpha shares in older/larger groups. The largest size quintile has 34.3% negative versus 16.4% in the smallest; the oldest age quintile has 29.9% versus 16.5% in the youngest. Positive-alpha shares are not monotonically decreasing in every size bin. High-flow funds have an estimated 18% positive share in the preceding five years but only 2.4% subsequently. Lowest-flow funds' negative share declines from 47.1% to 27.0%. These conditional associations are consistent with inflows reducing future surplus, but do not isolate a causal capacity effect or prove investor irrationality.

Pre-expense returns add one-twelfth of the most recently reported annual expense ratio to each monthly net return. The eligible sample becomes 1,836 funds. Estimated shares are 85.9% null-like, 4.5% negative, and 9.6% positive. Trading costs remain embedded; these are not frictionless gross returns. Published Table VI swaps the count arithmetic for the two non-null groups: 4.5% of 1,836 is approximately 83 and 9.6% approximately 176, while its printed number row reverses them. Use the proportions and explicitly corrected arithmetic rather than copying the row as consistent data.

The higher pre-expense null share does not mean adding expenses destroys economic skill. With small pre-expense alphas, alternatives can remain difficult to distinguish from nulls. The article gives a t-noncentrality near 0.9 for an illustrative expense add-back, with approximately 18% chance of a negative estimated pre-expense t-statistic. This is direct evidence of the estimator's power limitation. The pre-expense positive share is an estimated detectable mixture component, not a complete census of every slightly positive gross-alpha manager.

Benchmark choice also matters. CAPM gives negative and positive shares 14.3% and 8.6%; Fama–French three-factor gives 25.0% and 1.7%; Carhart gives 24.0% and 0.6%. CAPM right-tail funds load on size and value; three-factor right-tail funds load on momentum. Multiple-testing adjustment cannot repair an omitted-factor alpha definition. The intended “skill” always remains relative to the specified benchmark.

## Annual fund selection and achieved error control

For each year-end 1979–2005, estimate each eligible existing fund's alpha and p-value using the previous five years. For gamma values 0.01, 0.02, through 0.60, estimate positive-tail contamination

$
\widehat{\mathrm{FDR}}_\gamma^+=\frac{\hat\pi_0\gamma/2}{\hat S_\gamma^+}.
$

Only positive-alpha funds belong to this tail; a small two-sided p-value alone would also select negative performers. Skip undefined ratios when no funds qualify, with any fallback explicitly documented. For each target 10%, 30%, 50%, 70%, or 90%, choose the grid value whose estimated FDR is closest to the target. Equal-weight selected funds for the following year; when a fund disappears, reallocate its weight to survivors for the remainder. Repeat annually through the 1980–2006 holding sample.

The paper's target is not a guaranteed upper bound. A requested 10% target achieves average estimated FDR 41.5%, selecting 3.0% of funds; some years have too little estimated skill to reach the target. The 30% target achieves 47.5%, selecting 8.2%. More permissive targets increase diversification and contamination. Choosing “closest” rather than “at most” is important for reproducing these outcomes.

Reported annualized four-factor alphas are 1.45%, 1.15%, 0.95%, 0.68%, and 0.39% across those targets; bootstrap p-values are 0.04, 0.05, 0.10, 0.15, and 0.30. Residual volatility declines from 4.0% to 2.7% and information ratio from 0.36 to 0.14. For the most restrictive target, only 36.7% of originally selected funds remain one year later, 12.8% after two, and 3.4% after three. These are selection-retention rates, not asset-weight turnover percentages.

Returns are net of fund operating expenses but not necessarily investor loads, taxes, or platform switching costs. Testing several FDR targets adds a strategy-choice dimension beyond fund-level multiplicity; the displayed p-values are not presented as familywise-adjusted tests across every strategy variant. Figure 5 also shows declining expanding-window alpha and narrowing advantage over fixed top-decile rules. Neither the full-period 1.45% estimate nor the fitted FDR fraction guarantees present-day performance.

## Interpretation and replication boundaries

The Bayesian discussion interprets a tail-average null probability as $\pi_0(\gamma/2)/E[S_\gamma^+]$. This is distinct from a local posterior conditional on an individual exact t-statistic. The empirical ratio estimates that tail composition in a large cross-section; finite-sample expectation of a ratio is not generally ratio of expectations, and zero selections need a convention. The appendix's Bayesian decision illustration additionally assumes specific null/alternative densities and misclassification costs, whereas the main frequentist population estimator avoids those parametric alternatives.

A reproducible implementation therefore needs valid individual null distributions, full fund eligibility histories, explicit threshold grids, bootstrap conventions, dependence diagnostics, and a clear cost/benchmark definition. The retrieved appendix supplies the MSE grids and simulation calibration, but not seeds, full empirical data, or every numerical boundary rule. Weak alternatives, factor misspecification, time-varying alpha, and strong common residual shocks remain failure modes.

The durable lesson is to estimate how much of a selected performance tail is plausibly noise before treating the tail as an opportunity set. This paper provides an economical way to do that for a large fund cross-section and shows why a negative average can coexist with a large null-like majority. It also demonstrates the limit of the inference: estimating few detectable positive alphas is not the same as observing each manager's latent talent or proving the economic absence of small, hard-to-measure skill.
