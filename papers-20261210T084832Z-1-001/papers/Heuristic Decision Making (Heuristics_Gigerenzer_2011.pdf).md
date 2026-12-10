# Heuristic Decision Making

Gerd Gigerenzer and Wolfgang Gaissmaier, *Annual Review of Psychology* 62 (2011), 451–482. DOI: 10.1146/annurev-psych-120709-145346. [Source PDF](<../../Finance/Heuristics_Gigerenzer_2011.pdf>). The supplied file contains the 32-page review and three journal-contents pages. The discussion below uses printed article pages. A [publisher erratum](https://www.annualreviews.org/content/journals/10.1146/annurev-ps-62-040111-200001), published April 1, 2011, is linked from the article; its full correction text was inaccessible during this review. Numerical examples therefore describe the supplied version, not a verified corrected edition.

## Why this matters

The contribution is a research framework for evaluating deliberately simplified decision algorithms. The authors argue that ignoring information can improve prediction when estimating additional parameters introduces more error than the extra information removes. They call the matching of an algorithm to its information environment ecological rationality. This is a comparative claim about particular rules and environments, not a theorem that simplicity always wins.

For quantitative research, the useful implication is to treat simple rules as serious competitors. A complex model can contain a simple model as a special case and still forecast worse because its extra flexibility must be estimated. The relevant comparison is out-of-sample performance under the same information set, including the cost of selecting the rule. Neither the statistical significance of fitted coefficients nor the sophistication of an optimizer establishes that it makes better decisions.

This is a narrative, theory-organizing review, not a new unified experiment or systematic meta-analysis. It explicitly concentrates on formal models of inference, for which an external correctness criterion exists. Much of the numerical evidence comes from cited studies whose complete protocols, raw data, confidence intervals, and code are not reproduced. The note specifies the algorithms that can be reconstructed from the review and identifies where reproducing a particular experiment requires its primary source.

## The organizing model: a toolbox of explicit procedures

A heuristic is a strategy that omits some information to make decisions faster, with less information search, or more accurately. It need not be unconscious. Its operational definition is more important than a label such as intuition or availability. A label that can explain opposite outcomes after the event is not a predictive model.

The framework separates three components. A search rule determines which cues or alternatives are examined and in what order. A stopping rule determines when examination ends. A decision rule maps the examined evidence into a choice. Core capacities—recognition memory, retrieving examples, monitoring frequencies, or imitation—make the operations feasible. The collection of available procedures and capacities is the adaptive toolbox.

The framework also separates two questions. A descriptive test asks whether the procedure predicts what a person does. A prescriptive test asks whether following it improves an externally measured outcome. A rule may describe a harmful institutional practice extremely well. Conversely, a high-performing algorithm need not be the cognitive process people actually use.

Ecological rationality concerns uncertainty in the outcome, redundancy among cues, sample size relative to the number of cues, and dispersion in cue importance. One-reason rules are particularly plausible when cues are redundant and one cue is substantially better than the rest. Equal weighting is more plausible when estimating separate weights is unreliable. These are environmental hypotheses to test, not sufficient conditions for every dataset.

## Error, estimation, and fair model comparisons

The review contrasts a bias-only account of error with a bias–variance account. For precision, the familiar squared-error decomposition can be written as

$
E[(Y-\widehat f_D(x))^2\mid x]
=\sigma^2(x)+\{E_D[\widehat f_D(x)]-f(x)\}^2
+\operatorname{Var}_D[\widehat f_D(x)],
$

where $D$ denotes the training sample. This is an explicit squared-loss formulation of the review's schematic decomposition, not a universal decomposition for classification accuracy or every psychological error. A fixed rule can accept approximation bias in exchange for lower training-sample variability. Additional data or parameters are helpful only if their useful information exceeds their estimation cost.

The review describes a fixed hiatus threshold as having zero variance because it has no parameters fitted to the current samples. That statement conditions on the rule and threshold already being fixed. Choosing the threshold, the cue, the universe, or the heuristic after seeing outcomes introduces selection variability. This qualification matters in trading research: a strategy without estimated portfolio weights can still have a heavily optimized signal definition.

Four methodological principles follow in the review. Compare several explicit competing models rather than testing only one null. Evaluate individual participants because group means can conceal mixtures of distinct procedures. Test adaptive use across environments rather than requiring one rule to explain every decision. Finally, distinguish fitting observed outcomes from predicting unseen ones with fixed parameters.

A complete benchmark should also count training effort. A lexicographic decision can be cheap once its cue order is known, but discovering that order is not free. The same applies to a sophisticated statistical model whose hyperparameters were selected elsewhere. The review recognizes this learning and strategy-selection problem but does not supply a universal optimal selection mechanism.

## Recognition and fluency

For a pair of alternatives, the recognition heuristic selects the recognized alternative when exactly one is recognized, predicting it has the higher criterion value. It makes no choice for the both-recognized or neither-recognized cases without an additional rule. Its recognition validity is

$
\alpha=\frac{C}{C+W},
$

where $C$ and $W$ count correct and wrong inferences across eligible pairs. Recognition is useful only if the process generating familiarity is positively related to the target within the relevant reference class. Recognition of a city can predict population without predicting geographic distance.

The review reports Swiss-city recognition validity of 0.86 for population but 0.51 for distance from the country's center. Participants' corresponding agreement with the recognition rule was 89% and 54%. Across 11 studies, recognition validity and agreement with the rule had correlation 0.64. These findings support environment-sensitive use; agreement rates alone cannot identify the rule uniquely if other procedures predict the same responses.

A stronger descriptive test provides additional cues that conflict with recognition. The pure heuristic predicts ignoring those cues when it applies. Some participants consistently did so; others did not. The review argues that rejecting the pure rule does not by itself identify a compensatory weighted-sum process. A competing process must also be explicitly specified and tested.

The less-is-more prediction compares $\alpha$ with knowledge validity $\beta$, the accuracy for pairs where both alternatives are recognized. When $\alpha>\beta$ and both quantities are independent of the number $n$ recognized, increasing recognition can reduce accuracy over part of its range. Independence and stability are substantive assumptions; without them, an inverted-U pattern is not guaranteed. Recognition errors, including false familiarity, further affect the result.

For 2004 Wimbledon, the review reports 72% correct predictions from collective amateur recognition, versus 66% for ATP entry ranking, 68% for the Champions Race, and 69% for tournament seeding. These are cited forecasting results, not independent tests performed in this review. The supplied text's description of a later Wimbledon study differs in year from its bibliography, another reason to consult the original experiment before reconstructing its match universe.

Investment evidence is mixed. Some cited studies find recognition portfolios outperforming selected funds, indexes, random portfolios, or experts; another using college students finds no advantage. The review calls the conditions under which recognition survives financial competition an open question. It provides no complete dated holdings, transaction costs, factor adjustments, or return series sufficient to turn recognition into a validated investment strategy.

The fluency heuristic applies when both alternatives are recognized: choose the one recognized faster. It requires response latency to correlate with the target. Participants could distinguish latency differences above approximately 100 milliseconds; three reported environments had agreement rates of 74%, 63%, and 68%, rising to 82% for large differences. A reconstruction needs person-specific recognition judgments and latencies collected independently of the outcome being predicted. Experimentally manipulating apparent familiarity is a different test from forecasting individual choices from independently measured latency.

## One-reason inference and take-the-best

The hiatus heuristic classifies a customer as inactive if the time since the last purchase exceeds a fixed threshold. In the cited business study, thresholds were nine months for an apparel retailer and airline, and six months for an online CD retailer. It ignores purchase frequency and spacing once recency is observed.

Its comparator, Pareto/NBD, assumes Poisson purchases with a customer-specific intensity and exponential dropout with a customer-specific rate, with gamma heterogeneity across customers. The complex model was estimated on 40 weeks and evaluated on the following 40 weeks. Accuracy was 83% versus 75% for apparel, 77% versus 74% for the airline, and 77% for both in CDs. These are classification percentages, not profit improvements. Customer counts, class balance, decision costs, and uncertainty are not provided here. A replication must obtain those before deciding whether the percentage differences are economically or statistically decisive.

Take-the-best generalizes the one-reason idea to binary cues. Orient every cue so that one predicts a higher criterion than zero. Estimate each cue's validity among training pairs on which it discriminates. Search in decreasing unconditional validity order. Stop at the first cue that differs between the two alternatives and choose the alternative with the favorable value. If no cue discriminates, the implementation needs an explicitly declared tie rule; random guessing is a natural completion, not a source-specified universal convention.

Unconditional ordering is essential. A greedy variant updates cue importance conditional on previous search steps. That can improve performance with population probabilities known but worsen prediction when conditional validities must be estimated from small samples. Figure 1 compares take-the-best with nearest neighbors, C4.5, CART, and greedy take-the-best for German-city population and mammal lifespan comparisons. The plotted cross-validation curves generally favor ordinary take-the-best across the displayed training sizes; the text says this pattern was frequent across 20 environments. The figure does not supply exact numerical errors or a complete hyperparameter protocol for the benchmark implementations.

The mechanistic interpretation is that avoiding conditional estimation can matter more than stopping early alone. The rule retains ordinal cue-quality information without estimating a full vector of compensating weights. It can fail when lower-ranked cues jointly contain important independent information, when cue rankings change, or when the highest-ranked cue's estimated advantage is noise.

Behavioral evidence also tests search time. A sequential rule predicts longer decisions when more cues must be examined before discrimination. The review reports such timing patterns across several experiments. In another adaptive-selection study, choices consistent with take-the-best increased from 28% to 71% when cue validities differed greatly, but fell to 12% when validities were similar. Such results support conditional use rather than universal reliance.

Other one-cue examples use task geometry. The circle rule for geographic profiling predicts an offender's location at the center of the circle whose diameter joins the two most distant crime sites. It performed well against ten other strategies in the cited comparison; complex methods improved when at least nine locations were available. This illustrates a limited-data comparison, not a theorem about arbitrary spatial crime processes.

## Fast-and-frugal trees

For $m$ binary cues, a full branching representation can have $2^m$ leaves. A fast-and-frugal tree has $m+1$: examine cues in a fixed order, allow an immediate classification at each stage, and continue only along the other branch. The last cue resolves the remaining two possibilities. This is a structural restriction on the classifier, with an associated bias–variance trade-off. The review does not claim that all Bayesian methods require explicit estimation of every leaf; imposing independence or other structure can also reduce their complexity.

Figure 2's medical example first checks ST-segment changes and exits to coronary care if present. Otherwise it checks whether chest pain is the chief complaint; a negative answer exits to a regular bed. If chest pain is the main complaint, a final group of clinical factors determines coronary care versus a regular bed. This is the historical algorithm shown in the review, not current clinical guidance. Its cited study reports fewer missed heart attacks and nearly half the physicians' initial false-alarm rate relative to an earlier practice that sent roughly 90% of patients to coronary care. The review does not give the complete patient-level dataset or confidence intervals.

The legal example has a very different purpose. Magistrates' decisions are predicted by sequentially checking whether the prosecution requested punitive conditions, a previous court imposed them, and the police imposed them. A positive answer produces punitive action; only three negative or inapplicable answers lead to unconditional bail. Cross-validated prediction accuracy was 92% and 85% in two London courts, versus 86% and 73% for weighted-additive models. The authors regard this as passing responsibility to prior decision makers and ignoring relevant defendant information. Predicting judicial behavior accurately therefore does not establish legal or ethical quality.

Across 30 cited classification problems, simple trees reportedly predicted close to complex methods despite inferior training fit. The operational benefit includes transparency and memorability. The review supplies no single universally optimal tree-learning algorithm, exit-order criterion, or cost-sensitive threshold selection procedure. Those are required design choices for a new application.

## Tallying, mapping, and equal allocation

Tallying gives cues equal weight. For two alternatives, count favorable cues among a chosen set and choose the larger count; examine another cue if tied and available, otherwise guess. Unlike take-the-best, it permits many weaker cues to outweigh one stronger cue. It discards estimated magnitudes of importance rather than discarding all but the first discriminating cue.

The review associates good relative performance with small sample-to-cue ratios, low linear predictability, and cue redundancy. The cited unit-weight evidence includes ratios of ten or fewer observations per cue and $R^2\leq0.5$. These are reported conditions in particular studies, not universal parameter cutoffs.

The mapping model extends tallying to numerical outcomes: count positive cues, then predict the median training outcome among objects with that count. For a new object with $s$ positive cues,

$
\widehat y=\operatorname{median}\{y_j:s_j=s\}.
$

An empty count group requires a declared fallback not supplied here. The model reportedly describes skewed-outcome judgments and sentencing decisions better than several alternatives in cited work. Again, describing actual sentences is different from establishing appropriate sentences.

Equal allocation sets $w_i=1/N$ across the available alternatives. The portfolio example reviews DeMiguel, Garlappi, and Uppal's comparison with 14 optimizing rules across seven investment datasets. The described rolling experiment uses ten years of returns to form a next-month allocation. Equal weighting ranked first on certainty-equivalent returns, second on turnover, and fifth on Sharpe ratio; none of the optimizing rules consistently dominated. This review does not reproduce the complete universes, estimation variants, and cost definitions from that separate paper.

Even a parameter-free allocation depends on the asset menu. Splitting one asset class into several alternatives changes its combined allocation. Equal weighting also requires rebalancing rules and incurs trading costs. Its lack of fitted weights should not be confused with invariance to portfolio design.

## Social decisions, limitations, and research use

The framework extends the same search and aggregation rules to social information. Imitating successful peers can teach cue order; majority voting aggregates binary judgments; averaging can reduce independent errors. Correlated mistakes, shared information, and selection of whose judgment to imitate limit those gains. The review discusses defaults as implicit institutional recommendations: the same tendency to retain a default can generate very different observed behavior when institutions choose different defaults.

A household example shows why the rule and its goal must be distinguished. Equal daily time among currently present children need not produce equal cumulative childhood attention. With at least three children of different ages, middle children lack the exclusive parental periods available to the oldest and youngest. The review connects this mechanism to a survey of 1,296 families; it is not an experimental identification of every determinant of parental care.

The main limitation is evidential granularity. This selective review offers formal rules and illustrative studies, without pooled effect sizes, preregistered inclusion criteria, complete datasets, or a single replication package. Its publication-era institutional and medical examples must not be treated as current recommendations. The inaccessible erratum further limits verification of the supplied version.

For a new quantitative application, reconstruct the cue-generation process and freeze the information set before testing. Fit cue direction, validity order, thresholds, and any strategy-selection policy on training data only. Compare the explicit heuristic with adequately tuned regularized alternatives using the same outer validation splits. Report predictive loss, economic loss where applicable, uncertainty, search effort, turnover, and sensitivity to changes in the cue menu. This protocol is an application of the review's methodological principles, not an experiment it performed.

The durable takeaway is conditional: computational restraint can protect prediction from estimation noise. Its value must be demonstrated in the relevant environment, while keeping the accuracy of a behavioral description separate from the desirability of the behavior it describes.
