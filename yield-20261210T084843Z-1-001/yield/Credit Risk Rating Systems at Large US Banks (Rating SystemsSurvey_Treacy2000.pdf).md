# Credit Risk Rating Systems at Large US Banks

William F. Treacy and Mark Carey, *Journal of Banking & Finance* 24 (2000), pp. 167–201, PII S0378-4266(99)00056-4. [Source PDF](<../../Finance/Rating SystemsSurvey_Treacy2000.pdf>). All thirty-five pages, including Tables 1–2 and Figures 1–4, were read. Printed page references equal PDF page plus 166. Statements about banking practice and regulation describe the study's historical setting, not present-day rules.

## Why this matters

A credit grade is useful only if its economic meaning is clear and its assignment process preserves that meaning. A statistical model cannot reliably turn an ambiguous mixture of default probability, recovery prospects, and administrative concern into a precise portfolio-loss input. Treacy and Carey show how the architecture and operation of internal ratings respond to the uses made of them, and how new uses can undermine the reliability of existing grades.

The paper's contribution is a detailed institutional study of large banks' internal systems, supplemented by an early aggregation of commercial-loan quality on an agency-equivalent scale. It does not estimate a new default-prediction model, optimize an economic-capital formula, or identify a causal effect of one rating-system design on realized losses. Its explanatory framework is that design should fit business mix and function, while controls must address the incentives created by rating-dependent decisions.

For quantitative implementation, the important distinction is between identifying a risk category, calibrating that category to a probability or loss rate, and using that calibrated quantity in a decision. Changes to pricing, compensation, approval rules, or capital charges can change staff behavior and thus the effective meaning of historical grades. A time series of unchanged grade labels is not automatically a time series of unchanged risk definitions.

## Research design and scope of evidence

The authors review internal reports and credit-policy documents from the fifty largest consolidated US bank holding companies. They interview senior personnel and other relevant institutions at more than fifteen major organizations and consult Federal Reserve examiners. Interviewed banks span size and practice, but relatively advanced internal systems are disproportionately represented. The text distinguishes observations about the fifty-bank document sample from percentages applying only to interviewed institutions.

The study also obtains mappings from internal grades to agency categories for twenty-six banks. Those institutions account for more than 75% of aggregate banking-industry assets at year-end 1997. Internally rated loans generally account for 50–60% of their total loans; consumer exposures, which rarely receive these judgmental ratings, are outside much of the analysis. Thus the mapped portfolio is not all assets or all loans at these banks.

There is no published bank-by-bank panel, interview transcript set, random sampling protocol, response model, or formal hypothesis-testing design. The article reports institutional patterns, descriptive counts, and author interpretations. Exact reproduction of its survey percentages or aggregate portfolio requires the confidential documents and mappings, which are not included. It is possible to reconstruct the aggregation method and the logic of the design choices, but not to refit a disclosed statistical experiment.

The relevant exposures include commercial and industrial loans, commercial real estate, leases, financial-institution and sovereign counterparties, commitments, and some derivatives-related credit exposure. The authors explicitly set aside loan-equivalency questions such as how much of an undrawn commitment will be drawn before default. Therefore the paper does not supply a complete exposure-at-default model or a universal conversion rule from commitments to expected dollar losses.

## Loss concepts: borrower probability, facility severity, and expected loss

The article distinguishes probability of default, PD, from the fraction lost if default occurs, called LIED. The latter corresponds to loss given default in more common terminology. PD is usually attached to the obligor; LIED is specific to the facility because collateral, guarantees, seniority, and structure affect recovery.

For a specified horizon and exposure basis, the expected loss rate is

$
\operatorname{EL}=\operatorname{PD}\times\operatorname{LIED}.
$

Here LIED should be interpreted as expected loss severity conditional on default. With that definition the product is an expectation decomposition, not an assumption that an unconditional loss severity is independent of default. A dollar calculation for a fixed funded exposure $E$ would be $E\,\operatorname{PD}\,\operatorname{LIED}$. Random drawdowns, discounting, recoveries over time, and exposure–default dependence need additional modeling not provided in this paper.

Banks generally use one borrower PD for practical purposes, although the authors acknowledge that strategic selective default can make default events differ across obligations. A lower facility expected loss does not necessarily imply a safer borrower. For instance, strong collateral can lower severity while leaving the obligor's probability of financial distress substantially unchanged.

About 60% of interviewed banks use one-dimensional facility ratings, and about 40% use two-dimensional systems. The authors characterize many single scales as approximately EL-based because collateral and structure influence the assigned grade. Some banks describe those same scales as primarily PD-based. The conflict is substantive: a mixed scale can be operationally useful while remaining ambiguous as a quantitative input.

In the traditional two-dimensional setup, the first grade represents borrower creditworthiness, approximately PD. A second facility grade starts from the borrower grade and is adjusted for better or worse recovery conditions, making it approximately an EL grade. The scales typically have the same number of categories. This is not yet the preferred explicit PD-plus-LIED architecture; it records PD and a combined expected-loss assessment.

Table 1 illustrates this system using a common 30% LIED. Borrower PD values of 0.1%, 0.3%, 1%, 3%, 6%, 20%, 60%, and 100% map to EL rates of 0.03%, 0.09%, 0.30%, 0.90%, 1.80%, 6%, 18%, and 30%. The numbers are an example, not estimated default frequencies for the fifty-bank sample. The table's first virtually riskless grade has zero PD and zero EL by construction, not a statistical proof that such a class can never default.

The authors prefer separate borrower-PD and facility-LIED scales. EL can then be calculated explicitly. This avoids hiding two different judgments inside one facility number and allows recovery forecasts to be evaluated against observed defaulted-facility outcomes. In a PD–EL system, limits on how far facility grades may differ from borrower grades can restrain optimism, but also prevent genuinely low-severity facilities from receiving an accurate EL classification.

## Administrative classifications are not another loss concept

All interviewed banks have a Watch mechanism and can identify the regulatory problem categories then called other assets especially mentioned, substandard, doubtful, and loss. All but two of the fifty banks incorporate corresponding regulatory grades directly into their scales. The two exceptions identify those assets through other procedures because the administrative categories do not fit their preferred risk concepts.

Watch status can trigger monitoring even when risk is not unusually high—for example, while a potentially important ownership change is pending. About half the interviewed banks use a Watch grade; others attach a flag or keep a separate list. A rating scale that mixes quantitative risk with monitoring priority can produce changes unrelated to a change in PD or severity.

This motivates storing risk estimates separately from administrative status. That separation follows the article's conceptual argument; it is not a claim that the sample universally maintained such separate fields. Treating all Watch changes as default-risk migrations would confound information about management action with information about economic loss.

## Granularity, concentration, and comparability

The number of Pass grades ranges from two into the low twenties. The median is five, including a Watch grade where present. Among the ten largest banks the median is six and the minimum four. Figure 1 covers forty-six banks with available information: four have one to three grades, thirteen have four, nine have five, thirteen have six, three have seven, and four have eight or more.

Identical numeric labels across banks do not mean identical risk. Even within a bank, increasing the number of labels provides little benefit if most exposures remain in one class. Figure 2 reports forty-five relevant institutions; sixteen, approximately 36%, assign at least half their rated balances to one grade. The figure measures concentration in the largest grade, not the share in the riskiest grade.

Business mix affects where discrimination is valuable. Banks focused on large corporate lending tend to devote more grades to investment-grade borrowers; middle-market lenders spread grades more evenly. The reported median large-corporate system has four investment-grade and two riskier categories, whereas the median middle-market system has three and three. These are interview-based patterns, not an optimal universal allocation of grades.

The economically important range is nonlinear. Table 2 gives historical one-year Moody's default rates of 0.13% for Baa, 1.42% for Ba, and 7.62% for B over 1970–1995. S&P's different 1981–1994 sample gives 0.25% for BBB, 1.17% for BB, 5.39% for B, and 19.96% for the CCC/CC/C grouping. The two agencies' samples and definitions differ, so their frequencies are not interchangeable estimates with a common denominator.

A weighted average numeric grade can therefore misstate portfolio risk. In general,

$
\sum_g w_g\operatorname{PD}_g
\ne\operatorname{PD}\!\left(\sum_gw_gg\right).
$

Grade labels are ordinal and their implied PD relationship is highly nonlinear. The same warning applies to EL. The paper says some banks knowingly use an average grade only as a mix indicator, not as a quantitative loss measure. A portfolio report should retain distributions or calibrated loss quantities rather than infer risk from arithmetic on labels alone.

Adding finer categories costs more and increases legitimate disagreements. Splitting existing grades with plus/minus modifiers can preserve shared understanding better than replacing the entire scale. There is no theorem here that more grades always improve discrimination; excessive granularity can exceed raters' and reviewers' ability to make reliable distinctions.

## Assignment, approval, and monitoring processes

Ratings are normally assigned or reaffirmed during underwriting or credit approval. The grade influences approval limits and the number or seniority of required signatures, while approvers review the grade itself. Larger or riskier exposures usually need more approval. The person assigning the original rating generally monitors the credit and recommends changes, except where troubled assets transfer to workout or specialist units.

Responsibility varies. Roughly 40% of interviewed banks put primary responsibility with relationship managers; around 15% use credit staff for all initial ratings; about 20% use partnerships; and about 30% divide responsibility by exposure size or business. These approximate descriptive categories are not presented as a precisely additive population partition, and their sum should not be forced into 100% by inventing revised figures.

Relationship managers can have better and more timely information about smaller customers, making duplication by credit staff expensive. Independent credit specialists are more economical for large exposures and can improve consistency across a concentrated set of sophisticated borrowers. Genuine independence requires separate reporting and performance incentives tied to credit quality rather than sales volume or transaction profitability. Merely placing a credit person inside a business unit does not guarantee that independence.

Judgment is central. Raters assess debt service, cash flow, leverage, interest coverage, management, financial-reporting reliability, industry position, access to finance, country risk, facility structure, and unusual liabilities. Ratios are compared with industry norms rather than fed into one universal linear formula. Smaller firms can receive riskier grades despite good current ratios because their access to external finance and saleable spare assets is limited.

Written grade definitions are usually short and do not specify all factor weights. Much of the operative meaning is learned through experience, mentoring, and comparison with previously rated credits. A few banks use more structured forms or grids. The study does not disclose a reproducible scorecard with numerical cutoffs and coefficients for each borrower type; manufacturing such a formula would misrepresent its findings.

About three-quarters of interviewed banks consider statistical PD models and at least half consider available agency ratings. These usually serve as inputs or checks rather than determine ratings mechanically. The stated reasons for caution about models are qualitative factors, heterogeneous borrower classes, limited estimation data, and uncertainty about performance before a sufficiently long experience accumulates. These are the institutions' contemporary assessments, not a present-day empirical comparison of human judgment with modern statistical methods.

## Reviews and incentive conflicts

The article identifies three review layers: ongoing monitoring by the responsible rater, scheduled periodic review, and independent loan-review inspections. Routine reviews are commonly quarterly or annual. Loan-review units examine business units over cycles of roughly one to three years, sampling disproportionately from higher-risk credits while generally trying to include loans from each lender.

Independent loan review usually has final authority over grades and serves as the institution-wide interpreter of rating meaning. Reviewing similar borrowers together, such as within one industry, helps detect inconsistent assignments. Cross-industry and cross-business comparisons remain necessary because local consistency does not guarantee a common risk scale across the bank.

At almost all interviewed institutions, an individual two-grade discrepancy prompts discussion; isolated one-grade disagreements may be tolerated. Patterns of one-grade optimism within a unit can nevertheless trigger action. With only four to six Pass grades, a two-grade tolerance can span substantial economic risk. An unchanged label after review is not an independently measured statement that the PD error is small.

Interviewees report changes to approximately zero to 10% of reviewed loans, apart from major disruptions such as mergers or scale redesigns. A low override rate does not establish that review is unnecessary: anticipation of review can itself maintain discipline. Conversely, the sample does not provide an experimental estimate of review's effect on loss rates. The authors argue that reducing review on the basis of few observed errors can weaken long-run consistency.

Two uses of ratings create opposing pressures. When ratings govern monitoring and approval discipline, staff may defensively place ordinary credits near the riskiest non-Watch Pass category to avoid being caught underrating a future problem. That compresses the distribution and reduces risk differentiation. When ratings determine loss charges, allocated capital, relationship profitability, and compensation, staff have incentives to rate favorably because lower measured risk improves apparent profitability.

Introducing risk-sensitive profitability measures produced some upgrades and more disagreements at interviewed banks. The article gives no controlled before/after sample, quantified treatment effect, or causal estimate of opportunistic upgrading. Its mechanism is nevertheless concrete: the rating is simultaneously an input to measurement and a determinant of the rater's economic incentives.

Those incentives can change when the system's use changes, even if its written definitions do not. Historical default rates calibrated under one compensation regime may not map unchanged to labels assigned under a new regime. External regulatory reliance can create an additional conflict between the bank as a whole and outsiders, which internal separation of sales and credit does not necessarily resolve.

## Quantification and cycle-sensitive mapping

Judgmental assignment rules do not automatically yield numerical PD or LIED estimates. Calibration requires linking grades to actual outcomes and checking consistency across assets and time. For PD, one natural estimator is a grade-level default frequency using all performing and defaulting exposures classified at the start of a specified horizon. LIED estimation additionally needs defaulted-facility losses and recovery histories. The source discusses such concepts, but does not impose a unique weighting, censoring, or estimation formula.

Most banks lack sufficiently detailed historical data. Aggregate losses by business line are not enough: one needs original grades, migrations, borrower and facility characteristics, and outcomes. Mergers can make predecessor data incomparable or destroy accessible histories. Recovery studies may be easier because defaults are few enough for manual file review, but PD estimation requires denominators including nondefaults. No model can repair an absent denominator simply from a file of bad loans.

Mapping internal grades to agency grades is a partial substitute for own history. Banks use common rated borrowers, comparisons of typical financial characteristics, and judgment. Circularity arises if agency ratings determine internal ratings and the resulting agreement is then used as independent validation of the internal scale. Rated large companies also may not represent unrated middle-market borrowers, and loan recoveries can differ from bond recoveries.

The paper characterizes bank systems as assessing current-condition risk over one or a few years and agency systems as seeking stability through normal cycles, using stress-oriented assessments. These differing philosophies imply different migration and default patterns. A current-condition scale can migrate strongly as the economy changes while maintaining more stable PD within each grade; a more stable agency grade can exhibit greater cyclical variation in its realized default rate.

Consequently, mapping at one stage of the cycle and attaching a long-run agency average can produce significant errors, especially in high-risk Pass grades. The authors say inferred PD can differ by several percentage points depending on mapping choices. The detailed numerical example is in their separate 1998 article and is not reproduced in this source; the note does not import it as though it were available here.

The comparison with agencies is institutional, not an assertion that public ratings are infallible or immune to issuer incentives. The source emphasizes agencies' broader external audiences, committee review, published criteria, and longer default histories, while banks tailor private systems to their own decisions. Its optimistic claims about reputational discipline are arguments in the article, not statistically established elimination of rating bias.

## Reconstructing the aggregate 1997 loan-quality profile

For each of twenty-six banks, take outstanding internally rated loans by grade and the bank-supplied mapping to agency categories. Assign balances to agency-equivalent categories, then aggregate dollar balances. For agency category $k$, the intended calculation is

$
w_k=\frac{\sum_b L_{b,k}}{\sum_b\sum_jL_{b,j}}.
$

It is exposure-weighted across banks, not an average of bank percentages and not a count of borrowers. The article does not publish every mapping, treatment of internal bands straddling several agency grades, or raw $L_{b,k}$. Mappings vary in precision, with some distinguishing agency modifiers and some only broad categories. The resulting profile is explicitly described as a crude first approximation.

Figure 3 places about half the rated balances below investment grade and about 65% in BBB/Baa or BB/Ba, near the investment-grade boundary. The visually largest category is BB/Ba, around 40%, followed by BBB/Baa around the high twenties. Those chart readings are approximate; the source's text gives the aggregate half and 65% figures. They do not imply that half of all banking assets are low quality, because the denominator is internally rated loan outstandings in the selected banks.

The authors apply 1997 S&P grade default frequencies and a common 30% LIED. The implied expected annual portfolio loss is

$
\operatorname{EL}_{\mathrm{portfolio}}\approx0.30\sum_kw_k\operatorname{PD}_{k,1997}
\approx0.20\%.
$

They compare this with actual commercial-loan net charge-offs near 0.21% in 1997, using relevant Call Report loan categories. They explicitly say this agreement is not proof that their inferred distribution is representative. It matches one aggregate moment in one year using external probabilities and an assumed common severity; materially different grade mappings can produce a similar aggregate result. Charge-offs and a cohort's eventual default losses are also not identical accounting-timing objects.

Figure 4 groups banks into major syndication agents, smaller institutions with under \$25 billion of total assets, and remaining regionals. Approximate below-investment-grade rated-balance shares are 45%, 75%, and 60%, respectively. The ordering is descriptive and could reflect business mix and mapping differences. It does not establish that smaller banks are undercapitalized, have worse risk-adjusted performance, or bear excessive risk.

No default-time dependence, correlated loss simulation, migration matrix, maturity adjustment, or tail-capital confidence level is fitted in this aggregation. The portfolio profile is an input description. It cannot be used by itself to reconstruct an economic-capital or credit-VaR model.

## Uses of ratings and the authors' design recommendations

Nearly all sampled banks report problem-grade balances internally; about 80% also report Pass-grade distributions. The latter can reveal gradual changes in risk mix before loans become troubled. Reports are less informative when most exposures occupy one category or when numeric grades are averaged without respecting their nonlinear loss content.

The article describes historical reserving practices, profitability analysis, pricing guidance, compensation, and potential securitization or regulatory uses. Its quoted reserve percentages and regulatory-capital rules belong to that historical discussion. They are not presented here as current requirements. For profitability, the important mechanism is that a better grade lowers assigned EL and often allocated capital, increasing measured profit and potentially compensation. The paper does not give a universally applicable formula for reserve adequacy, capital allocation, or a fair loan spread.

Its eleven recommendations can be organized into four connected design choices. First, define explicit borrower PD and facility LIED, with enough—but not excessive—grade granularity for the business. Second, document criteria and individual decisions more thoroughly, use independent credit staff where economically feasible, and review comparable borrowers together while maintaining consistency across asset classes. Third, quantify grade risk with participation beyond the modeling team, compare multiple external references carefully, and warehouse complete grade histories, characteristics, nondefault observations, and losses. Fourth, preserve underwriting and monitoring functions while accommodating new analytical and external uses, recognize the new incentives those uses create, and avoid imposing one identical internal scale on every bank.

These are the authors' judgments, explicitly not Federal Reserve policy statements. They do not specify a mandatory universal grade count or an operational scoring algorithm. The central architectural prescription is clarity of risk concepts and accountability for their use, with local scales permitted to differ when functions differ.

## What can be implemented and what remains unreported

A reader can reconstruct the conceptual data architecture: obligor identity and dated PD grade; facility identity and dated severity assessment; separate Watch and administrative fields; rating-assignment and review provenance; borrower and facility characteristics; exposure balances; default events; and recovery/loss outcomes. This is a practical reconstruction of the paper's requirements, not a published database schema. It supports calibration, migration analysis, comparison of raters, and aggregation without conflating distinct quantities.

The source does not disclose the complete confidential bank sample, interview timing and questionnaires, raw grade distributions, bank-specific cutoffs, exact PD horizons, outcome definitions, all agency mappings, or uncertainty intervals around reported proportions. It cannot support replication of each institution's rating assignment from a set of financial statements, nor a causal claim that adopting its recommendations reduces defaults by a particular amount.

The durable lesson is that a risk label is produced by an organizational process as well as a measurement rule. Moving that label into more consequential pricing, capital, and compensation applications raises the demands on calibration and changes incentives to manipulate it. A useful quantitative implementation therefore needs a defined loss concept, a documented horizon, comparable historical data, and controls capable of preserving the meaning of the input. The study provides a detailed account of why those conditions were often missing and why a more elaborate downstream model alone could not supply them.
