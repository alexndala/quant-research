# An Investigation into the Use of Generalized Additive Neural Networks in Credit Scoring

D. A. de Waal, J. V. du Toit and T. de la Rey. The supplied manuscript does not establish a publication venue or formal date; the source basename dates it to 2005 and the references include work then in preparation. Source: [NeuralNets_deWaalduToitdelaRey2005.pdf](../../Finance/NeuralNets_deWaalduToitdelaRey2005.pdf). Page references below count the ten PDF pages.

## Why this matters

A conventional credit scorecard can miss a nonlinear association even when its coefficients are estimated correctly. The authors propose learning separate nonlinear transformations of the predictors, inspecting them, and then incorporating the transformed variables into the familiar scorecard workflow. The contribution is a bridge between an interpretable additive model and operational scorecards. It is not an unrestricted neural network with interactions, and the evidence does not establish an improvement in lending profit or in a future economic regime.

The paper's experiment is useful precisely because it exposes the consequences of preprocessing. Mean imputation, unusual observations, discretization and score cutoffs materially affect what appears to be a modeling gain. Reproducing only the network architecture would miss much of the experiment.

## Model and construction

Let $y_i=1$ denote a BAD account and $x_{ij}$ a predictor. An explicit reconstruction of the binary additive model in Section 2 is

$
\eta_i=\beta_0+\sum_{j=1}^{p}f_j(x_{ij}),\qquad p_i=\Pr(y_i=1\mid x_i)=\frac{1}{1+\exp(-\eta_i)}.
$

A univariate subnetwork can contain a direct linear connection and hidden neurons:

$
f_j(x)=w_{0j}x+\sum_{h=1}^{H_j}v_{jh}\tanh(a_{jh}+b_{jh}x).
$

The direct connection represents the linear effect; the hidden units represent curvature. Because each subnetwork sees one variable, there are no learned cross-variable interaction surfaces. Binary inputs can use direct connections without an unnecessary nonlinear subnetwork. A separate intercept and arbitrary component constants require an identification convention, such as centering each fitted component; the paper does not give the exact implemented convention.

The construction starts with a linear connection plus one hidden neuron for each continuous predictor. The linear coefficient and intercept can be initialized from the generalized linear model. Other neuron parameters are initialized from a normal distribution with variance 0.1. The initial continuous-variable subnetwork has four parameters: the direct coefficient, hidden intercept, hidden slope and output weight. Training maximizes the likelihood. Growth and pruning use partial-residual evidence or the AutoGANN procedure implemented in SAS Enterprise Miner. The paper cites the algorithm's companion description rather than reporting enough numerical detail to reproduce that software exactly: the optimizer, convergence tolerances, selection criterion, restart policy and complete stopping rule are absent. The illustrated model is deliberately limited in complexity and computing time, rather than claimed to be the globally best architecture.

For a nonlinear link, the intuitive residual $g(y_i)-\eta_i+f_j(x_{ij})$ is unsuitable when $g$ is the logit and $y_i$ is zero or one. The first-order working partial residual is instead

$
r_{ij}^{\mathrm{partial}}=f_j(x_{ij})+\frac{y_i-p_i}{p_i(1-p_i)}.
$

This is an interpretable diagnostic of the fitted component, not an additional observed response. Very small or large fitted probabilities magnify the working residual. A practical reconstruction therefore needs a numerical convention for extreme probabilities; the source does not report it.

## Data, preprocessing and comparator

The example contains 5,960 home-equity accounts, of which 1,189 are BAD, approximately 20%. These are applicants already granted credit. The design does not evaluate the unobserved outcomes of rejected applicants. The calendar period, institution, precise default or serious-delinquency horizon and outcome-labeling details are not supplied.

There are twelve original inputs: loan purpose REASON; six-category JOB; requested LOAN; existing mortgage balance MORTDUE; property VALUE; debt-to-income DEBTINC; years in present job YOJ; number of derogatory reports DEROG; number of trade lines CLNO; delinquent trade lines DELINQ; age of credit history in months CLAGE; and recent credit inquiries NINQ. The nominal split is 67% training and 33% validation. No oversampling is applied. The random seed, stratification and chronological separation are not reported, so this is not demonstrated to be a future-cohort test.

DEBTINC has roughly 20% missing observations. Mean imputation is used for interval predictors and other missing inputs are treated similarly. The manuscript does not establish that imputation statistics were estimated exclusively on training observations. It also does not describe a separate missingness indicator. These omissions matter because missingness itself can carry credit information and full-sample imputation can leak information across the split.

The logistic comparator uses stepwise selection with significance level 0.05. REASON and YOJ are removed; JOB becomes five indicators through $N-1$ coding. The model has fourteen explanatory coefficients plus an intercept, fifteen degrees of freedom. The authors intentionally omit conventional nonlinear transformations in this comparator so the nonlinear-model effect is visible. Consequently, the experiment compares GANN with a restricted logistic specification, not with a fully tuned scorecard or an equally flexible spline-logistic model.

Table 2 reports mostly linear GANN components. DEBTINC and DEROG are nonlinear; REASON and YOJ are deleted. The subarchitecture codes for DEBTINC and DEROG are four and two, respectively, and the model has 23 degrees of freedom. Those codes should not be translated directly into hidden-neuron counts without the software's architectural definition.

## Classification results and a source inconsistency

Tables 1 and 3 on PDF page 4 provide the validation counts:

| Model | False positives | False negatives | True positives | True negatives |
|---|---:|---:|---:|---:|
| Logistic | 43 | 282 | 111 | 1,532 |
| GANN | 80 | 140 | 253 | 1,495 |

Both validation rows contain 1,968 accounts, with 393 BAD and 1,575 GOOD outcomes. Calculated from those counts, BAD sensitivity increases from $111/393=28.24\%$ to $253/393=64.38\%$. GOOD specificity declines from $1532/1575=97.27\%$ to $1495/1575=94.92\%$. The reported classification therefore exchanges more false alarms for fewer missed BAD accounts. Without the classification threshold, loss matrix or a comparison at a common approval rate, the two confusion matrices alone do not isolate a pure discrimination gain.

The training table contains an internal error that should be retained as a qualification, not silently repaired. Logistic counts sum to 3,992, consistent with the full sample minus validation. The printed GANN counts, 165 false positives, 292 false negatives, 504 true positives and 3,101 true negatives, sum to 4,062. They cannot describe the same training cohort. Subtracting seventy from the last cell would reconcile the total, but that is an unsupported correction. The validation comparison above does not require making it.

The ROC figures support the authors' qualitative claim of improved separation, but numerical AUC estimates, confidence intervals and a formal test of their difference are not supplied. “Significant” improvement in the prose should therefore not be read as a reported significance-test result.

## What the fitted functions reveal

The partial-residual plots are part of the substantive result. On PDF page 5, the DEBTINC curve has a pronounced shape and an upward tail influenced by three unusual observations. The paper uses this example to warn against interpreting every learned bend as a stable economic effect. Sparse observations in an extreme region can dictate an apparently strong nonlinear relationship.

DEROG provides another warning. Mean imputation produces a value near 0.25 even though derogatory-report counts are naturally discrete. The resulting cluster influences the fitted function. Its curvature partly reflects an imputation convention, rather than evidence that a fractional derogatory report has a meaningful behavioral interpretation. An implementation should separately inspect missing accounts, the support of each raw predictor, and sensitivity to influential observations before exporting a transformation to a scorecard.

The remaining predominantly linear components show why additive networks can be more restrained than a generic multilayer network. The method can preserve a simple relation where the data do not justify curvature. Nevertheless, those component plots are conditional associations in an accepted-loan sample, not causal effects of changing an applicant characteristic.

## Export to scorecards and approval-rate evidence

The proposed operational step transforms each input through its estimated univariate component and then applies traditional grouping, weight-of-evidence and logistic scorecard procedures. The original group structure is largely retained for illustration; the grouping is not optimized. Rounding transformed split points to four decimal places can change LOAN group assignments. This is a numerical implementation issue, not a new economic signal.

For DEBTINC bands at 30, 35 and 40, the original score contributions are 96, 29, 82 and 54, whereas the transformed scorecard gives 106, 95, 84 and 22. The revised order is more consistent with a deterioration at high debt burden. The paper does not provide all conventions required to regenerate a production score: base odds, points-to-double-odds calibration, rounding, exact boundary handling and treatment of all exceptional inputs remain necessary decisions.

The gains tables on PDF page 9 permit a more comparable operating-point assessment than the separate confusion matrices. In the original scorecard, the highlighted row approves 1,516 accounts, 77.03% of validation, including 147 BAD accounts: cumulative bad rate $147/1516=9.70\%$. In the new scorecard, the highlighted row approves 1,483 accounts, 75.36%, with 113 BAD accounts: 7.62%. These are nearby, not identical, approval rates. Their printed bad rates differ by 2.08 percentage points, rather than a 2% relative reduction. The authors describe approximately 77% approval and a reduction of more than 2%; the table's precise operating points qualify that shorthand.

At the next new-scorecard row, approval reaches 1,613 accounts, 81.96%, including 161 BAD accounts, a 9.98% cumulative bad rate. This supports the more modest assertion that approval can rise from about 77% to about 82% at a similar observed bad rate. It does not establish equality of future expected losses, because exposures, recoveries, interest income and default timing are not modeled in this calculation.

## Reproduction limits and takeaway

A faithful reconstruction should preserve the accepted-loan sample, the reported split, imputation, intentionally untransformed logistic comparator, additive restriction and final scorecard discretization. It should then report validation ROC behavior and bad-rate-versus-approval curves, not merely classification accuracy at unspecified thresholds. The original data, exact split and AutoGANN settings are unavailable in the manuscript, preventing exact numerical replication from this document alone.

The strongest methodological takeaway is that a learned additive transformation can improve a conventional scorecard while keeping individual effects inspectable. The strongest limitation is that several favorable results depend on comparison choices and data handling. The evidence is one illustrative validation sample, with a restricted baseline and no economic cost function, future-period validation or demonstrated regulatory acceptance. A modern extension would need to distinguish those additional tests from what this source actually establishes.
