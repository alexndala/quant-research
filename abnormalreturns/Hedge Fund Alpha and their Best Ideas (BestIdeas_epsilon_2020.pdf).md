# Hedge Fund Alpha and their Best Ideas

Faryan Amir-Ghassemi, Andrew Papanicolaou, and Michael Perlow, Epsilon Asset Management, April 2020. Source: [BestIdeas_epsilon_2020.pdf](<../../Finance/BestIdeas_epsilon_2020.pdf>), 16 pages, all read. Pages 6, 8, 10–12, and 14 were inspected visually, including formulas lost from plain text extraction. This is the practitioner white paper, not the complete academic paper or a rerun of the underlying holdings study.

## Why this matters

A manager can have stock-picking skill without its most overweight or largest holdings outperforming its remaining book. The white paper tests those two questions separately. It finds positive factor-adjusted performance for reported hedge-fund long-equity holdings over its full sample, but little evidence that weight-inferred best ideas outperform the rest after factor adjustment.

The distinction matters for concentrated copying, co-investments, and idea conferences. An inferred conviction measure is not the same as the manager explicitly declaring a favorite investment, and a profitable long portfolio is not evidence that the largest holding offers incremental alpha. The study also separates gross stock-picking performance from the net return received by a fund investor.

## Holdings sample and scope

The reported universe contains 1,489 unique hedge-fund firms, using Novus Partners' Form 13F holdings linked to CRSP security prices. Eligible U.S. securities trade on NYSE, Nasdaq, or AMEX with share codes 10 or 11. The full evaluation runs July 1999–December 2018. The surrounding prose rounds this to twenty years and sometimes more than 1,500 managers; the precise displayed unique-firm count is 1,489.

The portfolio data reflect reported long domestic equity holdings. They do not reveal a firm's short book, derivative positions, complete financing, leverage, or nonreported assets. Managers may have hedges that materially change conviction and risk relative to the visible long positions. The authors explicitly exclude management and incentive fees from the measured return. Exact treatment of transaction costs, financing, turnover, and filing delays is not documented in the white paper.

The authors argue that compulsory filings avoid voluntary database selection, incubation, and survivorship problems, including failed firms. This improves coverage relative to self-reported hedge-fund returns, but does not establish that every relevant selection issue disappears. The regulatory reporting threshold, identification of firms as hedge funds, amendments, changing eligibility, and the mapping from a filing entity to its investment strategies still matter. Their detailed inclusion algorithm is not provided here.

## Aggregate portfolio construction

The fund-weighted composite gives each firm's reported long portfolio equal aggregate weight. The asset-weighted composite weights firms by reported holdings value. Let $w_{ik,t}$ be normalized long-equity weight in stock $k$ for firm $i$, and $A_{i,t}$ the reported relevant assets. A reconstruction of the stated aggregation is

$
W^{FW}_{k,t}=N_t^{-1}\sum_iw_{ik,t},\qquad
W^{AW}_{k,t}=\frac{\sum_iA_{i,t}w_{ik,t}}{\sum_iA_{i,t}}.
$

These equations express the described weighting, not every undocumented implementation choice. Exact replication needs quarter-end availability dates, return commencement, within-quarter drift, cash handling, entry/exit, stale filings, amendments, stock mapping, delistings, and rebalancing rules. Using holdings before public availability might be appropriate for estimating managers' historical positions but would not represent an investable copy strategy. The paper does not clearly distinguish those use cases in its summary implementation.

## Factor-adjusted performance

Returns are evaluated using Fama–French five factors, the Hou–Xue–Zhang q-factor model, and Carhart's four-factor model. The generic monthly regression is $R_{p,t}-R_{f,t}=\alpha_p+\beta_p'f_t+\varepsilon_{p,t}$. Factor data come from Ken French and Lu Zhang. The displayed annualized estimates should not be confused with raw benchmark excess returns or compounded annual alpha.

| Composite | Fama–French five-factor alpha | q-factor alpha | Carhart alpha |
|---|---:|---:|---:|
| Equal firm weight | 2.4% | 2.6% | 2.4% |
| Asset weight | 1.6% | 1.6% | 1.1% |

The corresponding displayed annualized total returns are 7.5%, 6.0%, and 5.1% for fund-weighted, asset-weighted, and market portfolios. Those total returns do not directly equal regression alpha plus the market return because exposures to multiple factors differ.

The authors also split firms into dynamically larger and smaller halves, reporting more than 60 basis points of annual excess performance for smaller firms. The white paper does not give the complete size-breakpoint construction or inferential table. Equal-weight versus asset-weight differences are consistent with a size relationship, but do not by themselves identify a causal effect of adding assets to a given firm.

## Temporal comparison

Period 1 is July 1999–June 2009, and Period 2 July 2009–December 2018. They contain 120 and 114 months respectively, not two exactly equal ten-year samples. The first period's market return is reported as −2.2% annualized with Sharpe −0.26; the second's is +13.5% with Sharpe 1.04. The table gives average reported hedge-fund assets of USD 700 billion and USD 1.8 trillion, while nearby prose rounds the second figure to about USD 2 trillion.

The first period has reported annual alpha of roughly 3.5–4%. In the later period some monthly alpha estimates are as low as five basis points and are often statistically insignificant. Growing industry assets and a different market environment coincide with that decline. The design does not separate competition, manager composition, factor exposures, valuation dispersion, or other macroeconomic causes. A split around the crisis is not an instrument for industry capacity or a controlled experiment in incentive fees.

## Nine definitions of a best idea

Page 10's rendered table supplies exact score forms. Let $w_i$ be firm $i$'s stock-weight vector, $\bar w$ the market-capitalization benchmark, $\widetilde w_i$ the cap-weighted benchmark restricted to stocks held by that firm, $\bar w^{hf}$ the hedge-fund-universe benchmark, $\sigma_k^2$ stock variance, and $\Sigma$ the stock covariance matrix. The nine scores for stock $k$ are:

| Method | Score |
|---|---|
| $r_1$ Market tilt | $w_{ik}-\bar w_k$ |
| $r_2$ Variance-adjusted market tilt | $\sigma_k^2(w_{ik}-\bar w_k)$ |
| $r_3$ Intra-cap weight tilt | $w_{ik}-\widetilde w_{ik}$ |
| $r_4$ Variance-adjusted intra-cap tilt | $\sigma_k^2(w_{ik}-\widetilde w_{ik})$ |
| $r_5$ Mean–variance tilt | $(\Sigma w_i)_k$ |
| $r_6$ Cap-adjusted mean–variance tilt | $(\Sigma(w_i-\bar w))_k$ |
| $r_7$ Intra-cap-adjusted mean–variance tilt | $(\Sigma(w_i-\widetilde w_i))_k$ |
| $r_8$ Portfolio weight | $w_{ik}$ |
| $r_9$ HFU tilt | $w_{ik}-\bar w^{hf}_k$ |

Variance multiplies the tilt in $r_2$ and $r_4$; it is not an inverse-variance weighting. The mean–variance forms are motivated by reverse optimization: under a suitable unconstrained quadratic objective, expected returns are proportional to covariance times weights. Unknown constraints, hedges, preferences, and reporting aggregation can break that inference.

The white paper does not specify the covariance estimator, lookback, stock universe, missing-return treatment, winsorization, tie-breaking, or precise hedge-fund benchmark construction. Nor does it provide all filter rules for small portfolios. Those gaps are essential when reproducing scores rather than merely matching their economic labels.

For each method and firm, select one maximum-score holding. Across firms, these selections receive equal weight, including repeated selections of the same stock. Thus consensus stocks accumulate larger aggregate portfolio weight; the portfolio is not equal weighted across unique names. The authors evaluate these constructions across quarters, but the summary does not fully specify when publicly filed holdings begin to earn returns.

## Standalone best ideas versus incremental value

The displayed Fama–French monthly best-idea alphas are positive, with point estimates around 0.2–0.33% on the chart. Only $r_1,r_3,r_8,r_9$ are marked statistically significant. Methods with larger point estimates need not be more precisely estimated. The white paper does not reproduce their standard errors, exact significance threshold, or all factor-model coefficient tables.

The next experiment is more diagnostic: long each best-idea composite and short the corresponding remaining portfolio holdings, excluding selected best ideas from the short side. All nine resulting factor-regression alphas are statistically insignificant. Seven of nine raw mean-return bars are below the displayed risk-free reference line.

Calling this portfolio market neutral is too strong from dollar neutrality alone. Long and short legs can have different market betas and style exposures; the text itself acknowledges style differences. Capital normalization, short financing, collateral yield, and borrow costs are not stated, so comparing an uncollateralized long–short spread directly with a cash yield is also ambiguous. The factor-adjusted comparison is conceptually more relevant to incremental stock-picking skill, but still depends on model specification.

Nonrejection is not proof of equal true alphas. Without confidence intervals or an equivalence margin, the result is limited to a lack of statistically persuasive best-minus-rest outperformance in these constructions. It does not establish that every manager's own favorite position lacks value, particularly when weight is an imperfect proxy for its information.

## Progressive removal of best holdings

A second experiment removes the top 1, 5, 10, 15, or 20 ranked holdings and evaluates the remaining portfolio under all nine scoring methods and three factor models. Most remaining-book alpha estimates do not systematically decline. The main exception is $r_3$, with a weaker pattern for $r_4$. The charts therefore do not show that every method yields an identical rest portfolio; they show generally weak evidence of the expected monotonic deterioration.

For $r_3$, the comparison benchmark cap-weights only the firm's existing holdings. This can make it more informative for sector- or size-specialist managers than a broad market benchmark. Its comparatively robust behavior is reported evidence, not a reason to label the post-selected best-performing metric an out-of-sample optimum. Nine definitions and many exclusion/model combinations create a multiple-comparison issue that the white paper does not formally resolve.

The interpretation that incentive fees prevent low-alpha portfolio filler is plausible but not identified. The study does not randomly assign fee contracts, match otherwise comparable mutual funds and hedge funds, or isolate compensation from selection and reporting differences. Its association cannot establish that adding an incentive fee to a manager would cause the observed construction behavior.

## Postscript and reconstruction resources

The report adds January 2019–March 2020 outside the main study. Fund-weighted and asset-weighted composites underperform the market by about 9% and 5% respectively, reversing their earlier size ordering. Best ideas broadly trail the market by about 5%, depending on method, though some outperform their rest books in the first quarter of 2020. The proposed role of balance-sheet quality is interpretive, not established by a displayed causal decomposition.

The PDF links to a fuller [academic paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3586138), which returned access denied during this run. Its [research repository](https://github.com/michaelepsilon/best_ideas) was accessible at the README level. That README organizes outputs by nine methods and lists full/pre/post-crisis regressions with unadjusted and Newey–West 9- and 18-lag variants. This is supplementary provenance from the repository description, not a claim that its code, data, or all output tables were independently inspected or executed.

The reconstruction priority is to recover filing timing and universe selection, match the nine score definitions and covariance conventions, rebuild equal-firm and asset-weighted holdings, and compare standalone and best-minus-rest portfolios with consistent return and financing units. Confidence intervals, multiple-testing treatment, turnover, fees, and omitted short/derivative exposures must remain visible. The main supported distinction is between historical gross long-equity stock-picking alpha and the much weaker evidence for concentration in inferred best ideas; neither is a demonstrated net hedge-fund copying strategy.
