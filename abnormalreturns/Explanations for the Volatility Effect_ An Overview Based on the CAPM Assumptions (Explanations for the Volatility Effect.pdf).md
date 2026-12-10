# Explanations for the Volatility Effect: An Overview Based on the CAPM Assumptions

David Blitz, Eric Falkenstein and Pim van Vliet. [Source PDF](<../../Finance/Explanations for the Volatility Effect.pdf>). The supplied 26-page manuscript has no explicit date on its title page and cites work through 2013. This note refers to that manuscript rather than assigning an unverified publication version. Pages 1–20 contain the argument and pages 21–26 the references; all were read. Its five displayed preference/payoff equations were visually checked.

## Why this matters

A flat or negative relation between measured stock risk and subsequent average return can arise from several different mechanisms. Borrowing restrictions, benchmark-relative mandates, convex compensation, lottery demand and biased information processing need not imply the same portfolio positions, time variation or response to institutional reform. The paper's contribution is to organize those explanations by the CAPM assumption each relaxes.

The main practical insight is that an anomaly need not be driven solely by irrational individual beliefs. A manager can respond rationally to a mandate that rewards benchmark outperformance or a bonus that benefits from volatility, even when the resulting holdings are unattractive for an end investor. Persistence then depends partly on institutional incentives, not just on whether an anomaly is publicized.

This is a narrative review, not a newly estimated anomaly, calibrated equilibrium or horse race among causal mechanisms. It supplies conceptual models and suggestions for discriminating tests, without a unified dataset, estimation specification or numerical attribution of the observed effect to each explanation.

## Empirical target and taxonomy

The benchmark CAPM predicts $E[R_i]-R_f=\beta_i(E[R_M]-R_f)$, with market covariance beta. The reviewed literature instead finds a relation flatter than that line, sometimes flat or negative. The authors use “volatility effect” broadly for this family of low-risk findings. Beta, total volatility and short-horizon idiosyncratic volatility are not identical sorting variables. The paper specifically notes that the past-one-month idiosyncratic-volatility anomaly may be distinct, less robust and more expensive to trade.

The introduction cites evidence from US equities, developed and emerging markets, bonds and futures. It discusses robustness to size, value, momentum and industries by reference to other studies. These are reported literature findings, not controls re-estimated in this manuscript. No exact annualized low-minus-high premium, standard error or investable turnover estimate is produced here.

Five assumptions organize the discussion: unconstrained trading; risk-averse absolute-wealth mean-variance preferences; a single investment period; complete and rationally processed information; and perfect markets. Section headings interchange the first two roman-numeral labels relative to the introductory list. The substantive categories, rather than those inconsistent numbers, are used below. The authors link explanations to at least four categories; they do not provide an exhaustive proof that each isolated friction generates the anomaly.

## Leverage constraints: demand for embedded market exposure

In an unconstrained mean-variance CAPM, investors choose different leverage on the same efficient risky portfolio. If borrowing is constrained, an investor wanting greater market exposure may instead buy higher-beta securities. That demand raises their prices and lowers their expected returns relative to the unconstrained line. Low-beta securities become relatively unattractive to investors unable to lever them.

The distinction between flattening and reversal matters. A borrowing-constraint model can flatten the positive security market line without generating a negative slope. Claims that it alone explains a fully inverted relation require the conditions of a specific model or additional beliefs and preferences. The review explicitly identifies this limitation rather than treating every low-risk result as the same prediction.

It summarizes funding-constraint models that predict beta compression toward one and a flatter relation when funding conditions tighten, with constrained investors preferring high-beta assets and less constrained investors holding low-beta assets. Those dynamic predictions could distinguish the mechanism from a purely static valuation story, but the full equations, parameter estimates and sample are not reproduced. Many of the later explanations also implicitly need a limit on leveraging low-risk alternatives.

At an allocation level, moving from 60% conventional equity/40% bonds to 80% low-beta equity/20% bonds is offered as a way to obtain exposure without security-level borrowing. These mixes are illustrations, not estimated equal-risk portfolios. Their equivalence depends on equity and bond exposures, covariance, duration and financing; the percentages alone do not prove equal total risk.

## Regulatory and short-sale constraints

Uniform capital charges on equity categories can reward more market exposure per unit of regulatory capital. The historical examples are 23.2%, 32% and 25% equity capital buffers in named banking, insurance and Dutch pension frameworks. The 23.2% figure is calculated as 8% times a 290% risk weight. These describe the source's historical examples, not current requirements or a claim that every institution faced the same charge.

The hypothesized distortion is that a low-beta allocation may use as much nominal equity capital as a high-beta one, making the latter attractive to a capital-constrained investor. Testing it requires the rules actually binding on each institution, not simply a country dummy. The article does not estimate demand elasticities or quantify the resulting price effect.

Short-sale restrictions can prevent pessimistic views from fully entering prices, particularly where beliefs differ strongly. The review links disagreement with high volatility and high beta, suggesting a larger optimistic-holder bias in those securities. It also discusses predicted higher turnover and shorting by unconstrained arbitrageurs.

This mechanism requires a belief structure as well as a trading restriction; it is not implied by a positive borrow fee alone. The review characterizes some versions as irrational. More generally, disagreement, information and constraints must be specified before deciding whether behavior is rational under the relevant model. The absence of easy shorting does not by itself determine a unique equilibrium premium.

## Absolute and benchmark-relative objectives

The absolute mean-variance objective is

$
J_{abs}=E[R_p]-\lambda\operatorname{Var}(R_p),\qquad\lambda>0.
$

Equation (2) replaces portfolio return by active return relative to benchmark $R_b$:

$
J_{rel}=E[R_p-R_b]-\lambda\operatorname{Var}(R_p-R_b).
$

Benchmark risk is a deviation from the benchmark, not the portfolio's total loss risk. In a simple one-factor decomposition with benchmark beta one, a portfolio beta of 0.5 and one of 1.5 both have a market-driven tracking-error magnitude of $0.5\sigma_M$. If their residual risks and costs are comparable, a positive beta–expected-return slope makes the higher-beta portfolio more attractive to a relative-return manager. The equality of total tracking error is conditional on those omitted residual components, not a consequence of beta alone.

The paper cites an extreme relative-wealth model yielding equal expected returns across securities and a zero equity premium. That aggregate implication is restrictive. It also discusses mixed absolute/relative investor populations and a two-stage allocation system: the asset owner chooses risky allocation using absolute objectives, then delegates constrained stock selection using relative evaluation. Such structures can generate a flatter within-equity relation while retaining a positive equity premium across asset classes.

The review does not solve or estimate one common equilibrium encompassing all these variants. Reproducing a cited model would require its investor types, endowments, market clearing and constraints. The two objective functions explain the incentive distinction but are not by themselves a complete asset-pricing model.

## Convex compensation and agency demand for volatility

Equation (3) models a manager's reward as $c+\max(R_p-X,0)$, a fixed component plus a call-like payoff above hurdle $X$. A mean-preserving increase in portfolio-return spread can raise the expected convex payoff. The end investor can remain risk averse while the manager seeks volatility because the manager's payoff is a different claim.

The expected-option-value argument is clearest under a fixed mean and a convex-order comparison. Higher variance alone does not rank every possible return distribution or every concave utility of compensation. The article uses the payoff as a simplified incentive mechanism, and notes that dismissal or loss of the supposedly fixed fee can temper extreme risk taking.

Three organizational levels can reinforce the mechanism. Portfolio managers compete for bonuses and recognition; analysts can attract attention by recommending exciting high-upside stocks; and management firms can benefit from a convex relation between performance and asset flows. An extreme short-run winner may gain disproportionately more assets or career opportunities than a modestly successful fund.

The two-units-inflow versus one-unit-outflow illustration on p. 11 explains how asymmetric responses to good and bad years can favor higher-beta products. It is not an estimated universal flow coefficient. The review cites evidence that funds overweight volatile securities, but explicitly notes that several different hypotheses predict the same holdings. Observing high beta does not identify whether compensation, leverage restrictions, relative risk or lottery preferences caused it.

A sufficiently strong incentive can in principle support high-beta expected returns below low-beta returns, rather than merely flattening a positive slope. The manuscript proposes this qualitative possibility; it does not calibrate the compensation convexity needed to produce the observed magnitude.

## Skewness preference and lottery characteristics

Positive skewness offers a small chance of a large gain. Investors may pay for that feature, lowering expected returns of lottery-like securities. Low prices and high volatility can correlate with it, but volatility is not skewness and neither is sufficient to establish lottery demand.

The paper writes the moment objective

$
J_3=E[R_p]-\lambda E[(R_p-E[R_p])^2]
+\gamma E[(R_p-E[R_p])^3],\qquad\gamma>0.
$

This expression rewards the third central moment, with parameters whose units depend on how returns are measured. It is not a fully specified probability-weighting model or a globally concave expected utility over all real wealth values. A nonzero cubic polynomial cannot remain globally concave over the entire real line without a restricted domain. References to concave cubic utility therefore require an explicit relevant wealth range.

The authors argue that large skewness premiums are hard to reconcile with sustained global risk aversion in the models they discuss. Their numerical illustration contrasts a 5% equity premium with a much smaller 0.5% skewness premium. The manuscript does not prove a universal 10% ratio bound for all preferences and distributions; it should be read as an illustrative scale argument tied to the cited assumptions.

Strong lottery demand can also produce concentration because diversification dilutes a spectacular single-name upside. That is a different channel from an agent purchasing volatility to maximize a bonus, even if both create demand for similar securities.

## Downside preferences and omitted catastrophes

The lower-partial-moment objective is $E[R_p]-\lambda LPM(R_p,\theta,n)$. A conventional definition making it executable is $LPM=E[\max(\theta-R_p,0)^n]$, where $\theta$ is the target and $n$ commonly two. This penalizes shortfalls rather than all variation around a mean.

The source considers an extreme common catastrophe destroying all stocks. If the only priced risk is that identical catastrophe exposure, ordinary volatility differences need not imply different expected compensation. A rare event absent from surviving-market samples can therefore distort inference about what risk investors priced beforehand. This is a “peso problem” explanation, not evidence that every omitted disaster equalizes all stock risks.

The manuscript loosely connects an LPM threshold near −100% to complete loss. At a threshold exactly −100% with unlevered returns bounded below by −100%, the usual shortfall moment above is zero, so that objective alone cannot price the catastrophe. A discrete disaster state, a threshold above the lower bound, or a different tail-risk formulation must be specified. The broader economic idea should not be implemented by a degenerate LPM.

The cited evidence for higher crash correlations does not show that they become exactly one. Dependence in severe states and common disaster probabilities are separate parameters. No complete disaster calibration, event sample or estimated cross-sectional premium is provided here.

## Horizon and compounding

The review stresses that a one-period model needs a stated period. Monthly observations are a convenient empirical choice, not an economic law. A longer investment horizon reduces the number of independent observations and can change the relevant return distribution.

For a return sequence, terminal growth is $\prod_t(1+R_t)-1$, whereas the arithmetic mean estimates a one-period mean under the appropriate sampling assumptions. The source's low-volatility example of +20% followed by −20% ends at −4%; +50% followed by −50% ends at −25%, despite both arithmetic means being zero. Those two-period examples illustrate volatility drag, not a proof of a particular expected premium.

For horizon-$h$ expected simple return, first construct $\prod_{j=1}^h(1+R_{t+j})-1$ and then estimate its arithmetic expectation across appropriate observations. A geometric mean over an entire sample is a growth statistic and does not generally equal that expected terminal return. Overlapping windows need inference that handles their dependence.

The paper cites an approximately 3-percentage-point annual widening of the low/high-risk spread from compounding in another study. It does not reproduce that sample or calculation. It should not be treated as an invariant adjustment that can be added to any measured low-volatility premium.

## Information-processing mechanisms

Attention constraints can direct purchases toward names in the news, with unusual volume or extreme recent returns. High-volatility names are more likely to enter that attention set. Representativeness can then make vivid success stories dominate base rates: the observation that some great winners were risky does not establish that all risky stocks have high expected returns.

Mental accounting separates a safe core from an aspirational lottery allocation, or separates asset allocation from stock selection. It can obstruct substitution of a larger low-beta equity allocation for a conventional equity/bond mix even when the total-portfolio economics warrant considering it. This resembles but is not identical to an institutional benchmark constraint.

Overconfidence can induce managers and individuals to seek volatile securities because those offer larger rewards to perceived stock-picking skill or a chance to signal it. A market timer expecting a rise may buy high beta, while one expecting a decline exits equities rather than holding low beta. Such behavior can reduce demand for low-risk stocks without requiring a conscious preference for low expected returns.

The social, psychological and neural studies cited offer possible background for these channels. They are not direct causal estimates of the equity volatility effect. The manuscript provides no unified mapping from a psychological survey score to portfolio demand or a return premium.

## Discriminating tests proposed by the authors

The review suggests comparing settings where a mechanism should apply strongly with settings where it should be absent or weaker. Benchmark incentives predict effects in delegated equity and bond selection but need not eliminate the equity premium in asset allocation. Agency explanations suggest differences across institutionalization and mandate structures. A short-sale-only explanation faces a challenge if similar effects occur in futures markets where long and short positions are comparably accessible.

The source cites commodity-futures low-risk findings as evidence against short-sale constraints being the sole explanation. It does not establish that futures are unconstrained: margin, position limits, capital and funding remain relevant. Failure of one channel to explain every market does not imply it contributes nothing in markets where it binds.

An implementable follow-up would define beta and volatility separately; use lagged estimates to form portfolios; record universe, delisting returns, microcap exclusions, borrow costs and rebalancing; and predefine mandate or constraint indicators. Test interactions and changes around plausibly external institutional shifts, with standard errors accounting for common returns and sorting. This is an extension inferred from their proposals. Those inputs and experiments are not supplied as a completed study in the manuscript.

## Normative implications and limits

The authors retain CAPM as a diagnostic benchmark even when its descriptive predictions fail. If distorted compensation or constraints drive inefficient holdings, changing those arrangements could improve investor outcomes. Suggested directions include risk-adjusted evaluation, more appropriate risk differentiation in capital rules and reducing behavioral biases. They do not estimate the welfare gain or demonstrate that a particular reform is feasible.

“Normative arbitrage opportunity” is their term for improving incentives and decisions, not a riskless tradable arbitrage. Low-risk portfolios can still suffer losses, valuation crowding, financing stress and benchmark-relative underperformance. Their long-horizon attractiveness cannot be inferred solely from the historical existence of a flat beta–return slope.

The review's enduring value is its map of distinct mechanisms and overlapping predictions. A faithful researcher should preserve the difference between flattening and inversion, covariance beta and total volatility, client and manager objectives, and mathematical possibility versus causal evidence. The manuscript supports a program of discriminating tests; it does not resolve which explanation dominates or quantify a replicable net trading premium on its own.
