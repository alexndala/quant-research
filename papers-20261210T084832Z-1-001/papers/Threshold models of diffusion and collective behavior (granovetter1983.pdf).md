# Threshold models of diffusion and collective behavior

Mark Granovetter and Roland Soong (1983), *Journal of Mathematical Sociology* 9(3), 165–179; DOI 10.1080/0022250X.1983.9989941. [Source PDF](<../../Finance/granovetter1983.pdf>). The 2010 online posting and 2013 download dates on the wrapper are not the article's publication year. PDF page 2 begins printed page 165. This is a self-contained theoretical extension of Granovetter's 1978 model, not the same paper.

## Why this matters

Small changes in the composition of a population can cause large changes in aggregate participation when decisions depend on others' previous decisions. Granovetter and Soong make that mechanism explicit using heterogeneous adoption thresholds. The same average willingness to participate can coexist with different collective outcomes, depending on the distribution near the point where a cascade starts and the system's history.

For quantitative finance this is a conceptual model of endogenous participation, crowding or imitation, rather than an estimated asset-pricing or trading model. Its main contributions are a distribution-based dynamic analysis, a worked discontinuity and hysteresis example, and an extension with both adoption and abandonment thresholds that produces oscillation without random shocks. It does not estimate financial contagion probabilities or demonstrate a profitable signal from observed investor behavior.

## Basic model and update convention

Consider a fixed population of $N$ people making binary decisions at discrete times. Each person has a threshold specifying how many, or what fraction, of the population must already participate before that person participates. Thresholds summarize heterogeneous motives; the model does not derive them from a utility function. Mixing remains homogeneous: everyone observes and responds to the same aggregate participation rate rather than a personal network.

Let $r_t$ be the participating fraction and $F$ the cumulative distribution of lower thresholds. With simultaneous updating,

$
r_{t+1}=F(r_t).
$

The convention is participation when the threshold is less than or equal to the observed fraction. $F(0)$ represents zero-threshold instigators. Starting at $r_0=0$ activates them, then successively activates people whose thresholds are reached. In a finite population the count version is obtained from the empirical distribution, with rounding and the denominator convention recorded explicitly.

If starting from zero with lower thresholds only, the trajectory is nondecreasing: $r_1\geq r_0$, and monotonicity of $F$ propagates that inequality. It reaches a fixed point in finitely many count changes. This does not imply that every arbitrary initial condition represents irreversible cumulative adoption. The general map recomputes the next active set from the previous aggregate state; a model in which adopters can never exit must explicitly retain that constraint if using arbitrary seeds.

The familiar example has 100 people with count thresholds $0,1,\ldots,99$. One instigator starts a complete cascade. Replacing the threshold-one person with another threshold-two person leaves virtually the same distribution of individual traits but stops the cascade after one person. This demonstrates the importance of the ordering and gaps in thresholds, not that individual characteristics have no causal effect.

## Equilibria, local stability and identification

An equilibrium solves $r_e=F(r_e)$, represented by an intersection with the 45-degree line. For differentiable $F$, a perturbation $h_t=r_t-r_e$ obeys

$
h_{t+1}=F'(r_e)h_t+O(h_t^2).
$

If $|F'(r_e)|<1$, the fixed point is locally attracting; if greater than one, it is repelling. For a CDF the slope is nonnegative, so instability comes from a slope above one rather than alternating sign. At slope exactly one, linearization is inconclusive and higher-order terms and the direction of approach matter. The source's sentence describing unit-slope “neutral stability” is not a general theorem; it also contains a repeated “negative” in its one-sided description (printed p. 169).

Starting at zero selects the lowest reachable equilibrium, which may differ from another stable equilibrium attainable from a larger initial participation level. Aggregate equilibrium alone does not identify the underlying threshold distribution: many distributions pass through the same fixed point. Conversely, nearly equal distributions can have quite different selected equilibria. A regression of participation on personal traits that omits this interaction mechanism can therefore conceal the traits' effect through thresholds.

The claim is conditional on the chosen dynamic model. It is not a proof that ordinary regression is always uninformative or that observed timing uniquely reveals a person's structural threshold. Common shocks, delayed observation, strategic waiting and network differences can all change the mapping from latent preferences to observed adoption.

## Worked polynomial family

The authors approximate threshold distributions with polynomial densities. For a symmetric quadratic density on $(0,1)$, with point mass $d=F(0)$ at zero, write

$
f(x)=ax^2-ax+c,\qquad c=1-d+a/6,
$

$
F(x)=\frac a3x^3-\frac a2x^2+(1-d+a/6)x+d.
$

The symmetry condition is $f'(1/2)=0$, not $f(1/2)=0$; this distinction is clear in the rendered source. Normalization gives $F(1)=1$. The continuous density must remain nonnegative: for $d=0.05$, the admissible range is $-5.7\leq a\leq11.4$. For negative $a$ the minimum is at the endpoints, requiring $0.95+a/6\geq0$; for positive $a$ the minimum is at one half, requiring $0.95-a/12\geq0$. A simulation must enforce these restrictions rather than treat every cubic as a CDF.

Solving $F(r)-r=0$ gives unity and

$
r_\pm=\frac14\left(1\pm\sqrt{1+48d/a}\right),
$

when these expressions are real and lie in the unit interval. The special case $a=0$ must be solved directly rather than divided by zero: $F(r)=d+(1-d)r$, so for positive $d$ unity is the only fixed point.

At $d=0.05$, $a=-3$, the equilibria are approximately 0.1382, 0.3618 and 1. Their derivatives are 0.8073, 1.143 and 0.45, respectively. The lower and upper fixed points attract nearby paths, while the middle one separates their basins. These are deterministic calculations, not fitted adoption rates.

Increasing $a$ toward −2.4 makes the two lower equilibria meet at 0.25, where the derivative is one. Beyond that value the two roots disappear, leaving full participation as the only equilibrium in this family. For $d=0.05$, the discriminant is $1+2.4/a$, making the threshold −2.4 transparent. Figure 4 prints “$a=2.4$” while the surrounding derivation requires **−2.4**; the note follows the algebra and text.

Once the system moves to the upper equilibrium, reversing the parameter change need not restore the previous participation level because unity remains stable over the negative-$a$ range. This is path dependence under the given update process. It does not mean that a sufficiently large negative perturbation could never leave the upper basin, nor that all behavioral changes are irreversible.

The parameter $a$ is interpreted as changing the shape or polarization of the threshold distribution. That is a qualitative interpretation, not a universal measure of polarization across distributions. The example holds the zero-threshold mass fixed while changing the continuous density, so it should not be described as merely adding instigators.

## Adding upper thresholds: bandwagon and snob effects

A lower threshold $L$ induces participation once enough others participate; an upper threshold $U\geq L$ induces exit once participation becomes too widespread. With the convention $L\leq r<U$, the next participating fraction is

$
r_{t+1}=P(L\leq r_t<U)=F_L(r_t)-F_U(r_t)\equiv G(r_t).
$

The subtraction works because $U\geq L$ makes the group already above its upper threshold a subset of the group above its lower threshold. Arbitrary marginals that violate this ordering do not define the stated individual model. Atoms also require explicit equality conventions; the smooth example avoids most boundary ambiguity.

Unlike a CDF, $G$ need not increase with $r$. More participation can activate some people and deactivate others. The stability criterion becomes $|G'(r_e)|<1$. A negative derivative can produce alternating convergence, and a derivative below −1 can destabilize a fixed point through oscillation.

This is not a model of random fatigue or adverse product experience. The authors discuss those mechanisms but do not formally implement them. Exit in the developed model is a response to the aggregate participation rate crossing an upper threshold. Since the map is recomputed each period, people can re-enter as participation falls; permanent abandonment would need another state variable.

## Fully specified oscillation example

On the triangular support $0\leq L\leq U\leq1$, the paper specifies joint density

$
f_{L,U}(l,u)=24(1-u)(u-l).
$

It integrates to one. Integrating out $u$ gives $f_L(l)=4(1-l)^3$, while integrating out $l$ gives $f_U(u)=12u^2(1-u)$. Therefore

$
F_L(r)=1-(1-r)^4,\qquad F_U(r)=4r^3-3r^4,
$

$
G(r)=4r-6r^2+2r^4=2r(r-1)^2(r+2).
$

The CDF expressions are derived here to make the example implementable; the paper prints the joint density and resulting $G$. The nonzero fixed point is around 0.56 with slope around −1.3, so it is unstable. Iteration from a generic nonzero starting value settles into a period-two cycle near 0.348 and 0.695, as reported on printed p. 173. To check stability of that cycle use the product $G'(r_a)G'(r_b)$, the derivative of the two-step map, rather than the derivative at either cycle point separately.

There is also a zero fixed point, since $G(0)=0$, with derivative $G'(0)=4$. It is unstable to positive perturbations, but an exactly zero starting state remains zero forever. The text's “only available equilibrium” overlooks this boundary solution. A reproducer must supply a positive seed to see the stated oscillation; starting the lower/upper-threshold example at exactly zero will not initiate adoption. Nor will an exactly chosen unstable nonzero fixed point depart without rounding or a perturbation.

For computational verification, evaluate $G$ and its derivative $4-12r+8r^3$, iterate a positive seed, discard transients, and compare alternating limits and their multiplier. Record the seed, precision, stopping tolerance and transient length. The paper does not specify these numerical settings, so they are implementation choices, not reported inputs.

## Chaos discussion and its limits

The authors relate the hump-shaped map to period-doubling results for one-dimensional systems and illustrate how a coefficient controlling its height changes the fixed-point slope. The argument is that deterministic heterogeneous response can produce complicated aggregate dynamics. They do not provide a calibrated bifurcation experiment, a critical chaos parameter, a Lyapunov exponent or a statistical test against stochastic noise.

Simply replacing the coefficient 2 in $G$ by an arbitrary larger number is not automatically a valid threshold model. The new map must remain between zero and one and must correspond to ordered lower and upper threshold distributions. Multiplying a normalized joint density by a new constant without renormalizing destroys its probability interpretation. A proposed parameterized family must therefore be specified and checked, rather than assuming all mathematical hump maps are economically admissible.

The source says steep adoption with delayed snob effects can yield volatile behavior, whereas slow adoption followed quickly by exit can yield a stable equilibrium. These are qualitative implications of response geometry. “Indistinguishable from random noise” should not be read as a demonstrated econometric equivalence: deterministic chaos can have testable structure, and noisy finite samples can make either diagnosis difficult.

## Networks and empirical design

The principal model assumes everyone reacts to the same aggregate fraction. The authors discuss a sociomatrix that weights one person's influence on another, as well as spatial and network-distance formulations. Such an extension needs an individual state vector and weighted local participation, rather than the single aggregate CDF map. The paper does not estimate a network or supply a general closed-form solution.

Analogies to mean-field and Ising models motivate further research. In particular, the suggestion that a higher-dimensional social distance representation might make mean-field predictions accurate is speculative. The critical-dimension statement from a particular physical model is not a theorem that every four-dimensional social network is well represented by the scalar threshold map.

For data analysis, the authors propose observing binary adoption and its exact timing, treating participation before adoption as an observed threshold, then relating those thresholds to personal characteristics. They discuss data collected in 1973 on 25 Korean villages and propose leaving out one village at a time: estimate on the other 24, predict thresholds and collective adoption in the held-out village, and compare with approaches based directly on individual traits.

This is a proposed validation design. No regression coefficients, prediction errors, village-level adoption estimates, confidence intervals or completed cross-validation results are reported. The source explicitly notes right-censoring: a person who has not adopted by the study end should not automatically be assigned a true 100% threshold. Network data create further complications. Observation intervals, adoption reversals, exogenous exposure and delayed decisions can also prevent observed aggregate participation at adoption from identifying the structural threshold; these are identification qualifications rather than additional results in the article.

## What can be replicated and what cannot

The deterministic examples are reproducible from the equations above: construct valid threshold CDFs, solve the fixed-point equations, classify derivatives, iterate from recorded initial states and vary parameters within the probability constraints. Distinguish sensitivity to initial participation from sensitivity to the distribution itself, and distinguish a stationary point from an attracting one. For the upper-threshold model, preserve re-entry and the positive seed needed for the reported cycle.

The article's central lesson is that collective outcomes depend on interaction structure and the full distribution of response thresholds. It supplies mechanisms for cascades, discontinuous shifts, path dependence and oscillation. It does not identify investor thresholds from prices, establish a distribution for financial returns or complete the proposed empirical study. Applying it to markets requires new evidence about who influences whom, what is observed when decisions are made, and whether apparent adoption changes reflect social interaction rather than shared information.
