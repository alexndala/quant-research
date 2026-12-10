# Measuring Fund Strategy and Performance in Changing Economic Conditions

Wayne E. Ferson and Rudi W. Schadt. *The Journal of Finance* 51(2), June 1996, pp. 425–461. [Source PDF](<../../Finance/Measuring Fund Strategy and Performance in Changing Economic Conditions.pdf>). The complete 38-page file was inspected, including all seven tables. PDF page 1 is an archive cover; printed page 425 begins on PDF page 2. Central specifications are equations (1)–(11), pp. 429–436; data are pp. 436–443; results are pp. 443–458.

## Why this matters

A fund's market exposure changes as managers trade, asset betas evolve, and relative prices change portfolio weights. If publicly observable economic conditions predict both those exposures and future factor premiums, a constant-beta regression can mistake ordinary dynamic exposure for manager skill or failure. This paper builds a performance benchmark that can itself use the same public information.

The contribution is conditional evaluation implemented through simple regressions: interact lagged public variables with contemporaneous benchmark returns. These interactions represent financed dynamic benchmark strategies. Alpha then measures average return beyond the corresponding public-information exposure policy. In the authors' surviving-fund sample, this adjustment largely removes the cross-sectional impression of negative alpha and perverse market timing. It does not establish widespread positive skill, nor prove that funds cover all investor costs.

For a quantitative researcher, the method is directly implementable without holdings data. Its primary risk is benchmark misspecification: a conditioning variable set and a linear beta function do not span every publicly replicable strategy. The paper repeatedly emphasizes that conditional timing regressions remain stylized and should not be treated as definitive production measures of stock selection versus market timing.

## Economic null and conditional alpha

Let $r_{i,t+1}=R_{i,t+1}-R_{f,t+1}$ denote a security's excess return, $r_{m,t+1}$ the market excess return, and $Z_t$ public information known before the return interval. The conditional CAPM representation is

$
r_{i,t+1}=\beta_{im}(Z_t)r_{m,t+1}+u_{i,t+1},\qquad E[u_{i,t+1}\mid Z_t]=0,\quad E[u_{i,t+1}r_{m,t+1}\mid Z_t]=0.
$

The second moment condition makes beta a conditional regression coefficient; the first imposes zero conditional abnormal return. If a fund uses weights $x_i(Z_t)$ based only on this information, multiplying these equations by the weights and summing preserves the conditional moment restrictions. Its beta is the weighted sum of security betas. The portfolio need not have a constant beta or a constant unconditional expected return to satisfy the null of no superior performance.

The normative premise is semi-strong-form efficiency: investors should not pay for a public-information strategy they can replicate. That premise assumes they can infer the strategy and replicate it at relevant costs. The authors explicitly abstract from institutional trading-cost advantages and acknowledge that inference about performance remains conditional on a valid pricing benchmark.

Approximate the fund's beta by

$
\beta_{pm}(Z_t)=b_{0p}+B_p^Tz_t,\qquad z_t=Z_t-E[Z_t].
$

Centering makes $b_{0p}$ the mean conditional beta under the linear approximation. It is a first-order functional-form choice, not a theorem that all dynamic portfolios have linear betas. Substitution yields the conditional performance regression

$
r_{p,t+1}=\alpha_p+b_{0p}r_{m,t+1}+B_p^T(z_tr_{m,t+1})+e_{p,t+1}.
$

Estimate the coefficients jointly by OLS. Under the maintained model and no superior information, $\alpha_p=0$. The five interaction regressors in the main implementation, together with the market return and intercept, produce seven columns. Public instruments themselves are not additional standalone regressors in this specification. Adding them would change the allowed conditional alpha function and therefore the model being estimated.

The interactions are returns on dynamic market/bill strategies: hold $z_{j,t}$ units of market exposure, financed against bills. Their coefficients reproduce a fund's public-information variation in beta. A positive alpha is an average return beyond those dynamic exposures, not merely beyond an index with a fixed average loading. Because the regression's intercept remains constant, it is not a fully nonparametric estimate of an arbitrary state-dependent alpha.

## Why constant-beta alpha is biased

Suppose the preceding conditional model is true with zero alpha, but an analyst fits $r_p=a_p+b_pr_m+v_p$. Omitting time indices, equation (7) gives

$
\operatorname{plim}\hat b_p=b_{0p}+\frac{B_p^T\operatorname{Cov}(r_m,zr_m)}{\operatorname{Var}(r_m)},
$

$
\operatorname{plim}\hat a_p=E[r_m](b_{0p}-\operatorname{plim}\hat b_p)+\operatorname{Cov}(r_m,B_p^Tz).
$

The slope need not equal even the average conditional beta. Moreover, $E[\beta_t r_{m,t+1}]$ is not generally $E[\beta_t]E[r_{m,t+1}]$. These are separate contributors to apparent unconditional alpha. The second covariance can be written using expected market return conditional on public information, since the return innovation is orthogonal to $Z_t$.

A useful example is a fund targeting relatively stable volatility. If market volatility and expected premium rise together, the fund lowers beta when market volatility rises. Its beta is negatively associated with the market premium. A constant-beta evaluator can assign negative alpha even though the fund follows an ordinary public risk-control policy with zero conditional alpha. This does not say such risk control maximizes every investor's utility; it says the static alpha attributes the wrong economic source to the return pattern.

Using sample moments to adjust the unconditional alpha for the omitted interactions gives the same intercept as estimating the full conditional regression. There is no need for a separate correction algorithm once the conditional design matrix is available.

For $K$ benchmark excess-return factors $f_{t+1}$ and $L$ instruments, fit

$
r_{p,t+1}=\alpha_p+b_p^Tf_{t+1}+\sum_{k=1}^K B_{pk}^Tz_t f_{k,t+1}+e_{p,t+1}.
$

The design has $1+K(1+L)$ columns: 25 with four factors and five instruments. Conditional modeling multiplies the parameter count, creating a genuine precision-versus-flexibility tradeoff. It does not solve factor selection or ensure that the chosen benchmarks span the fund's actual investment opportunity set.

## Timing models and the precise conditional extension

The unconditional Treynor–Mazuy regression is $r_p=\alpha+br_m+\gamma_{TM}r_m^2+v$. Convexity in the market payoff is interpreted as positive timing under strong assumptions about a manager's signal, preferences, and position response. The conditional extension retains the squared return and adds $z_tr_m$:

$
r_{p,t+1}=\alpha_p+b_pr_{m,t+1}+C_p^Tz_tr_{m,t+1}+\gamma_{TM,c}r_{m,t+1}^2+v_{p,t+1}.
$

The interaction term absorbs publicly predictable beta changes that would otherwise contaminate the quadratic coefficient. The remaining timing coefficient is intended to measure exposure changes associated with a private signal beyond $Z_t$. It is not a general causal decomposition when holdings, options, and trading frequency violate the motivating model.

Unconditional Merton–Henriksson timing uses $\max(0,r_m)$, an option-like payoff, in addition to $r_m$ and an intercept. The conditional version changes both the threshold and the relevant interaction structure. First estimate $m_t=E[r_{m,t+1}\mid Z_t]$ with a linear regression on the instruments. Define

$
r^*_{m,t+1}=r_{m,t+1}\mathbf1\{r_{m,t+1}-m_t>0\}.
$

The multiplied quantity is the market excess return, not the innovation itself. The threshold is the conditional expected return, not zero. Equation (11) implies a regression with intercept, $r_m$, $z_tr_m$, $r_m^*$, and $z_tr_m^*$:

$
r_p=\alpha_p+b_dr_m+B_d^Tz_tr_m+\gamma_c r_m^*+\Delta^Tz_tr_m^*+u_p.
$

Here $\gamma_c=b_u-b_d$ and $\Delta=B_u-B_d$. The conditional difference between up- and down-state beta is $\gamma_c+\Delta^Tz_t$. No timing requires both $\gamma_c=0$ and $\Delta=0$; positive timing on average implies $\gamma_c>0$ when instruments are centered. Testing only one average coefficient is weaker than testing the full timing block. The implementation has 13 regression columns with five instruments. The source's table captions occasionally describe gamma imprecisely; the equation supplies the unambiguous design.

The conditional expected market return is an estimated first-stage quantity. The article describes its linear estimation but does not supply a detailed generated-regressor variance correction or a rolling estimation protocol for the main full-sample timing results. Those should not be invented or represented as part of the original experiment.

## Fund sample, returns, and benchmarks

The fund panel contains 67 open-end mutual funds observed monthly from January 1968 through December 1990, 276 observations each. Returns reinvest all distributions and are net of fund expenses, but ignore sales loads and exit fees. The initial 1968–1982 data come from Lehmann–Modest, calculated from month-end bid prices and dividends checked against Wiesenberger and Moody's records. Only 67 of their original 130 funds could be matched and updated through 1990 using Morningstar, with overlapping histories used for matching.

This is a survivor sample. Failed or unavailable funds are absent, so overall performance levels are likely biased upward. Comparing conditional and unconditional regressions on the same survivors helps isolate the statistical effect of conditioning, but does not make the sample representative of all funds investors could originally choose.

Funds are classified using Wiesenberger objectives and policies at the end of 1982, approximately mid-sample. The categories are income, growth-income, growth, maximum capital gain, and special. Balanced and flexible funds are grouped with income; conservative stock funds with growth-income. Four special funds include Century Shares Trust, Fidelity Capital, Scudder International, and Templeton Growth. The latter two have substantial foreign exposure; Fidelity Capital merged into Fidelity Trend in 1982. A bond-oriented Scudder Income fund remains in the income group. These distinctions matter for benchmark adequacy and cross-sectional dependence.

The CAPM proxy is the value-weighted CRSP NYSE stock index. The four-factor benchmark uses S&P 500 total returns, Ibbotson small-cap returns for the NYSE ninth/tenth size deciles, approximately 20-year U.S. government bond returns, and low-grade corporate bond returns. The small-cap series changes to Dimensional's nine-ten portfolio in 1982. High-yield returns use Blume–Keim–Patel through January 1990 and Merrill Lynch High Yield Composite for the final eleven months. All factor returns are measured in excess of the monthly Ibbotson bill investment return with maturity at least one month.

These four factors are asset-class indexes, not the later standard four-factor equity model including momentum. Substituting modern Fama–French/Carhart data would answer a related but different question. Source Table I gives average fund excess return 0.25% monthly and average individual-fund volatility 5.26%; corresponding CRSP market figures are 0.29% and 4.74%. The 0.60% monthly bill figure is a gross bill return rather than an excess return.

## Public information and exact lag conventions

The five instruments are available at the end of the preceding month or known deterministically for the following interval. The bill-yield instrument is the annualized yield of the CRSP bill nearest 30 days to maturity, using the average of month-end bid and ask prices. This yield predictor is distinct from the Ibbotson realized bill return subtracted to form excess returns.

The dividend-yield predictor is trailing twelve-month dividends divided by the preceding month-end CRSP index price. The prose first refers to a NYSE/AMEX value-weighted series and later describes the detailed dividend construction for NYSE firms. This minor universe ambiguity should be resolved from original data if exact reproduction is required; it should not silently be replaced with an unrelated modern aggregate yield.

The term spread is constant-maturity ten-year Treasury yield minus three-month bill yield. The quality spread is Moody's BAA minus AAA corporate yield. Bond yields are previous-month weekly averages from Citibase. The fifth variable is a January dummy. For month $t+1$ returns, knowing whether that month is January does not require future economic information.

Demean instruments before forming interactions and keep return units consistent. Changing percentage returns to decimals changes quadratic timing coefficients; rescaling instrument units changes beta-response coefficients. It should not change fitted values or alpha when transformations are applied consistently. The article assumes these predictors counted as public information throughout the sample even before later academic publications popularized them. It discusses data-mining risk and historical precedent rather than providing a real-time predictor-discovery experiment.

## Estimation, inference, and passive controls

Run separate full-sample OLS models for each fund and equally weighted category portfolios. Test the joint significance of the five market interactions in the conditional CAPM, or the 20 interactions in the four-factor model. Tables primarily report heteroskedasticity-consistent t-statistics. The authors also use heteroskedasticity-consistent Wald tests and Newey–West covariance with one moving-average lag, obtaining similar conclusions. Exact small-sample scaling details are not specified in the PDF.

For joint category tests, stack the five category-portfolio regressions, impose zero alphas, and estimate by GMM with cross-equation covariance and conditional heteroskedasticity. Use the GMM overidentifying-restrictions chi-square statistic. Repeat excluding the special category. This accounts for common fund shocks; counting the signs of 67 alphas as independent does not. The source reports a simple binomial sign statistic for illustration but explicitly notes that it ignores cross-fund correlation.

Extreme-fund tests apply a conservative Bonferroni correction to one-sided individual p-values across 67 funds. A valid adjusted p-value is capped at one. Table VII prints 1.38 for one unadjusted multiplicity product; that should be interpreted as no rejection, not a probability greater than one. Rounded t-bin counts and prose counts of coefficients above two standard errors are not always identical, so threshold conventions should be preserved when checking tabulations.

Three passive controls start at 65% large stocks, 13% small stocks, 20% government bonds, and 2% low-grade bonds. One rebalances monthly to those weights; another buys and holds with drifting weights; the third resets annually in January. The buy-and-hold recursion normalizes each prior weight times its asset gross return by total portfolio gross return. These controls test whether a model spuriously labels mechanical weight drift as managerial timing. They do not include a calibrated replication trading-cost charge.

## Main alpha results

Table II shows that market-interaction terms are jointly significant at 5% for 50 of 67 funds by the standard F-test. Heteroskedasticity-consistent Wald tests reject for 43; MA(1)-robust results are similar. Average individual-regression $R^2$ increases from 0.817 to 0.831. The comparatively modest fit improvement does not imply a trivial alpha effect: small omitted dynamic exposures can materially affect intercepts over long samples.

For the equally weighted portfolio of all funds, unconditional CAPM alpha is -0.0331% monthly, t=-0.73; conditional alpha is 0.0186%, t=0.421. The shift is 0.0517 percentage points, or 5.17 basis points monthly. Annualizing that difference linearly gives about 62 basis points, a descriptive scale conversion rather than a new compounding estimate. Average individual alphas are -0.0307% versus 0.0220% monthly; that average is not numerically identical to the overall portfolio result reported in the table.

Category-portfolio results are:

| Category | Static alpha, % monthly | Conditional alpha, % monthly | Static → conditional alpha t-statistic |
|---|---:|---:|---:|
| Income | 0.0275 | 0.0601 | 0.43 → 0.913 |
| Growth-income | -0.0572 | -0.0261 | -1.66 → -0.766 |
| Growth | -0.0766 | -0.0388 | -1.35 → -0.715 |
| Maximum gain | -0.0804 | 0.0842 | -0.65 → 0.683 |
| Special | 0.1980 | 0.2670 | 1.93 → 2.530 |

About two-thirds of unconditional CAPM alpha estimates are negative, versus 34 of 67 conditional estimates. The source describes 13 unconditional alphas beyond two standard errors, eight negative, compared with 12 conditional, six negative. In the four-factor model, negative point estimates fall from 46 to 38; the all-fund portfolio alpha t-statistic moves from -1.71 to 0.14. Conditioning changes the qualitative distribution more than changing from one to four static factors in this sample.

This is not universal acceptance of zero alpha. Joint five-category GMM tests give p=0.07 and 0.02 for unconditional CAPM and four-factor alphas, versus 0.01 and 0.04 for conditional models. Conditional rejection is associated with the positive special-group alpha. Excluding that category, the reported joint tests do not reject zero alphas. “Centered near zero for typical domestic categories” is more accurate than “all funds have zero alpha.”

## Timing results and interpretation

The passive buy-and-hold portfolio has unconditional Treynor–Mazuy timing coefficient -0.004, t=-3.76, and alpha 0.082% monthly, t=2.01. Conditional timing falls to -0.001, t=-0.93, and alpha to 0.057%, t=1.39. The unconditional Merton–Henriksson coefficient is -0.065, t=-1.84, versus -0.010, t=-0.33, conditionally. None of the passive controls has significant alpha or timing in the conditional specifications. The static quadratic model's strongly negative timing for a passive portfolio is an especially clear specification warning.

Among actual funds, 44 of 67 unconditional quadratic timing coefficients are negative, compared with 27 conditionally. For the all-fund portfolio, the timing estimate changes from -0.0028, t=-2.47, to 0.0004, t=0.31. The individual regressions' average coefficient differs slightly from the portfolio estimate because of the table's averaging conventions. The source reports that only two of 13 conditionally significant individual timing coefficients are negative. This removes average negative timing evidence, but the positive tail must still be judged with multiplicity and model assumptions in mind.

For Merton–Henriksson timing, negative individual point estimates fall from 46 to 25. The all-fund coefficient changes from -0.0746, t=-2.38, to 0.0013, t=0.039. Joint tests across categories still reject some zero timing restrictions; conditional neutrality of the average is not equality of every individual coefficient to zero. The special category retains positive alpha and negative timing, consistent either with option-like exposure or an inadequate domestic benchmark for internationally invested funds. The authors lean toward benchmark inadequacy as an important concern and do not claim to have identified covered-call implementation from returns alone.

The economic interpretation is negative co-movement between public-information-related beta and expected market return. One preliminary explanation is flow-induced cash drag. A separate analysis supplied by Warther for March 1976–December 1990 finds beta changes negatively related to changes in new money, with slope t-statistics from -2.8 to -3.9 across groups. About 62 cents of each new dollar is invested immediately and 38 cents held in cash. Larger inflows accompany larger cash weights. These are preliminary aggregate associations, not a causal mediation test using complete fund-level flows and holdings.

## Robustness, reproducibility gaps, and implications

Splitting the sample into two 138-month halves broadly preserves the rightward alpha shift from conditioning. A historical-coefficient experiment estimates models through 1985 and calculates subsequent alphas over the last 60 months, 1986–1990, using those prior beta functions. Re-estimating solely on those 60 months is a separate comparison. Both show a rightward distributional shift. The full-sample instrument choices and survivor selection remain; this exercise does not remove every source of hindsight.

Cross-sectional alpha correlations between sample halves are 0.26 statically and 0.29 conditionally. Removing seven top and seven bottom first-half performers changes those to 0.32 and 0.14. The result suggests conditional persistence is more concentrated in extremes, rather than proving a universally more persistent skill measure. Category membership explains 25–49% of average factor-exposure variation, while beta-response coefficients exhibit greater within-category variation. Dynamic exposure functions therefore reveal strategy differences missed by an average-style label.

The source does not provide original matched fund identifiers, exact data-vintage files, a complete executable GMM routine, or a real-time estimation archive. Replication must recreate return matching, index splices, instrument lags, centering, return units, and covariance estimation before comparing printed coefficients. It should report survivor bias and any different benchmark universe rather than attributing every discrepancy to sampling noise.

The lasting methodological lesson is to benchmark a dynamic fund against dynamic opportunities available to investors. Static regressions can punish publicly predictable risk adjustment or mechanical cash accumulation. Conditional evaluation improves that comparison under its specified information set and beta function, but it does not eliminate benchmark inefficiency, option-induced nonlinearities, intramonth trading effects, costs, or omitted international exposures. Those boundaries are part of the result and essential to interpreting any apparent improvement in manager alpha.
