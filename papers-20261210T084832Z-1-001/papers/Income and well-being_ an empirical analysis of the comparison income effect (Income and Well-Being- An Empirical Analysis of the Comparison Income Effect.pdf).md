# Income and well-being: an empirical analysis of the comparison income effect

Ada Ferrer-i-Carbonell. *Journal of Public Economics* 89 (2005), 997–1019. Accepted June 8, 2004; available online September 11, 2004. DOI: 10.1016/j.jpubeco.2004.06.003. [Source PDF](<../../Finance/Income and Well-Being- An Empirical Analysis of the Comparison Income Effect.pdf>). All 23 pages, five tables, footnotes and the reference-group appendix were inspected. PDF page references correspond to journal pages starting at 997.

## Why this matters

An income increase can improve a person's material circumstances without improving the person's relative position. If satisfaction depends on peers' income as well as own income, extrapolating individual income effects into an aggregate growth/welfare effect can be misleading. The paper estimates those two associations separately and asks whether being below a reference group hurts more than being above it helps.

The main empirical finding is a positive own-family-income coefficient and a negative reference-income coefficient of similar magnitude. The evidence for comparison effects and upward asymmetry is clearer in West Germany than East Germany. These are associations from a German household panel, not experimentally identified effects of changing peers' income, estimates of an optimal tax rate, or a model of investment returns.

The article provides unusually detailed coefficient tables and an explicit ordered-response panel model, but it also contains unresolved reporting and inferential issues. A reader can reconstruct the intended model from this note; reproducing the numerical results requires the original data coding and resolving the discrepancies identified below.

## Contribution and hypotheses

The paper extends earlier relative-income work by considering four specifications rather than only entering a reference-group average. It combines a continuous income measure with an eleven-point subjective-well-being response and uses repeated individual observations to account for persistent heterogeneity. It also separates East and West Germany and tests a reference definition that additionally conditions on gender.

Its hypotheses are distinct from one another in economic interpretation: own income matters; reference-group income matters; satisfaction depends on distance from the reference; and upward and downward comparisons differ. However, some corresponding linear-index specifications are merely reparameterizations if variables and estimation procedures are identical. Their reported estimates should therefore not automatically be treated as four independent confirmations.

The comparison-income mechanism is also distinct from adaptation to one's own past income. The paper motivates both concepts but does not estimate a full dynamic hedonic-adaptation model with lagged income, endogenous expectations and a moving reference group chosen by the individual.

## Data, sample and outcome

The analysis uses the German Socio-Economic Panel, or GSOEP, during 1992–1997. The survey began in West Germany in 1984 and incorporated East Germany in 1990. The main estimation sample contains 15,881 individuals and 71,911 person-year observations. West Germany contributes 11,527 individuals and 51,472 observations; East Germany contributes 4,354 individuals and 20,439 observations. The panel is unbalanced.

The descriptive text gives approximately 28% Easterners, 60% workers and 48% males. Mean reported life satisfaction over the six years is 6.883. More than 90% answer the satisfaction question, but that is not a complete model-specific missing-data flowchart. The article does not provide an exclusion ledger connecting every original survey record with the final estimation rows.

Respondents rate current satisfaction with life as a whole on a scale from zero, totally unhappy, to ten, totally happy. The maintained interpretation is ordinal interpersonal comparability: higher reported categories indicate greater well-being, without assuming equal satisfaction distances between adjacent categories. The validity of the measure also requires willingness/ability to answer and a meaningful link between the response and the welfare concept of interest.

Income is net family income after tax, rather than individual labor earnings or household income equivalized by a supplied needs scale. Household composition enters as separate regressors. Members of the same household can thus share the same income but have different reference groups. Illustrative monthly amounts are expressed in Deutsche Mark. The paper does not fully specify the underlying variable code, reporting-period reconciliation, imputation rules or survey-weight use.

The author includes year effects rather than separately deflating nominal income, arguing these capture common annual price changes. With log income, a common proportional annual price deflator contributes a year-specific shift, making that reasoning natural for the additive index. Region- or household-specific inflation differences would not automatically be removed by a common year dummy.

## Reference groups and a coding ambiguity

The baseline reference group combines five education groups, five age groups and two regions, producing fifty groups. Age groups are younger than 25, 25–34, 35–44, 45–65 and at least 66; regions are East and West Germany. Reference income is the arithmetic average family income of individuals in the relevant group, followed by taking its logarithm. This differs from averaging log incomes.

The education definition as printed on PDF page 9 is “less than 10, 10, 11, 12, and 12 or more” years. The last two overlap. They cannot form five disjoint categories without an additional coding choice. A likely boundary correction must not be silently substituted for the published definition: original coding or clarification is needed to determine where people with exactly twelve years belong.

The paper treats the reference group as exogenous. It does not ask respondents whom they actually compare with. Nor does it fully specify whether each year's mean is recomputed from the estimation sample, whether survey weights enter, how tiny groups are handled, or whether the individual's own household income is left out of its reference average. Those decisions affect both generated-regressor dependence and the numerical estimates.

Conditioning on individual attributes rather than job characteristics allows nonworkers to remain in the sample. The approach nevertheless assumes that age, schooling and broad region approximate social comparison. It cannot distinguish that interpretation from every other contextual effect correlated with those group averages.

## Ordered-probit panel model

Let $S_{nt}$ be the observed category and $S^*_{nt}$ an underlying latent satisfaction index. A convenient explicit reconstruction of Equations 3–6 is

$
S^*_{nt}=\alpha+\lambda_t+I_{nt}+X_{nt}^{\top}\delta+\overline Z_n^{\top}\kappa+u_n+\epsilon_{nt}.
$

Here $I$ contains the chosen income specification, $\lambda_t$ are year effects, $X$ the other controls, and $\overline Z_n$ selected individual time averages. The remaining random intercept $u_n$ is normal with variance $\sigma_u^2$, and the idiosyncratic normal error has variance normalized to one. The intended random-effects likelihood additionally uses the usual conditional independence across dates given that intercept and covariates.

Observed responses are separated by ordered cutpoints. Conditional on $u_n$, the category probability is the difference between standard-normal CDFs at adjacent cutpoints minus the deterministic index and random intercept. The individual likelihood integrates the product of these probabilities over the normal random-intercept density. This integration is why treating the 71,911 observations as independent ordered-probit observations would not reproduce the model.

The time averages implement a Mundlak correlated-random-effects correction: persistent unobserved characteristics may correlate with selected observed covariates through their individual means. Tables include means of log family income, log years of education, log children-plus-one and log adults. Age and gender are not given corresponding means. The author treats the mean coefficients as statistical corrections, rather than separately interpreting them as welfare effects.

The correction relaxes independence only in the specified way; it does not prove income is exogenous. A permanent income counterfactual can also change the individual's time mean, unlike a transient change holding that mean fixed. Thus an isolated contemporaneous income coefficient is not automatically the total effect of every possible income intervention.

Controls include log age and its square, log education, log children at home plus one, log adults at home, male, living with a partner, worker status, and an Easterner indicator in pooled models. Year 1997 is omitted when 1992–1996 dummies are entered. The source uses LIMDEP 7.0 with default starting values and convergence settings, reporting no special optimization modifications. Quadrature accuracy and modern software-equivalence details are not supplied.

## The four income specifications

Write $a_{nt}=\ln y_{nt}$ and $b_{nt}=\ln y^r_{nt}$. The first model enters $I=\beta a$. The second enters $I=\beta a+\gamma b$, expecting $\beta>0$ and $\gamma<0$. The third enters $I=\theta a+\rho(a-b)$, interpreting the second term as relative income.

For the asymmetric fourth model define

$
R_{nt}=\max(a_{nt}-b_{nt},0),\qquad P_{nt}=\max(b_{nt}-a_{nt},0),
$

and enter $I=\theta a+\rho_RR+\rho_PP$. Both gap variables are nonnegative. An upward-comparison account expects $\rho_P<0$ and a small or zero $\rho_R$. Symmetric linear relative-income sensitivity instead requires $\rho_R=-\rho_P$, not equality of their signed coefficients.

The distinction between $\theta$ and the complete own-income derivative matters. Below the reference, the own-log-income slope is $\theta-\rho_P$ holding reference income fixed; above it, the slope is $\theta+\rho_R$. Calling a small $\theta$ proof that own income has no association would ignore that own income also enters the gaps.

## Baseline own-income results

Table 1 gives own-log-income coefficients of 0.248 for the pooled sample, 0.163 for Westerners and 0.334 for Easterners. Reported t-ratios are 16.672, 9.415 and 10.726. The author reports a t-statistic of 4.8 for the East/West difference and interprets greater income sensitivity among the lower-income East sample.

All coefficients are on a normalized latent index, not in points on the observed zero-to-ten response scale. A 10% income increase changes the latent index by approximately coefficient times $\ln(1.1)$, with other regressors held fixed. Converting that change into category probabilities or expected reported satisfaction requires the cutpoints and random-effect distribution.

The table reports random-intercept standard deviations near one: 1.019 pooled, 1.045 West and 0.948 East. Pseudo-$R^2$ values are around 0.07–0.08. These are likelihood-based fit summaries; they should not be translated literally into a percentage of latent welfare variance explained.

The paper compares living-with-a-partner and income coefficients using hypothetical representative people. Such compensating-income calculations are model-based index comparisons, not causal prices of relationships. The discussions of latent values around 3.6–3.8 and category seven locate an index among cutpoints; an expected latent index does not deterministically imply an observed category or equal the expected observed score.

## Reference-income coefficients and common growth

Table 2's main estimates are:

| Sample | Own log income | t-ratio | Log reference income | t-ratio |
|---|---:|---:|---:|---:|
| All Germany | 0.248 | 16.801 | −0.226 | −3.469 |
| West | 0.167 | 9.698 | −0.206 | −2.682 |
| East | 0.333 | 10.727 | −0.244 | −1.845 |

The negative reference term is statistically clearer in the pooled and West samples. The East t-ratio is below the conventional two-sided 5% threshold, although consistent with significance at roughly 10%. “Reference income is significant everywhere” therefore needs a stated significance convention.

For an equal proportional increase in own and reference income, holding controls and individual time means fixed, the latent-index response is $(\beta+\gamma)\Delta\ln y$. The point estimates of that sum are 0.022 pooled, −0.039 West and 0.089 East. They illustrate substantial offset, but proving a zero sum requires a joint covariance-based test. The paper's qualitative conclusion about aggregate growth is more secure as a conditional model interpretation than as an experimentally established welfare theorem.

A permanent economy-wide growth shock could also change time means, labor-market conditions, reference composition and expectations. Those channels are outside the simple coefficient-sum calculation. The estimates do not imply that every public policy which raises incomes proportionately has zero welfare effect.

## Relative distance and an unresolved equivalence problem

Table 3 reports distance coefficients of 0.138 pooled, 0.131 West and 0.158 East, with t-ratios 2.130, 1.682 and 1.229. The additional own-log-income terms are 0.109, 0.033 and 0.176 and are not conventionally significant. Evidence for the distance term is strongest in the pooled sample, rather than uniformly strong across regions.

A substantive replication issue arises because, as described and labeled, the second and third specifications span exactly the same income regressors:

$
\beta a+\gamma b=(\beta+\gamma)a-\gamma(a-b).
$

With identical rows, other covariates, likelihood and normalization, Table 2's estimates should translate into $\theta=\beta+\gamma$ and $\rho=-\gamma$ and produce the same maximized likelihood. Pooled values would be 0.022 and 0.226, not Table 3's 0.109 and 0.138. Moreover Table 2 reports pooled log likelihood −124,252 versus −124,199 in Table 3, despite the same observation count.

The discrepancy is larger than ordinary display rounding. The supplied text does not document a differing variable construction or constraint that explains it. It could reflect implementation, convergence or reporting differences, but choosing among those explanations would be speculation. A reproducibility exercise should first force a common design matrix and verify reparameterization invariance, then reconcile the published tables with original code. They should not be presented as independent identification of absolute and relative effects until that is resolved.

## Asymmetry results and a necessary inference correction

Table 4 reports the following gap coefficients:

| Sample | Richer gap | t-ratio | Poorer gap | t-ratio | Separate own-log-income term |
|---|---:|---:|---:|---:|---:|
| All Germany | 0.079 | 1.173 | −0.189 | −2.826 | 0.100 |
| West | 0.037 | 0.456 | −0.208 | −2.602 | 0.019 |
| East | 0.153 | 1.156 | −0.161 | −1.216 | 0.175 |

The point estimates support a stronger penalty below the reference in the pooled and West samples. The East gaps are similar in absolute size and individually imprecise. Failure to reject an East asymmetry is not proof of exact symmetry or absence of comparisons.

The article reports comparison statistics of 2.15 for West and 2.82 pooled, using a coefficient-difference formula with the sum of squared standard errors in the denominator. A formal symmetry test for these signed gap variables should test $\rho_R+\rho_P=0$ and use

$
\operatorname{Var}(\widehat\rho_R+\widehat\rho_P)=\operatorname{Var}(\widehat\rho_R)+\operatorname{Var}(\widehat\rho_P)+2\operatorname{Cov}(\widehat\rho_R,\widehat\rho_P).
$

Both coefficients come from the same regression and are generally correlated. The source does not provide that covariance matrix. Comparing signed coefficients for equality also differs from comparing magnitudes. Accordingly, this note reports the author's asymmetry conclusion and the suggestive point estimates, but does not claim the published summary calculation establishes a correctly reconstructed Wald test.

The proposed explanation for weaker East findings is that richer peers might convey information about future opportunities as well as an unfavorable comparison. These channels could offset one another during economic transition. The paper does not separately estimate those components or use an instrument isolating an information effect.

## Gender-based groups and other limitations

Appendix A doubles the reference groups from fifty to one hundred by adding gender. In the pooled second specification, the reference coefficient changes from −0.226, t=−3.469, to −0.181, t=−2.843; own income remains about 0.249. The negative association survives this definition change. The observation count changes from 71,911 to 71,953, however, so the comparison is not perfectly constant-sample.

The author reports no significant difference between the reference coefficients, again using a formula that does not supply the dependence between overlapping-sample estimates. A joint or bootstrap comparison would be needed for a rigorous reconstruction. The appendix tests one additional reference definition, not the correctness of all possible social comparison groups.

Generated reference means can be correlated with omitted group/year conditions. Individual random effects address persistent traits, while common year effects address shared shocks, but neither automatically removes all education-by-age-by-region contextual variation. Household sharing of income and group-level reference variables also introduce dependence beyond a simple individual random intercept. The paper does not document clustered or generated-regressor-adjusted inference for all those layers.

The main tables list nine estimated cutpoints plus a constant for an eleven-category response. A full implementation needs a location normalization, normally fixing an additional boundary; the exact package normalization should be checked before numerically reproducing latent indexes. The article also does not publish survey weights, quadrature settings, complete missing-value rules or data-release identifiers. These are unresolved inputs, not permission to invent defaults and claim exact reproduction.

## Reimplementation priorities and takeaways

Start with a person-year panel preserving family-income definitions and shared households, construct disjoint reference cells after resolving the schooling boundary, and document whether means include the focal person and survey weights. Build the four design matrices explicitly, including the Mundlak means and 1997 base year. Verify that the two linear income parameterizations yield identical likelihoods under common settings before comparing results. Save the full covariance matrix for coefficient sums, asymmetry and common-growth tests.

Compute predicted response probabilities and their integrated expected score rather than mapping a latent mean mechanically into one response category. Separate a temporary change holding individual means fixed from a permanent counterfactual that changes them. Finally, assess reference-group and household dependence in inference and report limitations of observational identification.

The substantive evidence is that family income and peers' income have oppositely signed associations with reported satisfaction, with upward-comparison patterns most apparent in the West. The paper offers a precise enough framework to formulate a reimplementation, but its coding, reparameterization and inference gaps must be resolved before treating the reported numerical results as a fully replicated causal model or drawing quantitative tax-policy conclusions.
