# Which Alpha?

Francisco Barillas and Jay Shanken, *Review of Financial Studies* 30(4), 2017, 1316–1338; advance publication December 30, 2016. DOI: 10.1093/rfs/hhw101. Source: [DataMining_Barillas_2017.pdf](../../Finance/DataMining_Barillas_2017.pdf). All 23 pages were read, including the proofs, likelihood example, empirical tables, nontraded-factor extension, and references. This paper clarifies model-comparison criteria; it does not provide the separate Bayesian model-probability procedure cited in its conclusion.

## Why this matters

A factor model can have smaller alphas on a selected group of test portfolios and still be inferior under an economically motivated comparison that includes the returns on the factors themselves. Looking only at test portfolios can conceal the most important failure: an inability to price an excluded traded factor. Barillas and Shanken show precisely when the test-portfolio evidence cancels from a relative comparison and when it does not.

The main result is not that test assets are useless. They remain necessary for checking whether the best available model is actually adequate. The distinction is between an absolute specification question—does a model price the available return universe?—and a relative question—which of two traded-factor models is closer under a specified common metric? Once all candidate factor returns are included in the comparison universe, the latter can depend only on the factor returns.

This changes how model contests should be designed. A battery of size, value, profitability, investment, or industry portfolios can describe model strengths and weaknesses without identifying the winner under a Sharpe-improvement or likelihood criterion. The paper supplies the algebra for that distinction and an empirical example in which familiar test-asset rankings conflict with those criteria.

## Population setting and the core identity

All traded factor and test-asset returns are excess returns relative to the same risk-free asset. Let $f$ contain $K$ factor returns and $R$ contain $N$ additional asset returns. The population linear projection is

$
R=\alpha+Bf+\epsilon,\qquad E\epsilon=0,\qquad \operatorname{Cov}(\epsilon,f)=0,
$

with residual covariance $\Sigma_\epsilon$ assumed invertible. A pricing model imposes $\alpha=0$. Write $Sh^2(X)=\mu_X'V_X^{-1}\mu_X$ for the maximum squared Sharpe ratio attainable from unrestricted portfolios of excess returns $X$, under nonsingular moments. The chosen positive-Sharpe orientation is understood.

The standard identity used throughout is

$
\alpha'\Sigma_\epsilon^{-1}\alpha=Sh^2(f,R)-Sh^2(f).
$

A derivation makes its content clear. Residualize returns by forming $g=R-Bf$. Then $E g=\alpha$, $\operatorname{Var}(g)=\Sigma_\epsilon$, and $\operatorname{Cov}(g,f)=0$. The span of $(f,g)$ equals that of $(f,R)$, while its covariance is block diagonal. Its maximum squared Sharpe is therefore the sum of the factor squared Sharpe and $\alpha'\Sigma_\epsilon^{-1}\alpha$. This proof needs neither normally distributed returns nor a particular asset-pricing theory; it is a second-moment portfolio identity.

The quadratic form uses residual covariance, not the unconditional covariance of the test assets and not an unweighted average of squared alphas. It measures the improvement available by investing in residualized assets in addition to the factors. Consequently different test portfolios' alphas are assessed jointly, including their covariance structure.

The authors connect this quantity to a modified Hansen–Jagannathan distance with restrictions appropriate to excess returns and correctly priced traded factors. It is not a claim that every version of SDF distance or every cross-sectional regression statistic is numerically identical. Maintain the risk-free and factor-pricing restrictions when invoking that connection.

## Why the test assets cancel in a relative comparison

Compare models $M_1$ and $M_2$ with factor sets $f_1$ and $f_2$, which may overlap. Let $F$ be their union with duplicate columns removed. Use the same available return universe $(F,R)$ for each model. The respective economic mispricing measures are

$
D_i=Sh^2(F,R)-Sh^2(f_i),\qquad i=1,2.
$

The term $Sh^2(F,R)$ is common. Therefore $D_1<D_2$ exactly when $Sh^2(f_1)>Sh^2(f_2)$. Equivalently, first add the other model's excluded factors, then add the common test assets; the latter increment is identical for both models and disappears from the difference.

This is the paper's central irrelevance result. It remains true even if both models misprice the test assets badly. The ranking and difference in these unscaled economic distances do not change with the test-asset set, provided the common comparison is framed as above and moments exist. The absolute distances can change greatly.

A model with larger factor squared Sharpe can still be a poor model because the full universe offers a much larger improvement. A common excluded test asset can expose a major failure shared by both candidates without changing which is less deficient. The winner is “better” only for the specified criterion; this does not establish its economic mechanism, causal interpretation, trading capacity, or forecasting stability.

The unrestricted population portfolio criterion also differs from a feasible allocation with turnover, leverage, short-sale, financing, or liquidity constraints. Factor returns can be theoretical gross portfolio returns that are expensive to implement. The quadratic alpha identity does not turn their population Sharpe into a cost-adjusted investor opportunity automatically.

## Nested models: direct and indirect restrictions

Let a smaller model contain $f_1$ and a larger one contain $(f_1,f_2)$. Regress the excluded factors on the smaller model:

$
f_2=a+Df_1+u.
$

Regress test returns on the larger model as $R=\alpha+B_1f_1+B_2f_2+\epsilon$. Substitute the excluded-factor regression to obtain the smaller-model projection. Orthogonality yields the exact identity

$
\alpha_{R,1}=\alpha+B_2a.
$

The smaller model prices both the test returns and excluded factors if and only if $\alpha_{R,1}=0$ and $a=0$. By the identity, this is equivalent to $\alpha=0$ and $a=0$: the larger model prices the test returns and the smaller model prices its excluded factors. These are the direct and indirect characterizations of the same zero-alpha restrictions.

If $a=0$, adding the extra factors does not change expected test-return predictions or test alphas. The models have the same factor-span maximum Sharpe, and parsimony can favor the smaller one. If $a\ne0$, the larger factor span improves maximum squared Sharpe by a nonnegative quadratic form, strictly positive under the nonsingular residual-covariance assumptions. This is a population statement, not a rule to accept every extra estimated factor without accounting for sampling error.

Crucially, a superior larger model need not reduce the absolute alpha of each test asset. The sign of $B_2a$ determines how the larger-model alpha moves. A factor with a positive excluded-factor alpha and a positive loading can make a test asset's already negative alpha more negative when included. The test asset then looks worse even though the factor adds an investment opportunity missing from the smaller model.

## An example of misleading test-asset alpha improvement

The paper compares the market-only model with a model adding SMB. For a loser decile portfolio over 1963–2013, the annualized market-only alpha is −11.06%, while the market-plus-SMB alpha is −11.79%. SMB has a positive market alpha and the loser portfolio a positive SMB loading. The alpha identity explains the direction: accounting for SMB's expected-return contribution makes the remaining loser mispricing more negative.

One cannot infer that the market-only model is superior merely because −11.06% is closer to zero. That conclusion ignores its omitted SMB pricing error. A model contest that includes the traded factor return must account for both pieces. Conversely, the larger model's better relative criterion does not solve the loser portfolio anomaly; its larger residual alpha makes that absolute weakness clear.

The argument also applies to comparisons often described as nested when factor construction differs slightly across versions. The source notes that FF3 and FF5 are not strictly nested because their SMB definitions differ. A replication should use actual return series, not infer nesting solely from shared factor labels.

## Non-nested models and excluded-factor regressions

For non-nested models, nest each in the union factor model $F$. Each candidate imposes zero intercepts for the factors it excludes, plus the same zero-intercept restriction on test assets regressed on the full union. The latter restriction is common. The relevant distinct evidence is how well each candidate prices the other's excluded factors.

When each candidate excludes several returns, examine their alpha vector with its residual covariance rather than compare isolated t statistics or count significant coefficients. A nonrejection can reflect low precision; it is not proof of zero population alpha. Likewise, a single large t statistic and several modest ones cannot be aggregated by informal vote counting into the paper's economic distance.

In finite samples, maximizing factor-span Sharpe introduces estimation error, especially as factor count grows. The theory identifies a population comparison and the information relevant to it. The paper explicitly does not develop a complete inference procedure for all non-nested comparisons; it points to separate work for Bayesian inference. This boundary matters when turning an algebraic ranking into a formal claim of model superiority.

## Likelihood factorization and cancellation

For model $i$, let $f_i^*$ denote factors in $F$ omitted from $f_i$. Factor the joint density of all observed returns into the marginal density of $f_i$, the conditional density of $f_i^*$ given $f_i$, and the conditional density of $R$ given $F$. Under the model restrictions, the latter two regressions have zero intercepts:

$
L(M_i)=L_i(f_i)\,L_i^*(f_i^*\mid f_i;\alpha_i^*=0)\,L_R(R\mid F;\alpha_R=0).
$

The last term is identical across candidates. It cancels from the likelihood ratio regardless of whether the common zero-alpha restriction fits the test assets. This is a comparison of the same joint return dataset, not a comparison of likelihoods fitted to different left-hand-side datasets with different sample definitions.

The formal statement maintains an elliptical joint distribution with finite second moments and an appropriate regression factorization; the paper illustrates iid normal observations. Conditional heteroskedasticity in a multivariate-t system can be accommodated in the factorization. Serial dependence can also be introduced if the factor likelihood terms do not acquire dependence on test-asset data. These are conditions, not permission to use arbitrary misspecified likelihoods and assume cancellation still holds.

The proposition initially holds unrestricted nuisance parameters fixed. In the normal illustration, maximized likelihood factorizes as the product of the independently maximized components, preserving cancellation. Arbitrary restrictions linking parameters across components, model-dependent estimation windows, missing-data treatment, or priors coupling test and factor parameters can require additional analysis. A likelihood result is not automatically a statement that every possible marginal likelihood or regularized procedure is test-asset invariant.

## Reproducing the normal likelihood calculation

For a multivariate regression with $T$ rows, $d$ dependent returns, residual matrix $U$, and residual covariance $\Sigma_U$, the normal log likelihood is

$
\ell=-\frac{Td}{2}\log(2\pi)-\frac T2\log|\Sigma_U|-\frac12\operatorname{tr}(U'U\Sigma_U^{-1}).
$

For an unrestricted regression include an intercept; for a pricing-restricted regression omit it. At the MLE use OLS coefficients and residual covariance $U'U/T$, not an unbiased degrees-of-freedom covariance unless the likelihood is adjusted consistently. Evaluate log determinants stably and use identical return units across all components.

The empirical illustration compares FF3, containing Mkt, SMB, and HML, with 4FM, containing Mkt, SMB, a timely value factor HMLm, and UMD. Their union has five factors. HMLm updates the market-price denominator in book-to-market monthly, unlike the annually lagged price in standard HML. The comparison thus changes both momentum inclusion and value construction.

For FF3 the excluded-factor block is HMLm and UMD. For 4FM it is HML. The common test block contains 25 size–momentum portfolios regressed on the union. Reported maximized log-likelihood components are approximately 3622.9, 2838.9, and 37001.0 for FF3, and 4724.4, 1767.0, and the same 37001.0 for 4FM. Total values are about 43462.8 and 43492.4.

The factor-side parameter counts are eighteen and nineteen. For FF3 they comprise three factor means, six factor covariance entries, six excluded-factor betas, and three residual covariance entries. For 4FM they comprise four means, ten factor covariance entries, four excluded-factor betas, and one residual variance. Common test-block parameters cancel from the difference.

AIC is $-2\ell_{max}+2m$, with lower values preferred. The source reports AIC values −86889.4 and −86946.7, a difference 57.3 favoring 4FM. Small discrepancies from calculating with the rounded component likelihoods reflect rounding and should not be repaired by inventing extra parameters. The reported relative AIC-adjusted likelihood is $\exp(57.3/2)$; this is not itself a posterior probability of the model or a formal non-nested hypothesis-test p value.

The direct representation, jointly regressing excluded factors and test assets on each candidate with zero intercepts, produces the same total maximum likelihood. This equality follows from equivalent restrictions and a one-to-one reparameterization. It is a valuable implementation check: cancellation is merely less visible in the direct calculation.

## Sample and numerical evidence

The factor/table sample is July 1963–December 2013, 606 monthly observations if complete. Market return is value-weighted excess return over the one-month Treasury bill. Standard test portfolios come from Kenneth French's data library. The paper does not provide a frozen dataset, source-code release, every factor-construction filter, or revision vintage; reproducing the exact historical sample requires those choices to be documented.

Table 1 reports annual percentage alphas, with standard errors in parentheses rather than t statistics. Against FF3, HMLm alpha is −0.56% with standard error 1.09%, and UMD alpha is 10.85% with standard error 2.07%. Against 4FM, standard HML alpha is −2.12% with standard error 0.68%. Thus much of the strong comparison favoring 4FM is driven by FF3's inability to price momentum, not merely by a relabeling of value exposure.

Reported annualized maximum factor Sharpe ratios are 0.76 for FF3 and 1.36 for 4FM. These support the same ranking in the illustrative sample. They are estimated gross portfolio opportunities; no transaction-cost, financing, turnover, or capacity analysis establishes their investable net counterpart.

For the five-factor union, average absolute factor alpha is about 2.28% under FF3 versus 0.42% under 4FM. The article also reports root-mean-square factor alphas, but its 0.44% figure for 4FM is inconsistent with its own stated single nonzero alpha of 2.12% across five factors: $\sqrt{2.12^2/5}\approx0.95\%$. The FF3 calculation, $\sqrt{(0.56^2+10.85^2)/5}\approx4.86\%$, agrees with the source. This arithmetic correction does not reverse the qualitative comparison.

Table 2 demonstrates the conflict with test-only metrics. For seventeen industry portfolios, average absolute annual alpha is 2.22% under FF3 and 2.40% under 4FM; GRS statistics are 3.41 and 4.96. For 25 book-to-market–investment portfolios, average absolute alpha is 1.31% versus 1.82%, and GRS is 1.96 versus 2.37. Those particular metrics favor FF3.

For 25 size–momentum portfolios, 4FM does much better on the same descriptive dimensions: average absolute alpha 1.30% versus FF3's 3.90%, with GRS 3.78 versus 4.72. The differing results are informative about where each model fails, but they do not overturn the union-factor comparison under the paper's criteria. The reported GRS p values reject both models for all tabulated groups at conventional levels; printed .0000 values are rounded small probabilities, not literal zero.

The empirical example is chosen to illustrate logic, not as the outcome of a comprehensive search for the best factor model. It has no prospective holdout, predictive strategy, or estimated trading rule. Its value is demonstrating that the theoretical disagreement between criteria occurs with familiar factor and portfolio data.

## Nontraded factors: where test assets re-enter

A nontraded factor such as consumption or GDP growth has no directly observed investable factor return. The paper replaces it with a mimicking portfolio formed by regressing the factor on available base returns and a constant, then normalizing the slope weights to sum to one. The normalization requires a nonzero sum. Near-zero slopes or nearly singular base-asset covariance can make this construction unstable.

The attainable mimicking return depends on the base assets. Adding test assets can improve that projection and change the mimicking portfolio's squared Sharpe, potentially reversing a model ranking. Thus the blanket traded-factor irrelevance statement does not extend to nontraded factors without qualification.

If the mimicking portfolio is imposed to lie in a fixed subset of base assets, then additional test assets outside that construction can again cancel from a relative comparison using the same criterion. The distinction is whether the factor return representation changes with the test universe. Estimated mimicking portfolios also introduce sampling error; a population projection argument does not resolve its empirical uncertainty automatically.

## Connection to cross-sectional regressions

Let $R_B$ contain common base excess returns, including the traded factors from both candidates, and let $V_B$ be their covariance. For model betas $B$, constrain the excess zero-beta rate to zero and define GLS prices of risk

$
\gamma_{GLS}=(B'V_B^{-1}B)^{-1}B'V_B^{-1}E[R_B],\qquad e=E[R_B]-B\gamma_{GLS}.
$

With traded factors or their specified mimicking returns $f_p$, the source uses

$
e'V_B^{-1}e=Sh^2(R_B)-Sh^2(f_p).
$

Thus the same ranking follows when the common return universe is used, the zero-beta rate is fixed at the risk-free rate, and nontraded factors are replaced consistently. A free cross-sectional intercept changes the problem: it permits different zero-beta rates and can prevent the test-asset component from cancelling. Ordinary OLS cross-sectional $R^2$ is also a different metric.

The constrained GLS $R^2$ divides the distance by the common total quadratic mean-return term. Its ranking is preserved under a common base universe, but the size of an $R^2$ difference changes with that denominator. Do not extend the exact invariance of the unscaled distance difference to every normalized statistic.

## Practical interpretation

A rigorous model contest should state its universe, risk-free convention, factor definitions, and comparison criterion before examining results. For traded factors, calculate excluded-factor regressions and their joint residual covariance, and distinguish model-ranking evidence from absolute pricing tests. For nontraded factors, specify the base assets and mimicking-portfolio construction explicitly.

The paper does not excuse factor mining. Searching for candidate factors on the same historical sample can inflate estimated Sharpe and likelihood; cancellation of test-asset data does not remove selection bias from factor discovery. Nor does parsimony automatically select the smallest model when exclusion alphas are only imprecisely estimated. A full inference procedure, robustness to sampling error, and economic implementation costs remain separate tasks.

The durable conclusion is precise: when comparing traded-factor models on a common universe with the stated Sharpe-improvement or likelihood structure, excluded-factor pricing carries the relative information. Test portfolios remain important for judging whether either model is good, diagnosing where it fails, and constructing nontraded-factor mimicking returns. Maintaining those boundaries prevents a compelling algebraic result from becoming an overly broad claim that all asset-pricing validation can be reduced to one historical factor Sharpe.
