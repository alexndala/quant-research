# Decision by sampling

Neil Stewart, Nick Chater, and Gordon D. A. Brown, *Cognitive Psychology* 53 (2006), 1–26. DOI: 10.1016/j.cogpsych.2005.10.003. Source: [HeuristicDecisionTheory_StewartChaterBrown_2006.pdf](../../Finance/HeuristicDecisionTheory_StewartChaterBrown_2006.pdf), 26 pages, including references. This is a cognitive theory supported by environmental-distribution analyses and a verbal-probability experiment; it is not an asset-pricing or trading backtest.

## Why this matters

Many descriptive decision models assume a curved utility function, a nonlinear probability-weighting function, or hyperbolic discounting, then fit its parameters. Decision by sampling (DbS) proposes a mechanism behind those shapes: people compare a target with a small sample of remembered/contextual values and count favorable comparisons. A value's rank, rather than its absolute magnitude on a stable internal scale, determines its subjective evaluation.

The implication is that apparent risk preferences can change when the comparison distribution changes. A gain can look modest among large gains and attractive among small gains without changing the nominal payoff. For a quantitative researcher, this offers hypotheses about context dependence and elicited preferences. It does not supply a calibrated institutional-investor utility function or show that rank-based portfolio optimization is economically optimal.

## Core algorithm and statistical prediction

For a target attribute $x$, retrieve comparison values $Z_1,\ldots,Z_n$ from a reference distribution $F$. Perform only ordinal comparisons and form

$
\hat r_n(x)=\frac1n\sum_{j=1}^n\mathbf1_{Z_j<x}.
$

If the decision sample includes the target among $N=n+1$ total items, its normalized rank is $(R-1)/(N-1)$, the source's expression. The distinction prevents an off-by-one error. For independent continuous comparison draws,

$
n\hat r_n(x)\sim\operatorname{Binomial}(n,F(x)),\qquad
E\hat r_n(x)=F(x),\qquad
\operatorname{Var}(\hat r_n(x))=F(x)[1-F(x)]/n.
$

Small samples therefore add variability but do not change the expected rank under unbiased independent sampling. The paper illustrates five sampled comparisons and a GBP 250 target. It does not estimate five as a universal human memory sample size. Dependence among retrievals, unequal sampling weights, and target-dependent retrieval alter these expressions.

The source alternates between strict and weak comparisons; ties matter for discrete prices and probabilities. A reconstruction must state whether ties count zero, one-half, or a rank convention. The sample size, tie rule, memory/context mixing weight, and cross-attribute comparison policy are not completely fixed. The central mechanism is ordinal counting, not a fitted numerical distance function.

Context can be represented as a mixture of a memory distribution and the immediate choice set. If a fraction $\omega$ of comparisons comes from memory, expected rank is $\omega F_{memory}(x)+(1-\omega)F_{context}(x)$ under simple independent sampling. This is a useful mathematical reconstruction of the stated mechanism, not a fitted equation or parameter estimate reported in the source. Introducing an option changes the empirical contextual CDF and can change existing evaluations.

The model concerns construction of attribute values. It does not fully specify a unique aggregation rule for gains, losses, probability, and time in every multiattribute choice. Multiplying independently sampled attribute ranks, averaging them, or using cumulative prospect weights would create different complete decision models. A replication should not present one such added rule as uniquely dictated by this article.

## Gains: environmental frequencies produce curvature

The gain analysis uses one year of credits to current accounts at a leading UK bank as a proxy for experienced monetary gains. The authors describe a random account-transaction sample, omitting automatic credits while including manual-payment categories as stated, including salary payments. Bank identity, exact dates, sample count, detailed payment-code filters, account weighting, and raw records are not supplied. These are important limitations: a transaction-weighted distribution is not automatically a distribution of memories for a randomly selected individual.

Small credits occur more often than large ones. The observed frequency curve is approximately a power law, with fitted exponent −0.93 for gains. Ranking a target within that distribution produces a steep increase at small amounts and diminishing increments at larger amounts. Figure 2 plots empirical ranks over roughly GBP 0–1,500. A GBP 1,000 credit has less than twice the rank-based value of GBP 500 in that comparison population.

For a density proportional to $g^\gamma$ on finite positive support $[a,b]$, a properly normalized reconstruction is

$
F(g)=\frac{g^{\gamma+1}-a^{\gamma+1}}{b^{\gamma+1}-a^{\gamma+1}},\qquad a\le g\le b,\quad\gamma\ne-1.
$

For $\gamma=-1$, replace powers with $\log(g/a)/\log(b/a)$. Finite support or another tail specification is required: a power law with exponent −0.93 cannot be normalized over all large positive values. The source gives an indefinite integral form; bounds and normalization must be restored before using it as a CDF. The gain exponent corresponds locally to a very concave power of about 0.07, but the actual empirical ranks depend on support and mass distribution, not the exponent alone.

The key identity is $F'(g)=f(g)$. Diminishing marginal rank follows where the environmental density decreases. Positive skew by itself does not mathematically guarantee concavity at every point. Multimodal distributions or price clusters can create locally different curvature. The paper treats its observed skewed distributions as supporting the broad shape, rather than estimating a universal smooth preference law.

On p. 6 the prose describes the increasing rank curve as a probability of a gain “at least as big.” The rank definition and figures correspond to the fraction **below** the target, not its upper tail. The latter would be decreasing. This wording should not reverse the implemented comparison direction.

## Losses and apparent loss aversion

Debits from the same account setting proxy losses. They also exhibit many small and fewer large transactions, with fitted exponent −0.96. More small losses than small gains means an equal monetary amount can rank higher among loss magnitudes than among gain magnitudes. The suggested psychological mechanism is receiving income in lumps and spending it in many smaller payments.

Applying a negative sign to a concave rank function of loss magnitude creates a convex value curve over negative outcomes. Separate comparison distributions can also create unequal gain/loss valuation at the same amount. These are qualitative mechanisms for diminishing sensitivity and losses looming larger than gains, not a measured universal multiplicative loss-aversion coefficient. Separate normalization, support, and reference-point conventions matter to a cross-sign comparison.

The density exponents alone cannot establish the magnitude of loss aversion. Nor is a debit necessarily experienced as an economic loss relative to a reference point: it may purchase valuable consumption, repay debt, or transfer savings. A credit need not be net wealth creation. The mapping from bank cash flows to psychologically relevant gains/losses is an empirical proxy assumption.

As an additional ecological check, the authors examine 9,756 supermarket prices, with separate bread and chocolate examples. Most examined price distributions are positively skewed, and rank curves broadly concave. This supports the possibility of context-specific comparison distributions, but is not a controlled preference experiment showing that each customer's choice curvature equals the store's price CDF. Product-selection rules, exact date, supermarket identity, and raw item list are not fully described.

## Delays and decreasing discount rates

The delay analysis uses counts of temporal phrases in Google search results, aggregating equivalent strings such as “a day,” “one day,” “1 day,” and “24 hours,” from one day to one year. It compares the resulting power-law slope of about −1.5 with earlier newspaper/corpus slopes of −1.7 over 30 days and −1.4 over a much longer historical range. These are linguistic frequencies, not observed waits until actual rewards.

The proposed reasoning is again ordinal: short delays are common, so increasing an already long delay changes its rank less. A decreasing density of experienced delays yields a concave badness rank. The paper relates a tail density proportional to $t^{-s}$, with $s$ approximately 1.4–1.7, to discount-like powers about −0.4 to −0.7, slower than a reciprocal-time tail.

Care is needed with signs and normalization in Section 4.1. An increasing delay CDF and a decreasing discount factor are different objects. For a normalized Pareto tail on $t\ge a>0$,

$
F(t)=1-(a/t)^{s-1},\qquad1-F(t)=(a/t)^{s-1}.
$

The survival function, not the CDF, has the declining power-law form. A shift such as $D(t)=(1+t/a)^{-(s-1)}$ gives $D(0)=1$ and instantaneous discount rate $(s-1)/(a+t)$, but that shift and the rule converting rank to a discount multiplier are additional modeling choices. The paper motivates decreasing discount rates without uniquely fitting all these choices from individual intertemporal decisions.

The original search date, full query list, duplicate-page treatment, language filters, engine hit-count uncertainty, regression weights, and fit errors are not reported sufficiently to reproduce the Google curve exactly. Modern search counts would constitute a new environmental sample, not replication of the old one. The paper provides no randomized manipulation of experienced delays followed by estimation of each person's discount function.

## Extensions require additional retrieval assumptions

Pure random delay sampling does not explain why larger rewards are discounted less. The authors explicitly add similarity-based retrieval: larger gains are associated with longer waits and therefore evoke longer comparison delays. A fixed target delay then ranks as less bad. This is plausible but depends on an unestimated joint reward-delay memory distribution and retrieval kernel. It should not be attributed to the baseline random-sampling model alone.

The gains-versus-losses discussion distinguishes discounting from monetary curvature. If $u(x)=x^c$ and $u(x)=u(y)D(t)$ at indifference, then $x/y=D(t)^{1/c}$. The monetary ratio combines time discounting and utility curvature. It is a discount **factor**, not an instantaneous rate. Different fitted monetary curves can therefore yield different apparent discounting despite the same underlying time function. The article does not independently identify all components for its participants.

The working-memory argument also needs the immediate context. Smaller random memory samples alone leave expected rank unchanged. With an immediate option's zero delay retained in the decision sample, reducing long-term memory comparisons makes a delayed option look particularly unfavorable relative to zero. The authors use this to explain previously reported working-memory-load effects. Those behavioral experiments are cited evidence, not new randomized data collected in this article.

Savoring, dread, and mental accounting remain outside the model. The paper expressly does not claim to account for every intertemporal-choice phenomenon.

## Probability phrases: a more explicit empirical protocol

The probability analysis starts with 71 verbal phrases generated in an earlier study of 20 participants. The current paper elicits numerical meanings from 40 participants. Each imagines a truthful speaker describing the chance of drawing a red ball from an urn with 100 balls, then states the corresponding red-ball count. Phrases are presented in separately randomized order for each participant.

There are 2,840 responses. The authors remove 121 responses lying more than two interquartile ranges beyond the quartiles; they report that retaining them does not change the qualitative pattern. Table 2 gives means, standard deviations, medians, and IQRs. Recruitment characteristics, incentives, exact wording for every instruction, and participant-level responses are not provided, limiting exact behavioral replication.

Each phrase is then counted in the approximately 100-million-word British National Corpus World Edition. Occurrences embedded inside longer listed phrases are excluded from the shorter phrase's count. A random sample of twenty occurrences per phrase estimates what fraction genuinely describes probability rather than another meaning. Multiply that fraction by raw frequency to obtain adjusted frequency. Handling phrases with fewer than twenty occurrences and coding reliability is not fully documented.

A reconstruction assigns each phrase its mean elicited probability and adjusted-frequency weight, then builds the weighted rank curve. Using the full distribution of elicited meanings instead of just each mean reportedly gives a similar pattern. This robustness is described qualitatively, without complete alternative-fit output.

Examples show why weighting matters. “Never” has raw frequency 48,217 and adjusted frequency 38,574; “always” 41,869 and 37,682. “Possible” has mean 42.69%, raw count 31,550, but only 20% probability uses, yielding 6,310. “Likely” averages 69.70%, adjusted count 14,223. “Almost certain” averages 92.32%, adjusted count 1,694. The large endpoint masses and phrase ambiguity are real features of this proxy, not an evenly spaced numerical-probability experiment.

## Probability-weighting result and interpretation

The weighted language distribution has more very small and very large probabilities than intermediate ones, with greater weight on high probabilities. Its rank function has an inverse-S-like shape, crossing the identity below one-half. The fitted form is

$
w(p)=\frac{p^b}{[p^b+(1-p)^b]^{1/b}}.
$

The best fit is $b=0.59$ with reported $r^2=0.92$. Values 0.46–0.67 capture at least 90% of the variance under the authors' fit criterion. This is **not** a 90% confidence interval. The paper compares the exponent with values from earlier gamble-choice studies, such as 0.56 and 0.61, but does not estimate a joint participant-level choice model linking a person's memory to that person's risky choices.

The fit describes environmental ranks of phrases positioned by elicited meanings. It does not show a 0.59 behavioral weighting parameter for every subject. Endpoint atoms and ties also require a rank convention; a raw empirical CDF need not coincide with a smooth function satisfying a particular treatment of certainty and impossibility. Probability weighting in a decision model is distinct from a calibrated forecast of objective event frequencies.

Three further arguments support the proposed distribution. First, previous probability-weighting experiments often oversample extreme probabilities, which can itself induce an inverse-S rank function from immediate context. Second, a cited study finds people judge low/high probabilities more frequent in the environment. Third, a toy event universe shows how relative probabilities can become extreme even with a simple event-frequency law. These are complementary illustrations, not four independent causal validations of one fitted mechanism.

## Reproducing the toy universe

Take 100 events with Zipf frequencies $p_i\propto1/i$, normalized to sum to one. For each ordered pair $(i,j)$, use pair-sampling probability $p_ip_j$ and relative likelihood $q_{ij}=p_i/(p_i+p_j)$. Accumulate the distribution of these relative likelihoods with the pair weights, then compute its weighted rank/CDF. This finite enumeration is a direct reconstruction of the stated pair model; the paper supplies plots rather than implementation code or a random seed.

The result contains many extreme relative probabilities and spikes at round ratios such as one-half and one-third. Including both event orientations makes the conceptual pair construction symmetric; it does not by itself reproduce the language distribution's high-probability asymmetry. Treatment of repeated identical events, discrete ties, and histogram bins must be specified when reproducing Figure 9.

Replacing $q$ with odds $q/(1-q)$ preserves ranks under the same sample because the transformation is monotone. This does not imply that presenting odds and probabilities evokes the same memory samples. The source explicitly allows presentation to change retrieval, which would break the fixed-sample equivalence in a behavioral experiment.

## What remains unspecified

The authors suggest a sequential version accumulating favorable comparisons until a deadline or threshold. They do not estimate a stopping boundary, response-time distribution, dimension-switching policy, or competition parameters. It is a proposed extension rather than a completed time-course model. Similarity and recency sampling are also natural additions, but the particular kernel cannot be inferred uniquely from this article.

The relation to range–frequency theory follows by mixing contextual ranks with a uniform external comparison distribution: the latter contributes a linear position-within-range term. This explains how apparent magnitude/range effects could emerge from ordinal comparisons. It does not prove that every observed range effect is generated that way.

A defensible implementation should therefore distinguish the fully specified rank/count mechanism from the partially specified retrieval and choice layers. The strongest reported numerical results are environmental exponents and the phrase-rank fit; the article gives no held-out behavioral likelihood comparison, broad parameter-recovery study, or investment-return experiment. Its main contribution is a parsimonious mechanism for flexible value construction, with clear predictions that altering remembered or immediate comparison distributions should alter apparent preferences. Testing that mechanism requires observing or manipulating those distributions, rather than merely finding another concave curve in historical data.
