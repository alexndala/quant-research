# The Impact of Industry Classifications on Financial Research

Kathleen M. Kahle and Ralph A. Walkling, *Journal of Financial and Quantitative Analysis* 31(3), September 1996, pp. 309–335.

Source: [IndustryClassification_KahleWalking_1996.pdf](<../../Finance/IndustryClassification_KahleWalking_1996.pdf>). The original basename spells the second author “Walking”; the paper's author is Walkling. The 31-page PDF includes a JSTOR cover, the complete article, and three pages of linked references. Article page 309 is PDF page 2, so printed page equals PDF page plus 307 for the article.

## Why this matters

A researcher's choice of industry-code vendor can change the sample, the control firm, and whether abnormal operating performance is detected. Two databases can both label a field SIC without assigning the same company to the same industry. This paper shows that the difference is economically consequential rather than merely a data-cleaning nuisance.

Its central experiment evaluates matched-firm research designs. Under the null, several matching rules have reasonably similar rejection behavior. Once known performance shifts are injected, industry-and-size matching, particularly with Compustat classifications, detects those shifts more often than size matching alone. Finer industry matches generally help, even though they produce less exact size matches. The paper therefore separates false-positive control from statistical power: a method can look well behaved under random assignments and still be poor at detecting a real effect.

For a quantitative researcher, the broad use is benchmark design. Residual profitability, leverage, valuation, and other operating anomalies depend on the peer definition. The study does not demonstrate a stock-return trading premium or prescribe a modern industry vendor. Its conclusions concern historical SIC implementations and simulated accounting-performance experiments.

## Distinct contributions and historical scope

The paper contributes three related investigations. First it documents disagreement between CRSP and Compustat SIC codes and changes in historical CRSP classifications. Second it quantifies how the source changes exclusions of financials and utilities and labels mergers horizontal or nonhorizontal. Third it conducts repeated simulated matched-control studies for six financial ratios, comparing code source, two- versus four-digit granularity, size-only versus size-and-industry matching, parametric versus nonparametric tests, exchange groups, trimming, and sample size.

The database-description claims apply to the early-1990s releases examined. In that setting Compustat supplied the most recent SIC classification, whereas CRSP provided a historical array. This is not a statement about present database capabilities. Applying today's historical Compustat fields or revised CRSP codes would be a new data-vintage experiment, not an exact replication.

## Why nominally identical SIC systems disagree

Government SIC definitions do not determine a unique primary code for every diversified listed company. Vendors make assignment decisions. A company with 40% of shipments in one four-digit business and 30% in each of two businesses sharing another broader industry can receive a primary four-digit code whose truncated two-digit code represents only 40% of its total activity. Thus truncating the chosen primary code need not identify the largest aggregated business division.

The authors describe CRSP's NYSE/AMEX sourcing through Interactive Data, S&P's Register, and SEC-related information, while noting that exact vendor practices were partly proprietary. Nasdaq supplied many codes at three-digit detail, and CRSP commonly appended a zero as the fourth digit. Compustat analysts examined annual-report or 10-K business descriptions and could use broader two- or three-digit codes to consolidate sparse categories or describe diversified firms. Compustat also used some proprietary codes not in the government manual. The same numerical digit count therefore need not imply equal business detail across vendors or exchanges.

A further conceptual warning is that the government's broad SIC divisions do not equal ten leading-digit bins. The divisions use two-digit ranges: for example, mining and construction share a leading digit, and wholesale and retail trade can be incorrectly combined or split by a one-digit rule. A researcher wanting government divisions should map their actual ranges rather than truncate mechanically.

The authors manually inspect 19 disagreements and find that even stated vendor assignment rules are not always followed. Penn Virginia provides an extreme example: its business spans coal, oil/gas, and investment activities, and multiple commercial sources place it in different industries. This inspection illustrates ambiguity; it does not establish a definitive ground-truth code for the whole sample.

## Classification disagreement, sample restrictions, and mergers

The 1993 cross-source comparison matches firms on CUSIP and requires available SIC codes. It contains 9,518 firms: 2,511 NYSE, 1,062 AMEX, and 5,945 other firms, predominantly Nasdaq but also OTC and regional listings. Compustat's latest code is compared with CRSP's code on the last trading day of 1993.

Overall agreement is approximately 21% at four digits, 50% at three, 64% at two, and 79% at one. Four-digit agreement is 39% for NYSE firms, 27% for AMEX, and 12% for the other group. Nasdaq's frequent three-digit-plus-zero construction is one reason fine-code agreement is low. The paper does not infer that disagreement alone makes one database incorrect.

Matching only common CUSIPs can understate disagreement. Merger-related identifier treatment differs across databases, and firms with changed business activities may be particularly likely to fail a simple match. Multiple share classes and multiple Compustat tape appearances introduce further complications; the paper provides examples but not a complete modern link-resolution algorithm.

For utilities, defined narrowly as SIC 4910–4939, Compustat identifies 174 firms and CRSP 181. Of the Compustat utilities, 15 are not utilities in CRSP; of the CRSP utilities, 22 are not utilities in Compustat. For financials, SIC 6000–6999, the corresponding counts are 2,473 and 2,636, with disagreement on 171 and 334 members. These are conditional disagreement rates with different denominators, approximately 9%/12% for utilities and 7%/13% for financials.

An implication derived from those counts is that the common utility intersection has 159 firms and the common financial intersection 2,302. This arithmetic helps distinguish membership changes from aggregate count differences. Excluding “all financials” using either vendor does not produce the same nonfinancial sample.

The merger exercise begins with 1,431 successful and unsuccessful W. T. Grimm acquisitions from 1982–1991, but only 201 bidder–target pairs have both vendors' codes. An acquisition is labeled horizontal when bidder and target codes agree at the selected digit level. At four digits, Compustat labels 60 horizontal and CRSP 31. CRSP reverses 39 of the 60 Compustat-horizontal labels; Compustat reverses 10 of the 31 CRSP-horizontal labels. The shared horizontal intersection is therefore 21, and the vendor-dependent labels differ on 49 of 201 deals. The 65% and 32% headline reversal rates refer to the conditional horizontal sets, not 65% of every acquisition.

Even coarser comparisons disagree: at two digits, horizontal counts are 98 versus 72, with 42 versus 16 reversals; at one digit, 116 versus 106, with 31 versus 21 reversals. This shows sensitivity of an operational same-code merger label. It does not separately classify vertical integration or prove that every different-code transaction is economically unrelated.

## Historical changes and look-ahead concerns

The historical comparison spans 1974–1993. Cross-vendor agreement generally declines when the latest Compustat code is compared with earlier CRSP history. In 1974 agreement is 19% at four digits, 43% at three, 56% at two, and 70.3% at one, against approximately 21%, 50%, 64%, and 79.3% in 1993.

Adjacent-year changes in CRSP codes are usually below 2%, with an approximately 10% change around 1985–1986 attributed to classification revisions. The conclusion uses a somewhat narrower “generally less than 1%” description; the safer reading is low ordinary annual turnover with an important revision-year exception. Low one-year turnover does not imply negligible long-horizon changes.

Table 3 reports 81.6% unchanged codes over 1974–1993 in the full endpoint sample and 76.7% in the common-vendor endpoint sample. Table 4 instead counts firms appearing at some time in the period: of 17,350 CRSP firms, 81.1% never change four-digit code, 15.5% change once, and 3.4% more than once. In the 9,697-firm common sample, only 75.9% never change. The two tables use different eligibility conditions, so their percentages need not coincide.

These results make code vintage part of the research design. A latest-code peer assignment may benefit from later business information. Compustat's stronger historical simulated power does not establish that using future classifications is acceptable in a prospective trading or causal design. The paper interprets its results as evidence that assignment quality can outweigh the disadvantage of missing historical codes in the tested experiments; it does not decompose that effect from all possible look-ahead influences.

## Simulation population and six outcomes

The repeated experiments use financial data from 1984–1993, approximately 40,000 valid firm-years depending on the variable. Exclude the year in which a firm changes fiscal year. Each outcome is its own eligibility and sampling experiment. Definitions use historical Compustat item numbers:

| Outcome | Formula |
|---|---|
| Operating return on sales | D13/D12: operating income before depreciation divided by sales |
| Operating return on assets | D13/D6: operating income before depreciation divided by assets |
| Leverage | $D9/(D9+D24\times D25)$: long-term debt over long-term debt plus equity market value |
| Asset turnover | D12/D6: sales divided by assets |
| Payout ratio | D21/D172: dividends divided by net income |
| Market/book | $(D24\times D25)/D60$ |

The operating ratios use income **before** depreciation, and asset turnover is sales/assets. These choices differ from many modern profitability fields and from studies using assets/sales. Leverage uses market capitalization in the denominator; it is not debt/assets or total liabilities/book equity.

The source reports deletion rules for price below one, shares outstanding below 10,000, sales below 10,000, assets below 10,000, negative payout, negative market/book, or negative leverage. It says restrictions apply to the relevant variable rather than deleting every firm globally. The PDF does not fully reconcile raw-field units and all these numerical cutoffs; its descriptive-table footnote even discusses firms with very low sales/assets. A replication must inspect the original data units and filtering code rather than assume “10,000” means 10,000 in a modern millions-denominated Compustat field.

Both untrimmed and trimmed distributions are tested. Trimming deletes the lower and upper 1% rather than clipping observations to those percentiles. Ties and natural zeros mean the retained count need not fall by exactly 2%; payout ratios have many zeros. The code for percentile interpolation, tie treatment, and matching after trimming is not supplied.

Descriptive statistics show why robustness matters. Untrimmed market/book has mean 3.925 and standard deviation 70.420; trimmed mean and standard deviation are 2.231 and 2.828. Untrimmed return on sales has mean −0.224 and standard deviation 6.173, versus trimmed mean 0.060 and standard deviation 0.519. These are ratio units, not percentages already multiplied by 100. For example, 0.060 represents 6% operating margin. Heavy tails can leave a mean-based test with poor power even when its false-positive rate is conservative.

## Reconstructing the repeated experiment

For each outcome, draw 50 valid firm-years with replacement from the 1984–1993 population. For every sampled observation, construct five alternative controls: the nearest-size firm regardless of industry; nearest size with the same two-digit Compustat SIC; same two-digit CRSP SIC; same four-digit Compustat SIC; and same four-digit CRSP SIC. These are five **different matching designs**, each supplying one comparison firm, not an average of five peer firms.

Size is year-end calendar market value of equity from Compustat. CRSP SIC comes from the historical array, while Compustat supplies its current code. The intended comparison is contemporaneous financial characteristics of the sampled firm and its matched control. Exact tie breaking, self-match exclusion implementation, duplicate control reuse, and how unmatched observations change each draw's effective size are not completely documented. Table 6 confirms that match counts can be below the nominal 50,000 across 1,000 replications.

For each matching rule, form outcome differences between sampled firms and controls and test no difference. Repeat 1,000 times. The source labels the tests a parametric t-test and nonparametric Wilcoxon test but does not supply enough implementation detail to identify all software options, zero/tie handling, or exact versus asymptotic Wilcoxon calculation. For a paired reconstruction, a natural t-statistic is $\bar d/(s_d/\sqrt n)$ and a signed-rank procedure applies to differences; these are implementation interpretations to verify, not code reproduced from the authors.

Under the null, no shift is added. Report rejection frequencies at nominal 1%, 5%, and 10%. A one-sided binomial test flags rejection rates significantly above the nominal rate at the 5% level. Low rejection rates are called conservative. Thus “well specified” in the paper often means no significant overrejection; it does not guarantee exact size equality.

For power, shift every sampled firm's outcome by $k\theta$ before comparing with its unchanged control, where

$
\theta=(Q_{0.75}-Q_{0.25})/8.
$

Table 8 uses $k=-2,-1,+1,+2$ at nominal 5%; Figure 1 extends to −4 through +4. Reported increments are 0.02 for ROA and ROS, 0.04 for leverage and payout, 0.13 for turnover, and 0.18 for market/book. A +2 increment therefore corresponds to about +0.04 ROA, or four percentage points, not a 4% proportional increase in ROA. The shock is a common additive location shift and not a model of an actual merger's heterogeneous performance effect.

The same full-sample increments are used in the exchange-specific experiments. Thus comparisons between NYSE/AMEX and Nasdaq power reflect both matching and different outcome dispersion. They are not automatically standardized to equal effect size within each exchange.

## What the null experiments actually show

Table 7 supports broadly comparable null behavior for size-only and industry-size controls, but there are exceptions. At nominal 5%, two-digit Compustat ROA t-tests reject 3.5% and Wilcoxon tests 5.1%; pure size matching rejects 4.1% and 5.0%. For ROS, two-digit Compustat t-tests reject only 1.6%, while Wilcoxon rejects 5.6%. Conservatism is especially visible in heavy-tailed outcomes.

Four-digit nonparametric tests sometimes overreject. Compustat ROA Wilcoxon rejects 6.7%, leverage 6.7%, and payout 6.5%, each flagged; CRSP ROA rejects 6.9% and market/book 6.4%, also flagged. The four-digit Compustat leverage t-test rejects 6.2% and is flagged. These cases qualify the broad statement that all procedures are well specified. A raw power advantage can partly reflect a larger actual test size, so an exact size-adjusted power comparison would be a useful extension absent from the paper.

With 1,000 independent simulation repetitions, the binomial Monte Carlo standard error at a true 5% rejection probability is approximately $\sqrt{0.05(0.95)/1000}=0.0069$, or 0.69 percentage point. This is a calculation for interpreting simulation precision, not an uncertainty interval reported by the authors. The repeated use of the same underlying finite database also limits interpretation of simulation precision as population uncertainty.

## Power results and the matching trade-off

Table 8 shows large gains for some outcomes. At +2 increments of sales/assets, the size-only t-test rejects 30.4%, the two-digit Compustat t-test 50.8%, and four-digit Compustat 64.0%. Corresponding Wilcoxon rejection rates are 34.9%, 76.6%, and 86.1%. Four-digit CRSP Wilcoxon rejects 71.5%. Thus both adding an industry restriction and choosing the code source can matter substantially.

For payout at +2 increments, size-only t-test power is 8.4%, two-digit Compustat 12.2%, and four-digit Compustat 15.2%. Wilcoxon power is 48.3%, 71.8%, and 83.5%. The dominant improvement here comes from a test less dominated by extreme ratio values, while industry matching adds further gains. Market/book at +2 increments has t-test rejection rates around 7%–8%, but four-digit Compustat Wilcoxon reaches 49.5%, compared with 29.9% for size-only Wilcoxon.

For ROA at +2 increments, four-digit Compustat Wilcoxon detects 63.4% versus CRSP 53.4% and size-only 37.7%. Yet the corresponding t-test is not uniformly best: four-digit CRSP rejects 24.9% versus Compustat 23.7%. For leverage at +2 increments, four-digit Compustat t-test and Wilcoxon powers are 51.7% and 55.3%, compared with size-only 40.5% and 40.4%. These examples show that the ranking is not identical in every outcome and direction.

Across 48 source-comparison cells, Compustat has significantly greater power in 13 parametric and 41 nonparametric cells; CRSP leads significantly in six and one, respectively. At two digits, Compustat wins 19 of 24 Wilcoxon comparisons; at four digits, 22 of 24. Finer codes improve Compustat rejection rates in 15 of 24 t-test and 21 of 24 Wilcoxon comparisons; CRSP improves in 17 and 19. These are reported cell counts, not independent discoveries, since experiments share outcomes, samples, and nested matching rules.

Tighter industry matching makes size matching less exact. For the ROS-eligible pooled sample, Table 6's median absolute market-cap difference is only \$0.04 million for unrestricted size matching, \$1.3 million for either two-digit industry design, and \$8.4 million for four-digit Compustat versus \$11.4 million for four-digit CRSP. Means are much larger because large firms and sparse industries create large gaps. The power gains therefore cannot be explained simply by four-digit matches being closer in size. The experiment trades size proximity for economic similarity.

## Exchange, trimming, and sample-size checks

Exchange-specific experiments restrict controls to the same broad exchange sample. The Nasdaq category also includes OTC and regional listings in the study's operational grouping. Differences in coding detail, firm size, maturity, and heavy tails motivate this split.

Table 10 illustrates the dispersion effect. For +2 increments of ROA, two-digit Compustat Wilcoxon power is 77.9% among NYSE/AMEX firms and 35.1% in the Nasdaq group. For ROS, corresponding powers are 59.9% and 30.1%. These shifts use the same full-sample scale. The difference should not be interpreted purely as better code quality for one exchange.

At two digits, Compustat is significantly more powerful than CRSP in 20 of 24 NYSE/AMEX nonparametric comparisons and 16 of 24 Nasdaq comparisons. Its parametric significant wins are six and three, while CRSP has two and four. The paper reports similar four-digit conclusions, with some underlying results available on request rather than printed. The detailed unavailable tables cannot be reconstructed exactly from the article.

Trimming 1% from each tail generally improves parametric power and also improves nonparametric power, while leaving the main source ranking intact. Increasing each simulated sample to 100 firm-years substantially improves Wilcoxon power across all six outcomes. Parametric power improves materially for only two outcomes identified in the text as leverage and sales; it remains below nonparametric performance. The source does not print every larger-sample or trimmed rejection frequency, so no complete numerical robustness grid is available here.

## Limits and practical use

A faithful replication needs the original database vintages, link and duplicate rules, unit-aware screens, contemporaneous control eligibility, exact test implementations, random seed, and treatment of unmatched observations. The paper identifies the major design dimensions but does not provide executable code. Its historical field limitations and some screening-unit ambiguities should be resolved before claiming an exact reproduction.

The simulated alternative is an additive shift in randomly selected firm-years. It does not cover endogenous event selection, clustering of actual events by industry and year, heterogeneous treatment effects, or selection on prior operating performance. Nor does the paper compare all modern matching methods, propensity scores, synthetic controls, or granular economic-exposure models. Nonparametric superiority in these heavy-tailed matched-ratio experiments should not be generalized to every statistical estimand; a signed-rank test and a mean test impose different distributional interpretations.

For new research, record the code source, date, digit mapping, peer-selection rule, and effective sample for every result. Evaluate both null rejection rates and power under alternatives relevant to the economic question. Preserve point-in-time classifications when future information is unavailable to the decision maker. The paper's strongest lesson is that benchmark quality affects sensitivity: industry controls that appear harmless under a null can materially change whether a real operating-performance shift becomes visible.
