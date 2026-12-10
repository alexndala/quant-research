# Another Look at the Radner–Stiglitz Nonconcavity in the Value of Information

Hector Chade and Edward E. Schlee, *Journal of Economic Theory* 107 (2002), 421–452. DOI: 10.1006/jeth.2001.2960. Received April 19, 2000; final version September 21, 2001.

Source: [Information_ChadeSchlee.pdf](<../../Finance/Information_ChadeSchlee.pdf>). The PDF has 32 pages; printed page equals PDF page plus 420. All sections, examples, three figures, and appendix proofs were inspected.

## Why this matters

A research process can have almost no marginal value at its starting point and still be valuable at a substantial scale. If information has zero initial marginal benefit but positive initial marginal cost, evaluating a project only through a local first-order condition can reject an information investment that is globally worthwhile. This paper formalizes when that possibility follows from Bayesian decision theory and when it does not.

For quantitative research, the useful lesson is about specifying an information-production technology. Increasing a signal's coefficient, buying additional independent observations, and allowing rare fully revealing events are different experiments. They can imply different curvature of the research value function even under the same payoff objective. The paper does not estimate the commercial value of a dataset, test trading strategies, or establish a universal increasing-returns law for research. It provides sufficient conditions and explicit counterexamples with which to audit such claims.

## Novel result and its scope

Radner and Stiglitz's earlier finite-state, finite-signal result gives conditions under which the marginal value of information at a null experiment is zero. If some more informative experiment is valuable, the value function cannot then be globally concave. Chade and Schlee extend this argument to general state and signal spaces. Their central technical additions are differentiation of stochastic kernels in total variation, an integrable domination condition permitting passage through the prior expectation, and primitive conditions ensuring a continuous optimal policy that is constant across signals at null information.

The distinction between two meanings of nonconcavity is essential. The **Radner–Stiglitz mechanism** is specifically a zero derivative at null information combined with positive value elsewhere. A value function can also fail concavity while having a positive initial derivative. The paper demonstrates the latter possibility even for normal sampling indexed by its effective sample size. Failure of the main theorem's assumptions is therefore not evidence that the resulting problem is globally concave.

The core results concern a single Bayesian decision maker. They do not automatically extend to equilibrium information acquisition, principal–agent games, competing researchers, or strategic experimentation. The authors explicitly identify extension to games as nontrivial because the proof uses optimality in a single-agent problem.

## Decision problem, timing, and notation

Let $S$ be a complete separable metric state space, with its Borel sigma-algebra and prior probability $\mu$. Let $Y$ be a complete separable metric signal space. The information index is $h\in[0,\bar h]$. Conditional on state $s$, information structure $h$ generates a signal according to stochastic kernel $Q(dy\mid s,h)$. For each measurable signal set, its probability is measurable in the state; for each state, it is a probability measure over signals.

Null information means $Q(\cdot\mid s,0)$ is independent of $s$. It need not mean there is no random observation: a random signal whose distribution is identical across states is uninformative. This distinction matters when checking probability mass assigned to signal realizations at the boundary.

The action space $A$ is also complete and separable. Utility $u(a,s)$ is jointly continuous and bounded in the main framework. A strategy $d:Y\to A$ is measurable: the agent first receives the signal, then chooses an action conditioned on it. With $D$ the measurable decision rules, gross value is

$
V(h)=\sup_{d\in D}\int_S\int_Yu(d(y),s)Q(dy\mid s,h)\mu(ds).
$

This is the optimized expected payoff under an experiment. The incremental value relative to no information is $V(h)-V(0)$. The agent may always ignore the signal and take the optimal null-information action, so $V(h)\ge V(0)$ without requiring that every positive $h$ dominate every smaller positive index. In Section 5 the authors impose the stronger convention that increasing $h$ represents Blackwell improvements.

A posterior kernel $P(ds\mid y,h)$ and unconditional signal measure $\nu(dy\mid h)$ give the extensive-form representation

$
U(y,h)=\sup_{a\in A}\int_Su(a,s)P(ds\mid y,h),\qquad V(h)=\int_YU(y,h)\nu(dy\mid h).
$

If $A$ is compact, the measurable maximum theorem yields a nonempty posterior argmax with a measurable selection and a bounded measurable optimized payoff. Compactness supplies existence, not uniqueness or continuity of the selected action at the null experiment. Those require additional restrictions.

A costly acquisition problem is $\max_h\{V(h)-C(h)\}$. The paper also embeds two-period experimentation: the first action changes what is learned, and its current-period payoff sacrifice acts as $C$. For example, demand can be $(b-p)s+\varepsilon$. Setting the first-period price at $b$ eliminates dependence of sales on $s$; writing $h=b-p$ yields observed sales $hs+\varepsilon$. The relevant information technology is then a signal coefficient controlled through pricing, rather than an arbitrary precision parameter.

## Main theorem: exact regularity requirements

Theorem 1, printed pp. 431–433, combines four requirements. They are sufficient conditions; the authors do not claim they are necessary.

**A0: a continuous, flat optimal selection.** There exists a measurable optimal policy $d^*(y,h)$ such that, for every signal $y$, $d^*(y,h)\to d^*(y,0)$ as $h\downarrow0$, and $d^*(y,0)=a_0^*$ is the same action for every $y$. The condition couples the decision maker with the information structure. It is stronger than saying a prior-optimal action exists. Rare signal realizations can force different limiting actions even when those realizations are impossible at $h=0$.

**A1: setwise differentiation of the kernel.** For every state $s$ and measurable signal set $B$, the difference quotient

$
\frac{Q(B\mid s,h)-Q(B\mid s,0)}{h}
$

has a finite right limit, denoted $Q_h(B\mid s,0)$. The derivative is treated as a finite signed measure over signals.

**A2: convergence in total variation.** Let $\|\lambda\|_{TV}=|\lambda|(Y)$ for a finite signed measure. Require, for every state,

$
\left\|\frac{Q(\cdot\mid s,h)-Q(\cdot\mid s,0)}{h}-Q_h(\cdot\mid s,0)\right\|_{TV}\longrightarrow0.
$

This is not merely weak convergence of distributions or pointwise convergence of cumulative probabilities. It controls integration against changing bounded functions. With finitely many signals, coordinatewise differentiation gives this norm convergence automatically; in general spaces it is substantive.

**Prior-integrable domination.** There is a $\mu$-integrable $M(s)$ bounding the total variation norm of the undifferentiated difference quotient for every relevant $h>0$. The paper notes that a bound in a sufficiently small neighborhood of zero is enough:

$
\left\|\frac{Q(\cdot\mid s,h)-Q(\cdot\mid s,0)}{h}\right\|_{TV}\le M(s),\qquad\int_SM(s)\mu(ds)<\infty.
$

Under these conditions, $V'(0+)$ exists and equals zero. The theorem does not require differentiability of the optimal action with respect to information, differentiability of utility in the action, or an interior optimum. Those would make an informal envelope derivation convenient but are unnecessary for the rigorous argument.

## Proof mechanism, including the appendix lemma

The intuitive envelope argument differentiates only the experiment. At null information, the optimal action is signal independent; since the probabilities of all signals always sum to one, the signed derivative of total probability is zero. Consequently the first-order change in expected payoff is zero. The actual proof establishes this without differentiating the policy.

Decompose $V(h)-V(0)$ into two terms. The first, $T_1(h)$, changes the signal distribution while holding the $h$-optimal rule fixed. The second, $T_2(h)$, evaluates that rule instead of the prior-optimal constant rule under the null experiment. Explicitly,

$
T_1(h)=\int_S\int_Yu(d^*(y,h),s)[Q(dy\mid s,h)-Q(dy\mid s,0)]\mu(ds),
$

$
T_2(h)=\int_S\int_Y[u(d^*(y,h),s)-u(a_0^*,s)]Q(dy\mid s,0)\mu(ds).
$

Null-optimality gives $T_2(h)\le0$. For the first term, use the appendix's signed-measure dominated-convergence lemma: if finite signed measures $\lambda_n$ converge in total variation to $\lambda$, and uniformly bounded measurable $f_n$ converge pointwise to $f$, then $\int f_n\,d\lambda_n\to\int f\,d\lambda$.

The lemma follows by adding and subtracting $\int f_n\,d\lambda$. The changing-measure error is bounded by $K\|\lambda_n-\lambda\|_{TV}$; the fixed-measure error vanishes by dominated convergence applied to the positive and negative variations of $\lambda$. Total variation is therefore doing a precise job, not merely furnishing a stronger-looking topology.

Apply the lemma for each state using A0, utility continuity, and A2. The integrable $M$ and bounded utility permit dominated convergence across states. The resulting limit is

$
\lim_{h\downarrow0}\frac{T_1(h)}h=\int_Su(a_0^*,s)\left[\int_YQ_h(dy\mid s,0)\right]\mu(ds)=0.
$

The bracket vanishes because each original kernel has total mass one. Thus the upper right limit of the value quotient is at most zero. Ignoring the signal gives a nonnegative quotient, so the lower right limit is at least zero. Together these inequalities establish the zero right derivative. This proof explains why continuous action adjustment and sufficiently controlled probability adjustment are both needed.

## Translating assumptions into densities and posterior behavior

Corollary 1 treats kernels with a common sigma-finite dominating measure $\eta$ and density $q(y\mid s,h)$. It is enough, alongside A0, that the density be right differentiable at zero and that its difference quotient be bounded in absolute value by a function integrable under $\eta\times\mu$. Then dominated convergence gives setwise differentiation, convergence of density derivatives in $L^1$, hence total variation convergence, and the required state-level bound.

A useful safe verification route is an integrable envelope for $|q_h(y\mid s,h)|$ locally in $h$, followed by the mean-value theorem. The paper also discusses integrability-based formulations in Corollary 2 and a normal example. For an implementation, merely checking a finite derivative at each point is insufficient: the integral and limit must be justified uniformly enough to exchange their order. Common Gaussian formulas can have unbounded likelihood derivatives or singular parameter behavior at zero.

Corollary 3 restates the conditions for cumulative distribution functions on a bounded signal interval. Its norms are bounded-variation norms, not sup norms of CDF differences. Uniformly close CDFs do not automatically establish the derivative's convergence in total variation. That distinction is central to the moving-support examples.

Proposition 4 derives A0 from primitives. Require compact $S$, compact convex $A$, strict concavity of $u(\cdot,s)$, and a version of the posterior converging weakly to the prior for each fixed signal as $h\downarrow0$. Strict concavity yields a unique posterior-optimal action. Compactness and continuity make expected utility jointly continuous at the boundary; uniqueness then forces the maximizing action to converge to the prior optimum. The appendix proves this by taking a convergent subsequence of any purported discontinuous maximizers and contradicting uniqueness.

Strict concavity can be replaced by another uniqueness condition. More importantly, it cannot replace posterior convergence: smooth likelihood probabilities can create a previously impossible, fully revealing signal. Corollary 5 gives sufficient density/support restrictions. For almost every fixed signal, sufficiently near zero it must either remain in the common positive-density support across all states, including null information, or remain outside all of those supports. Together with measurability, boundedness, and continuity of densities, the authors obtain posterior convergence through Bayes' formula. The proof uses dominated convergence; a reproduction in a new model should explicitly verify the needed domination, not assume that a bound depending arbitrarily on the parameter is enough.

## Counterexamples that identify the failure modes

### Rare revealing events and discontinuous posteriors

Example 2 has two equally likely states and two signals. One signal occurs only in the low state with probability $h$ and is impossible at zero. Whenever it occurs for any positive $h$, the posterior assigns probability one to that state. Thus differentiable finite-state probabilities do not force the posterior at that signal to approach the prior. Positive mass at every null signal is a sufficient finite-state way to avoid this problem, though the general theory allows weaker support conditions.

Example 6 quantifies a related mechanism under squared-error utility. A signal revealing the high state arrives there with probability $g(h)$, with $g(0)=0$ and positive derivative. If the low-state prior is $m_L$, the initial value derivative is

$
V'(0+)=m_L^2(1-m_L)g'(0)(s_L-s_H)^2>0.
$

The rare event changes beliefs dramatically, even though its probability is small. A0 cannot be satisfied with both continuity in information and flatness across signals at zero. This matters for research technologies with occasional decisive discoveries: a smooth probability of a breakthrough does not make posterior consequences locally small.

### Uniform versus smoothly tapered moving supports

Example 4 uses squared-error loss, two states separated by $\Delta s$, and uniform signal densities on $[0,1]$ in the low state and $[h,1+h]$ in the high state. For $0\le h\le1$, observations in the nonoverlapping tails identify the state; the overlapping region leaves the prior unchanged. If $p$ is the high-state prior, residual expected squared error is $(1-h)p(1-p)(\Delta s)^2$. Therefore gross value improves linearly:

$
V(h)-V(0)=hp(1-p)(\Delta s)^2.
$

This reproduces the reported positive initial derivative and global concavity on that interval. Differentiation in the strong total-variation sense fails. Shifting a density with sharp edges creates first-order probability of a fully revealing tail.

Example 5 shifts instead a density proportional to $6y(1-y)$ on its positive support. It vanishes smoothly at the boundaries. The corresponding shifted high-state density is $\max\{0,6(y-h)(1-y+h)\}$. The authors show the relevant regularity conditions hold and the initial derivative is zero. Moving support itself is therefore not the decisive prohibition. How probability accumulates at newly informative boundaries matters. Figures 1 and 2 contrast the rectangular and tapered densities; there is no simulation calibration behind them.

### Multiple optimal actions

Example 7 uses states $-1$ and $1$ with equal prior probability, action $a\in[0,1]$, and utility $as$. At null information every action is optimal. Signal probabilities vary smoothly: $q(y_1\mid-1,h)=1/2$ and $q(y_1\mid1,h)=1/2-h$, for $h\le1/2$. For every positive $h$, the optimal action is zero after the first signal and one after the second. Gross value is $V(h)=h/2$.

The positive derivative comes from a discrete change in the optimal response to arbitrarily weak evidence. There is no optimal selection that is both continuous and signal independent at zero. In applications, discrete model choices or binding all-or-nothing decisions can create this type of failure even when the experiment probabilities themselves are exceptionally smooth.

## Information units, costs, and global optimization

If $V'(0+)=0$, $C'(0+)>0$, and some positive $h$ gives greater net payoff than zero, the net objective initially falls but later exceeds its starting value. Its upper contour sets are not intervals, so it is not even quasiconcave. This is stronger than merely saying its second derivative changes sign.

Proposition 3 shows that a strictly increasing onto relabeling of a one-dimensional information index cannot remove this failure of quasiconcavity when both benefit and cost are transformed consistently. The reason is order preservation: a point between two better points remains between them after the relabeling. A change of units can change derivatives and ordinary curvature, but cannot erase that valley in net preferences. Rescaling the benefit while leaving a linear cost unchanged would instead change the economic problem.

The practical consequence is that local first-order conditions need not identify when information demand begins. A zero-information solution may coexist with a superior positive-scale research investment. Under suitable pricing and choice conditions, acquisition can jump as price changes. The theorem does not provide a universal jump size, a portfolio allocation, or a numerical budget rule; those require a specified cost function and a global solution.

## Why normal sampling does not settle the question

Observing a normal signal with mean $s$ and variance $1/h$ is equivalent, for positive $h$, to observing

$
y=s\sqrt h+\varepsilon,\qquad\varepsilon\sim N(0,1).
$

Here $h$ is the continuous analogue of independent sample size, because the sample mean of $n$ unit-variance observations has variance $1/n$. The signal coefficient changes at an infinite rate at zero; the theorem's differentiability requirements fail. In contrast, $y=sh+\varepsilon$ has a smoothly changing coefficient and can satisfy the theorem under the policy assumptions. The two formulas imply precision proportional to $h$ and $h^2$, respectively. They cannot be exchanged while retaining the same acquisition cost and claimed economics.

Example 8 then disproves a blanket concavity result even for the sample-size parameterization. Let states be zero and one, prior probability $p\in(0,1)$ on state one, actions nonnegative, and payoff $u(a,s)=2a-sa^2$. With $y=s\sqrt h+\varepsilon$, posterior-optimal action and payoff are both $1/P(s=1\mid y,h)$. Integration yields

$
V(h)=2-p+\frac{(1-p)^2}{p}e^h.
$

Thus $V'(0+)=(1-p)^2/p>0$ and $V$ is globally strictly convex. As a numerical illustration derived from the formula, $p=1/2$ gives $V(h)=1.5+0.5e^h$, starting at two. This is a counterexample calculation, not an empirical estimate.

Its unbounded actions and payoff opportunities are important. The main theorem assumes bounded utility, while this example deliberately leaves that setting. It does not contradict eventual diminishing returns results for finite states and finite actions. The paper discusses bounded approximations in footnote 16, but its literal statement that quadratic utility is bounded on an unchanged nonnegative action space is not true as $a$ tends to infinity. Restricting attention to an appropriate bounded action set in a regularized positive-state problem is an additional step. The robust takeaway is the explicit counterexample and its limits, not an unsupported assertion that every bounded model is globally convex.

## A criterion for concavity across decision makers

For two states, write posterior belief as $p$ and its ex-ante CDF as $G(p;h)$. The optimized interim payoff $U(p)$ is convex because it is a supremum of functions linear in beliefs. Bayes plausibility fixes the mean posterior at the prior. Integrating $V(h)=\int U(p)dG(p;h)$ by parts twice shows that the only information-dependent contribution is an integral of

$
H(p,h)=\int_0^pG(w;h)dw
$

against the nonnegative curvature measure $dU'(p)$. Consequently concavity in $h$ for every differentiable convex interim payoff requires $H(p,h)$ to be concave in $h$ for every threshold $p$, and that condition is sufficient within this representation.

An expanding posterior support can violate this requirement. If a low-belief region has zero probability over an initial information interval but later gains positive probability, its integrated CDF is first flat at zero and then positive. It cannot be concave. One can construct a decision problem whose payoff curvature concentrates near that threshold and therefore has nonconcave information value. Figure 3 illustrates the mechanism by placing extra payoff curvature where newly available posterior beliefs appear. This establishes existence of some affected decision maker, not failure of concavity for every utility function under that experiment.

## Using the result responsibly

To apply the paper, specify the actual signal technology, action constraints, prior, and acquisition cost before choosing an optimizer. Check null-information support, posterior convergence, policy uniqueness, and an integrable norm derivative. For a numerical experiment, solve posterior actions at each signal, integrate against the unconditional signal distribution, and compare the full net objective over the feasible information interval. Refine quadrature near rare revealing tails rather than treating them as negligible solely because their probabilities are small.

No datasets, trading universe, transaction-cost model, statistical inference exercise, or simulation hyperparameter search is reported in this theoretical paper. Its reproducible objects are the decision problems, sufficient conditions, proof steps, and analytic counterexamples. The main contribution is a disciplined explanation of why information benefits need not have the diminishing returns assumed by a convenient research-budget optimizer, together with precise reasons that some familiar normal-learning models escape the zero-initial-value mechanism.
