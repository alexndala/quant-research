# Aggregating predictions from experts: a review of statistical methods, experiments, and applications

Thomas McAndrew, Nutcha Wattanachit, Graham C. Gibson and Nicholas G. Reich (2021), *Wiley Interdisciplinary Reviews: Computational Statistics* 13(2), DOI 10.1002/wics.1514. The supplied file is the public-access author manuscript, available in PMC in March 2022. [Source PDF](<../../Finance/cdc_104812_DS1.pdf>). Page pointers below refer to its 38 PDF pages.

## Why this matters

Investment decisions often require combining forecasts from analysts, portfolio managers, external specialists and statistical systems. The practical question is whether an aggregation method extracts additional information or simply creates a more elaborate expression of shared beliefs. This review argues that the literature has not adequately separated two objectives: making an accurate forecast and producing a consensus that participants consider representative. An agreed distribution can support a decision without having established predictive accuracy.

The paper's original research is a structured literature search, article-level coding and analysis of methods and experimental designs. It does not propose a new forecasting estimator, run a financial backtest or estimate a pooled performance advantage for expert judgment. Its most useful contribution is methodological: expert information may help under sparse or changing data, but comparisons often fail to isolate that information from the ordinary benefits of ensembling. Simple pooling remains a demanding benchmark, while the evidence for more complicated weighting is much weaker on real forecasts than on simulations.

## Review question, search and screening

Section 3 specifies a Web of Science search performed on March 6,2019, restricted to English-language articles. The exact reported expression is `(expert* or human* or crowd*) NEAR judgement AND (forecast* or predict*) AND (combin* or assimilat*)`. This wording, spelling and proximity operator matter for reproduction. The review is not an exhaustive search of every model-averaging or ensemble-learning paper: it seeks studies eliciting expert judgments and combining them to predict natural phenomena or future events.

The authors deliberately do not impose an external definition of expertise during screening. They inherit each study's designation. That decision makes the sample broad but limits comparisons between expert populations. A study combining students, domain professionals and self-rated geopolitical forecasters can involve very different information and incentives even if all inputs are called expert judgment.

Two randomly assigned reviewers independently read each abstract and decide whether it is in scope. Agreement on inclusion advances the article; disagreements go to a randomly assigned third reviewer whose inclusion decision breaks the tie. Full texts are then allocated randomly among the coauthors for a detailed reading and a prespecified questionnaire. A full-text exclusion is possible after that review. Unlike abstract screening, the reported full-text stage is not described as independent dual coding of every article.

The search returns 285 articles. The narrative reports 50 agreed inclusions and 74 disputed abstracts, of which 17 are included by a third reviewer, yielding 67 full texts. Another 14 are excluded, leaving 53 analysis articles. The arithmetic is consistent if the other 161 abstracts are agreed exclusions and 57 disputes are rejected:218 total initial exclusions. Figure 1 instead labels 235 excluded while also showing 67 included from 285. Those displayed branches do not sum to 285. Use the narrative's reconciled flow and retain the figure discrepancy as a source qualification rather than silently accepting both counts.

For an exact rerun, preserve the original database export, database version and search date. Repeating the same query today would include later records and altered indexing. The manuscript provides a GitHub repository address for the article database and points to online supplementary coding sheets, but those sheets are not included within this supplied PDF. This note reconstructs the published protocol and aggregate results; it does not claim an independent audit of every underlying coding decision.

## Coding variables and text analysis

Table 4, PDF page 38, is the operational questionnaire. It records target identity; whether the target is categorical, continuous or a time series; whether experts received relevant data; domain terminology and definitions; model classes and covariates; novelty; Bayesian/Frequentist status; treatment of expert correlation; point versus distributional inputs; parametric/nonparametric status; changing or revisable information; existence of a comparative experiment; number of forecasters; number of forecasts; and evaluation metrics.

Categories are not exclusive. A study may combine continuous time-series forecasts, investigate both Bayesian and Frequentist methods or contain multiple model types. Unanswerable questions are missing rather than negative. Percentages must therefore use each item's reported denominator, not automatically 53. The unit is an **article**, not an independent dataset, forecasting tournament or forecast observation. Several articles can arise from the same project, an important distinction when interpreting repeated evidence.

For text analysis, tokenize abstracts, remove words in NLTK's English stop-word repository, and stem the remaining words using the referenced stemming procedure. Let $n_w(t)$ count occurrences of stem $w$ in year $t$, $N_t$ be all retained words in that year's abstracts, and $N_w=\sum_t n_w(t)$. Absent words receive zero counts. Rank stems by aggregate frequency and plot the top 5%; the paper also follows the 12 most common stems through time.

There is a normalization inconsistency: Section 3.2 describes an annual plot using $n_w(t)/N_w$, whereas Figure 4's caption and axis describe the fraction of all abstract words within each year, $n_w(t)/N_t$. These answer different questions. The former allocates one word's lifetime frequency across years; the latter measures its annual prevalence. Reproduce the figure with its stated annual denominator and record the methodological ambiguity unless the original code resolves it.

The analysis articles span 1992–2018 and 34 journals. The leading outlets are *International Journal of Forecasting* with four articles, *Reliability Engineering & System Safety* with three, and *Risk Analysis* and *Decision Analysis* with two each. Publication frequency increases sharply around 2010–2011. This is a pattern within the selected query and language restriction, not an estimate of growth in the entire forecasting literature.

“Expert,” “forecast” and “judgment” dominate word frequency partly because the search conditions select for them. The later appearance of probability-related stems suggests increased attention to distributional forecasts, but word counts do not directly measure method quality or causal changes in the field.

## Mathematical objects: forecasts and combination rules

Section 2 describes a model as a family of distributions $\mathcal M=\{P_\theta:\theta\in\Theta\}$. A point forecast is one target value; a probabilistic forecast supplies a distribution over possible values. A mean, median or mode can be extracted from a distribution, while a point mass is a limiting probabilistic representation. The appropriate point functional depends on the decision loss, so replacing a distribution with its mean can discard information essential to tail-sensitive decisions.

A combination rule maps inputs from $E$ models or experts into one forecast. Its parameters may be weights, regression coefficients or a more flexible function. Improving individual input quality, enlarging the expert pool and changing the combination rule are different interventions. A comparison that changes all three cannot identify which intervention improved performance.

The standard linear opinion pool, displayed on PDF page 13, is

$
f(y)=\sum_{e=1}^{E}w_e f_e(y),\qquad w_e\geq 0,\qquad\sum_e w_e=1.
$

Equal weighting sets $w_e=1/E$. For point forecasts the analogous combination is $\widehat y=\sum_e w_e\widehat y_e$. A weighted average of distributions is not the same operation as averaging quantiles. If $F=\sum_e w_eF_e$, its $p$-quantile solves $F(q_p)=p$ and generally differs from $\sum_e w_eF_e^{-1}(p)$. The review observes both practices, so an implementation must specify which object is combined.

A useful mathematical implication, rather than a new finding estimated by this review, is the mixture variance decomposition:

$
\mu=\sum_e w_e\mu_e,\qquad \operatorname{Var}_f(Y)=\sum_e w_e\{\sigma_e^2+(\mu_e-\mu)^2\}.
$

Disagreement between component means increases mixture dispersion. This helps explain why individually calibrated predictive distributions need not yield a calibrated linear pool. The review discusses overdispersion results from the cited forecasting literature; those results require their conditions and nontrivial differences between forecasts. Identical calibrated forecasts pooled together remain unchanged, so “necessarily miscalibrated” should not be read without qualification.

The manuscript also suggests that combining unbiased point forecasts can produce a biased result. Fixed normalized weights preserve unconditional unbiasedness by linearity of expectation. Bias can arise with misspecified constraints, estimated or outcome-dependent weights, conditional objectives or biased inputs, but it is not an automatic consequence of averaging unbiased forecasts. Keep this distinction when translating the review's informal historical discussion into code.

## Methods surveyed and what their parameters mean

Cooke's classical model uses experts' probabilistic responses to calibration questions with known outcomes to construct performance weights, possibly setting poorly performing experts' weights to zero using a threshold. Its motivation is externally assessed calibration rather than confidence or reputation alone. The review does not give a complete numerical specification for its calibration/informativeness scoring and threshold optimization, so it is not sufficient to reproduce a particular Cooke application without the cited primary method.

A supra-Bayesian method instead places a prior over the target or unknown state and treats elicited expert reports as evidence through a likelihood. The crucial ingredients are the likelihood of those reports conditional on the state and their dependence structure. Multiplying expert predictive distributions as if they were independent likelihoods is not the generic Bayesian solution, especially when experts share training data. The review describes Bayesian belief networks, beta-binomial models, mixtures and decision trees, with numerical integration sometimes needed for posterior forecasts.

One displayed variant uses outcome-dependent weights based on the probability that an expert observed information $D_e$ conditional on target $y$. The expression is schematically $\sum_e g(D_e\mid y)f_e(y\mid D_e)$. Unlike a convex pool with fixed normalized weights, this expression is not automatically a normalized density over $y$ without further conditions or normalization. The paper does not fully specify those conditions; it should be understood as a description of a cited model, not a ready-to-use density formula.

Regression combinations use expert forecasts as predictors, alongside statistical forecasts or other covariates. The review also describes judgmental bootstrapping and the Brunswik lens framework: regress an expert's judgment on observed cues to approximate the expert's decision rule. Its example is $y_e\mid x_e\sim N(\beta_0+\beta'x_e,\sigma^2)$. Residual variance may contain unmeasured intuition, but also noise, omitted cues and model misspecification; it does not identify useful intuition by itself.

Recent calibration methods reviewed include spread-adjusted linear pools, which transform component spreads before pooling, and beta-transformed linear pools, which transform the combined CDF. They address the calibration/sharpness tradeoff. The article names these families and their references but does not provide every fitting objective or constraint needed to reproduce a chosen estimator.

Stacking learns a generalizer from out-of-sample base-model predictions. A super learner in the review uses a convex combination chosen to minimize validation loss. For example, a reconstruction of this principle would solve

$
\widehat w=\arg\min_{w\in\Delta_E}\sum_{t\in\mathcal V}\ell\!\left(y_t,\sum_e w_e\widehat y_{e,t}^{\mathrm{OOF}}\right),
$

where $\Delta_E$ is the probability simplex and OOF denotes predictions generated without training on the scored outcome. This equation makes the described objective explicit; it is not a newly fitted experiment in this paper. Its theoretical guarantees are conditional and asymptotic, rather than a promise that every finite-sample ensemble beats every component.

## Quantitative results of the article audit

Table 2, PDF page 36, is the clearest source for counts and denominators:

| Characteristic | Yes / answered | Reported percentage |
|---|---:|---:|
| Categorical target |18/53|34%|
| Continuous target |36/53|68%|
| Time-series target |22/53|42%|
| Novel model or method |25/53|47%|
| Bayesian method |13/52|25%|
| Frequentist method |26/53|49%|
| Nonparametric model |13/52|25%|
| Parametric model |38/52|73%|
| Point estimates combined |30/53|56%|
| Predictive distributions combined |19/53|36%|
| Changing or revisable expert data |21/51|41%|

The prose rounds time-series prevalence to 40%, but the table gives 22/53 and 42%. Because categories overlap and some fields are missing, the rows must not be forced into a partition. A single percentage does not reveal whether the same articles provide the strongest comparative evidence.

Only 42% of articles reportedly use a formal forecast-performance metric, and 43% conduct a comparative experiment. The latter is defined as comparing at least two models using a formal metric. These nearby percentages are not fully reconciled in the narrative; avoid deriving exact experiment counts by rounding percentages alone. Three articles are described as conducting experiments without formal metrics, including absent or visual-only evaluation. Among articles evaluating forecasts, the paper reports 68% focused on points and 23% on probabilities, with two in neither category.

No analysis article reportedly uses the logarithmic score, despite its importance in the broader literature. Many studies elicit a density but evaluate only a point extracted from it. Such an evaluation cannot establish whether the remaining uncertainty distribution is accurate.

More than half the studies with elicitation counts use fewer than ten experts, and close to 80% of those reporting forecast counts have fewer than 100 forecasts. The plotted count distributions have fewer observations than the full 53-article analysis set; Figure 5's cumulative bars reach roughly 36 and Figure 6's reach 44. Thus “more than half” should retain its reporting subset rather than becoming a count of all 53 articles. Simulation-based studies dominate the largest sample sizes, with the Good Judgment Project a notable real-data exception described in the text.

The Good Judgment Project recruits approximately 2,000 participants over two years, using online geopolitical probability questions, self-rated expertise and performance feedback. Other examples include 452 forecasts from 17 PollyVote experts and 638 forecasts from 31 demand forecasters. Many repeated predictions from a few people increase the observation count without creating the same number of independent expert information sources.

## Evaluation metrics and experimental identification

Table 3, PDF page 37, collects aliases and formulas. For continuous outcomes $y_t$ and point forecasts $\widehat y_t$, use

$
ME=\frac 1 T\sum_t(\widehat y_t-y_t),\quad MAE=\frac 1 T\sum_t|\widehat y_t-y_t|,\quad MSE=\frac 1 T\sum_t(\widehat y_t-y_t)^2,\quad RMSE=\sqrt{MSE}.
$

ME measures signed bias, not overall accuracy. MAPE uses absolute percentage error and is unstable or undefined at zero outcomes. The review's table groups several percentage-error aliases together; signed mean percentage error and absolute percentage error should remain distinct in an implementation.

For binary events, the Brier score is $T^{-1}\sum_t(p_t-y_t)^2$, with lower better. Classification accuracy evaluates a discrete decision, often after thresholding, and discards probabilistic confidence. Interval coverage checks whether observations fall between specified quantiles, but wide intervals can achieve coverage without useful sharpness. Density comparison by counting which model assigns higher likelihood to each outcome also differs from averaging log likelihood: it ignores the magnitude of wins and losses.

The discussion recommends proper probabilistic scoring. For a continuous predictive density, negative log score is $-T^{-1}\sum_t\log f_t(y_t)$, with lower better. A model assigning zero density at a realized outcome receives an infinite loss unless a prespecified numerical convention is used. This is an explanatory formulation of the method discussed by the review, not a score computed on its article set.

Most comparative papers find an aggregate better than a single expert, but some individuals beat the aggregate and outlier forecasts can damage a simple mean. Median aggregation can improve robustness in those settings. Novel methods tend to beat simple rules in simulations, whereas real-data gains are often comparable to simpler aggregation. The review does not report a meta-analytic effect size, uncertainty interval or universal ranking of methods; these are qualitative patterns across heterogeneous studies.

Its key identification criticism is that comparing a statistical model against an ensemble containing both that model and experts mixes two effects: added expert information and aggregation. The authors find no study implementing the complete comparison among expert-only, statistical-only and hybrid forecasts. A hybrid win over one statistical component therefore does not establish experts' incremental value over a properly constructed statistical ensemble.

## A reproducible research design implied by the findings

The following is a methodological implementation of the review's recommendations, not a backtest performed by its authors. Define the target, horizon, resolution rule and information cutoff before elicitation. Record who qualifies as an expert using observable selection criteria. Preserve each prediction's timestamp, revision history, available data and relationship to other forecasters. Shared models, discussion and copied inputs can create dependence even when the names on forecasts differ.

Construct expert-only, statistical-only and hybrid ensembles with comparable training opportunities. Within each family include equal weights, a robust point rule when appropriate and any proposed learned weighting. Separate calibration/training questions from final evaluation. For financial time series, use chronological validation and a common forecast origin; fitting weights on outcomes subsequently counted as test observations is leakage.

Evaluate distributions with a proper score and calibration diagnostics, and evaluate the relevant point functional with its corresponding loss. If the decision is an allocation, report the decision rule separately from forecast quality so that leverage or utility assumptions do not masquerade as informational improvement. Track missing forecasts and expert entry/exit rather than silently selecting a hindsight-complete panel.

The review explicitly recommends simulation with small, medium and large expert pools when ground truth is unavailable. Vary dependence, calibration and outlier behavior, because the cited simulations show these can change the ranking of mean, median and weighted methods. A simulation demonstrates behavior under its assumptions; it cannot verify the real-world accuracy of forecasts about events that have not occurred.

## Dependence, elicitation and the limits of consensus

The variance of a point-forecast combination makes the dependence issue precise. If forecast-error covariance is $\Sigma$ and weights are fixed, combined error variance is $w'\Sigma w$. Under equal individual variance $\sigma^2$ and common pairwise error correlation $c$, equal weighting gives $\sigma^2[c+(1-c)/E]$. This is a mathematical illustration of the correlation problem discussed in the review, not an estimate from its database. As the expert count grows, the common-error term remains. Adding many forecasters who share one information source can therefore have much less value than adding a smaller number with distinct information.

A minimum-variance weighting calculation would require estimating the covariance matrix reliably. With few resolved targets and many experts, that estimation itself can be unstable. This supplies a concrete reason to regard equal weighting as a serious benchmark even when an optimally estimated population rule would use unequal weights. The paper's empirical synthesis is consistent with this difficulty, but does not isolate covariance-estimation error as the unique cause of the forecast-combination puzzle.

Table 1 distinguishes elicitation processes that are sometimes conflated. Behavioral aggregation seeks agreement through structured discussion. Mathematical aggregation transforms separately supplied judgments. Judgmental adjustment lets a person modify an already visible statistical forecast; integrative judgment uses human forecasts as predictors inside a model. These procedures create different information sets. A person adjusting a statistical prediction has already seen that model, so the resulting report is not an independent second source that can automatically be pooled as if separately generated.

The same issue appears in performance weights. Calibration questions need known answers and relevance to the intended target. A specialist may be well calibrated on one class of questions and poorly informed on another. The review argues that expertise is context-specific and should be defined well enough for another team to recruit a comparable group. A generic credential or self-assessment alone does not establish transferable predictive skill.

Consensus also involves a choice about whose disagreement is represented. A linear mixture retains multiple expert scenarios, while averaging locations or quantiles can compress disagreement in different ways. Neither operation is automatically a normative posterior for a decision maker. The appropriateness of a distribution for group deliberation and its ability to predict realized events are separately assessable properties. This is why the review treats a consensus-only application as potentially useful while refusing to infer forecast accuracy from successful implementation alone.

Feedback is another separate intervention. The large online projects described in the paper simplify questions and return accuracy information to participants. Better results could reflect learning, recruitment, incentives, elicitation format or aggregation. A study changing several of these at once should report their joint package rather than attributing all improvement to its final weighting formula.

## Limits and takeaways

This is an English-only, single-database, query-defined review through early 2019. It inherits subjective expertise definitions, contains article-level dependence across projects and does not independently replicate underlying experiments. Full-text coding reliability, study-level risk-of-bias scores and pooled comparative-performance inference are not supplied. Referenced supplements could resolve some coding details, but they are not embedded in the local manuscript.

The authors' case for experts is strongest as an information-access argument: humans may observe context unavailable in structured training data and can issue forecasts when data are sparse. The review does not establish that domain status, consensus or subjective confidence guarantees accuracy. Nor do the small-study percentages establish the optimal number of experts or a universal advantage for a Bayesian versus Frequentist combiner.

For quantitative research, the actionable lesson is to define the information contribution and evaluation target before choosing a sophisticated aggregation model. Preserve a simple benchmark, measure dependence and uncertainty, use genuinely held-out outcomes and distinguish accepted consensus from demonstrated predictive performance. The paper's contribution is a clearer map of what would constitute convincing evidence, alongside evidence that much of the reviewed literature has not yet supplied it.
