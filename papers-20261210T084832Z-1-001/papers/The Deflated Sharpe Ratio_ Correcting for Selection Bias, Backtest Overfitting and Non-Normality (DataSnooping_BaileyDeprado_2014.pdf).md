# The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality

David H. Bailey and Marcos López de Prado. Supplied manuscript dated July 31, 2014, first version April 15, 2014, forthcoming in the *Journal of Portfolio Management*. SSRN identifier 2460551. Source: [DataSnooping_BaileyDeprado_2014.pdf](../../Finance/DataSnooping_BaileyDeprado_2014.pdf). The 22-page file contains the complete article, three appendices, code, four groups of exhibits, and references. Page numbers below refer to that PDF.

## Why this matters

A research process that examines many candidate strategies will usually find a better historical Sharpe ratio than a process examining one, even if neither has any ability to predict returns. The reported winner therefore needs to be evaluated against the search that produced it. Its own return series is insufficient: information about the unselected alternatives changes the appropriate benchmark.

The paper's contribution is to combine an extreme-value approximation for the best Sharpe ratio across trials with a non-Gaussian sampling approximation for an individual Sharpe ratio. The result is the deflated Sharpe ratio, or DSR. It replaces an arbitrary fixed hurdle by a search-dependent hurdle, then measures how far the selected estimate clears that hurdle relative to its estimated sampling uncertainty. The calculation is simple enough to reproduce from a research ledger and return data.

The important practical insight is that sample length, return shape, variation across candidates, and the effective breadth of search all matter together. A high annualized Sharpe can be less compelling than it appears when it follows many experiments and comes from negatively skewed returns. The method is a diagnostic under explicit approximations. It is neither an automatic correction for every research bias nor a complete model of future strategy profitability.

## What is novel and what is inherited

The Sharpe ratio itself, the probabilistic Sharpe ratio, extreme-value theory, and multiple-testing methods predate this paper. The novelty is the particular combination: use an estimate of the expected maximum Sharpe under a null strategy class as the threshold inside the earlier probabilistic Sharpe formula. The authors also offer an approximate reduction from correlated trials to an implied independent-trial count.

The discussion of the probability of backtest overfitting refers to a separate procedure from other work. That procedure evaluates how a selection process behaves out of sample relative to alternative candidates. It is not computed by the DSR formula. Similarly, the online random-backtest demonstration motivates the problem but is not a new empirical validation of DSR in this manuscript.

The paper is methodological. It does not estimate an equity factor, specify an implementable Treasury strategy, or report realized investment performance after costs. The Treasury example is hypothetical and supplies numerical inputs to the statistic. The actual simulation experiment evaluates the expected-maximum approximation for Gaussian draws, rather than the complete strategy-selection rule under realistic market data.

## Inputs, notation, and units

Let $r_t$ be the selected strategy's excess return at a fixed sampling frequency, for $t=1,\ldots,T$. Define its sample Sharpe estimate $\widehat s=\bar r/\widehat\sigma$, sample skewness $\widehat\gamma_3$, and ordinary Pearson kurtosis $\widehat\gamma_4$. Normal returns have skewness zero and kurtosis three. Software returning excess kurtosis must add three before substituting into the displayed formula.

Let $\widehat s_n$ denote candidate Sharpe estimates across a declared strategy class. Write $v_s$ for the variance across these estimates and $N$ for the number of independent trials, or the effective count used as a substitute. These quantities concern the *cross-section of experiments*, whereas skewness and kurtosis concern the *time series of the selected strategy*. Mixing them changes the method.

All Sharpe quantities must have compatible units. If returns are daily and there are $A$ observations per year, an annualized Sharpe is $\sqrt A$ times the daily Sharpe under the usual scaling convention. Annualized cross-candidate Sharpe variance is $A$ times daily variance. Therefore convert both the winning Sharpe and cross-trial variance to daily units before using the daily observation count $T$. Skewness and kurtosis are dimensionless at the observed frequency; an annual return distribution can have different shape and is not obtained merely by relabeling daily moments.

The paper's numerical example uses $A=250$, not 252, and $T=1250$. Its reported numbers cannot be matched precisely if one silently substitutes a different annualization count. More fundamentally, square-root annualization assumes an appropriate dependence structure. It is a reporting convention here, not a remedy for autocorrelated strategy returns.

The candidate class and the scope of the search must be declared. Changing a signal transformation, universe, estimation window, holding period, stop-loss, cost assumption, or selection criterion can introduce another experiment. The article does not supply an operational taxonomy for counting every adaptive research decision. Keeping the actual candidate return series and a record of unsuccessful experiments is therefore essential to applying its proposed adjustment credibly.

## Expected maximum of independent trials

Suppose candidate Sharpe estimates are identically distributed Gaussian variables with mean $\mu_s$ and variance $v_s$, and are mutually independent. Define Euler's constant $\gamma_E\approx0.5772156649$, the standard normal CDF $\Phi$, and

$
m_N=(1-\gamma_E)\Phi^{-1}(1-1/N)+\gamma_E\Phi^{-1}(1-1/(Ne)).
$

The paper approximates the expected maximum by

$
E\left[\max_{1\leq n\leq N}\widehat s_n\right]\approx\mu_s+\sqrt{v_s}\,m_N.
$

Appendix 1 obtains the location-scale transformation exactly and imports the large-$N$ approximation for the expected maximum of standard normals. For positive scale, $\max_n(\mu_s+\sqrt{v_s}Z_n)=\mu_s+\sqrt{v_s}\max_nZ_n$. Thus only the approximation for $E\max Z_n$ needs to be established; the linear mean and standard-deviation scaling follow immediately.

The two inverse-normal evaluations approximate the mean of the limiting extreme-value distribution. They do not give a chosen upper quantile of the finite-sample maximum. This distinction matters because an expected maximum is a typical winner's level, while a familywise critical value is defined by a tail probability. Substituting one for the other requires a separate calibration argument.

For a zero-mean null strategy class, the DSR benchmark is

$
\widehat s_0=\sqrt{v_s}\,m_N.
$

If the null class has a nonzero mean, its mean belongs in the expected-maximum calculation. The zero-mean benchmark should not be described as a universal hurdle for every possible strategy population. The variance across candidate estimates can reflect both sampling noise and genuine differences in expected strategy performance. Treating it as a pure null dispersion is a modeling assumption, particularly when many unrelated economic strategies are pooled.

The expression is intended for sufficiently large $N$. At $N=1$, $\Phi^{-1}(0)$ is negative infinity, so the written approximation is not usable. The exact expected maximum for one zero-mean trial is zero. Small trial counts require exact numerical evaluation or a stated special case; a library function should not return an infinite negative benchmark. If the candidate Sharpe variance is zero, the deterministic limiting situation also needs separate handling rather than multiplying zero by an infinite quantile.

## Sampling uncertainty of one Sharpe estimate

The probabilistic Sharpe construction used by the authors is

$
PSR(s_0)=\Phi\left(\frac{(\widehat s-s_0)\sqrt{T-1}}{\sqrt{1-\widehat\gamma_3\widehat s+\frac{\widehat\gamma_4-1}{4}\widehat s^2}}\right).
$

The denominator is the estimated asymptotic standard-deviation factor for the Sharpe estimate. The associated standard error is that factor divided by $\sqrt{T-1}$. Under Gaussian returns it becomes $\sqrt{1+\widehat s^2/2}/\sqrt{T-1}$.

The following derivation explains the role of higher moments. It reconstructs the approximation rather than adding a new reported result. Write $z=(r-\mu)/\sigma$ and population Sharpe $s=\mu/\sigma$. A first-order influence function for the ratio of mean to standard deviation is $\psi(z)=z-\tfrac{s}{2}(z^2-1)$. Its variance is

$
E[\psi(z)^2]=1-s\gamma_3+\frac{s^2}{4}(\gamma_4-1).
$

This follows from $E z=0$, $E z^2=1$, $E z^3=\gamma_3$, and $E z^4=\gamma_4$. The covariance between estimation error in the mean and in the variance supplies the skewness term. The variability of squared observations supplies the kurtosis term. With positive estimated Sharpe, negative skewness increases the estimated uncertainty; positive skewness has the opposite sign, holding other terms fixed.

Finite fourth moments, a suitable central limit theorem, and stable parameters are needed for this approximation. Very heavy tails can make moment estimates unstable or invalidate the finite-variance influence-function argument. The formula also does not automatically account for serial dependence. With dependence, the long-run variance of $\psi(z_t)$ contains lagged covariances, while the paper's displayed denominator uses only the contemporaneous moments. Substituting an informal “effective sample size” is not a derivation of the required dependence correction.

Check that the estimated denominator is real and positive. A zero or negative fitted value is a diagnostic of a degenerate case, incompatible moment estimation, numerical error, or failure of the approximation. Clipping it silently to a small constant would manufacture statistical precision. Small samples also have uncertainty in the skewness and kurtosis estimates themselves, which the plug-in expression does not separately propagate.

## Deflated Sharpe ratio and interpretation

DSR is exactly the preceding PSR expression with $s_0=\widehat s_0=\sqrt{v_s}m_N$. Its five additional inputs beyond the winning Sharpe are trial dispersion, independent-trial count, sample length, skewness, and kurtosis. Increasing trial count or trial dispersion raises the benchmark. With a positive numerator, increasing sample length increases the standardized evidence. Changes in higher moments alter its estimated precision.

The output is a number between zero and one. It is not a Sharpe ratio expressed in return-per-risk units, nor a bias-corrected point forecast of a future Sharpe. Reporting “DSR equals 0.95” should be accompanied by the underlying benchmark and standardized statistic, rather than described as a reduced annualized Sharpe.

The source interprets PSR and DSR using probability language about the true Sharpe. A normal-CDF transformation of an asymptotic sampling statistic is not, by itself, a Bayesian posterior probability of skill. No prior over strategy skill or model for the selection event is supplied. More carefully, it is a one-sided confidence-style diagnostic against an estimated hurdle, conditional on the approximations and inputs.

Nor does a 0.95 cutoff automatically prove exact 5% familywise error control or 5% false discovery rate across the search. Under independent trials with common continuous null CDF $F$, the exact CDF of their maximum is $F(x)^N$. Its familywise upper-tail threshold at level $\alpha$ solves $F(x)=(1-\alpha)^{1/N}$. The DSR's expected-maximum hurdle plus a single-strategy standardization is a different construction. It can be useful without being identical to Bonferroni, Holm, or Benjamini–Hochberg procedures.

The distinction is especially relevant because the article describes the false discovery rate loosely as the probability that a rejected hypothesis is null. In the standard multiple-testing definition, FDR is the expected fraction of false rejections among rejections, with a convention when none are rejected. Those quantities are not interchangeable without additional structure. DSR is motivated by selection correction; that motivation does not establish every error-rate property associated with another procedure.

## Reproducing the Treasury illustration

The hypothetical winner has annualized Sharpe 2.5 over five years of daily observations. Set $T=1250$, $A=250$, $N=100$, annualized trial-Sharpe variance 0.5, skewness −3, and Pearson kurtosis 10. The required daily inputs are $\widehat s=2.5/\sqrt{250}$ and $v_s=0.5/250$.

Evaluate $m_{100}$ with the stated Euler constant and inverse-normal function. The daily hurdle is approximately 0.1132, equivalent to annualized Sharpe around 1.79. Substituting the daily winning Sharpe, daily hurdle, and return moments into PSR gives DSR approximately 0.9004, below the illustrated 0.95 decision threshold. These are reported example values, not results from historical Treasury returns supplied with the paper.

Keeping the winner and its moments fixed, the authors state that only 46 independent trials would give about 0.9505. Keeping a Gaussian shape instead, skewness zero and kurtosis three, 88 trials also give about 0.9505. These are sensitivity calculations illustrating the joint role of multiplicity and return shape; they do not establish optimal allowable search counts for arbitrary strategies.

No bond identifiers, auction dates, execution prices, financing assumptions, transaction costs, position sizing, or realized return observations accompany the illustration. One can reproduce the statistic from its numbers but cannot reconstruct an actual auction-cycle strategy backtest from this manuscript. The example should therefore remain a statistical worked case.

## Monte Carlo design and reported approximation error

Appendix 2 and its Python snippet evaluate the expected-maximum formula. For each tuple $(\mu_s,\sigma_s,N)$, draw $Q=10,000$ independent sets of $N$ Gaussian variables, take the maximum of each set, and average these maxima. Compare that mean with $\mu_s+\sigma_sm_N$. The error is the analytical approximation minus the Monte Carlo estimate. The standard deviation returned by the code is the dispersion of maxima; the Monte Carlo standard error of their mean is that dispersion divided by $\sqrt Q$.

The supplied code loops through 101 mean values from −100 to 100 and trial counts 10,20,...,1000, with $\sigma_s=1$. Exhibits also examine variance four, or standard deviation two. The plotted mean axis uses a narrower range than the full code grid, so reproduce the stated code and plot settings explicitly rather than assume they are identical. Neither a random seed nor a complete output dataset is included.

For variance one, the authors report occasional positive approximation errors below about 0.05 at small $N$, with error around 0.006 by 1000 trials. With variance four, the maximum displayed error is about 0.11. Doubling the standard deviation doubles the analytical approximation error in population, consistent with location-scale invariance. The reported Monte Carlo discrepancies also contain simulation noise; the heat maps do not establish deterministic uniform error bounds.

The experiment validates only an approximation to the mean maximum of iid Gaussian *Sharpe estimates*. It does not generate non-Gaussian return histories, estimate their higher moments, conduct adaptive strategy search, or measure the full DSR procedure's false-positive frequency. It does not test the dependent-trial approximation, nor demonstrate cost-adjusted investment performance. These limits are central to assessing what the numerical evidence actually supports.

## Estimating an effective independent-trial count

Appendix 3 proposes summarizing an $M\times M$ candidate correlation matrix $C$ by its mean off-diagonal correlation,

$
\bar\rho=\frac{\mathbf1'C\mathbf1-M}{M(M-1)}=\frac{2\sum_{i<j}C_{ij}}{M(M-1)}.
$

The proposed interpolation is $\widehat N=\bar\rho+(1-\bar\rho)M$. It returns $M$ when average correlation is zero and one when average correlation is one. The paper acknowledges that correlation is only a measure of linear dependence and suggests information-theoretic redundancy measures as alternatives, but does not implement a particular entropy estimator or validate one here.

This interpolation is a heuristic, not a consequence of the distribution of a maximum. For example, under equicorrelated Gaussian candidate estimates with $0\leq\rho\leq1$, represent each standardized estimate as $\sqrt\rho Z_0+\sqrt{1-\rho}Z_i$. The exact expected maximum is $\sqrt{1-\rho}\,E\max_iZ_i$, since the common component has mean zero. In general this differs from $m_{\rho+(1-\rho)M}$. This derived counterexample shows why matching endpoints does not establish exact behavior between them.

Average correlation also discards dependence structure. A collection of several independent clusters of near-duplicate trials can have the same average correlation as a diffuse equicorrelated collection but a different maximum distribution. Candidate Sharpe-estimation errors, contemporaneous candidate returns, and underlying economic hypotheses are related but distinct objects; the paper does not fully specify which correlation estimator should define search redundancy in every application.

For a positive semidefinite correlation matrix, $\mathbf1'C\mathbf1\geq0$ gives $\bar\rho\geq-1/(M-1)$. It does not prove that average correlation becomes positive with a large number of candidates. Negative average correlation would make the interpolation exceed $M$, so bounds and interpretation must be declared. The source's discussion overstates what its lower-bound argument establishes.

The appendix also warns about short-sample ill-conditioning. A conventional sample correlation matrix is positive semidefinite, though singular when dimension exceeds its data rank. Its average off-diagonal correlation can still be computed without inverting it. The printed comparison of $T$ with $M(M-1)/2$ is not a general rank criterion, and singularity alone does not make the average meaningless. The real issue for DSR is whether estimated dependence and its compressed effective count approximate the relevant search distribution well enough.

## Research-process claims requiring qualification

A genuinely untouched holdout can provide valid evidence for a model selected using training data, subject to appropriate assumptions. The article's strongest criticism applies when the holdout itself is repeatedly queried, used for revisions, or searched across many reported winners. Reusing it converts validation into another selection stage. Therefore “holdout cannot prevent overfitting” should not be read as a theorem that every correctly isolated holdout is useless.

Similarly, the discussion of memory effects invokes proofs in separate work. Mean reversion can reverse a selected transient pattern, but arbitrary serial dependence does not imply that every optimized strategy will maximize subsequent losses. The direction and size of the effect depend on the data-generating process and selection rule. This paper does not estimate those dynamics for its hypothetical Treasury example.

The proposed secretary-problem stopping rule—inspect about $1/e$ of a prespecified random ordering, then choose the next record—comes from an irreversible best-choice problem. Strategy research often allows revisiting past candidates, changing the candidate population, and paying unequal research costs. Its objective is also not simply to pick the best item in a known finite pool. The paper acknowledges the recall difference, but does not prove that the rule minimizes financial false discoveries or optimizes research expenditure. Treat it as an analogy, not a validated stopping certificate.

## Implementation and practical conclusion

A reproducible calculation should archive candidate identities and return histories, specify the search family, estimate selected-strategy moments with declared conventions, and retain trial count and dispersion in compatible units. Compute the expected-maximum hurdle, sampling standard error, standardized excess over the hurdle, and DSR separately. Report sensitivity to effective counts and dispersion estimates rather than present one uncertain input choice as exact.

Check the iid Gaussian special case, the paper's Treasury arithmetic, the single-trial limit, and the behavior under duplicated candidate histories. A stronger extension would simulate the entire search under a realistic null, including dependence, heteroskedasticity, return tails, and researcher adaptation, then measure actual rejection rates. That extension is a proposed validation design, not an experiment reported here. Resampling methods likewise need to preserve relevant time dependence and to repeat the full selection process.

DSR's useful discipline is to make research breadth and sampling uncertainty explicit. It supplies a concise, computable alternative to judging only the winning backtest. Its limitations are equally important: a heuristic effective-trial count, an expected maximum rather than a calibrated maximum quantile, plug-in higher moments, and no model of trading costs or future regime stability. Passing the statistic is evidence relative to that specification, not proof of economic skill or a guarantee of profitable deployment.
