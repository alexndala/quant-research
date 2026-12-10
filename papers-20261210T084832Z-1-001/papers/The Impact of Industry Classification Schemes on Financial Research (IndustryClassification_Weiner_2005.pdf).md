# The Impact of Industry Classification Schemes on Financial Research

Christian Weiner, SFB 649 Discussion Paper 2005-062, December 20, 2005. [Source PDF](<../../Finance/IndustryClassification_Weiner_2005.pdf>). All 52 PDF pages were read, including Tables 1–10; the last three pages are the series catalogue. Printed page number equals PDF page number minus one after the cover. This is distinct from Kahle–Walkling's 1996 industry-classification paper and Bhojraj–Lee–Oler's 2003 comparison, both discussed as earlier work.

## Why this matters

Industry labels are research inputs, not uniquely defined economic facts. They determine which companies are excluded, which residuals count as industry adjusted, which firms are used as valuation peers, and whether a segment appears to trade at a diversification discount. The same nominal SIC code system can yield different peer groups when vendors assign different codes or supply different historical vintages.

Weiner's distinctive contribution is to combine a multi-vendor classification audit with two valuation experiments. One compares classification levels and the tradeoff between narrow, small groups and broad, heterogeneous groups. The other builds an artificial peer taxonomy by clustering value drivers, then compares median multiple-valuation errors against established industry systems. The paper thereby separates the number of categories from the economic similarity of the firms actually assigned to them.

Its practical result is conditional: intermediate SIC levels generally work well for its valuation exercise, while GICS and direct value-driver matching are competitive. It does not establish a universally best industry system for return prediction, risk modeling, or causal controls. Several data counts and descriptions conflict internally, and the clustering benchmark uses market-value information. Those limitations matter for reproducing the study and prevent interpreting its errors as clean out-of-sample valuation forecasts.

## Classification systems, vendor assignments, and historical vintages

The main sources are U.S. companies in Compustat and Worldscope. Compustat supplies SIC, historical SIC, GICS, and NAICS; Worldscope supplies SIC, Worldscope Industry Groups, and Dow Jones classification. The Fama–French 48-industry mapping is derived from each vendor's SIC codes rather than independently assigned to each company. Value Line is described in the taxonomy review but is not a main empirical classification sample.

The SIC hierarchy uses one through four digits, with more digits narrowing the group. NAICS uses two through six digits. Historical GICS uses two-, four-, six-, and eight-digit categories. Worldscope Industry Groups use two or four digits; the Dow Jones code is supplied at a single subgroup level in this dataset. These structures and counts belong to the study's early-2000s vintage and must not be replaced with current taxonomies while retaining the old interpretation.

SIC and NAICS provide a formal category structure, while vendors map firms into it. Principal-business assignments often rely on revenue or sales, but GICS also uses earnings and market perception. The paper illustrates the assignment issue with Texaco: Worldscope places it in crude petroleum and natural gas, Compustat in petroleum refining. Both can be defensible descriptions but lead to different comparable companies. Vendor identity is therefore part of an empirical variable's definition.

The data audit distinguishes current and historical fields. Compustat current SIC is a 2004 fiscal-year-end classification; historical SICH spans 1985–2004 with 136,325 company-years. Current SIC covers approximately 21,000 companies. Annual SPGIC covers 1994–2004 with 63,338 company-years; current NAICS covers 19,217 companies, and historical NAICSH supplies 68,484 company-years. Coverage availability is not the final matched valuation sample.

Worldscope uses historical SIC field wc19506 and current SIC wc07021, with 101,016 historical company-years and 15,117 current-code firms in the reported extraction. Current Worldscope Industry Group wc06011 covers 15,399 firms, and Dow Jones wc07040 covers 9,779. The paper associates firm assignments with net sales/revenues wc01001. Historical comparisons start in 1985 where appropriate, but specific exercises later use 1990–2002 or 1994–2002. A reproduction must maintain separate samples for each table rather than reuse these headline counts everywhere.

Historical code availability also differs across vendors and taxonomies. In the final valuation comparison, if a dated code is missing the author uses the last available information; Worldscope Industry Group and Dow Jones codes are static 2002 values. The text does not fully distinguish backward filling from forward carrying when a system did not yet exist. GICS and NAICS columns printed before their stated coverage starts therefore are not necessarily historical assignments available to an investor at those dates.

## Classification use in the research literature

The bibliographic audit examines 1995–2003 articles in AER, Journal of Accounting and Economics, Journal of Accounting Research, Journal of Finance, and Journal of Financial Economics. The procedure identifies whether a classification is used, its system/provider, its level of detail, and one or more purposes. Categories include comparable selection, sample restriction, industry dummies, industry effects, distribution, diversification, and international use.

The broad finding is that industry classifications are frequent in empirical finance and accounting, overwhelmingly using Compustat SIC in this sample. Table 2 Panel B reports Compustat SIC shares of 92%, 96%, 91%, 85%, and 79% for the five journals respectively. These percentages describe the classifications identified in that audit, not the universe of all possible economic industry uses. The manuscript does not provide an article-level coding dataset or an inter-coder reliability protocol.

There are substantive reporting conflicts. The text initially describes four journals but lists five; its total article counts and some annual percentage denominators do not reconcile cleanly. The introduction quotes purpose shares of 34% for sample restrictions and 31% for comparables, whereas Table 3's displayed averages are 40% and 27%. The table also reports industry dummies 8%, industry effects 12%, industry distribution 8%, diversification 4%, international use 6%, and other 4%. Multiple purposes are allowed, so these need not sum to 100%.

The useful conclusion is the prevalence and varied roles of the input. Exact journal-level prevalence estimates should be independently recoded before use as precise bibliometric findings. The paper's approximate claim that about 30% of leading-journal studies use classifications is contextual evidence, not a necessary parameter in the valuation model.

## Distribution of companies across categories

Table 4 describes U.S. coverage in 2002, separately by system and level. Worldscope SIC has 8,711 firms across 752 occupied four-digit categories, median three firms per category, mean eleven, and a maximum of 452. At three digits it has 327 groups, median eight, mean 26, and maximum 1,050. The move to broader categories sharply increases potential peer counts while sacrificing specificity.

Compustat SIC has 7,515 firms and 424 occupied four-digit groups, with median nine, mean seventeen, and maximum 435. At three digits it has 270 groups, median 11.5 and mean 27. Thus identically named four-digit SIC systems differ considerably in occupied-category counts and group sizes. A five-peer requirement can remove very different observations depending on vendor, even before accounting variables are joined.

GICS has 9,337 firms and 123 eight-digit categories, median 41 and reported mean seventy. At six digits, 59 groups have median 96 and reported mean 148; at four digits, 23 groups have median 308. NAICS has 19,217 firms in 1,010 occupied six-digit categories, median five and mean eighteen. These are not equal-cardinality samples. Differences in within-group dispersion can reflect universe composition as well as taxonomy.

Some Table 4 means do not equal the reported number of firms divided by occupied groups. For example, the Worldscope Fama–French row has 8,711 firms and 48 categories but a printed mean 344, while their ratio is about 181.5. The main prose also interchanges descriptions of narrow and broad levels. These contradictions cannot be corrected uniquely without the underlying data. Reproduce the counts from raw records, retain the source's table as a reference, and avoid using its inconsistent averages as algorithm inputs.

The economic tradeoff is plausible independently of those transcription problems. A very narrow category yields few peers and unstable median multiples; a very broad category mixes business models. But neither category count nor balanced group size is itself a statistical criterion for superior valuation. The later experiments are needed to evaluate the effect on the chosen task.

## Concordance statistic and what it actually measures

The reference partition is Compustat four-digit SIC. Match firms across systems on CUSIP, retain the intersection with valid codes, and for each reference industry $i$ count how its $f_i$ matched firms distribute across categories $g$ of a comparison system. Equation (1) defines

$
C_i=\sum_g\left(\frac{n_{ig}}{f_i}\right)^2.
$

For a reference group distributed as 40, 20, 20, 10, and 10 firms across comparison groups, $C_i=0.26$. Using all shares rather than only the largest match distinguishes this measure from a modal-overlap percentage. Restricting to the matched intersection prevents missing coverage alone from being treated as a category mismatch.

The measure is a within-reference-group concentration index. It is directional and does not penalize merging several distinct reference industries. A comparison scheme putting every firm into one giant category would yield one for every reference group. Similarly, the Compustat-derived Fama–French mapping yields one because each four-digit SIC category maps wholly into one FF category. That does not mean FF48 and four-digit SIC are equivalent partitions or equally useful valuation taxonomies.

For a finite number of occupied categories, the minimum is not literally zero: it is $1/K$ under a perfectly even split into $K$ categories. Singleton reference groups necessarily score one. The paper reports averages across reference industries but does not fully specify all weighting and small-group conventions. A replication should distinguish an equal-industry average from a firm-weighted average and provide reverse-direction or symmetric partition diagnostics as extensions.

Table 5 shows Worldscope SIC concordance falling from 0.79 in 1990 to 0.46 in 2002. GICS is approximately 0.83–0.84 in 1994–1998, drops to 0.64 in 1999, and is 0.64 in 2002. Worldscope-derived FF falls from 0.92 to 0.72; NAICS falls from 0.79 in 1997 to 0.76 in 2002. Dow Jones and Worldscope Industry Groups are 0.54 and 0.55 in 2002. Counts of matched reference industries also change substantially.

These statistics describe assignment fragmentation relative to one reference scheme. They do not establish that a more concordant system is more economically correct. The sharp GICS transition coincides with changing coverage, and the paper does not isolate taxonomy change from sample entry. Its recommendation to substitute NAICS for GICS when seeking Compustat-SIC correspondence is a correspondence recommendation, not the later valuation ranking.

## Homogeneity and temporal stability

For 2002, the homogeneity exercise requires valid codes and six financial characteristics: ROA as EBIT/total assets; leverage as total debt divided by market equity plus total debt; annual price return; log total assets; log sales; and market equity/book equity. For each characteristic and category, calculate the cross-sectional standard deviation, then take the median of those standard deviations across categories. Despite Table 6's title “Variance analysis,” the displayed values are standard deviations, not variances.

At Compustat SIC four digits, median within-category dispersion is 0.143 for ROA, 0.844 for annual stock return, 0.247 for leverage, 2.181 for log assets, 2.151 for log sales, and 0.648 for market/book. At two digits the corresponding ROA and return dispersions rise to 0.306 and 1.546. Six-digit NAICS gives 0.117 and 0.689, while eight-digit GICS gives 0.446 and 1.521. Those figures favor fine classifications for this particular within-sample dispersion calculation, not necessarily for valuation after peer scarcity is considered.

The paper reports little variation in leverage dispersion across levels, roughly 0.229–0.293, but very large differences for ROA, price returns, and market/book. No comprehensive outlier trimming or singleton-standard-deviation convention is specified. Small denominators and tiny groups can materially affect such metrics. Because available universes differ by system, a matched-common-universe homogeneity comparison would be an additional robustness test, not what can be assumed from the table.

Temporal analysis counts classification changes, treating a move away and back as two changes. Table 7 reports no-change shares of 54.12% for Worldscope four-digit SIC, 74.65% for Compustat four-digit SIC, and 81.51% for Compustat eight-digit GICS. Thus observed at-least-one-change shares are 45.88%, 25.35%, and 18.49%. Broader groups are more stable: the no-change share reaches 83.10% at one-digit Worldscope SIC and 92.40% at two-digit GICS.

The caption gives 1994–2002, while prose elsewhere calls GICS coverage five years. GICS firm-year counts are 27,053 in the table and 37,053 in the prose. The text both requires codes in every year and allows shorter histories. These unresolved sample definitions prevent exact reconstruction of the change rates. The general warning survives: using the current label throughout a long panel can misclassify earlier economic activity and erase genuine industry transitions.

## Multiple valuation: sample restrictions and formula

The first valuation exercise uses separate system-specific U.S. datasets: 1990–2002 for SIC and 1994–2002 for GICS. It requires identifiers, year, total debt, EBIT, total assets, and market equity. Fiscal year-end must be calendar year-end, and the company must have only one stock type. Market price is observed on the last trading day of April in year $t+1$, associated with accounting year $t$.

Historical SIC is preferred, with static SIC substituted if historical information is missing. Exclude absent or non-four-digit SIC, SIC 9999, and financial firms in 6000–6999. GICS requires a valid eight-digit code. The resulting samples are 35,807 firm-years for Compustat SIC, 50,009 for Worldscope SIC, and 18,110 for GICS. Over 1994–2002, the SIC counts are 29,130 and 41,209. These distinct samples complicate direct system rankings unless one separately matches firms.

The source's enterprise value is $EV_i=MV_i+Debt_i$, without a cash subtraction. It is therefore not a modern net-debt enterprise-value definition. For peer set $C_i$, estimate

$
\widehat{EV}_i=EBIT_i\,\operatorname{median}_{j\in C_i}\left(\frac{EV_j}{EBIT_j}\right),\qquad
APE_i=\left|\frac{\widehat{EV}_i-EV_i}{EV_i}\right|.
$

The prose occasionally calls the denominator observed market value, but the formula is enterprise value. Preserving that distinction matters. Treatment of zero/negative EBIT, near-zero denominators, missing debt, duplicate securities, and target-firm exclusion from its own peer set is not fully stated. A leave-one-out implementation is sensible but cannot be attributed to the source without qualification.

For SIC, evaluate four-, three-, two-, and one-digit peer definitions; for GICS, eight, six, four, and two digits. Table 8 counts which level gives each firm's smallest error and separately reports average errors by level/year. Winning the largest number of firm-level contests differs from minimizing a single aggregate error; a level can win many small contests and lose a few large ones. This table is also different from Table 10's explicitly median absolute errors.

In 2002, Worldscope SIC three-digit peers give the lowest error for 1,254 firms, compared with 970 at four digits, 771 at two, and 951 at one. Its reported average errors are 0.36, 0.38, 0.38, and 0.37 respectively when ordered by three/four/two/one digits. Compustat SIC three digits wins for 1,253 firms and has average error 0.37, compared with 0.42, 0.39, and 0.40 at four/two/one digits. For GICS, four digits wins for 669 firms with error 0.36, versus 0.39 at eight digits, 0.37 at six, and 0.40 at two.

Across years, three-digit SIC generally performs best by the count criterion; GICS six digits is stronger in much of the 1990s and four digits in 2000–2002. The source interprets this as the group-size/homogeneity tradeoff. It is not evidence that three digits is optimal for every valuation multiple, market, or future period, and no independent period is reserved to select that rule prospectively.

## Value-driver clustering benchmark

The artificial taxonomy is constructed separately each year using Compustat firms with sales growth, ROA, leverage, and log total assets. Standardize the characteristics by a z-transformation so their different scales do not dominate Euclidean distance. If $z_i$ is a standardized four-vector, the firm distance is $\|z_i-z_j\|_2$. The source does not fully specify the standard-deviation denominator, winsorization, or handling of extreme standardized observations.

Start with one company per cluster and apply agglomerative hierarchical Ward clustering. The stated within-cluster objective is the sum of squared deviations of standardized characteristics from cluster means. In a standard Ward implementation, the increase from merging $A$ and $B$ is $n_An_B/(n_A+n_B)\|\bar z_A-\bar z_B\|^2$; select the smallest increase at each step. This formula makes the named method executable, but software variants, tie handling, and whether the author's implementation minimizes incremental rather than absolute merged dispersion must be checked against code that is not supplied.

The decisive missing input is the stopping rule or dendrogram cut. The author discusses validity and group size but does not give a reproducible numerical selection criterion. Table 9 reports 82 groups from 1,057 firms in 1990, 153 from 1,893 in 1994, and 156 from 2,115 in 2002. The 2002 median cluster size is thirteen, mean 13.6, minimum one, maximum fifty, and standard deviation 8.9. These reported group counts can be used as conditional replication cut points; doing so recovers an output constraint, not the undisclosed procedure that selected it.

Singletons are particularly consequential. Conventional systems in the benchmark comparison must provide at least five peers: start at the finest classification and broaden until the minimum is reached, up to the entire market. The artificial clusters are used without that adjustment. If the target remains in its own peer set, a singleton would produce zero error mechanically; if removed, it would leave no peers. The PDF does not resolve this. The benchmark's advertised advantage must therefore be checked under explicit common leave-one-out and minimum-group rules.

Leverage is another important limitation. Its market-equity-plus-debt denominator contains the enterprise value being estimated. The clustering benchmark therefore uses information related mechanically to the valuation target. This can be legitimate for explanatory grouping, but it is not an independent forecast of an unobserved market value from purely accounting inputs. Replacing leverage with a book-based measure or lagged point-in-time inputs would be a new, more restrictive validation exercise.

## Benchmark performance and interpretation

Table 10 reports median absolute valuation errors. The artificial benchmark has errors 0.21–0.24 during 1990–1997, rises to 0.26 in 1998, 0.30 in 1999, and 0.31 in 2000, then is 0.29 in 2001–2002. An error 0.24 means a median absolute deviation equal to 24% of observed enterprise value; it is not a 24% stock-return loss or trading profit.

The table's average benchmark-minus-system differences are −2.5 percentage points for Worldscope SIC, −8.5 for Worldscope Industry Groups, −6.5 for Dow Jones, −3.2 for Compustat SIC, −3.0 for NAICS, and −2.3 for GICS. Thus GICS is closest on this reported average, while the broader proprietary Worldscope/Dow Jones groupings are farther away. The prose gives 8.5 for Dow Jones as well, but the table says 6.5; retain the table and flag the discrepancy.

The benchmark is not uniformly best. In 1996 Compustat SIC has median error 0.23 against benchmark 0.24; in 1998 and 2001 GICS has 0.25 and 0.28 against benchmark 0.26 and 0.29. The source flags some differences with t-test significance stars, but does not fully specify the pairing, exact underlying statistic for inference on median summaries, or clustering across repeated firms. The stars should not be recast as fully documented robust tests of median differences.

Higher errors around the technology bubble are a reported temporal pattern, not an identified bubble effect. Sample composition, accounting behavior, and taxonomy coverage change too. The final comparison also includes backfilled/static labels and different history lengths. An operational replication should first match each table's disclosed construction, then re-estimate on identical firm-years with dated labels, common peer exclusions, and explicit treatment of loss-making companies.

The main usable lesson is to audit the assignment source, label date, category level, group size, and peer construction jointly. Direct clustering can help organize financial similarity, but its valuation advantage here is conditional on incompletely specified stopping and peer rules and access to market-value-based features. The paper motivates stronger research design around industry inputs; it does not make a static industry code, a reported concordance score, or a retrospectively selected cluster partition a universal economic truth.
