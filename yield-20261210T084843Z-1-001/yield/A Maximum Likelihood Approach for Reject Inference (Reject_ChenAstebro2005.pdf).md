# A Maximum Likelihood Approach for Reject Inference

Gongyue Chen and Thomas Åstebro, September 2005 working paper. [Source PDF](<../../Finance/Reject_ChenAstebro2005.pdf>). The complete twenty-eight-page source was read, including the missing-data argument, equations, all three result tables, score-band extrapolations, and three appendices. Equations (1)–(4) and the landscape result tables were checked visually.

## Why this matters

A lender observes repayment outcomes for granted credit but not the counterfactual outcomes of rejected applicants. Chen and Åstebro propose retaining rejected cases with fractional outcome labels inferred from historical and currently accepted score bands. Those fractional labels enter a logistic fitting objective directly rather than being converted into one hard good/bad assignment.

The practical idea is simple and implementable once the reject bad probabilities are supplied. The difficult part is whether those probabilities can be inferred reliably and what statistical claim the objective supports. The paper’s broad assertion that score-based screening generally creates missing-not-at-random outcomes is incorrect when acceptance is a deterministic function of fully observed information. Its proposed method also does not dominate accepted-only fitting in the later-survey comparison. These qualifications are central to evaluating the contribution, not peripheral warnings.

## Variables and a necessary correction to the missingness argument

Let $X_i$ denote fully observed application covariates, $s_i$ the observed score, $A_i=1$ an accepted case with an observed outcome, and $Y_i=1$ a bad credit outcome. For rejected cases $A_i=0$, $Y_i$ is hidden. The source initially illustrates a convention in which higher scores imply better credit, then in the experiment uses predicted delinquency probability times 1,000, so **higher experimental scores are worse**. Reproduction must use the latter direction for its cutoffs.

If the decision is $A_i=\mathbf1\{s_i\le c\}$ and $s_i=f(X_i)$ with all relevant inputs observed, then

$
P(A_i=1\mid X_i,Y_i)=P(A_i=1\mid X_i).
$

Missingness is conditionally MAR given that observed information. A difference in bad rates between accepted and rejected regions, or a powerful score, does not invalidate this equality. The source rejects this reasoning, but the rejection confuses marginal outcome selection with conditional dependence on missing outcomes.

A genuine MNAR mechanism would require acceptance to depend on default-relevant information remaining unobserved after conditioning on the recorded predictors and score. Overrides using unrecorded information could do that, but the experiment explicitly excludes additional selection rules. Fitting the initial score using outcomes from the same data introduces data reuse; it does not establish the claimed general MNAR classification.

There is nevertheless a serious problem under deterministic score-based MAR: there is no accepted-outcome support in the rejected region. A correctly specified parametric conditional model may extrapolate there, but a flexible nonparametric risk surface cannot be identified without additional assumptions or data. Positivity, extrapolation, model misspecification, and the missingness classification are different issues. Complete-case fitting is not automatically unbiased for every reduced subset of predictors, as the paper’s broad language suggests; conditioning and specification matter.

## Logistic model and fractional-label objective

Use the standard convention

$
p_i(\theta)=P(Y_i=1\mid X_i)=\frac{1}{1+\exp(-X_i^\top\theta)}.
$

This convention agrees with the latent-index discussion and ordinary logit coefficient signs in Appendix 3. Printed equation (3) instead sets the default probability to $F(-\beta^\top X)$, opposite to the preceding likelihood and latent-index derivation. That displayed sign should not be copied into code without relabeling coefficients and outcomes.

For each rejected case, let $q_i$ be an externally or extrapolatively supplied estimate of its probability of being bad. A consistent reconstruction of the proposed objective is

$
\ell(\theta)=\sum_{i:A_i=1}\big[Y_i\log p_i+(1-Y_i)\log(1-p_i)\big]
+\sum_{i:A_i=0}\big[q_i\log p_i+(1-q_i)\log(1-p_i)\big].
$

The source calls $q_i$, denoted $\lambda_i$ there, a probability of “missingness.” Operationally it must be a **bad-outcome probability for a rejected case**, not the probability that the outcome is missing. Acceptance is already observed. Confusing those quantities would generate the wrong weights.

The objective is equivalent to a weighted logistic fit with two copies of each rejected case: a bad copy weighted $q_i$ and a good copy weighted $1-q_i$. It can also be fitted as fractional-response cross-entropy. With $\widetilde Y_i=Y_i$ for accepts and $q_i$ for rejects, the score and Hessian are

$
\nabla\ell=\sum_iX_i(\widetilde Y_i-p_i),\qquad
\nabla^2\ell=-\sum_i p_i(1-p_i)X_iX_i^\top.
$

A Newton or iteratively reweighted least-squares solution follows, provided the design is identifiable and numerical separation is handled. The paper mentions maximum-likelihood software but does not provide convergence tolerances, initialization, regularization, or a separation policy.

## What this objective does not identify

For fixed generated $q_i$, the expression is an expected complete-data criterion under an assumed reject distribution. It is not automatically the observed-data likelihood of an identified MNAR model. To see the missing object, let $\pi_y(X)=P(A=1\mid Y=y,X)$. A selection-model observed likelihood has accepted-case contribution

$
p_i^{Y_i}(1-p_i)^{1-Y_i}\pi_{Y_i}(X_i)
$

and rejected-case contribution

$
(1-p_i)[1-\pi_0(X_i)]+p_i[1-\pi_1(X_i)].
$

The paper does not jointly specify and estimate these acceptance functions. Under conditional MAR their contributions separate from the outcome parameters; rejected labels supply no direct conditional-outcome likelihood information. Adding fractional labels instead supplies information through the extrapolation assumptions.

Therefore, standard maximum-likelihood efficiency claims do not establish superiority of this procedure. Uncertainty and misspecification in $q_i$ are consequential nuisance inputs. The source discusses a jackknife in a related method but does not give a complete uncertainty calculation for its own two-stage band estimation and logit fit. Nor does equal averaging of two information sources guarantee better performance merely because the broader family of possible weights includes endpoints zero and one.

## Data and outcome definition

The experiments use the 1993 and 1998 U.S. National Surveys of Small Business Finances, not a bank’s actual application/approval panel. The 1993 survey has 4,637 observations; removing firms with zero total expense or zero total liability in 1992 leaves 4,589. About 20% report delinquency. The 1998 survey starts with 3,561 and ends with 2,805 after analogous exclusions; 493, or 17.6%, are bad cases.

The dependent variable is whether the firm had been **sixty or more days delinquent on at least one business obligation during the previous three years**. It is not a prospective loan-default event or a loss amount. Covariates describe business, owner, finance, and balance-sheet characteristics. Some may be contemporaneous with or later than parts of that retrospective outcome window. The design should not be represented as a chronological forecast of future loan repayment.

Survey exclusions include agriculture, financial institutions, nonprofits, government entities, and subsidiaries controlled by other corporations. Survey weighting, imputation treatment, and the exact reduction from 3,561 to 2,805 are not fully documented. The authors assume the survey represents the relevant universe. Whether a rejected firm would repay a particular hypothetical granted loan is a counterfactual beyond the observed survey delinquency variable.

## Initial scorecard: exact reported coefficients

Appendix 3 fits a logit on the complete 1993 sample: 4,589 observations, log likelihood −2033.014, LR statistic 527.22 on 33 degrees of freedom, and pseudo-$R^2=0.1148$. Its intercept is −4.8164. The coefficient vector needed to reconstruct the original screening score is:

| Variable | Definition summarized from Appendix 1 | Coefficient |
|---|---|---:|
| trad | Wholesale/retail trade or services indicator | −0.2071 |
| othliab | “Other assets” indicator as described in source | +0.2580 |
| payable | Accounts payable present | +0.5768 |
| ratio1 | 1992 sales / total expense | +1.2796 |
| ratio3 | 1992 profit / total expense | −1.4006 |
| ratio6 | 1992 sales / total liability | −0.0023 |
| ratio7 | 1992 profit / total liability | −0.0063 |
| small | Fewer than twenty full-time-equivalent employees | +0.2061 |
| isminor | More than 50% ownership in the source’s listed minority categories | +0.3300 |
| young | Principal owner age at most forty | +0.2178 |
| workexp2 | Owner experience over five through ten years | +0.3392 |
| workexp3 | Over ten through twenty years | +0.1645 |
| workexp4 | Over twenty years | +0.1534 |
| selfdo | Founded by current owner(s) | +0.1662 |
| newfirm | Firm age at most five years | +0.2607 |
| local | Sales area matches main-office area | +0.0129 |
| wide | National or international sales area | −0.3946 |
| export | Exports outside United States | +0.4923 |
| lineloan | Business line of credit | −0.2273 |
| lease | Capital leases | +0.4716 |
| motor | Business motor-vehicle loans | +0.1702 |
| equloan | Equipment-secured/installment finance | +0.1724 |
| othloan | Other nontrade, nonbank borrowing as defined | +0.4918 |
| trade | Purchases on account | +0.5396 |
| short | Seasonal or unexpected short-term financing need | +0.8761 |
| newequ | Additional equity from owners/relatives/partners in prior three years | +0.5384 |
| inven | Merchandise or production-material inventory | +0.1661 |
| isassets | Listed securities/prepayments/other current assets | −0.2454 |
| invest | Mortgage/real-estate receivables or other investments | −0.2522 |
| land | Land owned | −0.2118 |
| typeprop | Proprietorship | +0.2946 |
| typepart | Partnership | +0.1768 |
| typecor | Corporation | +0.2929 |

The source’s `othliab` name conflicts with its assets-based verbal definition, and the industry definition refers to SIC categories without providing a complete code mapping. Original survey coding is needed to resolve them. No winsorization is reported; ratios have extreme maxima, including 200,000 for sales/liabilities. Do not silently add a modern cleaning rule and claim exact reproduction.

The score is $s_i=1000p_i$, with observed range zero to 865. The baseline 1993 KS is approximately 0.35. At 80% acceptance, cutoff 297 gives accepted bad rate 14.2%, versus 20% under random selection. Applied to 1998, the initial scorecard has KS about 0.23; a cutoff of 218 rejects 493 cases and leaves bad rate 15.1%. These establish score deterioration across surveys, not an MNAR test.

## Four simulated selection designs

The experiment deliberately hides outcomes based on the original score:

| Survey | Selection | Reject above cutoff | Outcomes hidden | Hidden fraction |
|---|---|---:|---:|---:|
| 1993 | Weak | 297 | 918 | 20.0% |
| 1993 | Strong | 200 | 1,767 | 38.5% |
| 1998 | Weak | 218 | 493 | 17.6% |
| 1998 | Strong | 160 | 934 | 33.3% |

“Strong” approximately doubles rejection, not exactly. The wording in one earlier paragraph mistakenly compares strong selection with itself; the implemented cutoffs and counts identify the intended comparison. There is no random acceptance experiment or actual lender override in these simulations.

For evaluation, the authors fit an oracle benchmark using complete outcomes in the relevant survey and compare modified logit, their earlier Bayesian bound-and-collapse method, bivariate two-stage probit, accepted-only logit, and augmentation. The 1998 outcome model uses a different set of predictors, with details explicitly omitted. Its “out-of-sample” label refers partly to using the 1993 score to select the later sample; the alternative models are then redeveloped and evaluated on 1998 cases. It is not a fully specified held-out future prediction experiment.

## Estimating fractional reject outcomes

Scores are divided into 31 bands: roughly twenty-point bands through 240 and forty-point bands from 241 to 1,000. The first band includes zero. Band bad rates are observed for accepted cases and extrapolated into rejected ranges with linear regression. In 1998, the reject estimate averages the corresponding 1993 historical band rate and the 1998 internal extrapolation with fixed weights 0.5/0.5. For 1993, only the internally extrapolated accepted-region curve is used.

Table 1 reports these fitted linear bad-rate functions, with probabilities expressed as fractions and score on the zero-to-1,000 scale:

| Purpose | Estimated bad-rate curve |
|---|---|
| Historical 1993 sparse tail, scores above 720 | $-0.00589+0.001039s$ |
| 1998 weak-selection internal extrapolation | $0.04728+0.0009713s$ |
| 1998 strong-selection internal extrapolation | $0.03673+0.001152s$ |
| 1993 weak-selection extrapolation | $0.003456+0.0009666s$ |
| 1993 strong-selection extrapolation | $0.01558+0.000790s$ |

The tabulated band predictions use representative scores near band centers, with probabilities capped at 100% where necessary. The exact OLS band weighting, center rounding, and handling of partly observed cutoff bands are not fully specified. Table 1 directly supplies the reject probabilities for those cases and is a necessary numerical reference for reproducing the published fit.

Examples show the strength of the assumption. In the 1998 strong case, assigned reject bad probabilities are 18.72% for scores 161–180, 25.64% for 201–220, 55.49% for 441–480, and 100% for 961–1,000. The 1993 strong-case extrapolation gives only 18.15%, 37.90%, and 78.98% in the latter three bands. These are estimated labels, not observed outcomes. Sparse high-score bands, drift between surveys, and extrapolation shape can materially change the resulting credit model.

Some empty bands are assigned 100% bad rates in the exploratory graph; the authors say no imputation occurs for empty bands. A nonempty band with few cases remains statistically noisy. Neither graph linearity nor a high band-regression $R^2$ establishes accuracy of the unobserved reject outcomes.

## Performance definitions and inference gaps

KS measures separation between good and bad score distributions. Accepted bad rate is evaluated at a fixed rejection fraction: 20% for the 1993 comparison and 17.58% for 1998, even when the training sample is censored more severely. Keep the training-selection threshold distinct from the evaluation acceptance rule.

The source also reports Brier and logarithmic scores, lower being better. It does not print their exact normalization. A standard binary Brier score is $n^{-1}\sum_i(p_i-Y_i)^2$; a two-class sum doubles this value. The reported values therefore should not be compared with an independently computed binary score until conventions are reconciled. The logarithmic score is consistent with mean negative log likelihood: $2033.014/4589\approx0.443$, matching the 1993 oracle entry.

Tables provide $t$ tests of score differences against the oracle and modified logit. They do not adequately specify pairing, survey weighting, nuisance-label uncertainty, resampling, or adjustments for multiple comparisons. Oracle in-sample fitting is not proof of optimal population prediction, and higher KS need not imply better probability calibration or lower accepted bad rate.

## Main results: 1993 fitted-sample comparison

| Method | Weak: Brier | Strong: Brier | Strong: KS | Strong: accepted bad rate | Strong: log score |
|---|---:|---:|---:|---:|---:|
| Complete-outcome oracle | 0.281 | 0.281 | 0.354 | 14.2% | 0.443 |
| Modified logit | 0.282 | 0.286 | 0.344 | 14.5% | 0.448 |
| Bayesian | 0.283 | 0.288 | 0.332 | 14.6% | 0.451 |
| Bivariate probit | 0.289 | 0.314 | 0.257 | 16.3% | 0.493 |
| Accepted-only logit | 0.284 | 0.296 | 0.314 | 15.4% | 0.462 |
| Augmentation | 0.289 | 0.301 | 0.314 | 15.7% | 0.475 |

The modified model is close to the oracle under weak censoring and performs better than the listed competitors under strong censoring on these metrics. Its strong-case accepted bad rate is 0.9 percentage points below accepted-only fitting and 1.8 points below bivariate probit. The reported Brier-difference tests against modified logit give $t=8.493$ for accepted-only and 11.248 for bivariate probit, both displayed with $p<0.001$.

For weak censoring, modified versus Bayesian Brier difference has $p=0.078$, not significance at 5%. Modified KS is 0.358, slightly above the oracle’s 0.354, demonstrating that the complete-sample fitted model is not best on every reported metric. These are same-survey constructed-sample results and depend on the generated labels and selected scorecard.

## Main results: 1998 comparison and limits of dominance

| Method | Weak: Brier | Strong: Brier | Strong: KS | Strong: accepted bad rate | Strong: log score |
|---|---:|---:|---:|---:|---:|
| Complete-outcome oracle | 0.251 | 0.251 | 0.361 | 12.5% | 0.402 |
| Modified logit | 0.253 | 0.260 | 0.333 | 13.1% | 0.416 |
| Bayesian | 0.254 | 0.261 | 0.327 | 13.0% | 0.418 |
| Bivariate probit | 0.255 | 0.264 | 0.337 | 13.0% | 0.424 |
| Accepted-only logit | 0.252 | 0.255 | 0.353 | 12.6% | 0.409 |
| Augmentation | 0.253 | 0.259 | 0.341 | 12.9% | 0.416 |

Accepted-only logit beats modified logit in both Brier columns and has better strong-case KS, bad rate, and log score. For strong censoring, its Brier advantage has reported $p=0.031$. For weak censoring, the corresponding $p=0.350$ is **not significant**, contrary to the prose’s assertion that both differences are significant. The modified-versus-Bayesian strong-case difference is only marginal, $p=0.081$.

The authors attribute the weaker 1998 outcome to a mixture of MAR and MNAR and changes in which covariates predict delinquency. The experiment does not establish that missingness diagnosis. Population drift and inaccurate extrapolated labels are sufficient alternative explanations, while its deterministic observed-score selection remains conditionally MAR. The results do not justify the broad claim that there is little to lose from always applying this correction.

## Reimplementation and appropriate use

Reconstruct the survey samples and original 1993 score with the reported coefficients before censoring any labels. Freeze the scoring rule, generate the four cutoffs, and keep complete outcomes sealed for evaluation. Estimate band curves using only allowed accepted labels and truly historical external information, with a documented rule for partially censored bands. Fix or vary the blend weights explicitly, clip only under a declared policy, and fit the fractional-label objective with the ordinary logit sign convention.

Reproduce the oracle and accepted-only controls before comparing more complex methods. The 1998 model’s omitted predictor list and the competitors’ incomplete implementation details prevent exact reconstruction from the source alone. Report probability calibration, score normalization, accepted bad rate at fixed acceptance, and uncertainty that includes estimating the reject probabilities. A future validation design should separate model development from assessment, rather than use the same survey for both.

The contribution is a convenient way to inject assumed reject risk into model fitting. Its value depends on the quality and stability of that external information, not on a general maximum-likelihood efficiency guarantee. The most durable lesson is to distinguish conditional missingness from lack of support and to treat reject-outcome assumptions as sensitivity inputs whose failure can make an apparently sophisticated correction worse than a simpler accepted-only model.
