# Are rich people smarter?

Moshe Levy, *Journal of Economic Theory* 110 (2003), 42–64, DOI 10.1016/S0022-0531(03)00024-3. [Source PDF](<../../Finance/Inequality_Levy_2003.pdf>), 23 pages including Appendices A–D. The file also appears in Finance under a wealth-accumulation basename; this note addresses one work. The paper concerns investment-driven wealth **within the rich population**, not intelligence testing, the determinants of entry into wealth, or inequality across the whole population. Printed-page pointers are used below.

## Why this matters

Repeated multiplicative investment returns can generate large differences in wealth even when everyone has the same ex-ante opportunities. Conversely, persistent differences in return distributions can change the shape of the cross-sectional wealth distribution. Levy proposes using that shape as indirect evidence about the importance of persistent investment talent.

The paper's contribution is the comparison between a homogeneous-return process and mixtures of persistent investor types. Its strongest mechanical observation is that a sum of Pareto distributions with different exponents is not an **exact single Pareto** over their entire common support. Its stronger conclusion—that empirical Pareto tails show luck dominates talent—requires substantial additional identification assumptions. The supplied proof also contains a density-transition error, detailed below. A reproducing researcher should preserve both the economic hypothesis and these limitations.

## Empirical target and exponent conventions

The paper takes the high-wealth density to be

$
p(W)=CW^{-(1+\alpha)},\qquad W\geq W_0,\quad \alpha>0.
$

Normalization gives $C=\alpha W_0^\alpha$, and survival probability is $\Pr(W>w)=(W_0/w)^\alpha$. Density and survival slopes on log axes differ by one. Rank-size plots reverse the relationship: wealth at rank $n$ scales approximately as $n^{-1/\alpha}$. Confusing these plots changes the inferred exponent.

The empirical illustrations are inherited from earlier sources rather than a newly assembled wealth panel. The Great Britain figure uses wealth classes from *National Income and Expenditure*, 1970, with a reported log-density correlation −0.975. Swedish survival data give slope −1.66 and correlation −0.999. The 1996 Forbes 400 rank plot gives slope −0.729, corresponding to $\alpha$ about 1.37 by direct inversion; the text reports 1.35, presumably reflecting underlying unrounded fitting or a rounding discrepancy. It reports correlation −0.998. These correlations are not formal tests that an exact Pareto is uniquely preferred to other heavy-tailed laws.

The article distinguishes a roughly lognormal lower-wealth region from a Pareto upper region, arguing that labor income and consumption dominate the former while capital returns matter more in the latter. The estimated upper-region population share and wealth concentration come from cited literature. No common country/year sampling scheme, wealth measurement error model, threshold selection procedure or joint goodness-of-fit comparison is provided. Thus the empirical premise is approximate tail regularity, not a demonstrated exact population identity.

## State dynamics and the lower boundary

The basic recursion is

$
W_i(t+1)=W_i(t)\Lambda_{i,t},\qquad \Lambda_{i,t}\sim f_i,
$

where $\Lambda$ is a **gross** return multiplier. Homogeneity means every investor uses the same return law $f$, while separate realized draws create different wealth paths. It does not mean every investor holds an identical portfolio at every date. The paper interprets equal skill as investors sampling from the same long-run mixture of portfolio opportunities.

A lower wealth threshold separates participation in this upper-wealth investment process from the unmodeled lower region. With positive aggregate growth it is defined relative to current average wealth:

$
W_0(t)=\omega\bar W(t),\qquad \bar W(t)=\frac1N\sum_iW_i(t),\qquad0<\omega<1.
$

An absolute fixed floor can become irrelevant when all wealth grows, so the moving frame matters. The paper assumes inflow across the threshold balances outflow to keep the participant count stable. It discusses either replacing an exiting investor by one of the same type or drawing entrant type with fixed probability. These affect group sizes and normalizations.

The boundary is not fully specified as a unique simulation kernel. “At least the floor” could be implemented by reflection, resetting, removing/replacing agents, or another entry distribution, and those are different finite-sample dynamics. One must also say whether the floor is recomputed before or after each update, whether all agents update synchronously, and how replacement affects the population mean. The article's qualitative robustness statements do not resolve those choices. Exact reproduction of its plotted Monte Carlo paths therefore requires information not fully reported.

The expected growth of log wealth, not arithmetic return alone, governs typical multiplicative growth. A positive gross multiplier is required for positive wealth and a log transform. If simple returns are modeled as an untruncated normal distribution, returns below −100% remain possible; the paper later uses a normal-return example but does not document how such events are treated.

## Homogeneous-return experiment

Theorem 1 claims convergence to a stationary Pareto distribution for any nondegenerate initial distribution under the homogeneous process and lower bound. The main simulation actually begins with equal wealth of \$100 million, illustrating that a concentrated initial condition can also disperse. The gross multiplier is 1.10 or 0.95 with equal probability, and $\omega=0.2$.

These draws have arithmetic simple-return mean 2.5%, while mean log gross return is $[\log(1.10)+\log(0.95)]/2\approx2.201\%$ per model period. The source does not calibrate a period to a particular empirical wealth-panel frequency. Calling 100 periods “100 years” would add an assumption.

Figure 2 reports a distribution still concentrated around its mean at ten steps, approximately Pareto by 100, and similarly shaped at 10,000. The log-density slope is −2.25, giving $\alpha=1.25$. This is consistent with a simple exact-Pareto normalization check: if $W_0=\omega E[W]$ and $\alpha>1$, then

$
E[W]=\frac{\alpha W_0}{\alpha-1}
\quad\Longrightarrow\quad
\alpha=\frac1{1-\omega}=1.25.
$

That derivation, reconstructed from Appendix C, uses an exact unbounded Pareto on the whole support and a finite mean. Boundary distortions, finite populations and alternate entry rules can affect the relation. It is not a universal exponent formula determined only by a minimum-wealth fraction in every stochastic growth model.

The paper reports a Kolmogorov–Smirnov discrepancy of 0.010 for the homogeneous sample shown after long simulation. It calls this acceptance of Pareto. Statistically it is nonrejection under a particular test, not proof of the distribution or identification of equal talent. The seed, number of independent replications, Monte Carlo error bars and complete simulation code are not supplied.

## A substantive problem in Appendix A

Appendix A treats $P(W)$ as a **density with respect to wealth**, but its transition equation (A.2) is printed as

$
p_{t+1}(w)=\int p_t(w/\lambda)f(\lambda)\,d\lambda.
$

For positive multipliers independent of wealth, the correct interior density transformation contains the Jacobian:

$
p_{t+1}(w)=\int_0^\infty p_t(w/\lambda)\frac{f(\lambda)}{\lambda}\,d\lambda,
$

before accounting for any boundary reinjection. The missing $1/\lambda$ is visible in the PDF, not an extraction omission. Integrating the printed right-hand side over $w$ gives $E[\Lambda]$ times total probability, which generally fails mass conservation. The issue cannot be removed by calling it a survival equation because the paper explicitly defines $P$ as a density and uses the density exponent $1+\alpha$.

Substituting a Pareto tail into the correct interior kernel yields the familiar candidate condition $E[A^\alpha]=1$ for the **effective relative-wealth multiplier** $A$, under a stationary boundary-driven setting. The printed equation (A.4) instead uses $E[\Lambda^{1+\alpha}]=1$. In a growing economy, the effective multiplier must also remove aggregate growth: if average wealth scales by $g$, use $A=\Lambda/g$, not the raw gross return. Random mean normalization and finite-agent interactions require more care than simply treating $g$ as a known constant.

Correcting the Jacobian does not by itself prove existence, uniqueness or convergence to an exact Pareto for arbitrary $f$. Conditions on log drift, regeneration, support, moments, nonarithmetic behavior and the boundary matter. Degenerate multipliers, lattice effects, unbounded growth without effective stationarity and wealth-dependent returns can defeat an overly general statement. The theorem's intuition is consistent with important classes of multiplicative-growth models, but the printed proof is not a complete valid theorem under only the displayed assumptions.

This distinction is central for implementation. A simulator can generate Pareto-like tails even if an accompanying analytical proof is wrong. Matching a plot does not validate its transition equation, and fixing the equation does not establish all of the article's economic conclusions.

## Persistent heterogeneous types

The two-type example assigns most investors the 1.10/0.95 multiplier law and a more successful group 1.11/0.96, again with equal probabilities. The advantage is one percentage point in both simple-return outcomes each period. The better distribution first-order dominates the baseline in that particular construction. It is a fixed persistent advantage, not a noisy measured ranking of skill that changes over time.

The source argues that entry prevents ordinary investors from disappearing completely. Each homogeneous subgroup develops a Pareto distribution, but its exponent and normalization differ. With population weights absorbed into constants, the combined density is

$
p(w)=C_1w^{-(1+\alpha_1)}+C_2w^{-(1+\alpha_2)}.
$

For $C_1,C_2>0$ and unequal exponents, it is not a single exact power law on the common support. Appendix C relates higher mean wealth to a smaller exponent when the same lower support and finite-mean normalization apply. That connection depends on holding the lower threshold and distribution family fixed.

The paper describes the log-log mixture curve as “concave.” With the usual axes $z=\log w$ and $\log p(e^z)$, the expression is a log-sum-exp of affine functions and is **convex**, not concave:

$
\frac{d^2}{dz^2}\log p(e^z)=\operatorname{Var}_{\pi(z)}(1+\alpha_j)\geq0,
$

where $\pi_j(z)$ are the wealth-dependent normalized component weights. The important observation is curvature, not the source's sign label. This derivative is a reconstruction that makes the distinction unambiguous.

As the article itself acknowledges in footnote 13, the mixture is asymptotically Pareto: the smallest exponent dominates at sufficiently high wealth. Consequently an approximately Pareto extreme tail does not, on its own, rule out persistent heterogeneous investor types. It may simply be dominated by the most successful group's tail. Whether empirical data cover the crossover region with enough precision is an identification question, not settled by the algebra of exact mixtures.

## Continuum experiment and its inferential limits

In the broader simulation, every investor has simple-return volatility 20%, while permanent investor-specific mean returns are drawn from a normal distribution centered at 10% with standard deviation 2%. About 68% of mean draws lie between 8% and 12%. The source describes this as mild talent heterogeneity, but even a modest permanent advantage can compound substantially over a long horizon. It does not estimate that distribution from observed investor returns.

For a sample of 1,000 investors, the reported KS distance from the best-fit Pareto is 0.310, compared with the quoted 99% critical value $1.63/\sqrt{1000}\approx0.052$. This is a large descriptive deviation in that experiment. However, ordinary KS critical values assume a fully specified continuous null and independent observations; fitting the Pareto parameters to the same sample and coupling agents through the sample-mean floor changes the reference distribution. A parametric bootstrap repeating fitting and population dynamics would provide a more appropriate simulation-based calibration. The article does not report it.

There is also no stated common random-number seed, complete generation horizon for every heterogeneous figure, replication count, treatment of negative gross multipliers or quantified uncertainty in the fitted tail exponent. The result supports rejection of a particular simulated distribution being exactly Pareto; it does not statistically reject all economically reasonable skill heterogeneity in actual data.

Additional robustness claims cover discrete, truncated-normal and lognormal return laws, alternative skill distributions, proportional consumption and finite lives with inheritance. Most are stated without numerical tables. They should be recorded as author-reported robustness, not fully inspectable experiments. Short lives with rapidly changing, uncorrelated skill can average away persistent heterogeneity; the footnote explicitly identifies that limiting exception.

## Consumption and heterogeneous preferences

Appendix B multiplies the gross return by $1-\phi_t$, where $\phi_t$ is the consumed fraction of wealth. If the resulting effective multiplier has a common stationary law, the multiplicative framework can be applied to that law. This does not cover arbitrary additive consumption, borrowing, wealth-dependent taxes or correlated investor-specific spending without further assumptions.

The discussion recognizes a serious identification problem: equal skill does not imply equal return laws when investors have different risk preferences or constraints. Appendix D offers one possible story in which long-horizon investors all seek a geometric-growth objective but have equally skilled, fluctuating estimates of means/covariances, so their chosen portfolios share the same ex-ante mixture distribution.

This is an additional behavioral assumption, not a consequence of the wealth recursion. Long horizons do not universally make every expected-utility investor choose log-optimal portfolios. The paper's footnote acknowledges Samuelson's power-utility objection. Almost-sure growth dominance and expected-utility optimization are different criteria, particularly when rare outcomes have large utility weight.

The geometric-mean approximation also needs units. For small simple returns $R$, $E[\log(1+R)]\approx E[R]-E[R^2]/2=\mu-(\sigma^2+\mu^2)/2$. The familiar $\mu-\sigma^2/2$ ignores the second-order $\mu^2$ term or uses a continuous-time drift convention. The source describes its approximation as valid only for small moments. Untruncated normal gross wealth can cross zero, so a log objective needs a positive-wealth domain or an explicit approximation interpretation.

## What the evidence does and does not identify

The paper does not observe intelligence, effort, investor-level returns and wealth jointly. It interprets a cross-sectional wealth shape through a family of stochastic models. The interpretation requires persistent return differences to translate into distinct tail exponents, all important countervailing mechanisms to be excluded, and the observed Pareto fit to be precise enough to reject mixtures over the relevant wealth range.

Different return laws need not always imply different tail exponents. In an illustrative reflected-log-diffusion construction, changing log-volatility while changing negative log drift proportionally can leave the stationary Pareto exponent unchanged. That is not a counterexample to the paper's specific first-order-dominating two-type simulation, but it is a counterexample to identifying an entire return law or a universal notion of talent from one exponent. Entry, inheritance, taxation, entrepreneurship, measurement error and endogenous skill decay create further observational alternatives.

The distinction between becoming rich and redistributing wealth among already-rich investors is appropriately explicit in the source. Its claims about social desirability and resource allocation are interpretations, not causal estimates of policy or welfare. Neither the simulations nor the Pareto plots establish that all active investment has zero value or that effort is irrelevant.

## Reproduction priorities

A faithful test would separately specify the gross-return laws, cross-investor/time dependence, participant count, relative-wealth normalization, exact boundary and replacement rule, permanent type assignment, entry probabilities, consumption/inheritance dynamics, simulation horizon and replications. It would estimate tail thresholds and exponents with a documented procedure, then compare exact Pareto, mixtures and other heavy-tail models using uncertainty calibrated to that procedure.

The supplied paper gives useful illustrative return laws, threshold fraction, time snapshots and KS distances. It leaves several of the preceding implementation choices unresolved, and its printed stationary-density proof needs repair. The durable result is that chance alone can generate a highly unequal wealth distribution, while persistent heterogeneous growth can leave finite-range curvature. The data-to-talent inference remains much less decisive than the title and broad conclusions suggest.
