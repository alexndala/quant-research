# The Myth of Long-Horizon Predictability

Jacob Boudoukh, Matthew Richardson, and Robert F. Whitelaw, *The Review of Financial Studies* 21(4), 2008, pp. 1577–1605; advance access October 25, 2006; DOI 10.1093/rfs/hhl042. [Source PDF](<../../Finance/StocksPredictability_Boudoukh_2007.pdf>). The filename’s 2007 date does not identify the printed publication year. The complete twenty-nine-page source includes the covariance derivation in Appendix A. References below use printed page numbers, equations, and tables.

## Why this matters

A return predictor can appear more convincing at a five-year horizon than at one year because its coefficient and regression $R^2$ increase with the horizon. This paper shows that, for persistent predictors and overlapping returns, the same pattern is expected under no predictability. A chance short-horizon association gets reused across horizons, with little independent information added. Five individually impressive regressions need not constitute five pieces of evidence.

The contribution is a joint sampling framework for the horizon coefficients, verified in finite-sample simulations and applied to U.S. aggregate-return predictors. The authors do not conclude that returns can never be predicted. They find strong joint evidence for net payout yield and the equity share of new issues, while standard dividend, earnings, book-to-market, and yield-spread variables do not reject at 10% under their simulated joint nulls. The appropriate lesson is to test the joint coefficient vector against its covariance structure and a defensible finite-sample null, rather than interpret increasing long-horizon fit as independent confirmation.

For implementation, the main deliverable is an inference design. It is not a trading strategy: there are no forecast-to-position rules, portfolio constraints, rebalancing returns, transaction costs, or out-of-sample investor-utility calculations. Claims about statistical predictability in these regressions should not be converted directly into attainable alpha.

## The regression system and maintained null

For horizon $h=1,\ldots,H$, the authors fit

$
R_{t,t+h}=\alpha_h+\beta_hX_t+\varepsilon_{t,t+h}.
$

$X_t$ is observed before the future return and is typically a persistent valuation ratio or yield. The null is joint: $\beta_1=\cdots=\beta_H=0$. Future returns at adjacent formation dates overlap, and the same future annual return enters several horizons. The predictor also changes slowly, so a particular return shock is multiplied by similar nearby predictor values in many observations.

The analytical results use fixed-horizon asymptotics, conditional homoscedasticity, and the no-predictability moment restrictions. Appendix A derives the joint coefficient covariance from GMM moments. The return-aggregation structure underlying the formulas is additive: a multi-year return is a sum of one-year return innovations under the null. The article’s empirical description says excess returns are formed monthly and then analyzed at annual horizons, but does not fully spell out every simple-versus-log and aggregation convention. A reproduction should document that choice and ensure it matches the derivation rather than silently substitute compounded simple returns.

Let $\sigma_R^2$ be one-period return variance, $\sigma_X^2$ predictor variance, and $\rho_\ell$ the predictor’s lag-$\ell$ autocorrelation, with $\rho_0=1$. The result of Eq. (2) can be written compactly as the following equivalent double-sum reconstruction:

$
\operatorname{Cov}(\hat\beta_j,\hat\beta_k)\simeq\frac{\sigma_R^2}{T\sigma_X^2}C_{jk},\qquad C_{jk}=\sum_{a=1}^{j}\sum_{b=1}^{k}\rho_{|a-b|}.
$

In particular, $C_{jj}=j+2\sum_{\ell=1}^{j-1}(j-\ell)\rho_\ell$. This formula accounts for both horizon overlap and predictor persistence. It is not the ordinary independent-observation regression variance, and estimating each horizon’s standard error independently does not recover the cross-horizon covariance required for a joint test.

Under an AR(1), $X_{t+1}=\rho X_t+u_{t+1}$, set $\rho_\ell=\rho^\ell$. The double-sum representation is often easier to implement and inspect than the closed-form geometric expressions in Eq. (3). It avoids cancellation in formulas containing $(1-\rho)^{-2}$ when $\rho$ is close to one. A unit-root limit is not automatically covered by the stationary fixed-horizon theory; the paper discusses alternative asymptotics in its background rather than proving this formula uniformly at a unit root.

## Why slope estimates scale with horizon under the null

For one and two years, the dimensionless covariance matrix is

$
C=\begin{pmatrix}1&1+\rho\\1+\rho&2+2\rho\end{pmatrix},
$

giving correlation $\sqrt{(1+\rho)/2}$. With $\rho=0.953$, the analytical one-year/two-year correlation is 0.988. The one-year correlations with horizons three, four, and five are 0.974, 0.959, and 0.945. Four- and five-year coefficient estimates are correlated approximately 0.996. These are sampling correlations under the null, not correlations of true expected returns.

Eq. (5) prints a unit-diagonal matrix while labeling it a covariance expression. Its numerical entries are correlations. It must not be used directly as the unnormalized covariance matrix for the Wald calculation: actual estimator variances increase with horizon. Construct those scales using Eq. (2) or the double sum above.

In the limiting joint-normal approximation, condition on a realized nonzero one-year estimate $b$. The expected long-horizon estimate is

$
\mathbb E[\hat\beta_h\mid\hat\beta_1=b]=A_hb,\qquad A_h=\sum_{a=0}^{h-1}\rho^a=\frac{1-\rho^h}{1-\rho}.
$

For $\rho=0.953$, $A_h$ equals 1.953, 2.861, 3.727, and 4.552 at horizons two through five. As persistence approaches one, $A_h$ approaches $h$. A slope that roughly doubles when the horizon doubles is consequently compatible with a shared null sampling error.

This does not assert that all nonzero estimates are errors, or that their absolute magnitude is irrelevant. It states what pattern to expect conditional on a particular short-horizon estimate when the joint null is true. A large one-year estimate may still be unlikely under the null; the near-proportional long-horizon values do not supply equivalent independent corroboration.

The source’s Eq. (7) gives an analogous proportional relation for $R^2$, using $A_h^2/h$ times one-year fit. That expression captures the squared conditional-mean scaling, but should not be treated as an exact Gaussian conditional expectation. In general, $\mathbb E[\hat\beta_h^2\mid\hat\beta_1]$ also includes positive conditional variance. A reconstruction that holds the variance normalizers at their population null values would add a term proportional to $(C_{hh}-A_h^2)/T$. The paper’s finite-sample simulations are the stronger support for the qualitative $R^2$ pattern; this note does not rely on omitting that variance term.

## Joint Wald testing and what gives it power

Let $\hat\beta$ collect the horizon slopes, and define $V$ as the asymptotic covariance of $\sqrt T\hat\beta$, namely $V=(\sigma_R^2/\sigma_X^2)C$. The joint Wald statistic is

$
W=T\hat\beta'\hat V^{-1}\hat\beta.
$

Equivalently, use $\hat\beta'\widehat{\operatorname{Cov}}(\hat\beta)^{-1}\hat\beta$ with no extra $T$. This scaling distinction matters because the source’s discussion sometimes refers to covariance generically while its equations report the $T$-scaled object. Under the maintained fixed-horizon null, the asymptotic reference is $\chi_H^2$.

For two horizons, an illuminating equivalent form is

$
W=\frac{T\sigma_X^2}{\sigma_R^2}\left[\hat\beta_1^2+\frac{[\hat\beta_2-(1+\rho)\hat\beta_1]^2}{1-\rho^2}\right].
$

Holding the one-year estimate fixed, the joint statistic is smallest when the two-year estimate is $(1+\rho)$ times it. Near-double slopes are the least surprising relative to that short-horizon draw. Conversely, a pattern that departs from the tightly linked null relation can provide evidence even when individual coefficients look modest.

For larger $H$, numerical implementation should solve the linear system $Vq=\hat\beta$ and evaluate $T\hat\beta'q$, rather than form a matrix inverse explicitly. Report conditioning and check positive definiteness because high cross-horizon correlations can make the statistic sensitive to small covariance changes. Arbitrary ridge regularization would change the test and its reference distribution; it is not prescribed by this paper.

The authors emphasize that a joint test can have power against alternatives whose cross-horizon pattern differs from the null. This does not imply a universal power advantage over correctly specified short-horizon estimation. If one-period expected returns are linear in a persistent ARMA predictor, direct estimation of that short-horizon model and predictor dynamics may be preferable. The paper’s principal objection is treating horizon-by-horizon regressions as independent evidence.

## Simulation design

Section 1.4 simulates annual data under

$
R_{t,t+1}=\epsilon_{t+1},\qquad X_{t+1}=\rho X_t+u_{t+1},
$

with no predictive slope. Each experiment has 75 observations and estimates overlapping one- through five-year regressions; 100,000 replications are used. Parameters match dividend-yield persistence and return/predictor innovation behavior: $\rho=0.953$, $\sigma_u=0.154$, and contemporaneous innovation correlation $\operatorname{Corr}(\epsilon,u)=-0.712$.

There is an inconsistency in the supplied source: footnote 8 gives $\sigma_\epsilon=0.202$, while Tables 1–3 and figure captions give 0.212. The table-caption value is the most consistent specification for reproducing the printed simulation tables, but both should be recorded. Return and predictor scale do not determine the correlation mechanism, although they affect coefficient units. The source does not state the random seed, innovation distribution in a fully explicit simulation algorithm, initial-state draw, burn-in, or exact endpoint handling for every horizon. These are missing reproducibility inputs, not grounds to invent an exact code specification.

The negative contemporaneous shock correlation reflects the mechanical relation between price-based predictors and returns. It generates finite-sample coefficient bias without making lagged $X_t$ truly predictive. A second experiment sets this correlation to zero while preserving the other parameters, separating small-sample bias from dependence across horizons.

Additional persistence experiments use $\rho=0.750,0.500,0.250,0$. The source also conditions ratio analyses away from nearly zero denominators: $|\hat\beta_1|>0.01$ for coefficient ratios and one-year $R^2>0.5\%$ for fit ratios. Table 3’s caption omits the absolute-value bars in one place, but the text, figure caption, and retained counts support the absolute-value interpretation. Conditional ratio averages are not unconditional population coefficient ratios.

## Simulation results with numerical magnitudes

Table 1A’s one-year coefficient mean is 0.055, followed by 0.106, 0.153, 0.196, and 0.235 at longer horizons, although every true slope is zero. Their standard deviations are 0.076, 0.143, 0.203, 0.257, and 0.307. The sampling correlations of the one-year estimate with the remaining four are 0.966, 0.926, 0.885, and 0.843. These are below the stationary asymptotic values but still high enough to create strong common patterns.

Coefficient estimates are monotone across horizons in 66.02% of baseline replications. When the innovation correlation is set to zero, coefficient means are approximately zero but monotonicity remains 57.30%. Thus the dependence mechanism is not merely a restatement of biased slope means. The text contrasts this with IID horizon statistics, but states an IID monotonicity probability of 0.83%. For five independent continuously distributed, identically distributed values, the probability of either increasing or decreasing order is $2/5!=1.67\%$; 0.83% is one specified direction. The qualitative comparison remains large, but the two-direction benchmark should be corrected.

Table 2A reports mean $R^2$ values of 1.833%, 3.469%, 4.966%, 6.337%, and 7.600%, with monotonicity 52.21%. With zero innovation correlation, the corresponding means are 1.345%, 2.525%, 3.614%, 4.626%, and 5.574%, and monotonicity 42.58%. Positive in-sample fit and increasing fit occur under no predictability. These statistics are in percent, not decimal fractions.

For the retained ratio samples in Table 3A, mean slope ratios at two through five years are 1.934, 2.798, 3.592, and 4.318; 88,495 simulations satisfy the coefficient cutoff. Mean $R^2$ ratios are 1.957, 2.880, 3.766, and 4.612; 62,126 satisfy the fit cutoff. The ratio standard deviations become large at long horizons, reaching 4.326 for the five-year slope ratio and 3.821 for the fit ratio. Ratios with small denominators should not be interpreted as precise economic amplification factors.

The asymptotic Wald test is oversized in the simulated samples. Under the baseline null, rejection frequencies are 18.507%, 10.645%, and 3.015% at nominal 10%, 5%, and 1%. With zero innovation correlation, they are 16.813%, 9.684%, and 2.773%. This is why the empirical section reports simulated p-values as well as chi-square p-values. High estimator dependence survives finite samples, but asymptotic significance levels do not automatically carry over accurately.

Figures 1–3 display the persistence dependence, conditional ratios, and conditional distributions. Figure 3’s prose says the conditioning centers are the actual one-year slope 0.131 and $R^2$ 5.16%, but its caption lists $0.115<\hat\beta_1<0.119$ and $4.215\%<R_1^2<4.414\%$. These ranges do not contain the cited actual values. The visual comparison is therefore not fully reproducible from a single consistent conditioning rule. Report the discrepancy rather than selecting one range without comment.

## Empirical design and predictor timing

The dependent series is excess return on the CRSP value-weighted portfolio, with monthly excess returns calculated using the one-month Treasury-bill rate in the CRSP Fama risk-free file. Annual formation observations support one- through five-year horizons over returns spanning 1926–2004. The common predictor-date span is 1925–1999 where available, yielding 75 observations so that each horizon uses the same formation dates. The four payout series begin in 1926 and have 74 observations; the equity-share series begins in 1927 and has 73. The table’s generic 75-observation label must be read with this footnote.

The ten predictors are log dividend yield; two gross payout yields adjusting for repurchases using cash-flow and treasury-stock methods; log net payout yield; log S&P 500 earnings yield; Baa-minus-Aaa default yield spread; long-government-minus-bill term spread; log aggregate book-to-market; equity share of new issues; and one-month bill yield. Definitions and data construction for several series are delegated to cited papers and historical author websites. The source does not provide a self-contained reconstruction of aggregate issuance, buybacks, treasury-stock adjustments, reporting availability, or vintage data revisions.

The predictors enter lagged relative to future returns. The paper does not establish that every accounting aggregate was historically available at the formation timestamp under the timing convention a trader would require. It is an in-sample predictability study with fixed candidate variables, not a real-time publication-lag-controlled strategy backtest. No universe filters or security-level portfolio construction are needed because the dependent object is an aggregate index.

For each predictor, the authors estimate the horizon slopes, analytical standard errors, individual p-values, a joint Wald statistic, and simulated p-values from an AR(1) null calibrated to that predictor. The simulation’s persistence uses a Kendall bias correction,

$
\hat\rho_{1C}=\hat\rho_1+\frac{1+3\hat\rho_1}{T}.
$

The analytical covariance, however, uses the uncorrected sample autocorrelation function, including relevant higher lags. This distinction is deliberate: the authors say uncorrected sample autocorrelations produce invertible covariance matrices in their data and simulations, unlike some corrected or regression-derived alternatives. Substituting corrected AR(1) powers everywhere would not reproduce their empirical test.

## Empirical results and the exceptions to the title

Dividend-yield slopes are 0.131, 0.257, 0.390, 0.461, and 0.521 from one to five years, with $R^2$ values 5.164%, 9.551%, 15.836%, 18.143%, and 20.756%. Individual asymptotic p-values are between 0.021 and 0.044, but simulated values are 0.148, 0.142, 0.125, 0.150, and 0.172. The joint statistic is 7.576, with asymptotic p-value 0.181 and simulated p-value 0.293. The apparently strengthening long-horizon pattern does not reject the simulated joint null.

The compact comparison below preserves the source’s primary joint results and endpoint fit measures:

| Predictor | One-year $R^2$ | Five-year $R^2$ | Wald | Joint asymptotic p | Joint simulated p |
|---|---:|---:|---:|---:|---:|
| Log dividend yield | 5.164% | 20.756% | 7.576 | 0.181 | 0.293 |
| Gross payout, cash-flow measure | 8.664% | 25.829% | 7.840 | 0.165 | 0.211 |
| Gross payout, treasury-stock measure | 7.729% | 25.827% | 7.309 | 0.199 | 0.270 |
| Net payout yield | 23.399% | 26.247% | 19.024 | 0.002 | 0.001 |
| Earnings yield | 3.334% | 11.798% | 5.175 | 0.395 | 0.430 |
| Default spread | 0.306% | 6.417% | 3.335 | 0.648 | 0.690 |
| Term spread | 3.041% | 13.905% | 7.082 | 0.215 | 0.230 |
| Book-to-market | 3.665% | 18.520% | 5.841 | 0.322 | 0.441 |
| Equity share of new issues | 16.126% | 10.831% | 16.161 | 0.006 | 0.005 |
| Risk-free rate | 3.112% | 12.646% | 9.776 | 0.082 | 0.145 |

The prose on p. 1597 gives 0.32 for the term-spread asymptotic joint p-value, while Table 4 gives 0.215. The table is used here. Neither value changes the nonrejection conclusion. The risk-free rate is the only standard predictor with an asymptotic joint p below 0.10, but its simulated p is 0.145.

Net payout slopes are 0.718, 1.321, 1.536, 1.537, and 1.512. Fit peaks at 37.990% at two years and declines thereafter. Equity-share slopes are −0.741, −1.181, −1.311, −1.351, and −1.189; fit peaks at 20.103% at two years. These vectors have both stronger individual-horizon evidence and patterns less consistent with the ordinary persistent null. The equity-share predictor has corrected persistence only 0.360, while net payout has 0.713, compared with dividend yield’s 0.953.

The authors also recognize that AR(1) is less satisfactory for these two predictors. Net-payout autocorrelations decay faster than AR(1) powers, while equity share has a fourth-lag rebound. Augmenting predictor dynamics with lagged returns can produce up to twice the AR(1) coefficient bias, although the authors say it remains small relative to estimated slopes and does not change their qualitative findings. They do not publish complete augmented-process equations, coefficients, or separate test tables. That robustness claim is reported, but cannot be exactly reconstructed from the article alone.

## Reproduction checklist and interpretation limits

A replication should archive the exact aggregate-return and predictor series, state whether horizons use sums or compounded returns, align a common set of formation dates, and keep the shorter payout/issuance samples distinct. Estimate every horizon on those same dates. Compute the uncorrected predictor autocorrelation function and the full cross-horizon covariance, then verify that its diagonal standard errors and the slope vector reproduce Table 4 before interpreting the joint statistic.

For finite-sample calibration, fit predictor persistence and innovation covariance under the no-predictability null, apply the stated persistence correction only in the simulation DGP, and simulate the same horizon endpoints and number of observations used by the data regression. Recompute the entire statistic, including its covariance estimator, within each replication if reproducing an estimated-statistic null. The paper’s narrative and tables do not completely specify every such implementation detail, so sensitivity to initialization, endpoint treatment, innovation distribution, and the 0.202/0.212 discrepancy should be shown rather than concealed.

Report individual and joint p-values separately; match the directional convention of individual tests. The displayed individual asymptotic p-values, such as approximately 0.025 for a positive dividend slope about 1.96 standard errors from zero, are one-sided, while the joint Wald test is an omnibus test. Comparing them as identically defined p-values would misstate the evidence.

The null is restrictive: constant linear predictive slopes with the specified conditional-moment and simulation assumptions. Nonrejection does not prove no nonlinear, time-varying, or regime-dependent forecasting relation exists. Rejection also does not establish a tradable improvement after estimation error, reporting lags, costs, or multiple testing across the literature. The source does not perform a full data-snooping adjustment over all possible predictors.

The most transferable takeaway is about the unit of evidence. Overlapping multi-year returns and a persistent regressor can make several regressions behave like repeated views of one noisy association. Evaluate the entire coefficient pattern, use a consistent covariance normalization, and calibrate the finite-sample test before assigning economic significance to higher long-horizon slopes or fit.
