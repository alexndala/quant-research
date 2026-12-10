# The Capital Asset Pricing Model: Some Empirical Tests

Fischer Black, Michael C. Jensen, and Myron Scholes (1972), in *Studies in the Theory of Capital Markets*, edited by Michael C. Jensen, Praeger. This note follows the 54-page electronic version in the library, including its grouping appendix. Printed page numbers start at PDF page 3; add two to a printed page number to locate it in the PDF. The electronic front matter contains later institutional affiliations, which do not change the original publication year.

[Source PDF](<../../Finance/CAPM_BlackJensenScholes_1972.pdf>)

## Why this matters

The paper establishes a disciplined way to test whether expected stock returns are proportional to market beta. Its central empirical finding is a flatter relation than the traditional CAPM predicts, especially after 1948: low-beta portfolios earn positive CAPM intercepts and high-beta portfolios negative ones. This is evidence about the pricing of beta relative to a specified market proxy, not a finding that high-beta stocks always have lower raw returns.

The methodological contribution is equally important. Sorting stocks by betas estimated over the same observations used to evaluate them can create exactly the intercept pattern that would seem to reject the model. Noisy beta estimates also flatten a cross-sectional regression. The authors separate sorting and evaluation observations, aggregate stocks into beta-ranked portfolios, and estimate a time series for a zero-beta return component. They then distinguish cross-sectional fit from uncertainty about a common return component's time-series mean.

An implementation should reproduce those distinctions before treating the result as a low-risk investment opportunity. The paper supplies neither a transaction-cost backtest nor evidence that borrowing constraints uniquely explain the findings. It compares the traditional restriction with a broader zero-beta representation and explicitly leaves competing economic explanations unresolved.

## Models, notation, and testable restrictions

Let $r_{jt}$ be stock $j$'s monthly total simple return, including dividends; $r_{Ft}$ the monthly risk-free proxy; and $R_{jt}=r_{jt}-r_{Ft}$ its excess return. Define $r_{Mt}$ and $R_{Mt}$ analogously for the market proxy. In the theory, the market contains all outstanding assets in value proportions. The empirical proxy instead gives equal weight to NYSE securities. This difference is substantive.

The traditional CAPM assumes single-period, risk-averse mean-variance investors, homogeneous distributional beliefs, no taxes or transaction costs, and borrowing and lending at a common riskless interest rate. Its expected-return restriction is

$
E[R_j]=\beta_jE[R_M],\qquad
\beta_j=\frac{\operatorname{Cov}(R_j,R_M)}{\operatorname{Var}(R_M)}.
$

The authors combine that restriction with a market-model return decomposition:

$
R_{jt}=E[R_j]+\beta_j\bigl(R_{Mt}-E[R_M]\bigr)+e_{jt},\qquad
E[e_{jt}]=0,\quad \operatorname{Cov}(e_{jt},R_{Mt})=0.
$

Substituting the CAPM restriction produces the operational regression, source equation (6):

$
R_{jt}=\alpha_j+\beta_jR_{Mt}+e_{jt},\qquad H_0:\alpha_j=0.
$

This is a time-series test. Estimating beta jointly with the intercept does not create the second-stage errors-in-variables problem that arises when estimated betas become regressors in a separate cross section. It does not eliminate market-proxy error, instability, or nonstandard sampling distributions.

The alternative expected-return representation, source equations (2) and (12), is

$
E[r_j]=(1-\beta_j)E[r_Z]+\beta_jE[r_M].
$

Here $r_Z$ is the return on the minimum-variance portfolio among portfolios with zero covariance with the market. The paper relates this representation to Black's equilibrium model without riskless borrowing opportunities. Zero beta means zero market covariance, not zero total volatility or a guaranteed return.

The authors also propose a realized-return representation:

$
r_{jt}=(1-\beta_j)r_{Zt}+\beta_jr_{Mt}+w_{jt}.
$

The second component is called the “beta factor” because its loading is $1-\beta_j$. In excess-return notation its mean is $E[R_Z]=E[r_Z-r_F]$. With the orthogonality underlying this representation, its implications for the single-market regression and cross-sectional pricing line are

$
\alpha_j=(1-\beta_j)E[R_Z],\qquad
\gamma_0=E[R_Z],\qquad
\gamma_1=E[R_M]-E[R_Z].
$

Thus a positive zero-beta excess return generates positive low-beta alphas, negative high-beta alphas, and a pricing-line slope below the market excess return. A negative value reverses those signs. The traditional expected-return restriction can hold even if this additional realized-return component exists, provided its mean excess return is zero. Testing the component's existence and testing its mean are different questions.

The paper's equations occasionally reuse numbers or mix total- and excess-return labels. In particular, the right-hand side of equation (25) is a total-return formula even though the left side is printed with the excess-return symbol. The internally consistent total-return equation above, followed by subtraction of $r_F$, is the intended restriction.

## Data and annual portfolio construction

Section II uses the University of Chicago CRSP Monthly Price Relative File, containing monthly prices, dividends, and adjustment information for NYSE-listed securities over January 1926–March 1966. The tested portfolios span January 1931–December 1965, or 420 months. Across the file, 1,952 securities enter the analysis; annual eligible counts range from 582 in 1931 to 1,094 in 1965 (Table 1). Eligibility depends on listing and return-history availability at each annual formation date, rather than survival to the end of the sample.

The empirical market return is that of an equal investment in every security listed on the NYSE at the beginning of each month. The risk-free proxy is the 30-day Treasury bill rate in 1948–1966 and the dealer commercial paper rate in 1926–1947. Treasury bill quotes are taken at the preceding month-end for the following month, from Salomon Brothers & Hutzler sheets; commercial paper rates come from the Federal Reserve's *Banking and Monetary Statistics*. This switch is a measurement limitation: commercial paper is not a Treasury riskless asset.

The annual algorithm is precise about the major timing decisions:

1. At the beginning of January 1931, identify NYSE securities with at least 24 monthly returns available in January 1926–December 1930.
2. For each security, estimate the excess-return market regression over its available observations within that preceding five-year window. Use the estimated beta as the ranking variable.
3. Rank from highest to lowest beta and assign securities to ten groups. Portfolio 1 contains the highest-beta decile and portfolio 10 the lowest.
4. Compute each group's monthly average constituent return for the following twelve months.
5. Repeat at the beginning of January 1932 using the immediately preceding five years, then annually through January 1965. Concatenate each rank portfolio's annual segments into a 420-month series.
6. Regress the resulting portfolio excess-return series on the contemporaneous market excess return to estimate evaluation-period betas and intercepts.

The appendix defines group return as the equal-weight arithmetic average of member returns. This establishes the aggregation formula, but the paper does not completely document how constituents disappearing within a holding year, incomplete subsequent returns, decile rounding, or ties are handled. It also does not provide modern CRSP share-code screens, delisting-return integration rules, downloadable code, or a reconstructed historical data vintage. These inputs must be documented rather than silently assumed in a replication. Treating the groups as beginning-of-year holdings with drifting weights would be a different convention from recomputing their equal-weight monthly average.

The important independence is between errors in the historical ranking beta and errors in the beta estimated from subsequent evaluation returns. The ranking estimate need not equal true beta. It must retain useful information about true risk without selecting on the evaluation estimate's noise. Annual reformation accommodates changes in individual stock betas, but stable rank-portfolio risk still requires appropriately balanced entries and exits across the risk spectrum. The source explicitly notes this condition.

## Why sorting and aggregation change the inference

If the same beta estimate determined group membership and evaluated performance, the highest-beta group would preferentially contain positive estimation errors. Its estimated beta would be too high and its fitted intercept too low. The lowest-beta group would exhibit the opposite effect. Therefore, a positive low-beta alpha and negative high-beta alpha can be selection artifacts even when the CAPM is true. Using earlier data for sorting is central to the test's credibility.

A separate error arises in a cross-sectional regression:

$
\overline R_j=\gamma_0+\gamma_1\widehat\beta_j+\varepsilon_j,
\qquad \widehat\beta_j=\beta_j+\eta_j.
$

Under the source's zero-mean, independent measurement-error assumptions, equation (11) gives

$
\operatorname{plim}\widehat\gamma_1=
\frac{\gamma_1}{1+\sigma_\eta^2/S^2(\beta)}.
$

The slope is attenuated toward zero; the fitted intercept moves away from zero. Increasing the number of individual stocks does not remove this bias while each beta remains noisy.

The appendix's solution sorts securities into a fixed number $M$ of contiguous risk groups, each with $L=N/M$ stocks. If residuals are independent with common variance $\sigma_e^2$, and $\phi=\sum_t(R_{Mt}-\overline R_M)^2$, then

$
\operatorname{Var}(e_{Kt})=\frac{\sigma_e^2}{L},\qquad
\operatorname{Var}(\widehat\beta_K-\beta_K)=\frac{\sigma_e^2}{L\phi}.
$

Rank grouping preserves dispersion in true group betas while reducing measurement error as $L$ increases. Holding $M$ fixed and letting $L$ grow therefore eliminates attenuation under these assumptions. Random grouping is ineffective: it reduces the cross-sectional spread of true group betas along with the noise, leaving the relevant signal-to-noise ratio unchanged.

The actual ten-portfolio data are not independent across all underlying securities. The appendix acknowledges that the ideal argument cannot literally eliminate all bias. Nevertheless, average beta standard error is reported as 0.0101, and the cross-sectional beta variance as 0.1144. Using the square of that average standard error as an approximation gives

$
\frac{1}{1+0.0101^2/0.1144}\approx0.9991.
$

This is the authors' quantitative argument that remaining attenuation is small, not a general theorem that ten portfolios always solve measurement error. The approximation also replaces a potentially heterogeneous error variance with a common summary.

Aggregation additionally handles within-portfolio residual dependence in an alpha's standard error: the variance of the observed group return incorporates the actual comovement of its constituent residuals. It does not make the ten portfolio intercepts mutually independent. A count of individually significant alphas should therefore not be treated as ten independent tests or a reported joint rejection statistic.

## Time-series evidence

Table 2 reports the 420-observation regressions. Betas descend from 1.5614 to 0.4992. The following are selected rows, with returns and alpha expressed in percent per month; beta and $t$ statistics are unitless.

| Portfolio | Beta | Mean excess return | CAPM alpha | Alpha $t$ |
|---|---:|---:|---:|---:|
| 1, highest beta | 1.5614 | 2.13 | -0.0829 | -0.4274 |
| 2 | 1.3838 | 1.77 | -0.1938 | -1.9935 |
| 5 | 1.0572 | 1.45 | -0.0543 | -0.8869 |
| 6 | 0.9229 | 1.37 | 0.0593 | 0.7878 |
| 9 | 0.6291 | 1.09 | 0.1968 | 2.3126 |
| 10, lowest beta | 0.4992 | 0.91 | 0.2012 | 1.8684 |

The market's mean excess return is 1.42% per month and its monthly standard deviation 8.91%. High-beta stocks still earn higher mean raw excess returns over the full sample. The rejection concerns their return relative to the proportional CAPM benchmark.

The sign pattern is stronger than the full-sample individual significance. Only three intercepts have absolute $t$ statistics above 1.85. Portfolio-market return correlations are 0.8981–0.9915; residual standard deviations are 1.24%–3.93% monthly. Reported lag-one residual autocorrelations range approximately from -0.125 to 0.129. The authors caution against literal normal-theory significance because return residuals have heavy tails.

They split the sample into four nonoverlapping 105-month intervals. Table 3 shows a reversal followed by growing departures:

| Interval | Portfolio 1 alpha, % monthly | Portfolio 10 alpha, % monthly | Their alpha $t$ statistics |
|---|---:|---:|---|
| January 1931–September 1939 | 0.7366 | -0.0710 | 1.3881; -0.1978 |
| October 1939–June 1948 | -0.2197 | 0.1478 | -0.4256; 0.8377 |
| July 1948–March 1957 | -0.4614 | 0.2035 | -2.9030; 1.9879 |
| April 1957–December 1965 | -0.4475 | 0.3685 | -2.8761; 3.2439 |

Most intermediate portfolio betas are relatively stable, while the extremes move more. Portfolio 1's beta is 1.5416, 1.7157, 1.5427, and 1.4423 across the four periods; portfolio 10's is 0.4843, 0.5626, 0.4868, and 0.6226. Stability of the risk ranking is therefore approximate, not exact. The postwar alpha pattern should not be projected backward onto the Depression-era interval.

## Cross-sectional lines: fit is not precision about expected returns

Section III regresses each portfolio's average excess return on its estimated beta. For the subperiod plots, the reported implementation uses full-420-month portfolio betas to reduce sampling error. Re-estimating beta separately in each subperiod reportedly gives similar results. Full-sample beta use makes these particular plots retrospective descriptions, not prospective portfolio tests.

Table 4 gives the following coefficients, converted to percent per month per unit beta for the slope:

| Period | Intercept | Fitted slope | CAPM-implied slope |
|---|---:|---:|---:|
| Full sample | 0.359 | 1.080 | 1.420 |
| First 105 months | -0.801 | 3.040 | 2.200 |
| Second 105 months | 0.439 | 1.070 | 1.490 |
| Third 105 months | 0.777 | 0.330 | 1.120 |
| Fourth 105 months | 1.020 | -0.120 | 0.880 |

The figures show points close to lines, but those lines have markedly different intercepts and slopes. For the entire sample, ordinary cross-sectional standard errors imply an intercept $t$ of 6.52 and a slope-deviation $t$ of 6.53. In the last subperiod those numbers are 18.89 and 19.61. The authors explicitly warn that these impressive statistics overstate the relevant precision.

A single cross section cannot identify the time-series uncertainty of a common zero-beta return component. It observes a realized average factor return, and a common factor can shift all ten assets coherently without making the fitted line noisy. Thus a narrow cloud around a pricing line does not establish that its intercept's population expectation is known precisely. The subsequent explicit factor series supplies the missing dimension of sampling variation.

Figures 6–11 repeat the analysis using total returns, including recalculation of the portfolios and beta estimates. Seventeen nonoverlapping two-year plots from 1932–1965 continue to display approximate linearity. The basic pattern therefore does not appear to be solely an artifact of the chosen risk-free proxy. This robustness exercise remains a graphical and parametric check on these portfolios; it is not a comprehensive test against nonlinear alternatives across individual stocks.

## Constructing and testing the zero-beta factor

Solving the realized-return equation for the common component gives, for $\beta_j\ne1$,

$
\widehat r_{Zjt}=\frac{r_{jt}-\beta_jr_{Mt}}{1-\beta_j}
=r_{Zt}+u_{jt},\qquad u_{jt}=\frac{w_{jt}}{1-\beta_j}.
$

Choose weights $h_j$ summing to one to minimize the variance of estimation error in $r_{Zt}^*=\sum_jh_j\widehat r_{Zjt}$. If the $w_j$ are mutually uncorrelated, the optimum satisfies

$
h_j\propto\frac{1}{\operatorname{Var}(u_j)}
=\frac{(1-\beta_j)^2}{\operatorname{Var}(w_j)}.
$

The authors cannot separately observe the needed residual variances from the single-market regressions: those residuals also contain the zero-beta component. They therefore assume equal $\operatorname{Var}(w_j)$ and use $h_j=(1-\beta_j)^2/\sum_k(1-\beta_k)^2$. This gives more weight to portfolios far from beta one, which carry stronger information about the second component.

A numerically convenient equivalent, derived directly from their equations (16)–(22), is

$
r_{Zt}^*=\frac{\sum_j(1-\widehat\beta_j)
(r_{jt}-\widehat\beta_jr_{Mt})}
{\sum_j(1-\widehat\beta_j)^2}.
$

This combined expression avoids dividing individual observations by a near-zero $1-\widehat\beta_j$. It requires a nonzero denominator. The same expression with excess returns constructs $R_{Zt}^*$. It is an estimated common component with residual contamination, not an error-free observation of the theoretical minimum-variance zero-beta portfolio.

With known betas, arbitrary weights summing to one retain unbiasedness under the maintained zero-mean residual assumptions; incorrect equal-variance assumptions reduce efficiency and inflate measured variance. Correlated residuals also invalidate the diagonal inverse-variance optimum. The conclusion explicitly reserves full-covariance efficient estimation for future work because of potential ex post estimation bias.

Estimated betas create another bias. Equation (23) shows the estimate being pulled toward the market return by beta measurement error. Using the reported error variance near 0.0001, beta variance 0.1144, and mean beta 1.007 gives a contamination share of roughly 0.09%, which the authors judge negligible. This numerical conclusion depends on their portfolios and assumptions.

Table 5's factor results are:

| Period | Mean excess factor return, % monthly | Monthly standard deviation, % | Mean $t$ | Lag-one correlation |
|---|---:|---:|---:|---:|
| Full sample | 0.338 | 4.36 | 1.62 | 0.113 |
| First subperiod | -0.849 | 6.41 | -1.35 | 0.194 |
| Second | 0.420 | 4.55 | 0.946 | 0.208 |
| Third | 0.782 | 1.99 | 4.03 | -0.181 |
| Fourth | 0.997 | 2.28 | 4.49 | 0.414 |

The full-sample result is much weaker than the naive cross-sectional $t=6.52$. The strong evidence is concentrated in the later intervals. Also, Table 5 reports substantial serial dependence, especially 0.414 in the last subperiod. These are the authors' normal-theory statistics; the paper does not present a modern HAC or block-bootstrap adjustment jointly incorporating serial dependence and estimated betas.

Table 6 evaluates symmetric stable distributions with characteristic exponents from 1.5 to 2.0. At exponent 1.7, the last two intervals' standardized variates are 3.75 and 4.40, exceeding the reported 5% two-sided critical value 3.48. At 1.6, their 3.16 and 3.70 do not exceed 3.90. The claimed heavy-tail robustness is therefore conditional on the exponent; it is not rejection across every tail assumption. No exponent is estimated for these data. Stable-law scale estimation also differs from the ordinary sample-standard-deviation calculation, so its exponent-2 standardized statistic need not reproduce Table 5's $t$ exactly.

Table 7 reports total-return estimates. In July 1948–March 1957 the zero-beta mean is 0.9591% monthly versus the market's 1.2915%, with standard deviations 1.9895% and 3.6204%. In April 1957–December 1965 the corresponding means are 1.2889% versus 1.1723%, and standard deviations 2.2631% versus 3.8470%. The latter interval has a negative market-minus-zero-beta mean of -0.1167% monthly. These are simple monthly averages, not compound annual returns or trading profits after costs.

## Source checks, replication limits, and interpretation

Several visible errors warrant care when reconstructing tables. Figure 2's printed intercept reads approximately -0.00001, inconsistent with its drawn negative intercept and Table 4's -0.00801; use the table while retaining the discrepancy in an audit. Figure 10 repeats the wrong interval heading and prints -0.00954 and slope 0.03333, whereas its graph, caption, and Table 7 imply approximately +0.009537 and 0.003327 for July 1948–March 1957. Figure 11 similarly repeats the wrong heading. These are source defects, not economic findings.

Table 7's 1942–1943 row prints a zero-beta mean of -0.009898 while its market mean 0.035782 and market-minus-zero-beta value 0.036780 imply -0.000998. The printed cross-sectional intercept is -0.001069, supporting a value near the latter magnitude, but raw data would be needed to settle the precise corrected number. Do not copy that row without qualification. The text also gives 1.64 for the full-sample factor $t$ where Table 5 gives 1.62.

A faithful replication should first reproduce the annual universe counts, ten portfolio series, 420-month regressions, four fixed 105-month splits, and both excess- and total-return calculations. Next reproduce the attenuation diagnostic and factor weighting. Only then add clearly labeled sensitivity analyses: value-weighted market proxies, alternative eligibility and delisting treatment, different sorting windows, serial-dependence-robust uncertainty, and genuinely prior-only beta estimation. None of those additional results is supplied by this paper.

The zero-beta factor is estimated using evaluation-sample information. Its historical return series is therefore not itself a demonstrated implementable strategy. Shorting, borrowing, turnover, and transaction costs are not modeled in the empirical design. Moreover, a rejection using an equally weighted NYSE proxy jointly concerns the pricing restriction and that proxy's adequacy for the theoretical aggregate portfolio. Missing marketable assets, nonmarketable wealth, and tax effects are discussed as alternatives; borrowing restrictions are an interpretation, not a uniquely identified cause.

The durable result is a combination of economic and statistical evidence: beta-ranked portfolio returns are approximately linear in beta, but the traditional zero-intercept restriction performs poorly in the postwar subsamples. Accurate interpretation depends on separating selection bias, noisy-regressor attenuation, realized cross-sectional fit, and uncertainty about expected factor returns. The paper provides tools for making those separations while also showing why a compelling historical pricing pattern can fall short of a complete causal explanation or a deployable investment rule.
