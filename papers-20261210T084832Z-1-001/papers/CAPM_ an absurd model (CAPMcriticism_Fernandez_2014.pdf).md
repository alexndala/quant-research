# CAPM: an absurd model

Pablo Fernandez, IESE Business School, University of Navarra, manuscript dated October 21, 2014. [Source PDF](<../../Finance/CAPMcriticism_Fernandez_2014.pdf>). All 16 pages were read, including the literature discussion, qualitative scoring example and references. Page pointers refer to the supplied manuscript. The title expresses the author's position; it is not a conclusion independently established by this note.

## Why this matters

A valuation can appear precise because it contains a beta and a market premium even when both are highly uncertain or inconsistently defined. Fernandez's strongest practical contribution is to challenge that appearance of objectivity. He distinguishes expected returns from investor-required returns, records sensitivity of historical betas to measurement choices, and offers a qualitative risk-scoring alternative.

The manuscript is a polemical synthesis, not a new equilibrium model, systematic meta-analysis or controlled test comparing valuation methods. Its proposed alternative does not come with evidence that it predicts returns or values better than historical, industry or shrinkage betas. Reading it usefully requires preserving its concerns while distinguishing empirical claims, normative preferences and assertions that go beyond the evidence.

## Model being criticized

The conventional one-period CAPM relation is

$
E[R_i]-R_f=\beta_i(E[R_M]-R_f),\qquad
\beta_i=\frac{\operatorname{Cov}(R_i,R_M)}{\operatorname{Var}(R_M)}.
$

This notation makes the standard benchmark explicit; the manuscript uses expected-beta terminology and also mentions a zero-beta intercept version. The risk-free borrowing/lending and zero-beta variants should not be mixed without specifying their assumptions. A sample regression estimates a statistical exposure under a chosen distribution, window and market proxy; the theoretical relation prices expected returns under an economic equilibrium.

Fernandez emphasizes homogeneous beliefs, common investment horizon, risk-free borrowing and lending, short sales and fractional holdings. He lists common risky holdings and agreement on expected returns and risk premia as implications of the idealized setup. Mean-variance preferences, or conditions making mean and variance sufficient, are also part of the formulation he discusses. The no-friction assumptions are not descriptions of every investor's feasible portfolio.

His central objection is that actual investors have different expectations, portfolios and required returns. He therefore rejects treating one estimated beta and premium as the uniquely correct discount rate for every investor. This is a critique of applying an equilibrium benchmark literally and mechanically. It is not by itself a proof that every covariance exposure is meaningless or that no useful approximation can emerge from heterogeneous beliefs.

Some claimed implications, such as very low trading volume, rely on further assumptions about endowments, shocks and rebalancing. A one-period model is not a complete model of dynamic turnover. Unrealistic assumptions can motivate testing or limiting applications; their unreality alone does not quantify predictive error for a particular use.

## Expected, required, historical and implied returns

The source distinguishes four premium concepts:

| Concept | Meaning in the manuscript |
|---|---|
| Historical | A measured past market excess return under a chosen sample and benchmark |
| Expected | A forward-looking belief about a market excess return |
| Required | Compensation an investor demands for accepting an exposure |
| Implied | A discount-rate premium inferred from observed prices and assumed future cash flows |

A historical number is common across analysts only after agreeing on dates, index, reinvestment, return averaging, currency and risk-free instrument. Different measurement choices can give different historical estimates without anyone making an arithmetic error. Arithmetic and geometric premiums are different quantities; neither should be substituted for the other without considering horizon and compounding.

Expected and required returns can differ for a particular investor or an asset not at that investor's preferred price. In an equilibrium pricing model their relation is part of the model's restrictions. An implied premium is conditional on the assumed cash flows, growth and valuation equation, not directly observed from prices alone.

Fernandez argues that a market-wide expected premium or beta does not exist because investors disagree. That is stronger than what disagreement alone establishes. A statistical conditional expectation can be defined under a specified probability model even when agents hold heterogeneous subjective beliefs; a market-clearing pricing relation may also depend on their aggregation. The absence of a uniquely agreed belief is not the same as the mathematical impossibility of defining an expectation. The appropriate conclusion is to identify whose expectation or which pricing model is being used.

The paper's claim that forecast formulas would be kept secret until their discoverers became billionaires is rhetoric rather than a test of a risk model. A model of equilibrium compensation, a trading rule, and an estimator of an investor's hurdle rate have different objectives.

## Evidence on instability of estimated beta

Sections 7–8 collect results from other papers and previous Fernandez studies. The most detailed recent example cites Carelli and coauthors: 1,385 US companies, estimates as of March 31, 2014, with 147 beta specifications per company using daily, weekly and monthly returns and windows from one to five years. The reported median within-company maximum-minus-minimum range is 1.03, and the average maximum-minus-minimum rank range is 786 positions. For the 30 largest firms the median beta range is 0.72.

The source later calls the 1.03 figure an average rather than a median, creating a reporting inconsistency. The initial study description says median, so it should not be silently relabeled. The full list of 147 specifications, market-data adjustments, index definition, missing-observation rules and confidence intervals is not reproduced. An exact numerical replication requires the cited underlying study.

A second cited exercise estimates 3,813 US company betas from 60 monthly returns on each day in December 2001. The manuscript reports a median maximum/minimum ratio of 3.07 across firms, 2.11 for S&P 500 companies and 1.77 for the Dow 30; average industry maximum/minimum ratio 2.7; and 71.3% of firms changing a Fama–French-style portfolio classification between December 1 and December 15. Ratios can become especially unstable when a denominator is near zero or changes sign, so a range and its standard error are often more informative than a ratio alone. The exact monthly-endpoint updating convention is not specified here.

Other examples include Disney betas from 0.44 to 1.38 across frequencies, windows and market indices; Cisco from 1.45 to 2.7; and September 30, 2003 estimates ranging from −0.08 to 0.82 for Coca-Cola, 0.30 to 0.92 for PepsiCo, 0.32 to 2.10 for AT&T and 0.05 to 1.48 for Merck. These are quoted sensitivity exercises, not uncertainty intervals for one fixed estimand.

The inference supported is that specification choices materially affect estimated exposure. It does not follow that every estimate targets the same population beta or that averaging, shrinkage and conditional modeling can never improve it. Different horizons can legitimately measure different relationships, while sampling noise, non-synchronous trading and true parameter change create separate sources of variation.

## What the beta equals one comparison does and does not show

The manuscript cites Fernandez and Bermejo's comparison of annual Dow-company returns over 1989–2008 with beta-scaled S&P 500 returns versus unscaled market returns. It reports higher correlations for the unscaled market in all but Caterpillar and GM. The construction of the historical beta series is not fully given in this review.

For a fixed positive scalar $b$, $\operatorname{Corr}(R_i,bR_M)=\operatorname{Corr}(R_i,R_M)$ exactly. Therefore such a comparison can distinguish the two only if scaling varies across observations, beta is negative or the tested series differ in another way. It cannot show that replacing every fixed positive beta by one raises time-series correlation. This invariance is an algebraic qualification, not a claim to have rerun the cited study.

Prediction of levels, covariance, hedge errors or expected returns can differ despite identical correlation. A useful benchmark contest must specify the forecast target and evaluate an appropriate error measure. Declaring every beta estimate invalid from a particular correlation comparison overreaches the reported design.

## Cross-sectional return evidence and source errors

Page 5 summarizes decile findings attributed to Fama and French (1992), covering 1963–1990 in the preceding text. For size sorts, the largest group has beta 0.93 and annual average return 10.7%, while the smallest has beta 1.44 and return 18.2%. Beta-sorted groups show a much flatter pattern: beta 1.68 with return 15.1% at one end, and beta 0.80 with return 14.4% at the other. The high price-to-book group returns 5.9% with beta 1.35, versus 22.6% with beta 1.34 for the low price-to-book group.

Those figures illustrate why the source regards market beta alone as insufficient for the cross-section. They are not new estimates in this manuscript, and it provides no standard errors, full portfolio formation rules or investment-cost adjustment. Return sorting, ex-ante beta estimation, market proxy and sample composition must be recovered from the original empirical work before reproducing the table.

The literature survey also includes conflicting results: positive beta compensation under other sampling choices, concerns about proxy efficiency and measurement error, conditional beta models, and studies sensitive to omitted factors. It is a selected narrative, without a search protocol, inclusion criteria, quality weighting or pooled effect estimate. Counting the number of cited negative conclusions is not a meta-analysis.

A paragraph describing value and growth reverses their price-to-book labels: value conventionally has lower price-to-book, while growth has higher price-to-book, consistent with the paper's own table. That prose should not be used to implement a factor sort. Likewise, a negative beta is not inherently an impossible or erroneous estimate: a payoff hedging aggregate bad states can have negative market covariance. Under a pricing model it can also have an expected return below the risk-free rate without constituting an arbitrage.

## Survey evidence on practice and premiums

A cited professor survey has 2,510 responses from 65 countries, of whom 1,791 use betas. Among respondents who justify their beta, 97.3% cite regressions, websites, databases, books or papers, while 0.9% use only personal judgment. These are descriptions of stated practice, not estimates of method accuracy. Recruitment and nonresponse details are not supplied in this manuscript.

A review of 150 textbooks finds recommended market premiums from 3% to 10%, with 51 books giving different premiums in different places. The manuscript also reports that 129 identify expected and required premiums and 82 identify expected and historical premiums. Without context, some variation can reflect horizons, dates, countries or risk-free comparators rather than pure contradiction; those distinctions must be checked in the underlying coding.

For 2011 US premiums, cited means are 5.7% for professors, 5.0% for analysts and 5.6% for company managers, with standard deviations 1.6%, 1.1% and 2.0%. Respondents citing the same reference still report wide ranges. For 2012, about 75% of US premiums used reportedly fall between 4% and 6.5%. The survey does not demonstrate that any particular subjective answer is a better forward-looking predictor.

These results support sensitivity analysis and clear parameter definitions. They do not establish a single alternative premium, a probability distribution over today's required return or a valid confidence interval for a valuation.

## Proposed qualitative method: complete worked specification

The author proposes $K_e=R_f+RP_s$, with an optional decomposition $RP_s=\beta\,MRP$ using investor judgment. The same algebra as CAPM is retained, but beta becomes a qualitative risk multiplier rather than a covariance ratio estimated under an equilibrium model. Using the same symbol should not hide that change in meaning.

His MASCOFLAPEC example assigns scores from one, low risk, to five, very high risk, and computes $q=\sum_jw_js_j$. The weights sum to one. The displayed inputs are:

| Risk dimension | Weight | Score | Exact contribution |
|---|---:|---:|---:|
| Management | 0.10 | 1 | 0.10 |
| Assets/business/industry/product | 0.25 | 5 | 1.25 |
| Strategy | 0.03 | 4 | 0.12 |
| Country | 0.15 | 4 | 0.60 |
| Operating leverage | 0.10 | 4 | 0.40 |
| Financial leverage | 0.15 | 2 | 0.30 |
| Investment liquidity | 0.05 | 5 | 0.25 |
| Funding access | 0.05 | 3 | 0.15 |
| Partners | 0.02 | 4 | 0.08 |
| Other exposures | 0.05 | 2 | 0.10 |
| Cash-flow stability | 0.05 | 3 | 0.15 |
| Total | 1.00 | — | 3.50 |

A scale constant of 0.5 gives qualitative beta 1.75 and allows a range of 0.5–2.5. Changing that constant to 0.6 changes the range to 0.6–3.0. The source's one-decimal contribution column obscures some arithmetic; the exact contributions above reproduce the reported total.

This is fully reproducible as a score calculation. It is not empirically calibrated: weights, scoring anchors and the multiplier are chosen rather than estimated against a valuation target. No inter-rater reliability, uncertainty interval, held-out validation, error metric or benchmark contest is provided. The MARTILLO and BAMIFLEX alternatives are lists of considerations, not separately validated models.

The score can double count a risk already incorporated into expected cash flows or another risk adjustment. It also combines idiosyncratic business uncertainty with systematic market exposure. A high score for managerial uncertainty does not mathematically imply a high covariance beta. The appropriate use is as an explicit statement of judgment, with assumptions and sensitivities visible, rather than an objective estimate under a new name.

## Practical implications and limitations

Fernandez criticizes a regulator's reported beta of 0.471870073, derived after observing individual estimates between −0.24 and 1.16, as false precision. The practical point is sound: numerical digits from a calculation do not measure statistical or economic confidence. But a dispersed sample does not automatically make an average invalid; relevance of comparables, leverage treatment, estimation error and the decision target must be assessed.

The proposed rule that equity must always have a higher required return than debt or a government bond is an economic heuristic under ordinary positive-risk-premium assumptions, not a universal no-arbitrage theorem. A beta of zero is also not equivalent to absence of all risk. These distinctions matter particularly for hedging payoffs, currency changes and optional claims.

To evaluate the author's alternative independently, freeze a scoring rubric before observing outcomes, use several assessors, document cash-flow forecasts and financing conventions, and compare valuations or return forecasts with explicit baselines on held-out cases. Report where disagreements arise from cash flows versus discount rates. That would be a new study; the manuscript does not perform it.

The defensible takeaway is to avoid treating a historical beta and a premium estimate as exact constants that end a valuation discussion. Definitions, sample choices, uncertainty and economic relevance must be explicit. The paper supplies useful examples of fragile inputs and a transparent judgment template, but its rhetoric does not establish that all beta-based methods are meaningless or that qualitative scoring is demonstrably more accurate.
