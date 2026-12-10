# What's My Line? A Comparison of Industry Classification Schemes for Capital Market Research

Sanjeev Bhojraj, Charles M. C. Lee, and Derek K. Oler, *Journal of Accounting Research* 41(5), December 2003, pp. 745–774. Received December 3, 2002; accepted July 18, 2003.

Source: [IndustryClassification_BhojrajLeeOler_2003.pdf](<../../Finance/IndustryClassification_BhojrajLeeOler_2003.pdf>). This note covers all 30 PDF pages, including both appendices. Printed page numbers equal PDF page numbers plus 744.

## Why this matters

Industry membership is often treated as an innocuous data field. It determines comparable firms, valuation benchmarks, industry-adjusted signals, and the controls used to label operating performance abnormal. A classification that groups economically dissimilar firms can leave substantial common variation in the residual and change the interpretation of an empirical result.

This paper compares four widely available classification systems using the same research tasks. GICS generally provides more homogeneous groups for returns, valuation, growth, and operating characteristics, especially among large firms. However, its advantage is task dependent: production-based SIC and NAICS classifications explain leverage better in the aggregate sample. The actionable research principle is to choose and validate an industry definition against the intended control objective, with explicit attention to code vintage, group size, and mechanical self-inclusion.

These are explanatory-fit tests, not a portfolio backtest. Higher contemporaneous adjusted $R^2$ does not demonstrate greater expected returns, better out-of-sample forecasts, or a causally correct industry taxonomy. The paper's contribution is a controlled comparison of research inputs and its consequences for peer selection.

## What is being compared

The four systems differ in both category design and firm assignment. SIC is a governmental production/technology taxonomy, with actual firm codes supplied by vendors. NAICS is also production oriented and was developed jointly across North America. Fama–French's 48 industries regroup four-digit SIC codes for financial research; they are not independently estimated latent return clusters. GICS is maintained by S&P and MSCI, using principal business activity, revenues, earnings, and market context, with centralized assignment rather than vendor-specific choices.

The study compares two-digit SIC, three-digit NAICS, the FF48 mapping, and six-digit GICS industries. These levels were chosen to give broadly comparable numbers of usable categories, not because two, three, and six digits represent identical economic granularity. An industry is functional if it contains at least five members in the relevant year. Industries with fewer members are excluded from the regressions.

For the December 2001 S&P 1500 sample, Table 1 gives 54 functional SIC categories, 56 NAICS categories, 40 FF categories, and 51 GICS categories. At the time, official six-digit GICS had 59 industries, while the four-level GICS hierarchy had 10 sectors, 23 industry groups, 59 industries, and 123 subindustries. These are the historical taxonomy counts used in this source; reproducing the study with a later taxonomy is a different experiment.

GICS distributes firms more evenly across categories. The reported median group sizes are 12 for SIC, 9 for NAICS, 24 for FF, and 21 for GICS. Their means are 24, 20, 31, and 26; maximum sizes are 137, 173, 140, and 87. More even partitioning can be useful for constructing controls, but is not itself evidence of better economic classification. A skewed distribution may correctly reflect the investment universe. The authors therefore test explanatory performance rather than merely rewarding balanced categories.

Table 2 maps each two-digit SIC group to its modal category in the other systems. The modal NAICS mapping contains 1,203 of 1,500 firms, or 80%; the FF mapping contains 1,267, or 84%; and GICS contains 842, or 56%. This is a directional modal concordance, not a bijective mapping or adjusted clustering-similarity statistic. FF is derived from four-digit SIC, so using all four digits gives a deterministic mapping; its 84% agreement here reflects loss of detail from truncating SIC to two digits. The low GICS agreement demonstrates a materially different partition but does not by itself prove superiority.

## Data and historical information set

Return tests cover 1994–2001; accounting, valuation, and growth tests generally cover 1994–2000. The main universe is S&P 1500 firms, also partitioned into the S&P 500, MidCap 400, and SmallCap 600. Active and inactive companies are included. The authors state that excluding inactive companies does not materially alter their results, but do not provide every corresponding estimate.

Classification data and index membership come from S&P Research Insight. The paper labels its release “February 29, 2002,” an impossible calendar date. This is a source-vintage identification error, not a date to silently repair. A literal replication requires identifying the actual archived release. The text says membership lists are taken at the end of December of the prior year, whereas several table and figure captions describe firms in the index as of December for each year. That timing discrepancy matters for membership reconstruction and should be resolved against original code or tested as a sensitivity.

Historical GICS, mnemonic spgicm, is preferred to current GICS, spgicx. For inactive companies, the current field denotes the code immediately before delisting. Research Insight supplied historical GICS for S&P 1500 firms back to 1994; coverage outside that universe began in 1999. Figure 1 documents historical product availability, including a separate GICS History product extending back to 1985. Those are descriptions of the early-2000s data products, not claims about today's access.

When historical GICS, SIC, or NAICS is missing, the authors substitute the current classification. Annual code-change frequencies in their sample are approximately 2.8% for GICS, 3.4% for SIC, and 3.5% for NAICS. They report similar results when dropping missing-history observations or substituting the nearest adjacent historical code. This supports robustness of their explanatory comparison, but a current-code substitution can still introduce future information into a prospective strategy. A strict point-in-time implementation should keep those observations identifiable.

The authors use Research Insight because they found historical GICS errors in Compustat's research file for inactive stocks and confirmed the problem with S&P. Returns, December share prices, and shares outstanding come from the 2001 CRSP monthly database. Accounting inputs come from the 2000 merged Compustat active and research database. The analyst variable is the latest median IBES long-term earnings-growth consensus available in December of each year. Firm links use CUSIP to obtain CRSP PERMNOs. Exact link-history rules and treatment of multiple securities are not fully specified.

## Filters, transformations, and variable formulas

Return regressions do not impose the additional financial-data filters used in the other tests. For nonreturn tests, require nonmissing total assets, long-term debt, earnings before extraordinary items, debt in current liabilities, and operating income after depreciation. In historical Compustat item numbering these are D6, D9, D18, D34, and D178. Also require December share price above \$3, sales D12 above \$100 million, positive common equity D60, and positive stockholders' equity D216.

Price/earnings tests additionally require positive D18. Return-on-net-operating-assets tests require current assets D4, current liabilities D5, and property, plant, and equipment D8. Delete the top and bottom 1% of observations on the dependent variable of interest. This is trimming, not winsorization. The PDF does not specify every order-of-operations detail for trimming, filtering, calculating group means, and rechecking the five-firm minimum. Those choices can affect the retained peers and should be logged.

Appendix B supplies these definitions, using December CRSP market capitalization $M$ and annual accounts for the fiscal year ending in that year:

| Variable | Construction |
|---|---|
| Price/book | $M/D60$ |
| Enterprise value/sales | $(M+D9+D34)/D12$ in Appendix B |
| Price/earnings | $M/D18$, with positive earnings |
| Return on net operating assets | $D178/(D8+D4-D5)$ |
| Return on equity | $D18/D60$ |
| Reported asset-turnover variable | $D6/D12$ |
| Profit margin | $D178/D12$ |
| Leverage | Liabilities divided by stockholders' equity, subject to the field ambiguity below |
| Long-term growth | Latest December median IBES consensus |
| Next-year sales growth | $(D12_{t+1}-D12_t)/D12_t$ |
| R&D intensity | $D46/D12$ |

The turnover variable is deliberately the inverse of the standard sales/assets ratio, because the authors found fewer outliers. Replacing it with ordinary turnover changes the dependent variable and cannot reproduce the reported 80%-plus fits. The net-operating-assets return denominator is specifically PPE plus current assets minus current liabilities; it is not an arbitrary vendor ROIC field or a denominator averaged across years.

Two printed inconsistencies require attention. Table captions describe enterprise value/sales as market capitalization plus long-term debt over sales, omitting current debt, whereas Appendix B adds D34. Appendix B labels leverage's numerator “total liabilities” but assigns D9, which elsewhere denotes long-term debt. Thus the economic label and item number disagree. A reproduction should compare the stated total-liabilities ratio with the literal D9/D216 implementation and identify the variant used. Neither discrepancy can be resolved from the PDF alone.

No information lag is applied to turn the accounting tests into a tradable forecast. Annual financial statements are matched to the fiscal year ended in the calendar year. Next-year sales growth is explicitly a subsequent realization. These are cross-sectional homogeneity tests using available research data, not claims that every regressor was public at a portfolio formation date. Missing R&D treatment is also not specified sufficiently to assume all missing expenditure values are zero.

## Regression design and inference

For classification $c$, let $g_c(i,t)$ identify firm $i$'s industry. Form an equal-weight industry mean for each month for returns, and each year for the annual variables. The test equation is

$
x_{i,t}=\alpha_t+\beta\bar x_{g_c(i,t),t}+\epsilon_{i,t}.
$

Estimate OLS separately by sample year and classification. Return regressions pool the firm's monthly observations within the year; the table reports firm-month counts. For example, the 1994 GICS return test has 17,191 firm-months; 2001 has 17,399. Counts differ across classifications because the five-member requirement and classification availability produce different eligible groups. There is no documented common-intersection sample forcing each scheme to use identical observations.

The industry mean is defined over all included firms in the group, including the dependent-variable firm. This generates mechanical fit: a firm's own outcome is part of its regressor. The problem is more pronounced for small groups. It also means the regression is not an independent-peer forecast. A leave-one-out peer mean is a useful extension, but should be reported separately from the paper's design.

Adjusted $R^2$ is computed for each year, then averaged over eight years for returns or seven years for other outcomes. The main inference compares the time series of annual differences between GICS and a competitor. With $T$ annual differences $d_t$, the natural reconstruction of the stated two-tailed t-test is

$
t=\frac{\bar d}{s_d/\sqrt T}.
$

The authors report 10%, 5%, and 1% significance levels. They do not document a serial-correlation correction, alternative bootstrap, or familywise adjustment across the many outcomes and schemes. With only seven or eight annual observations, those conventional significance labels should not be interpreted as high-precision universal rankings. Cross-sectional firm count is not the degrees of freedom for this annual-difference comparison.

There is no train/test split, rolling estimation window, tuned classifier, or future-return forecast. The partition definitions come from external systems; the evaluation is contemporaneous explanatory fit. A researcher extending this to risk forecasting must add a prospective information set and out-of-sample loss criterion.

## Principal results with units

Table 3 reports average adjusted return $R^2$ of 22.9% for SIC, 24.2% for NAICS, 22.6% for FF, and 26.3% for GICS. The GICS advantages are 3.4, 2.1, and 3.7 **percentage points** relative to those competitors, significant at 1%, 5%, and 1%, respectively. These are not percentage returns or alpha estimates.

GICS beats SIC and FF in all eight years and NAICS in seven. The exception is 1998, when NAICS fits 31.9% versus GICS 31.2%. The gap is particularly large around the technology boom: in 2000 GICS fits 27.8%, against SIC 20.0%, NAICS 21.7%, and FF 21.1%. Figure 2 shows separation widening late in the sample for returns; the paper warns that a similar time trend is not significant for most other variables. It would overstate the evidence to claim GICS is improving over time on every financial outcome.

Table 4 gives the broader comparison:

| Outcome | SIC adjusted $R^2$ | NAICS | FF | GICS |
|---|---:|---:|---:|---:|
| Price/book | 18.2% | 19.1% | 18.8% | 23.3% |
| Enterprise value/sales | 31.5% | 32.7% | 33.6% | 37.4% |
| Price/earnings | 13.7% | 14.1% | 12.7% | 15.0% |
| Return on net operating assets | 18.3% | 19.8% | 20.0% | 20.9% |
| Return on equity | 9.7% | 10.8% | 8.6% | 11.4% |
| Assets/sales | 86.2% | 81.7% | 82.9% | 87.2% |
| Profit margin | 40.9% | 41.9% | 40.5% | 42.7% |
| Leverage | 19.6% | 21.3% | 17.9% | 17.8% |
| Analyst long-term growth | 32.8% | 33.7% | 33.5% | 41.9% |
| Next-year sales growth | 12.4% | 13.2% | 12.0% | 16.1% |
| R&D/sales | 42.5% | 51.9% | 52.7% | 64.2% |

GICS's advantage in price/book is 4.2 points against the nearest competitor, about 22% relative to NAICS's fit. For enterprise value/sales its advantage against FF is 3.8 points, significant only at 10% before simulation adjustment. For price/earnings, GICS's differences from SIC and NAICS are not significant at conventional levels. Greater mean fit does not mean statistical dominance in every pairwise comparison.

Long-term forecast growth and R&D have particularly large differences: GICS gains 8.2 points on the best competing growth classification and 11.5 points on the best competing R&D classification. Next-year sales-growth fit improves by 2.9 points over NAICS. These outcomes support relevance beyond price-based measures, though the study does not quantify how much improved peer fit would improve a specific valuation or earnings-management estimator.

Leverage is the major aggregate exception. NAICS fits 21.3%, compared with GICS 17.8%, a 3.5-point advantage significant at 1%. SIC also beats GICS by 1.8 points, significant at 5%. The authors suggest that production technology and capital intensity may better capture financing patterns. This is an interpretation, not a separately estimated causal mechanism. They recommend adding leverage directly as a control when it is central to the research question.

## Monte Carlo control for partition mechanics

Different category counts and group sizes can generate different fit even under economically random assignments. To test that explanation, Section 5.3 preserves each scheme's number of categories and the number of firms in every category, randomly reallocates eligible firms to those group slots, estimates the same regression, and repeats the process 500 times. The mean simulated adjusted $R^2$ is a scheme-specific benchmark.

Define the corrected comparison as actual fit minus the average simulated fit:

$
\widetilde R_c^2=R_{c,actual}^2-\frac1{500}\sum_{b=1}^{500}R_{c,b,random}^2.
$

Table 5's caption verbally describes the subtraction in the reverse direction. Its numerical columns and the surrounding text clearly implement actual minus simulated; for SIC returns, 22.9 minus 14.5 equals 8.4. A replication should follow that arithmetic rather than the erroneous caption.

Random return partitions still explain approximately 14.4%–14.5%, partly because market-wide return commonality survives arbitrary grouping and because the firm's own return enters its group mean. Revised return fits are SIC 8.4%, NAICS 9.7%, FF 8.1%, and GICS 11.9%. GICS's corrected leads are 3.5, 2.2, and 3.8 points. Thus category mechanics do not explain the principal return result.

For price/book, simulated fits are 3.9%, 4.4%, 3.1%, and 3.9%; revised fits are 14.3%, 14.7%, 15.7%, and 19.4%. For R&D, GICS's simulated fit is 6.4% and revised fit 57.8%, versus FF's 5.2% and 47.5%. The corrected GICS R&D advantage against FF remains 10.3 points and significant at 1%.

Not every conclusion is unchanged in strength. Revised enterprise-value/sales fit is 33.5% for GICS versus 30.5% for FF, with the reported significance disappearing. Revised net-operating-assets-return fit is 16.5% for both GICS and FF to displayed precision. NAICS retains a leverage advantage. These details favor interpreting the adjustment outcome-specific rather than declaring uniform domination after correction.

The simulation's random seed, exact sampling code, and complete per-year simulated distributions are not supplied. The annual-difference t-tests treat the mean simulated fit as constant rather than propagating its Monte Carlo uncertainty. The correction addresses category-count and size effects under this null; it is not an out-of-sample validation or a correction for every source of endogeneity.

## Size dependence and competing explanations

Table 6 shows the broadest GICS advantage among S&P 500 firms. Return fit is 40.6%, versus 34.5% SIC, 35.4% NAICS, and 35.9% FF. Price/book fit is 37.0%, versus 24.1%, 27.9%, and 30.1%. GICS even leads leverage in this subsample at 29.4%, though its 1.7-point difference from NAICS is not significant. Its R&D fit is 72.5%, against FF's 60.3%.

Midcap return fit is 36.3% for GICS, versus 28.8%, 29.9%, and 29.7%. Thus the headline “most pronounced among large firms” is a broad pattern across outcomes, not a claim that every individual gap is largest in the S&P 500. The midcap return gap versus SIC, 7.5 points, exceeds the corresponding large-cap gap. Midcap net-operating-assets return and leverage provide exceptions to GICS's leading average fit.

Small-cap return fit is 25.1%, versus 22.5%, 23.8%, and 22.0%. The 1.3-point advantage against NAICS is not significant. NAICS is better for small-cap enterprise value/sales, 41.6% against GICS 37.6%, and leverage, 24.5% against 20.5%. SIC slightly exceeds GICS on assets/sales. Yet small-cap R&D is a strong GICS result: 74.0%, versus the best competitor FF at 45.9%. A blanket statement that all small-cap effects are weak would miss this substantial exception.

The authors offer two possible explanations for size patterns from discussions with classification specialists: smaller firms often have one clear business line that production-based classifications handle adequately, and GICS categories were developed primarily around larger businesses. Neither mechanism is separately identified statistically. Centralized assignment and financially oriented categories are plausible explanations of GICS's overall advantage, not experimentally isolated effects.

Analyst perceptions are another concern, especially for forecast growth and valuation. GICS category design uses market context, and analyst perceptions may affect some dependent variables. Interviews led the authors to distinguish analysts influencing taxonomy design from assigning specific firms. Results for realized sales, R&D, and operating ratios make a purely forecast-bias explanation less persuasive. They do not fully eliminate endogenous classification or shared information effects.

## Replication sequence and limits

First reproduce the historical universe, code levels, and archived classification fields, retaining an audit flag for every current-code substitution. Resolve the December membership timing conflict and the erroneous release date. Next build the accounting variables and document the enterprise-value and leverage alternatives. Apply dependent-variable-specific trimming and minimum group sizes, preserving each scheme's actual sample count rather than assuming an identical universe.

Then form inclusive equal-weight group means and reproduce annual OLS adjusted fits and their averages. Compare annual GICS-minus-competitor differences using the stated small time-series sample. Finally reproduce the 500 random reallocations at fixed category sizes and the actual-minus-random correction. Only after matching that design should extensions introduce leave-one-out peers, common samples, lagged public information, or prospective predictions.

The paper supports better matched controls and more informative peer benchmarks; it does not measure the effect on realized portfolio PnL, trading costs, turnover, or capital requirements. Its expected benefits for discretionary-accrual tests, valuation models, and analyst studies are applications motivated by the evidence, not completed replications of each downstream model. Its U.S. index sample and early GICS vintage also limit extrapolation to microcaps, foreign issuers, and later classification regimes.

The practical takeaway is to treat industry taxonomy as an empirical modeling choice. GICS is the strongest general-purpose partition in this historical comparison, while leverage and several small-cap outcomes justify additional controls or alternative partitions. Correct vintage, peer construction, and field definitions are necessary before attributing a change in residual performance to an economic anomaly rather than a change in the benchmark itself.
