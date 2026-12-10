# Bayesian variable selection and model averaging in the arbitrage pricing theory model

Rachida Ouysse and Robert Kohn, *Computational Statistics & Data Analysis* 54 (2010), 3249–3268; accepted September 2009. DOI: 10.1016/j.csda.2009.09.034. Source: [APT_OuysseKohn_2014.pdf](../../Finance/APT_OuysseKohn_2014.pdf). The basename says 2014, but the article is the 2010 publication. References below use PDF pages 1–20; the file has no separate methodological appendix or accompanying code.

## Why this matters

Selecting observable risk factors and then reporting ordinary inference as though that selection were predetermined understates model uncertainty. This article moves factor selection inside a multivariate Bayesian regression. Posterior draws average over both alternative factor subsets and their parameters, allowing uncertainty in loadings and risk prices to reflect the search over models. Correlated idiosyncratic returns are permitted rather than forced to disappear at the portfolio level.

The innovative component is this integration of variable selection, multivariate estimation, and APT pricing diagnostics. With 21 candidate factors there are $2^{21}=2,097,152$ subsets. The authors integrate regression coefficients and residual covariance analytically when searching over subsets, then draw those parameters for inference. They investigate how the prior and the number of test assets change the selected structure. Their economic conclusions favor measured macroeconomic risks and describe changing realized risk prices over the business cycle.

A crucial qualification is that selecting a factor because it helps explain return *variation* is not the same as establishing a nonzero *price* for its exposure. A second qualification concerns prediction: the reported holdout exercise conditions on factor realizations in the prediction period. It does not establish that those future factors were forecastable at the original forecast date. Finally, multiple numerical and notation inconsistencies make the paper a usable methodological specification but an unreliable turnkey numerical benchmark without code or author clarification.

## Return model and the APT restriction

For $N$ assets and $T$ monthly observations, let $y_t$ be excess returns, $F_t$ a $k$-vector of observed, centered factors, and $\Lambda$ the $N\times k$ loading matrix:

$
y_t=\alpha+\Lambda F_t+e_t,\qquad E(e_t\mid F_t)=0,\qquad \operatorname{Var}(e_t)=\Sigma.
$

The likelihood is conditionally Gaussian, with independent observations through time, constant parameters, and a full residual covariance matrix. The approximate-factor motivation permits limited cross-sectional residual dependence, provided its largest covariance eigenvalue stays bounded as the universe grows. Pervasive factor loadings satisfy a nonsingular limit for $\Lambda'\Lambda/N$. Total return covariance is

$
\Psi=\Lambda\Sigma_F\Lambda'+\Sigma.
$

The APT pricing restriction is $E(y_t)=\delta_0\mathbf1+\Lambda\delta$, where $\delta$ is the vector of risk prices and $\delta_0$ an intercept interpreted as common mispricing. With factors centered to zero, $E(y_t)=\alpha$. For uncentered factors, the intercept restriction becomes $\alpha=\delta_0\mathbf1+\Lambda(\delta-\mu_F)$; subtracting factor means is therefore substantive to the notation, not an optional cosmetic operation.

The approximate no-arbitrage condition bounds a covariance-weighted sum of squared pricing errors as $N$ grows. It does not require exact zero pricing error for every finite panel. Nor does bounded residual eigenvalues imply that those eigenvalues converge to zero: the conclusion's stronger wording should not replace the assumptions in Section 2. Likewise, a uniformly bounded largest eigenvalue does not by itself bound the Frobenius norm uniformly in $N$.

The unweighted diagnostic, Eq. (8), is

$
Q_N^2=\alpha'[I-\Lambda(\Lambda'\Lambda)^{-1}\Lambda']\alpha/N.
$

This is an orthogonal-projection residual against the loadings, without an intercept in the displayed projection. The proposed weighted diagnostic in Eq. (9) is $(\alpha-\Lambda\delta)'\Sigma^{-1}(\alpha-\Lambda\delta)/N$. By contrast, the GLS estimator in Eq. (11) augments the loading matrix with an intercept. Defining $L=[\mathbf1,\Lambda]$, that estimator is

$
\widetilde\delta=(L'\Sigma^{-1}L)^{-1}L'\Sigma^{-1}\alpha.
$

A coherent implementation with an estimated intercept measures weighted residuals as $\alpha-L\widetilde\delta$. This includes the intercept omitted from Eq. (9). The source does not resolve which convention produced every reported pricing-error number. Both conventions should be named and computed rather than silently substituted for one another.

For a monthly realized cross-sectional risk price, replace $\alpha$ by observed $y_t$ in the same GLS projection. This produces an ex post series with fixed full-sample loadings; it is not automatically an ex ante conditional expected premium. Inverting $L'\Sigma^{-1}L$ requires full column rank and sufficiently many assets. The paper does not specify handling of selected models with more effective loading columns than the asset dimension, or nearly singular loading matrices. A replication must report exclusions, numerical rank thresholds, or any generalized inverse instead of assuming the displayed inverse always exists.

## Joint factor selection and conjugate regression

Stack returns into $Y\in\mathbb R^{T\times N}$. Let $X$ contain an intercept and the $K=21$ candidate factor columns. Binary indicators $\gamma_j$ include or exclude each factor; the intercept is always included. Write $q_\gamma=1+\sum_{j=1}^K\gamma_j$ for regression columns, and $k_\gamma=q_\gamma-1$ for economic factors. This distinction avoids the paper's reuse of model dimension with and without the intercept.

Under a subset, $Y=X_\gamma B_\gamma+E$. In column-vectorized form, $\operatorname{vec}(Y)=(I_N\otimes X_\gamma)\operatorname{vec}(B_\gamma)+\operatorname{vec}(E)$, with residual covariance $\Sigma\otimes I_T$. The common subset is selected for all assets; the method is not separate variable selection for every security.

Factor indicators are independent Bernoulli variables with probability one half. Every subset has prior probability $2^{-K}$, expected factor count $K/2=10.5$, and standard deviation $\sqrt{K/4}$. Uniform probability over subsets does not mean uniform probability over model sizes: intermediate sizes have many more subsets.

Conditional on a model, the conjugate prior is

$
\operatorname{vec}(B_\gamma)\mid\Sigma,\gamma\sim N(0,\Sigma\otimes H_\gamma),\qquad H_\gamma=c_\gamma(X_\gamma'X_\gamma)^{-1},\qquad \Sigma\sim IW(m,\Phi).
$

The inverse-Wishart parameterization has mean $\Phi/(m-N-1)$ when defined. The authors choose $m=N+2$ and $\Phi=\widehat\Sigma+s^2I_N$, where the covariance estimate and pooled average squared residual $s^2$ come from the full regression. Thus these “prior” covariance settings use the observed data. Empirical Bayes uncertainty in those estimated hyperparameters is not separately integrated out. An implementation should compute them once on the training sample, never using holdout outcomes.

Three prior-scale specifications are compared: $c_\gamma=4$; $c_\gamma=\max(T,K^2)$, giving 441 for $T=168$ and 528 for $T=528$; and a model-dependent empirical Bayes scale. The fixed value four gives coefficient shrinkage $\eta=c/(1+c)=0.8$. The larger fixed scale gives approximately 0.9977 or 0.9981. A larger $c$ makes coefficients less shrunk *within a model*, while also changing the marginal-likelihood complexity penalty. It need not select more factors. Letting $c$ become arbitrarily large can favor the intercept-only model, a form of the Bartlett–Lindley issue.

For reproducible empirical Bayes calculations, the paper supplies

$
\widehat F_\gamma=\frac{y'(\widehat\Sigma_\gamma^{-1}\otimes P_\gamma)y/[N(q_\gamma-1)]}{y'[\widehat\Sigma_\gamma^{-1}\otimes(I-P_\gamma)]y/[N(T-q_\gamma)]},\quad P_\gamma=X_\gamma(X_\gamma'X_\gamma)^{-1}X_\gamma',\quad \widehat\Sigma_\gamma=Y'(I-P_\gamma)Y/T.
$

Here $y=\operatorname{vec}(Y)$. The empirical Bayes discussion initially defines $c_\gamma=\max(\widehat F_\gamma-1,0)$, but Section 5 instead writes $\max(\widehat F_\gamma,0)$. Those choices are not identical. Moreover the displayed numerator uses the full projection including the intercept although the claimed hypothesis concerns slopes. The intercept-only model makes $q_\gamma-1=0$, and $c=0$ makes the written prior covariance singular. Neither edge-case convention is specified. These are explicit reconstruction gaps: calculate sensitivity to the two scale definitions, distinguish full from intercept-adjusted projections, and document a limiting or intercept-only treatment. Do not claim exact table reproduction from an unreported convention.

## Collapsed posterior and sampler

With the zero prior mean actually used, define $\eta_\gamma=c_\gamma/(1+c_\gamma)$ and $\widehat B_\gamma=(X_\gamma'X_\gamma)^{-1}X_\gamma'Y$. The posterior mean is $\widetilde B_\gamma=\eta_\gamma\widehat B_\gamma$, and

$
S_\gamma=Y'[I-\eta_\gamma P_\gamma]Y.
$

The analytically collapsed model weight, dropping constants common across models, is

$
p(\gamma\mid Y,X)\propto (1+c_\gamma)^{-Nq_\gamma/2}|\Phi|^{m/2}|\Phi+S_\gamma|^{-(T+m)/2}.
$

The uniform model prior is implicit here. With a different inclusion prior it must be multiplied back in. Evaluate log determinants using Cholesky factorizations and compare log weights to avoid underflow. That is an implementation recommendation, not a reported software detail.

Given a retained model draw, sample

$
\Sigma\mid Y,\gamma\sim IW(m+T,\Phi+S_\gamma),
$

then sample vectorized coefficients from a normal distribution with mean $\operatorname{vec}(\widetilde B_\gamma)$ and covariance $\eta_\gamma\Sigma\otimes(X_\gamma'X_\gamma)^{-1}$. These reduced formulas, Eqs. (29)–(32), suffice for the actual zero-mean prior; the more complicated general-prior expressions in Lemma 1 need not be transcribed into a reproduction.

The Kohn–Smith–Chan search updates factor indicators in a random order each sweep. For each indicator propose a new value from its conditional prior, one half for either value under the chosen prior. Hold other coordinates at their latest available values, and accept with probability $\min\{1,p(Y\mid\gamma^{P})/p(Y\mid\gamma^{C})\}$. Because the proposal is the conditional prior, the prior/proposal terms cancel. The proposal may leave an indicator unchanged; it is not a deterministic toggle. Sample regression parameters after the collapsed subset update; these draws do not feed back into that update's acceptance ratio.

The authors use 200,000 burn-in iterations and 50,000 retained iterations. Four initializations are examined: intercept only, every factor included, first half included, and second half included. Published results use the intercept-only initialization. Convergence is judged from broadly similar marginal distributions, not a formal modern multi-chain diagnostic. Reported inefficiency uses 500 autocorrelation lags,

$
\tau=1+2\sum_{l=1}^{500}(1-l/M)\widehat\rho_l,\qquad MCSE=\widehat\sigma\sqrt{\tau/M}.
$

Table 1 reports minimum inefficiencies around 1.5–2.1 and maxima up to 31.63. Some printed Monte Carlo standard errors do not agree with the stated formula: with $M=50,000$, $\widehat\sigma=0.0110$, and $\tau=4.88$, the formula gives approximately 0.000109, while the corresponding median entry is 0.00108. Calculate diagnostics from saved draws rather than copying these entries. Seeds, code, runtimes, and acceptance rates are not supplied.

## Model averaging and quantities to retain

Embed excluded factor coefficients as zero in a common $K$-factor coordinate system before averaging. Inclusion probability is the fraction of retained draws containing a factor; posterior mean model size is the sum of these probabilities. Parameter posterior distributions combine within-model uncertainty with shifts between models. A posterior mean conditional on inclusion differs from the unconditional mean with a point mass at zero, so label the convention.

For each draw calculate loadings, residual covariance, the GLS risk prices, both pricing-error conventions, and total covariance $\Lambda\Sigma_F\Lambda'+\Sigma$. Average the resulting functions. In general, evaluating a nonlinear function of posterior means is not equivalent to averaging its draw-specific values. The same caution applies to square roots of pricing errors and ratios of systematic to total variance.

The systematic-variance share for asset $i$ is $\lambda_i'\Sigma_F\lambda_i/\operatorname{Var}(y_i)$. This quantifies in-sample covariance explanation. It is not the proportion of next month's return that an investor could predict before observing the factors. Table 6 reports roughly 52% for nondurables and 75%–97% for most other 12-industry portfolios. Calling those values forecasting $R^2$ would misrepresent their timing.

Uncertainty in a factor risk price must be inferred from its posterior draws, not from inclusion probability alone. A factor can have high inclusion probability because its loading contributes materially to variation while its price is imprecise or straddles zero. Highly correlated candidates can also substitute for each other, distributing inclusion probability across economically similar specifications. These issues are especially relevant to the reported inflation variables, whose correlations are stated as 0.93–0.99.

## Derivation checks for estimation and predictive uncertainty

The collapsed computation can be reconstructed without integrating a huge vector numerically. For a selected model, combine the Gaussian regression sum of squares with the normal prior penalty. Completing the square in $B$ gives posterior precision $D_\gamma=X_\gamma'X_\gamma+H_\gamma^{-1}$ and center $D_\gamma^{-1}X_\gamma'Y$. Since $H_\gamma=c_\gamma(X_\gamma'X_\gamma)^{-1}$, this center is precisely $\eta_\gamma\widehat B_\gamma$. The remaining residual matrix is $Y'Y-Y'X_\gamma D_\gamma^{-1}X_\gamma'Y=S_\gamma$. Integrating coefficients contributes $|H_\gamma|^{-N/2}|D_\gamma|^{-N/2}=(1+c_\gamma)^{-Nq_\gamma/2}$. Integrating the inverse-Wishart covariance gives the determinant of $\Phi+S_\gamma$ with exponent $-(T+m)/2$. These identities explain both terms in the subset score: a fit improvement must overcome a dimension penalty that also depends on the number of assets.

The same conjugacy supplies predictive intervals, not just the point forecast in Eq. (42). The following is a derivation from the specified model, not an additional empirical experiment. For a future selected regressor vector $x_h$, the model-specific mean is $\widetilde B_\gamma'x_h$. Define $G_\gamma=D_\gamma^{-1}=\eta_\gamma(X_\gamma'X_\gamma)^{-1}$. Conditional on $\Sigma$, integrating coefficient uncertainty gives covariance $(1+x_h'G_\gamma x_h)\Sigma$ for a single new return vector. After integrating the inverse-Wishart posterior, its covariance is

$
(1+x_h'G_\gamma x_h)\frac{\Phi+S_\gamma}{m+T-N-1}.
$

The factor one is new residual noise; the quadratic term is coefficient uncertainty. Ignoring the latter produces intervals that are too narrow under the maintained model. For two different future dates, shared uncertain coefficients induce cross-date predictive covariance $(x_h'G_\gamma x_l)E(\Sigma\mid Y,\gamma)$ even though their *conditional residuals* are independent. Independent simulated residuals alone therefore do not represent the full joint predictive uncertainty.

Across subsets, the law of total variance adds the covariance of model-specific predictive means to the posterior-weighted within-model predictive covariance. Averaging only covariance matrices omits this between-model term. A convenient simulation instead draws the subset, covariance, coefficients, and future residual jointly, retaining the same parameter draw for every date in one predictive path. Missing-factor zeros must be inserted consistently before comparing paths across subsets.

These are finite-sample posterior statements conditional on the chosen likelihood, candidate set, and hyperparameters. They do not establish frequentist coverage under serial dependence or misspecification. In particular, estimating empirical Bayes hyperparameters from the same returns and then treating them as fixed omits another uncertainty component. “Exact finite-sample inference” in the article refers to the model-based posterior formulation, whose integrals are still approximated by finite MCMC runs; it is not a guarantee of exact Monte Carlo computation or universal calibration on real returns.

## Data and holdout design

The two estimation windows are January 1960–December 2003, 528 months, and January 1990–December 2003, 168 months. Section 4.1 says 167 for the second window, inconsistent with both the calendar and later tables. Portfolio sources are the French data library and CRSP. The panels include ten market-capitalization deciles, 12 broad industry portfolios, 43 of 48 finer industry portfolios, 93 of 100 size–book-to-market portfolios, and the combined 43+93 panel. The missing-observation screen drops five industry and seven characteristic portfolios; exact names and missing-data rules are not listed.

The 21 candidates are January dummy, consumption growth, term-structure return difference, default-risk return difference, expected inflation, unexpected inflation, changes in expected inflation, monthly and annual industrial-production growth, unemployment, producer-price changes, oil-price growth, money-base growth, private-saving growth, market factor, SMB, HML, momentum, value-weighted market return, equal-weighted market return, and S&P 500 return. The term-structure and default-risk variables are *bond-return differences* as defined by Chen–Roll–Ross, not automatically yield spreads. Consumption refers to real per-capita nondurable personal consumption expenditures. Monthly macro series are sourced through FRED, index returns through WRDS, and the characteristic factors through French.

Exact inflation forecasting filters, data vintage choices, release lags, factor standardization, and every transformation are not reproduced in this article; some are delegated to cited sources. Centering is required by the pricing notation. For a genuine forecasting extension, center and transform using training information and align macroeconomic observations by their public release date. Using revised macro data or contemporaneous factors without that alignment changes the information set.

The holdout section says “24 monthly observations” from January 2004 to December 2006, which spans 36 months. This conflict remains unresolved. The forecast origin is fixed, with no updating from holdout returns. More fundamentally, Eq. (39) assumes the entire future factor matrix $X^{out}$ is observed at origin $T$. Prediction is therefore conditional on future regressors. It can assess coefficient/model transportability conditional on realized factors, but it is not an operational demonstration of forecasting both factors and returns from then-available information.

For each holdout date, average $X^{out}_\gamma\widetilde B_\gamma$ across model draws. Residual forecast accuracy is

$
MSFE=\frac1{Ns}\sum_{h=T+1}^{T+s}(y_h^{out}-\widehat y_h^{out})'\widehat\Sigma_{pm}^{-1}(y_h^{out}-\widehat y_h^{out}),\qquad RMSE=\sqrt{MSFE}.
$

This is covariance-normalized error, not an ordinary return RMSE in percentage points. Rescaling all returns and residual covariance consistently leaves it dimensionless. The paper's percentage interpretation should therefore be treated cautiously. It reports no factor-forecasting model, portfolio construction rule, rebalancing strategy, transaction costs, or net trading performance.

## Numerical evidence and its limits

Table 3 makes prior sensitivity concrete. Under empirical Bayes with $T=168$, going from 12 to 43 to 93 to 136 assets gives posterior factor counts 10.83, 5, 4.60, and 6. Corresponding mean shrinkage weights are approximately 34.6%, 96.8%, 99.3%, and 98.5%. At $T=528$, factor counts are 11, 8.16, 5, and 5. For 12 industries, the shrinkage weight remains only 36.3% even with the longer sample. In these panels, adding cross-sectional breadth changes the balance of prior and data much more than extending a small panel's history. This is an empirical pattern under a particular data-dependent prior, not a theorem that time-series length is generally irrelevant.

The fixed $c=4$ choice behaves differently. At $T=168$, model counts rise from 4.70 for 12 industries to 20.03 for the combined panel. The risk/unit-information choice selects roughly one factor in the 12-industry panel and five in the combined panel. Thus claims about “the number of priced risks” depend materially on the prior, test assets, and chosen diagnostic.

For $T=528,N=93$, Table 3 gives RMSE 0.0372 under $c=4$, 0.0486 under empirical Bayes, and 0.0964 under risk/unit information. For $T=528,N=136$, the corresponding values are 0.0720, 0.0890, and 0.1545. The prior giving the smallest reported pricing error is not necessarily the one giving the smallest holdout error. These are the paper's normalized metric values, not independently reproduced forecasting results.

Table 4 reports empirical Bayes unweighted/weighted pricing-error means 0.3721%/0.0257% for the short combined panel and 0.2415%/0.0179% for the long panel. The different weightings need not have comparable physical units, so their numerical ratio alone does not establish a 94% improvement in the same economic loss. Several associated means, standard deviations, and intervals are mutually suspect. For example, the short-panel unweighted mean is 0.3721 with standard deviation 0.03, but its displayed 95% interval is [0.2231,0.2757]. A skewed posterior can put its mean outside a highest-density interval, yet this combination is too discrepant to adopt without checking draws. The long-panel unweighted interval also conflicts with its mean/dispersion. These uncertainties preclude treating the printed interval widths as dependable evidence of pricing precision.

Table 7 gives a January inclusion probability of 0.03 for industry portfolios in both samples, versus 0.93 and 1.00 for the characteristic portfolios. January's factor inclusion thus depends strongly on which test assets are used. The short-sample characteristic-panel premium is 0.0709% monthly with printed 95% interval [−0.0394%,0.0962%]. Even with high inclusion probability, this interval does not establish a strictly positive risk price. Zero-valued intervals for rarely selected factors can reflect the exclusion mass and should not be read as infinitely precise estimation.

The industry table assigns high inclusion to inflation, market-return proxies, and momentum in selected specifications; SMB and HML receive little robust support. But several premium intervals span zero, and some rows or headings disagree with the model dimensions reported elsewhere. This is evidence about the specified candidate set and prior, not a proof that characteristic-based factors can never price returns.

Tables 6–8 and Figure 2 describe changing realized risk prices and often greater dispersion in contraction months. A specific counterexample to a blanket “all premia are higher in recessions” statement is Table 8 Panel B: expected-inflation premium averages −0.0412% in expansions and −0.3571% in contractions, with reported dispersions 1.167 and 1.695. Those are more negative recession prices, not higher signed means. The same panel's value-weighted market proxy is −0.0374% versus −0.3070%, while the equal-weighted proxy is 0.0463% versus 0.0724%. The direction depends on factor orientation and exposure; higher absolute compensation and a higher signed price are different claims.

Business-cycle grouping uses NBER dates after observing the sample. The risk-price series use fixed full-sample loadings and same-period realized returns. No transition equation forecasts these prices, and no real-time recession classification is tested. The results are descriptive evidence about historical pricing dynamics rather than a validated regime-timing strategy.

## Source repairs and a defensible reproduction

Several additional transcription or interpretation issues deserve explicit checks. Table 8 prints a reversed mispricing interval [0.0029,0.0027]. Table 1's Monte Carlo error arithmetic is inconsistent in multiple entries. The expression labelled posterior standard deviation in Section 6.1 omits the squared deviations and square root; compute standard deviations conventionally from draws. The conclusion's residual-eigenvalue claim is stronger than its own approximate-factor assumptions. Bayesian posterior intervals crossing zero do not by themselves make a negative premium “very likely,” contrary to some surrounding prose. The combined-panel January result described in the text also does not cleanly match the table it cites.

A practical reconstruction should first implement the fixed-scale conjugate model on a small synthetic system where all subsets can be enumerated. Compare exact subset probabilities, posterior coefficient moments, and MCMC inclusion frequencies. Then add full empirical covariance priors, the 21-factor search, and both empirical Bayes conventions. Store model indicators and parameter draws, recompute rank-sensitive GLS quantities per draw, and report effective sample sizes separately from posterior uncertainty. These are proposed validation steps; the original article does not report this synthetic validation exercise.

Before matching empirical tables, resolve sample counts, holdout dates, factor transformations, centered versus uncentered conventions, intercept treatment in pricing errors, and empirical Bayes edge cases. Use realized-factor holdout tests only for their stated conditional purpose; a real-time investment test additionally needs lagged observable inputs or genuine factor forecasts. Report the prior sensitivity rather than choosing one specification because it gives the most favorable pricing result. With those repairs, the contribution remains valuable: uncertainty over economically plausible factor structures can be carried through to risk-price inference. The published numerical claims require substantially more care than the collapsed posterior formulas themselves.
