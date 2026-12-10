# Small Business Credit Scoring and Credit Availability

Allen N. Berger and W. Scott Frame. Federal Reserve Bank of Atlanta Working Paper 2005-10, May 2005. [Source PDF](<../../Finance/SMBScoring_BergerFrame2005.pdf>). All 26 supplied pages, footnotes and the final survey table were inspected. PDF pages 3–22 correspond to the main text's unnumbered opening page and printed pages 2–20. Monetary amounts, institutions, regulation and market-development statements are historical descriptions as of the paper, not current credit-policy guidance.

## Why this matters

A credit score can change lending through at least two different channels. It can make underwriting cheaper, allowing a bank to serve borrowers whose small loan size would not otherwise justify evaluation costs. Or it can add information, changing the precision with which a lender sets terms and evaluates risk. Those channels have different implications for loan volumes, prices, borrower risk and maturity.

The paper's central synthesis is that small business credit scoring increased credit availability across several dimensions, but the largest quantity expansion was associated with relatively automated, purchased-score use. That expansion did not require every accepted borrower to become more transparent or every loan to become safer. Banks using scores alongside other information showed different outcomes, including lower reported risk and longer maturities for some borrowers.

For model implementation, the important lesson is to distinguish prediction quality from the policy using the prediction. A probability-of-default model, an approval threshold, a pricing rule and a bank's organizational workflow are separate objects. Calling a lender a “score user” without identifying how it uses the score conceals much of the variation the review argues is economically important.

## Contribution and evidence status

This is a technology and empirical-literature review. It does not release a new trained credit model, estimate a new borrower-level causal experiment or publish a complete coefficient table for the studies it surveys. Much of the evidence comes from a January 1998 Federal Reserve Bank of Atlanta telephone survey of large banks, combined in cited studies with loan and bank data.

The novel organizing contribution is to connect several outcomes—quantity, borrower risk/opacity, neighborhood income, geographic distance and maturity—with differences in scoring implementation. It then considers implications for bank size, consolidation, competition and secondary markets. Conclusions about effects should be read in the context of observational adoption studies and the sample limits of the underlying survey, rather than as results from random assignment of scoring technology.

The paper describes small business credit scoring, abbreviated SBCS, primarily for “micro credits” below \$250,000. It uses consumer information about a principal owner combined with a comparatively limited set of business information. This distinguishes it from both ordinary consumer scoring and larger-company analysis based mainly on audited business financial statements.

## Lending technology and the information problem

Small firms often lack audited financial statements, public debt ratings or traded equity prices. Relationship lending responds by accumulating qualitative information from repeated interactions with owners, managers and the local community. Such soft information can take time to acquire and may be hard for another officer or distant headquarters to verify.

SBCS is classified as a transactions technology based on hard information: consumer bureau records, application data and, where available, commercial bureau information. Hard information can be gathered and transmitted more readily without a long prior relationship. The technology can therefore address opacity for some small borrowers and lower evaluation costs even for borrowers who were already comparatively transparent.

The owner/business link is central. Owner credit history can predict a small firm's credit performance because personal and business success are correlated and finances are often commingled. But the review does not claim this relationship is equally strong at every firm or loan size. As requested amounts rise, business-specific information may become more important, and a model validated for the smallest credits cannot automatically be extended to much larger exposures.

Other hard-information technologies include financial-statement lending, asset-based lending, factoring and leasing. A large bank's disadvantage in soft-information relationships therefore does not imply a general inability to finance opaque businesses. Conversely, calling information hard does not establish that a statistical score measures every economically relevant risk.

## What is specified about the scoring model

Section 2 describes early development using seasoned loans labeled good or bad according to a credit event such as default or delinquency. Candidate owner features include bureau history, income, net worth, available credit, previous delinquencies and bankruptcy. Business features include financial ratios such as leverage/profitability, prior business credit problems and industry classification. Developers might consider 50–60 predictors but retain about 8–12 because many were collinear.

Logit and probit were common limited-dependent-variable methods. In generic notation introduced here, a logit model would have $P(Y=1\mid X)=1/[1+\exp(-X^\top\beta)]$, while a probit would use $\Phi(X^\top\beta)$. These equations explain the model family named by the source; the paper does not provide a particular fitted $\beta$, intercept, chosen predictor set or score-to-probability mapping.

Critical reproducibility details are absent: the exact bad-event definition and performance horizon, vintage composition, treatment of rejected applicants, missing-value coding, class weighting, transformations, validation split and approval cutoffs. “Seasoned” loans do not solve all selection issues, because approved loans are not a random sample of all applicants. The review does not supply a reject-inference procedure or claim that one was used in every vendor system.

The first Fair, Isaac SBCS model, introduced in 1995, used over 5,000 small business loan applications across five years from seventeen large US banks. A 1996 refinement used information from twenty-five banks. These counts describe historical vendor model development, not the later Atlanta survey respondent count. Pooling broadens the development sample, but the paper does not report discrimination statistics, calibration errors, realized losses or an independent validation dataset for that scorecard.

The source notes interest in hazard/survival models because default probability can vary over a loan's life, and mentions investigation of methods such as neural networks. It does not compare these methods in a new experiment or establish that one has superior out-of-sample accuracy. A modern reimplementation would require an explicit time-to-event target before choosing between a fixed-horizon classifier and a hazard model.

## The 1998 survey: exact sampling frame and denominators

The Atlanta Fed contacted the lead, or largest, banks of the 200 largest US bank holding companies by domestic assets. As of June 30, 1997, those organizations represented 71.3% of US domestic banking assets and 53.2% of commercial loans below \$1 million. Ten banks were removed before calling because they were credit-card banks or had very little small-business lending, defined as under 0.50% of bank assets.

Of 190 contacted banks, 99 responded: a 52.1% response rate. Of those respondents, 62 reported SBCS use as of January 1998. Thus 62.6% is a respondent adoption fraction, not a nationally representative estimate of all US banks' use. The sample concentrates on large organizations, and nonresponse may also affect the observed fraction. The review does not present a response-propensity correction.

The questionnaire asks about scored loan sizes, automatic acceptance/rejection, use in setting terms, proprietary versus vendor systems and time since adoption. Table 1, visually checked on PDF page 26, reports:

| Measure | Number | Share of the 62 scoring banks |
|---|---:|---:|
| Scores loans below \$100,000 | 62 | 100.0% |
| Scores loans of \$100,000–\$250,000 | 46 | 74.2% |
| Scores loans of \$250,000–\$1 million | 13 | 21.0% |
| Uses automatic approval/rejection | 26 | 41.9% |
| Uses scores to set terms | 20 | 32.3% |
| Uses proprietary models | 8 | 12.9% |

Average reported experience with scoring is twenty-four months. The complementary vendor share is 87.1%. These rows overlap: a bank can score several loan-size groups and use scores in more than one decision. Their percentages should not be summed to produce a partition of bank types. The prose describes use for credits below \$250,000, while the table specifically labels the middle size interval; the table's interval is the more precise category to preserve.

A bank-level reproduction should distinguish holding company, surveyed lead bank and lending entities in other datasets. It also needs the original survey coding, adoption dates and any subsequent mergers. Assigning the lead bank's practice retrospectively to all affiliated banks without checking identifiers would add an undocumented assumption.

## Rules versus discretion: the mechanism distinction

The review calls purchased-score automation a rules approach: scores are used heavily in approval/rejection and setting loan terms. Its likely economic advantage is low underwriting cost. A bank may profitably accept somewhat riskier loans because evaluation is sufficiently cheaper. More lending is therefore compatible with higher average risk and does not by itself show improved information quality.

Discretion banks combine scoring with other lending information, often including proprietary modeling and judgment. The intended channel is better information and more accurate terms, potentially at higher underwriting cost. A score can complement rather than replace relationship or other transaction-based evidence.

These are shorthand categories, not literally exception-free algorithms. The paper emphasizes that rules banks permit judgmental overrides and discretion banks retain some automatic rejection parameters. One cited maturity study uses a particular operational distinction—scoring without automatic approval/rejection—rather than necessarily the full classification used by another study. A reconstruction must recover each study's coding rather than imposing one universal binary definition on every result.

Neither approach is universally declared superior. The relevant outcome can differ by borrower size, lender costs, data availability and the risk-adjusted profitability of the resulting credits. Without realized-loss and cost data, a lower internal risk rating or a higher approval volume does not alone determine which system creates greater welfare.

## Quantity, price and risk results

Frame, Srinivasan and Woosley examine 1997 lending below \$100,000 and find scoring associated with a significantly greater quantity of small-business credit, controlling for bank characteristics including size, organization and recent merger activity. The review does not reproduce the regression coefficient or a percentage quantity effect, so no such magnitude can be inferred from its word “significant.”

Berger, Frame and Miller extend the analysis to 1995–1997, loan-size groups below \$100,000 and \$100,000–\$250,000, experience/learning and implementation differences. For the smaller group, increases emerge especially after banks have had time to learn the technology and are concentrated among rules banks. The review reports no significant quantity change for the \$100,000–\$250,000 group. Extending the below-\$100,000 finding to all loans below \$250,000 would erase that qualification.

Scoring banks' smallest credits have higher average interest rates and risk ratings than non-scoring banks' credits. The rules/discretion split changes the interpretation: rules banks report higher risk on average, while discretion banks report lower risk. Rates rise for both groups, more strongly for discretion banks. Internal ratings are not the same as ex post default losses; changes in classification or borrower mix can matter.

The authors interpret much of the quantity expansion as consistent with cost reduction rather than the elimination of opacity. A simple economic representation, offered here as interpretation rather than an estimated model, is that lending becomes worthwhile when expected interest and fee income minus expected loss, funding/capital costs and underwriting cost turns positive. Reducing the last term can expand feasible lending even without reducing default probability. That explains why cheaper scoring and safer scoring need not produce identical observed loan portfolios.

The source does not identify the exact approval frontier, borrower demand curve or counterfactual loans denied without scoring. It consequently cannot quantify separately the welfare of newly served positive-value projects and any additional poorly priced risk. Those are further empirical questions, not numbers to manufacture from the survey shares.

## Neighborhoods, distance and maturity

Frame, Padhi and Woosley analyze loans below \$100,000 originated in 1997 by surveyed banks across US census tracts. Scoring is associated with greater lending of roughly similar magnitude in low/moderate-income tracts and middle/upper-income tracts. It is also associated with lending beyond a bank's local markets. The paper does not provide effect sizes or uncertainty intervals for these comparisons.

Neighborhood income is not an individual borrower's income or a test of every dimension of fair lending. Similarly, geographic reach is not identical to a measured reduction in borrowing costs or local market power. The results support a broader supply reach consistent with remotely usable information, while leaving other mechanisms and distributional outcomes unresolved.

Berger, Espinosa-Vega, Frame and Miller examine maturity using banks that add scoring without fully automating acceptance. For low-risk borrowers, maturity is longer when borrowing from those discretion-style scorers than from non-scoring banks. The interpretation is that extra information can support a longer contractual commitment. The review does not report a number of months or assert the effect applies to high-risk borrowers equally.

Together these studies broaden availability beyond a single loan-volume statistic. A borrower can gain through access at greater distance or longer tenor even without a uniform reduction in price. Conversely, higher quantity at higher rates may serve riskier customers rather than cheapen existing credit. Keeping the outcome definitions separate is necessary to reproduce and interpret the evidence.

## Identification and what can actually be replicated

Adoption is endogenous. Centralized organizations with fewer bank charters and more branches were more likely to adopt and adopt earlier in the cited diffusion research. The same organization, management quality, geographic ambitions or borrower demand could influence lending. Controls for observable bank characteristics do not automatically turn adoption into a randomized technology shock.

The review does not restate every original equation, fixed effect, instrument, standard-error method or robustness table. It cannot support claiming that a particular difference-in-differences estimator or instrument has been reproduced. To replicate the survey-based findings, obtain the original studies' survey linkage, lending measures, covariates, experience variables, classification rules and estimation procedures. Do not substitute a modern score-usage survey and label different-vintage results a replication of the 1990s estimates.

A faithful research dataset should have separate fields for adoption, duration since adoption, vendor/proprietary status, acceptance automation, pricing use, loan-size band and supplementary information. It should retain the non-scoring group and distinguish stocks of outstanding loans from new originations. The review refers to both bank-level credit quantities and tract-level originations; they cannot be interchanged as the same dependent variable.

Likewise, interest rates, internal risk grades and eventual default outcomes measure different things. Longer maturity mechanically extends the period over which a default might occur. A follow-up study testing realized performance needs a common outcome horizon or a survival treatment and should account for vintage and censoring. The source raises the dynamic-default issue but does not provide such a unified validation exercise.

## Organization, consolidation and competition

Section 5 argues that large banks' advantage in processing hard information can offset disadvantages in relationship lending. A low small-business-loan/assets ratio at large banks is not by itself proof of weak small-business supply: the denominator can be larger because those banks also make more large-company loans. One must study credit supply and market responses rather than read a ratio as a direct technology-efficiency measure.

Merger participants may reduce small-business lending, while other incumbent lenders or new community banks expand. The review cites evidence consistent with such offsetting market responses, so the effect on merging banks alone need not equal the net market effect. It also notes that small banks can purchase vendor scores and access pooled-data scale economies even if they do not develop a proprietary model.

Distance-based lending challenges a purely local picture of competition. The historical discussion describes US banking antitrust analysis using a cluster of services and local geographic markets. SBCS can widen the set of potential lenders without requiring physical proximity. This is a research implication about market definition in the paper's period, not a statement of current antitrust law or a claim that all bank products have become national markets.

## Secondary markets and subsequent research agenda

Scoring and standardized underwriting may reduce information asymmetry between loan sellers and buyers, making secondary trading easier. But better information is not sufficient to create a deep market: banks may already have liquid assets, deposit funding and other saleable loans. Demand for extra liquidity is part of the market-development problem.

The review distinguishes ordinary small-business credits from SBA-guaranteed loans, whose guarantees and standardization aid securitization. It discusses possible Basel II incentives concentrated at large banks and cites an estimated upper bound of about sixteen basis points on average marginal-cost benefits for a typical large US bank's average small-business loan. This is a cited conditional estimate in a historical regulatory discussion, not a currently applicable capital subsidy or a measured return from adopting scoring.

It also cautions that government guarantees can encourage negative-net-present-value lending and move risk to taxpayers. Direct loan sales, such as community banks originating under a larger bank's score rules and selling the loans to it, are a different organizational path from a broadly traded securitization market. The paper does not estimate which mechanism ultimately dominates.

The closing agenda emphasizes new surveys, small-bank use, international coverage, richer owner/business information and actual performance of scored loans. Shared data can also reveal borrowers simultaneously accepting offers from several lenders, a risk that isolated bureau observations may miss. Expanding information coverage and expanding the loan-size range require validation rather than assuming an old model's coefficients transfer unchanged.

The practical takeaway is to evaluate the complete lending system: information, prediction, decision rule, cost structure and borrower selection. The review supports a historically important expansion of availability associated with SBCS, especially through cost-saving rules. It does not disclose enough to rebuild a particular vendor scorecard or reproduce every causal claim quantitatively, and it does not equate expanded lending with uniformly lower risk, lower prices or greater welfare.
