# Choosing Factors in a Multifactor Asset Pricing Model: A Bayesian Approach

Johan Ericsson and Sune Karlsson. Stockholm School of Economics, SSE/EFI Working Paper Series in Economics and Finance No. 524, February 2004. Source: [original PDF](<../../Finance/ModelSelectionBayes_EricssonKarlsson_ 2004.pdf>). The space before 2004 is part of the original PDF filename. This note covers all 47 PDF pages, including the subsample, prior-sensitivity, data-definition, and marginal-likelihood appendices. PDF page numbers are used below; printed numbering is one lower after the title page.

## Why this matters

Selecting a factor model by its best regression fit ignores the cost of additional parameters and uncertainty about which specification is appropriate. This paper enumerates a finite model space and uses integrated likelihoods to compare all its members. Posterior inclusion probabilities show how much evidence supports each candidate variable after accounting for the other available variables and a specified prior.

The contribution is a tractable multivariate Bayesian selection exercise across several equity-portfolio universes, with explicit sensitivity to prior scale, test assets, and sample period. The method can be reconstructed from its conjugate Gaussian likelihood and a closed-form marginal-likelihood score. Its main empirical result is strong support for market, size, and value returns in the baseline full-sample exercise; support for momentum, credit spreads, and industrial production is substantially more conditional.

A crucial interpretation limit is that these are contemporaneous multivariate return regressions. A factor can improve their likelihood without having a separately estimated nonzero price of risk. The paper does not estimate a full cross-sectional risk-premium system, implement a causal macroeconomic identification scheme, or demonstrate a profitable out-of-sample strategy. Posterior model probabilities are conditional on the candidate set, likelihood, priors, transformations, and test assets; they are not unconditional probabilities that a financial theory is true.

## Model and the actual selection space

Let $r_t$ be $N$ portfolio excess returns, $f_{1t}$ demeaned macroeconomic variables, and $f_{2t}$ returns on reference portfolios. The basic equation is

$
r_t=a+\beta_1f_{1t}+\beta_2f_{2t}+\epsilon_t,
\qquad E[\epsilon_t]=0,\quad E[\epsilon_t\epsilon_t']=\Sigma.
$

For a candidate model $M_i$, stack observations into $R=X_iB_i+E$, where $R$ is $T\times N$, $X_i$ contains selected regressors, $B_i$ is the coefficient matrix, and residuals are matrix normal with independent time rows and unrestricted common cross-sectional covariance $\Sigma$. This permits residual correlation among portfolios, but assumes no serial dependence or conditional heteroskedasticity in the likelihood.

The empirical space has fifteen binary choices, **including the intercept**. Thus there are $2^{15}=32{,}768$ models, not fifteen economic variables plus a mandatory constant. The general derivation writes the regressor count as $q_i+1$ because it initially includes a constant, but the tables explicitly turn the intercept on or off. An implementation should use $p_i$, the actual number of included columns, in every determinant penalty. Automatically including an extra constant would evaluate a different model space.

The fifteen choices are the constant, market excess return, SMB, HML, momentum, short term spread, long term spread, credit spread, change in the three-month Treasury-bill yield, S&P dividend yield, monthly industrial-production growth, annual industrial-production growth, personal-income growth, consumption growth, and change in inflation.

A model without the constant constrains all portfolio intercepts to zero. A model including it adds an unrestricted intercept coefficient for each of the $N$ assets; it does not add one shared scalar alpha. With nontraded demeaned variables, however, an unrestricted-intercept return regression is not itself a complete test of an expected-return pricing restriction. The paper does not separately impose a common vector of macroeconomic risk premia linking intercepts to factor loadings.

## Priors and their units

Conditional on residual covariance, coefficients have a matrix-normal prior centered at zero:

$
B_i\mid\Sigma,M_i\sim MN_{p_i\times N}
\left(0,Z_i^{-1},\Sigma\right),\qquad
Z_i=gX_i'X_i.
$

Using column-stacked coefficients, the corresponding covariance is $\Sigma\otimes Z_i^{-1}$. The same $g>0$ is used across the candidate models in a given comparison. The baseline is $g=0.05$.

This notation reverses a common alternative convention for a Zellner prior. Here $g$ multiplies prior precision, so the coefficient prior covariance is $1/g$ times its OLS covariance conditional on $\Sigma$. A smaller $g$ means a more diffuse coefficient prior. Substituting a library's convention in which covariance is $g(X'X)^{-1}\Sigma$ without inversion would produce the opposite prior strength.

For $T=474$ monthly observations, $g=0.05$ represents prior precision equivalent to roughly 23.7 observations, approximately two years, under the source's information interpretation. The alternative $g=1/T$ represents about one observation of prior information. Because the prior uses $X_i'X_i$, its geometry depends on the observed regressor design; it is not a fully design-independent elicited prior about economically expected coefficients.

The baseline covariance prior is

$
\pi(\Sigma)\propto|\Sigma|^{-(N+1)/2}.
$

It is improper. The authors use a common covariance parameter and common improper normalization convention across models, allowing that constant to cancel in Bayes factors. This is more specific than a general permission to use unrelated improper priors in model comparison. Coefficient priors remain proper for full-rank $X_i$ and positive $g$.

All models receive equal prior probability, $2^{-15}$. Equivalently, each of the fifteen inclusion bits is independently Bernoulli one-half. This implies a binomial prior over model size centered at 7.5 columns; it is not a uniform prior over model sizes. Changing that model-size prior is a possible extension, but not part of the reported baseline sensitivity exercise.

A proper covariance-prior robustness check uses $\Sigma\sim IW(I_N,\nu)$ with $\nu=N+2$, giving prior mean $I_N$ under the source's parameterization. That scale depends on return units. An identity covariance in percentage-return units is not the same prior after converting returns to decimals unless the prior scale is converted too.

## Marginal-likelihood derivation

For an included-column design of full rank, calculate

$
\widehat B_i=(X_i'X_i)^{-1}X_i'R,\qquad
S_i=(R-X_i\widehat B_i)'(R-X_i\widehat B_i).
$

Combining the likelihood with the coefficient prior and completing the square gives coefficient posterior precision $A_i=Z_i+X_i'X_i$ and posterior center $A_i^{-1}X_i'R=\widehat B_i/(1+g)$ under the zero prior mean. Integrating coefficients contributes a determinant factor $|Z_i|^{N/2}|A_i|^{-N/2}$. Integrating residual covariance then yields the inverse-Wishart normalizing integral evaluated at

$
S_i^*=S_i+\frac{g}{1+g}\widehat B_i'X_i'X_i\widehat B_i.
$

Equivalently, if $P_i=X_i(X_i'X_i)^{-1}X_i'$,

$
S_i^*=R'R-\frac{1}{1+g}R'P_iR.
$

Because all models in a comparison share $T$ and $N$, the gamma-function and powers-of-two terms in the covariance integral cancel. A model's log evidence, up to one common additive constant, is

$
\ell_i=\frac{Np_i}{2}\log\left(\frac{g}{1+g}\right)
-\frac{T}{2}\log|S_i^*|.
$

This is a numerically convenient reconstruction of Eq. (13), not an additional estimated result. The Bayes factor favoring model $i$ over model $j$ is $\exp(\ell_i-\ell_j)$. The first term penalizes extra columns; the second rewards multivariate fit after shrinkage. A lower ordinary residual determinant alone does not determine the winning model.

For the all-excluded model, use $p_i=0$ and $S_i^*=R'R$ directly. There is no empty-matrix regression to invert. Positive definiteness of $S_i^*$ and a proper covariance integral must be checked; the formula is not a license to take the logarithm of a singular or negative determinant. Factor-design rank deficiencies also require treatment rather than an arbitrary pseudoinverse with an unchanged prior interpretation.

At $g=0.05$, the per-column log penalty is $(N/2)\log(1/21)$. At $g=1/T$ with $T=474$, it becomes $(N/2)\log(1/475)$, a substantially stronger dimensional penalty. Making the coefficient prior more diffuse can therefore reduce inclusion, even though it shrinks fitted coefficient means less. This explains why diffuse priors do not automatically favor larger models.

## Posterior probabilities and an executable enumeration recipe

With equal model priors, posterior probabilities are normalized evidences. To avoid numerical underflow, compute $c=\max_i\ell_i$ and

$
P(M_i\mid R)=\frac{\exp(\ell_i-c)}{\sum_j\exp(\ell_j-c)}.
$

The posterior inclusion probability for variable $k$ is the sum of those probabilities over models containing it. A high inclusion probability can coexist with no dominant individual model because several combinations share that variable. Inclusion probabilities should be computed from unrounded model probabilities, not from the three displayed best models alone.

A reproducible implementation can enumerate fifteen-bit masks, select each design, compute a QR factorization for fitted cross-products, use Cholesky log determinants for $S_i^*$, and retain log evidence and the mask. Repeat independently for each of the six return universes. Then normalize within each universe and report the complete inclusion vector, leading models, and their cumulative probability. This numerical procedure is an implementation of the source's analytic calculation; the paper does not supply code or exact linear-algebra routines.

For the proper inverse-Wishart robustness specification, its scale enters the integrated residual matrix and its degrees of freedom change the determinant exponent. The improper-prior score cannot simply be reused unchanged. Likewise, model probability tables for different universes have different data dimensions; their probabilities are separately normalized and should not be pooled as if drawn from one common posterior over all test assets.

## Data and factor transformations

The complete sample is July 1963–December 2002, 474 months. Returns and mimicking factors are supplied by Kenneth French; interest rates and macroeconomic series are obtained from the Federal Reserve. The six dependent-variable universes are six size–book-to-market benchmark portfolios, twenty-five size–book-to-market portfolios, ten industry portfolios, and ten portfolios each sorted on cash flow/price, earnings/price, and dividends/price.

The twenty-five portfolios are formed at each June from NYSE size and book-to-market breakpoints, including eligible NYSE, AMEX, and NASDAQ stocks. June book-to-market uses previous fiscal-year book equity divided by previous December market equity. Positive book equity and market capitalization in December and June are required. Returns run from July through the next June. The six-portfolio description says quarterly rebalancing, which differs from simply assuming identical annual reconstitution conventions; the original historical series should be identified before reconstruction.

Cash-flow sorts use earnings before extraordinary items plus equity's share of depreciation and deferred taxes when available, divided by December market equity. Earnings sorts use earnings before extraordinary items. Dividend sorts use dividends paid over the preceding July–June relative to June equity. These are annual characteristic sorts, not monthly firm-level forecasting signals. The appendix says there are ten industry portfolios but lists only nine industry labels; the missing classification and exact historical mapping are not resolved in the source.

SMB is the average of the three small-portfolio returns less the three big-portfolio returns; HML is the average of two high-book-to-market portfolios less two low-book-to-market portfolios. UMD uses six value-weighted portfolios formed monthly from two size groups and three groups based on months two through twelve of prior returns. NYSE median size and 30th/70th prior-return percentiles define breakpoints. Market excess return is the broad value-weighted NYSE/AMEX/NASDAQ return less the one-month Treasury bill.

The non-return variables are defined as follows:

- Credit spread is Moody's Baa yield minus Aaa yield.
- Long term spread is ten-year Treasury yield minus one-year Treasury yield; short term spread is one-year Treasury yield minus the federal funds rate.
- The Treasury-bill variable is the monthly change in the three-month bill yield, despite tables abbreviating its name as a yield.
- S&P dividend yield is the quoted annual percentage dividend yield.
- Monthly industrial-production growth is $\Delta\log IP_t$; annual growth is $\log IP_t-\log IP_{t-12}$.
- Change in inflation is $\Delta^2\log PPI_t$, using the finished-goods producer-price index, not the monthly inflation rate itself.
- Income and consumption growth are first log differences of the listed real, seasonally adjusted series.

The text initially refers to disposable income, whereas the appendix identifies personal income; exact vendor series identifiers are missing. Macroeconomic variables are demeaned. Full details about which interest-series columns are centered, real-time data vintages, revision handling, release-date lags, missing observations, and scale conventions are not provided. Those details matter particularly when the constant is selectable. Centering a regressor can change the no-intercept model space and a zero-centered coefficient prior.

These are contemporaneous explanatory regressions. Macroeconomic observations revised or released after month-end do not imply an executable contemporaneous trading signal. No forecast horizon, training/validation split for live prediction, transaction costs, or portfolio implementation is specified.

## Baseline full-sample results

Table 1, PDF p. 10, reports market, SMB, and HML inclusion probabilities rounded to 1.000 in all six universes at $g=0.05$. Rounded values represent near-one posterior mass, not literal certainty. The more discriminating variables are:

| Candidate | Six benchmarks | 25 size–B/M | Industry | Cash flow | Earnings | Dividends |
|---|---:|---:|---:|---:|---:|---:|
| Intercept | 0.068 | 0.999 | 0.379 | 0.557 | 0.519 | 0.218 |
| Momentum | 1.000 | 0.000 | 0.846 | 0.923 | 0.438 | 1.000 |
| Credit spread | 0.689 | 0.001 | 0.490 | 0.308 | 0.360 | 0.452 |
| S&P dividend yield | 0.348 | 0.000 | 0.140 | 0.137 | 0.121 | 0.331 |
| Monthly industrial production | 0.000 | 0.000 | 0.931 | 0.011 | 0.000 | 0.000 |

Most other baseline macroeconomic probabilities are close to zero. Credit-spread support is moderate and uneven when the return factors are present; it is not near-certain across the full set of universes. Momentum is especially sensitive to the twenty-five size–book-to-market portfolios, where it is effectively excluded.

The leading models in Tables 2a–2b have probabilities 0.523, 0.999, 0.365, 0.494, 0.294, and 0.450 across those six universes. For six benchmarks, the leading model contains market, SMB, HML, momentum, and credit spread, without an intercept. The second substitutes dividend yield for credit spread and has probability 0.241. The third includes both and has probability 0.083. Selecting only the most probable model would omit considerable uncertainty.

For the twenty-five size–book-to-market portfolios, market, SMB, HML, and intercept dominate with probability 0.999. This is a three-return-factor regression with nonzero alphas allowed, not evidence that the strict zero-alpha Fama–French pricing restriction is established. For industries, the leading model also includes momentum, credit spread, and monthly industrial production, without an intercept; its probability is only 0.365. The alternative adding an intercept but omitting credit spread has probability 0.312.

The paper checks other sorts because SMB and HML are constructed from size–book-to-market portfolios closely related to the initial dependent returns. Support for those factors persists in the alternative universes. This reduces one direct concern about test-asset construction but does not make the factors independent of the common underlying stock sample or eliminate all selection concerns.

## Removing portfolio-return factors

The authors repeat the exercise without market, SMB, HML, and momentum. That leaves eleven selectable columns, including the intercept. Under $g=0.05$, Table 3 gives credit-spread inclusion probabilities 0.982, 0.143, 0.994, 0.921, 0.940, and 0.952. The three-month yield-change probabilities are 0.998, 0.002, 0.493, 0.520, 0.035, and 0.845. For the six benchmarks, consumption growth has probability 0.995 and annual industrial-production growth 0.718.

These results show that the apparent relevance of a macro variable depends on what else is available to explain returns. They are consistent with some overlap between macroeconomic exposures and traded-factor exposures. They do not prove that a particular return factor is a structural hedge for one macroeconomic shock. That would require identifying shocks, estimating exposures and prices of risk, and assessing an explicit spanning or economic restriction.

The twenty-five size–book-to-market universe is unusual: with return factors removed, the intercept-only model has probability 0.854. A model that mostly fits mean returns through separate intercepts is not an economic explanation of priced covariance risk. Its dominance also illustrates why in-sample regression evidence and a valid asset-pricing model are different concepts.

## Sensitivity: prior diffusion, covariance prior, and time period

Changing $g$ is materially consequential. Table 5 uses $g=1/T$ rather than 0.05. Market, SMB, and HML remain strongly included in the full sample. Momentum probabilities become 1.000, 0.000, 0.955, 0.000, 0.000, and 0.454. In particular, momentum falls from 0.923 to effectively zero for cash-flow portfolios. The cash-flow leading model then becomes market, SMB, HML, and intercept with probability 0.997, compared with much greater model uncertainty in the baseline.

The industry monthly-production probability drops from 0.931 to effectively zero, while benchmark annual production rises from 0.006 to 0.605. Credit-spread probabilities become 0.608, 0.000, 0.959, 0.001, 0.136, and 0.313. These changes rule out describing all the noncore findings as prior-robust.

The macro-only results are even more revealing. Appendix Table C.3 gives credit-spread inclusion of 0.997 for six benchmarks but only 0.042 for industries, 0.096 for cash flow, 0.071 for earnings, and 0.057 for dividends at $g=1/T$. The corresponding baseline values were above 0.9 in all those universes except twenty-five size–book-to-market portfolios. Several macro-only diffuse-prior models favor no explanatory columns at all. This sensitivity is part of the result, not an incidental technicality.

Using a proper inverse-Wishart covariance prior at baseline $g$ changes less. Industry momentum moves from 0.846 to 0.896 and monthly production from 0.931 to 0.956; the main market, SMB, and HML findings persist. That is evidence of robustness to this particular scale/degree-of-freedom choice, not to every covariance prior or return-unit specification.

The sample is split into July 1963–December 1982, 234 months, and January 1983–December 2002, 240 months. One appendix heading incorrectly starts the later interval at 1983:12, but the table captions and main text specify 1983:01. Under baseline $g$, momentum's cash-flow inclusion changes from 0.975 to 0.170, while its earnings inclusion moves from effectively zero to 0.944. Intercept support rises markedly in several universes. These shifts show both temporal and test-asset sensitivity.

At $g=1/T$, the early dividend universe even gives SMB inclusion rounded to zero, while the later cash-flow universe gives it 0.615. Thus the baseline full-sample near-certainty for the three core return factors should not be elevated into invariance under every reported experiment. The appendices support a hierarchy of robustness, with market and HML particularly persistent and other factors more conditional.

## Comparison with information criteria and practical limitations

AIC selects broader specifications, often including momentum and more macroeconomic columns. BIC selects the same or smaller models relative to the baseline posterior winner; notably it excludes momentum for the cash-flow, earnings, and dividend universes. BIC's asymptotic connection with certain Bayes factors does not make it numerically identical to this finite-sample $g$-prior calculation.

The source does not provide all AIC/BIC implementation details, including the precise parameter-count convention for the multivariate covariance and selectable constant. Because covariance dimension is common within a universe, its fixed contribution cancels when comparing candidate means, but regressor coefficients add $N$ parameters per column. A reproduction must not penalize one added factor as only one scalar coefficient.

The paper supplies no risk-premium estimates, posterior intervals for economic prices of risk, investment turnover, cost assumptions, or realized model-averaged strategy performance. Those quantities should not be inferred from inclusion probabilities. A factor can enter with a small or unstable loading, and a high inclusion probability does not establish a large investable premium.

For replication, first fix historical portfolio and macro series, transformations, common sample, and constant treatment. Implement the analytic log score for every mask and verify that posterior mass sums to one and inclusion probabilities match the tables. Then reproduce the separate macro-only, split-period, $g$, and proper-covariance-prior exercises. Compare full probability vectors rather than only winning masks. Original data vintages and missing series identifiers remain obstacles to exact historical matching.

The reusable method is exhaustive Bayesian comparison with an explicit multivariate complexity penalty and visible model uncertainty. The substantive evidence supports market, size, and value strongly in the baseline exercise, while showing that momentum and macroeconomic additions can change sharply with prior scale and test assets. Any extension to forecasting, causal macro risk, or portfolio construction requires additional design and validation beyond what this source reports.
