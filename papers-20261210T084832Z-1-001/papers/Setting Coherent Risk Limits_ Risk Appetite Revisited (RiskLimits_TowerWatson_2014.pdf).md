# Setting Coherent Risk Limits: Risk Appetite Revisited

Towers Watson, 2014, publication NA-2014-38941; no individual author byline. Third paper in the firm's risk-appetite series. [Source PDF](<../../Finance/RiskLimits_TowerWatson_2014.pdf>). All 20 PDF pages were read. Printed page 1 is PDF page 3; pointers below use PDF pages.

## Why this matters

A firmwide risk tolerance is useful only if operational decisions can be constrained in ways that keep the aggregate business within it. Local managers often control quantities such as insured property values by state, while the board cares about capital exhaustion or sustained underperformance. Those quantities are neither expressed in the same units nor linked by a constant universal multiplier.

This paper provides a concrete bridge: detailed catastrophe models generate exposure sensitivities, a fast model approximates the loss-distribution response to geographic growth, and a second approximation maps that distribution into enterprise capital allocation. The resulting tool supports local growth limits and ongoing monitoring. The selected plan is finally checked by running the full detailed models again.

Its contribution is an implementable architecture for risk-budget translation, not a newly estimated investment premium. The case is explicitly a stylized amalgamation of several clients. Neither the data nor fitted coefficients are supplied, so its business results are illustrative rather than independently verified outcomes of a named insurer.

## Tolerances, budgets, and limits

Enterprise risk tolerances specify unacceptable impacts, probability standards, and horizons across the business. Local limits constrain particular drivers, portfolios, products, or concentrations using quantities managers can observe. A limit on an individual's payment or underwriting authority can be a useful control without being the kind of enterprise-material risk constraint addressed here.

The paper distinguishes risk allocation from risk budgeting. Allocation measures the current contribution of drivers and business units to the requirement for an adaptive buffer. Budgeting is a management decision about desired future use of that capacity. A high allocation need not itself imply a breach, and a budget need not equal the current allocation.

The capital allocation grid is not physical segregation of capital. All capital may support all parts of the enterprise; the allocation attributes the need for the resource and potentially its cost. Row budgets can constrain a driver such as catastrophe; column budgets can constrain a business unit; cell budgets can constrain a specific combination. Management can retain more local flexibility by budgeting a unit's total rather than dictating every risk mix within it.

The rationale for local limits also includes model validity. A risk model representing equities by a diversified index ceases to be representative if a manager concentrates the allocation in a single issuer or sector. The operational limit prevents an exposure change that would invalidate the enterprise model's loss function, not merely an accounting overrun.

## ABC's mission and quantitative constraints

The 2014 ABC is a mutual commercial property-and-casualty insurer serving a North American niche. It has three regional underwriting units and one investment unit. It has allowed premium volume to shrink rather than write inadequately priced business in a soft market, but now sees continuing loss of scale and customers as a threat to its franchise.

This ABC is different from the publicly traded multiline insurer and banking-products provider in the 2013 first paper. The shared placeholder name does not identify one common underlying company or dataset. Their numerical tolerances should not be combined as if they were one calibration.

ABC identifies three mission requirements. Capital must support at least an A− rating and avoid regulatory intervention. The target buffer is the larger amount needed to keep modeled downgrade odds to at most one in one hundred and intervention odds to at most one in two hundred fifty. A separate performance tolerance requires an average annual return on surplus of at least 3% on a rolling five-year basis. Franchise preservation calls for at least 12.5% annual premium growth over the next three years; the company regards its growth buffer as already exhausted.

The text later discusses a four-year forward projection and an end-of-five-year growth-period budget. Those horizon descriptions are not reconciled in a full dated planning schedule. A reproduction should declare its horizon explicitly and should not infer that the three-year franchise target and every later figure cover identical dates.

The enterprise stochastic model organizes exposures by risk driver and business portfolio. Each driver has a loss function for each portfolio. Examples include interest rates, credit spreads, defaults, inflation, reserve and pricing estimation error, and catastrophe. Dependence among drivers and portfolios matters to the aggregate requirement. The source acknowledges omitted and unknown risks but supplies neither a joint distribution nor complete loss functions.

## Current allocation and concentration diagnosis

Figure 3 on PDF page 9 allocates a total capital requirement of \$996 million. Region totals are \$182 million, \$267 million, and \$459 million; investments contribute \$88 million. The underwriting subtotal is \$908 million.

| Driver | Region 1 | Region 2 | Region 3 | Investments | Total, millions |
|---|---:|---:|---:|---:|---:|
| Counterparty default | 3 | 3 | 2 | 0 | 8 |
| Credit spread | 0 | 0 | 0 | 9 | 9 |
| Asset default | 0 | 0 | 0 | 6 | 6 |
| Interest rates | 0 | 0 | 0 | 39 | 39 |
| Equities | 0 | 0 | 0 | 30 | 30 |
| Foreign exchange | 0 | 0 | 0 | 4 | 4 |
| Monetary inflation | 17 | 21 | 26 | 0 | 64 |
| Reserve estimation | 36 | 30 | 45 | 0 | 111 |
| Pricing estimation | 40 | 51 | 55 | 0 | 146 |
| Catastrophe | 86 | 162 | 331 | 0 | 579 |

Catastrophe consumes approximately $579/996=58.13\%$ of allocated capital and a much larger share of the upper loss layers. Figure 4 shows shares reaching 80% or more in higher layers. That difference matters: a driver responsible for frequent modest losses can be important near the bottom of the buffer while catastrophe dominates its remote-loss portion.

The initial analysis is gross of outward reinsurance. A net-of-reinsurance limit framework would require treaty attachment, limits, reinstatements, counterparty risk, and other terms; none are supplied for this exercise. Do not interpret the displayed gross allocation as a fully specified net capital charge.

## Allocation by percentile layer

The authors prefer attributing each layer of capital to the drivers capable of consuming it. An allocation focused on one VaR percentile can ignore drivers associated with losses elsewhere in the distribution. A tail-only allocation can similarly omit contributors to lower capital layers. Layer allocation attempts to reflect the entire resource available to absorb losses up to its chosen extent.

In a reconstruction, first retain scenario-level aggregate and component loss information. For each capital layer, identify scenarios reaching it and attribute potential consumption to contributing portfolios or drivers, then add contributions across layers. The paper explains this principle but does not print a complete mathematical allocation operator, treatment of negative contributions, discretization rule, scenario weighting, or smoothing convention. An implementation must supply and disclose these choices.

The source says the approach avoids dependence on the selected percentile in the way a single-percentile allocation does. This should be read as avoiding narrow attribution at one loss point, not a theorem that all capital allocations are invariant to the amount of total capital, the loss distribution, or the layer definitions. The paper proves no such invariance.

Capital cost allocation is the economic motivation, not equality of every driver share. Although greater balance can be attractive, the paper explicitly recognizes expertise, available instruments, and expected compensation as reasons to retain an uneven mix. It does not prescribe equal risk contributions as a universal optimum.

## From current risk to a growth budget

Management wants premium growth without making the existing catastrophe concentration worse. It sets a future catastrophe allocation budget at 50% of the total, below the current roughly 58%. The threshold is chosen after testing its feasibility, rather than imposed without considering attainable growth patterns.

A ratio constraint requires care. A falling catastrophe share can result from more diversified business, lower catastrophe losses, or growth in the denominator. It does not necessarily mean catastrophe dollars fall. To reproduce the decision, model both catastrophe allocation and total required buffer under each plan, and check the ratio and absolute enterprise tolerances together.

State total insured value, TIV, is the chosen local control. It is readily understood, already reported in operating systems, relevant to catastrophe exposure, and supplemented by local mapping controls addressing finer concentrations. TIV measures insured property values, typically based on replacement cost and coverage limits. It is not premium revenue, a claim estimate, or a probability-weighted expected loss.

The company seeks as much local growth flexibility as its risk budget allows. Some states can grow substantially; others must be held flat or even shrink. The paper describes this optimization verbally but does not specify a scalar objective, commercial demand constraints, state bounds, premium conversion, solver, or convergence criteria. Maximizing every state's growth simultaneously is a multiobjective description unless weights or another aggregation rule are given. A reproducing researcher must make those missing choices explicit.

## Stage 1: exposure growth to catastrophe distribution

The detailed catastrophe model requires property-level records and simulates thousands of events. A complete run takes several days. Repeating it for every geographic growth combination would make optimization impractical.

The first step is a baseline event file. Run the current in-force exposure set through the catastrophe models and save the loss for every event, together with a consistent event identity. Aggregate these into the baseline annual catastrophe loss distribution.

Next, for each state construct incremental exposures equal to 50%, 100%, and 150% of its initially planned growth. These percentages multiply planned incremental growth, not the entire existing property book. If planned growth were 10%, the three experiment levels would represent additions of 5%, 10%, and 15% of baseline exposure; this is an explanatory example, not an extra case datum.

The new exposures are generated by sampling existing property records and changing ZIP codes to target growth areas. This assumes that the incoming properties have characteristics similar to those already insured apart from location. It can fail if expansion changes building types, vulnerability, coverage, policy terms, or underwriting quality.

Run each incremental state exposure set through the same event library. Then use a spreadsheet to interpolate state-level event losses between the three growth levels, add them to baseline event losses, sum across states, and aggregate events into years. In explanatory notation,

$
\widehat L_e(g)=L_{e,0}+\sum_s\widehat{\Delta L}_{e,s}(g_s),
$

where $e$ indexes a common event, $s$ the state, and $g_s$ its growth rate. Event alignment preserves the fact that one catastrophe can affect several states. Independently sorting and adding each state's loss quantiles would generally destroy that dependence and is not the described procedure.

The annual aggregation still requires frequencies, event combinations, and any applicable policy structure. The source does not publish these inputs. Its description of losses being “convoluted into years” is not a unique stochastic annual-loss algorithm recoverable from the PDF.

Even the spreadsheet is considered too cumbersome for repeated decisions. A stratified sample of alternative growth strategies is therefore evaluated through it. Ten generalized linear models approximate distribution summaries as continuous functions of state growth rates: VaR and TVaR at 90%, 95%, 99%, 99.5%, and 99.9%.

Let $z_k(g)$ denote summary $k$. The first approximation layer is $\widehat z_k=f_k(g)$ for $k=1,\ldots,10$. This notation describes the architecture. The source does not identify the GLM family, link, regressors, interactions, coefficients, fitting sample count, stratification rule, or held-out error. “Good fit” is reported qualitatively, not through a reproducible statistical result.

## Stage 2: distribution summaries to allocated capital

A sample of catastrophe distributions with known geographic growth and summary statistics is run through the full enterprise model. The resulting catastrophe capital allocation is regressed on the ten summaries using multiple linear regression. Schematically,

$
\widehat K_{\mathrm{cat}}(g)=\widehat\beta_0+\sum_{k=1}^{10}\widehat\beta_k f_k(g).
$

This two-stage composition allows almost instantaneous evaluations of a candidate growth plan after the expensive training runs. It is an approximation to a fixed model and calibration, not an independent prediction that removes catastrophe-model uncertainty.

The paper does not state that ten tail summaries are universally sufficient for capital allocation. Different distributions can share those summaries yet differ in other features relevant to enterprise dependence and layer contributions. The fitted mapping is justified locally by the tested plans, with additional error possible outside their range.

Two approximation sources are identified explicitly: interpolation of event losses and fitting summary-response functions. The second regression adds another fitted mapping. The authors say errors are small in the case because event losses are approximately proportional to TIV and fits are good, but publish no RMSE, worst-case tail error, confidence interval, or number of validation cases. The selected plan is therefore rerun end to end in the full catastrophe and enterprise models as a final validation step.

## Numerical example in the tool

Figure 6 displays one input scenario with weighted TIV growth of 36.4%. Selected state growth rates include Florida 9.3%, Louisiana 10%, Illinois 53%, Minnesota 72.6%, Missouri 67%, and Texas 44%. Those figures describe the illustrated tool inputs, not a complete published optimal plan or a list of universal safe limits.

Its baseline and growth-distribution summaries, rounded here to millions, are:

| Level | Baseline VaR | Scenario VaR | VaR increase | Baseline TVaR | Scenario TVaR | TVaR increase |
|---|---:|---:|---:|---:|---:|---:|
| 90% | 86.771 | 121.113 | 39.6% | 153.594 | 203.721 | 32.6% |
| 95% | 122.998 | 167.315 | 36.0% | 205.740 | 267.174 | 29.9% |
| 99% | 250.918 | 323.210 | 28.8% | 371.872 | 465.157 | 25.1% |
| 99.5% | 317.561 | 400.156 | 26.0% | 463.541 | 573.909 | 23.8% |
| 99.9% | 557.336 | 684.149 | 22.8% | 720.853 | 860.675 | 19.4% |

The differing growth percentages across quantiles illustrate changing distribution shape; a single 36.4% scaling of all losses would not reproduce the table. VaR uses empirical percentiles in the source. The TVaR estimator and finite-sample treatment at the percentile are not fully specified.

After geographic optimization, the narrative reports premium growth above 50% with required capital rising from \$996 million to \$1,092 million, approximately 9.6%. These are planned model outputs, not realized operating results. The PDF does not supply every final state weight or the full optimized loss distribution needed to independently obtain that result.

Monitoring uses monthly actual TIV by state against the limits and the fast model's estimated catastrophe allocation against budget. Full catastrophe and enterprise reruns are not required for every routine report. The authors nonetheless call for stronger controls and governance than an uncontrolled spreadsheet, or explicit institutional spreadsheet controls.

## Extension: equity allocation under two simultaneous buffers

The second example tests equity investment against both capital and performance tolerances. Existing equity exposure is below 2% of the investment portfolio. A favorable preceding four years has created room above the minimum five-year average return-on-surplus target. The current performance tolerance is at most a one-in-twenty chance of losing \$175 million of surplus over the coming year.

Four alternatives invest \$150, \$250, \$350, or \$450 million in equities. The assumed incremental expected return is 400 basis points on the equity allocation, producing expected-income gains of \$6, \$10, \$14, and \$18 million. This is an assumed reward, not an estimated equity premium from a new sample.

| Equity strategy | Required capital buffer, millions | Required performance buffer, millions |
|---|---:|---:|
| Minimal equities | 964.9 | 160.1 |
| 150 million | 979.2 | 167.3 |
| 250 million | 989.1 | 172.4 |
| 350 million | 999.0 | 177.7 |
| 450 million | 1,009.1 | 183.1 |

Available capital buffer is approximately \$995 million. The two largest alternatives exceed that amount, and also exceed the \$175 million performance buffer. The \$250 million alternative remains within both printed thresholds, but management chooses not to exceed \$150 million and will revisit the analysis annually. Feasibility is not the same as a management mandate to use every remaining unit of risk capacity.

Equity risk's capital allocation rises from \$21 million in the minimal strategy to \$278 million in the largest alternative. Its performance allocation rises from \$15.9 million to \$41.4 million. A driver can be a small capital-risk contributor while already contributing materially to performance risk. The same exposure must therefore be tested against different buffers, not converted to one universal risk score.

Figure 8 has visible arithmetic defects. Its total performance percentage under the \$350 million alternative is printed as 200%, evidently inconsistent with a total share. The five printed component amounts under the \$450 million alternative sum to 183.1, matching that total, whereas other columns can differ by a tenth from rounding. The five capital components under the \$350 million alternative sum to 1,001.0, whereas its printed total is 999.0. That discrepancy is larger than rounding can explain. Both amounts exceed the approximately \$995 million available buffer, so the feasibility conclusion is unchanged, but the exact total cannot be repaired from the PDF alone. These errors should not be propagated as economic results. The minimal-equity capital total of 964.9 also differs from the earlier 996 allocation; the paper does not reconcile every baseline across the two examples, so those totals should not be assumed interchangeable.

## Reproduction requirements and limits

The architecture can be reimplemented with property records, target ZIP codes, event-loss files with shared event identifiers and frequencies, an annual aggregation engine, an enterprise stochastic model, and a declared layer-allocation rule. Preserve gross-versus-net treatment, business-plan horizon, exposure units, and the relation between TIV and premium. Fix random seeds for synthetic exposure generation and retain event-level outputs so differences can be audited.

What cannot be recovered from this source is the actual calibration: property data, catastrophe vendors and versions, blending weights, event frequencies, policy financial terms, enterprise dependence structure, layer-allocation formula, GLM specification, regression coefficients, optimization objective and bounds, or validation errors. The paper permits reconstruction of the workflow, not numerical replication of its hidden models.

A practical limitation follows directly from the construction: the fast approximation is credible only while exposure composition and risk relationships remain represented by its training cases. Shifts in property vulnerability, coverage terms, catastrophe assumptions, or enterprise dependence require refreshed detailed runs. Passing a monthly state-TIV check cannot establish safety under a changed model.

The main takeaway is the chain of accountability from a firmwide resource tolerance to local observable controls, with explicit approximation and final full-model verification. The quantitative examples show how geographically diversified growth and simultaneous capital/performance constraints can shape decisions. They do not prove universal optimality of a 50% catastrophe budget, a particular equity allocation, or the underlying catastrophe models.
