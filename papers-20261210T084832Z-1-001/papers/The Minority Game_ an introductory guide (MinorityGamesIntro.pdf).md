# The Minority Game: an introductory guide

Esteban Moro, 2004. Review chapter prepared for *Advances in Condensed Matter and Statistical Physics*, edited by Elka Korutcheva and Rodolfo Cuerno; arXiv cond-mat/0402651v1, 26 February 2004. [Source PDF](<../../Finance/MinorityGamesIntro.pdf>). The file has a ResearchGate wrapper followed by the chapter: PDF page 2 is printed page 1. Page pointers below refer to PDF pages.

## Why this matters

The Minority Game isolates a practical problem in quantitative strategy research: an action can become less attractive precisely because other adaptive agents choose it. Success is endogenous to the population of competing strategies. Better forecasts, faster adaptation, and additional information need not improve collective outcomes when agents respond to the same opportunities.

This is an introductory synthesis of a theoretical literature, not an estimated trading strategy or a new empirical test. Its useful contribution is the connection between an implementable adaptive game, crowding and cancellation in strategy space, and analytical descriptions of the resulting phase transition. It explains why average predictability and aggregate volatility are different objects, why starting conditions can matter permanently, and why apparently similar simulation protocols can produce different outcomes.

The model has no realistic order book, transaction costs, balance sheets, or executable return series. Its financial relevance is a mechanism for competition over scarce opportunities. The review does not establish an investment premium, a capacity estimate in dollars, or a rule that can be traded profitably after costs.

## Economic problem and baseline game

The precursor is Arthur's El Farol problem. Agents decide whether to attend a bar that is enjoyable only when attendance is below a comfort threshold. Each agent maintains predictors, uses a currently successful predictor, and evaluates alternatives using observed attendance. Population behavior defeats a universally correct common forecast: if everybody expects an uncrowded bar and attends, the forecast invalidates itself.

The Minority Game makes the two alternatives symmetric. There are $N$ agents, conventionally an odd number, choosing actions $a_i(t)\in\{-1,+1\}$. Aggregate demand is

$
A(t)=\sum_{i=1}^{N}a_i(t).
$

An agent in the smaller group wins. Thus the winning action is $-\operatorname{sign}A(t)$. A generic payoff is $-a_i(t)g(A(t))$, where $g$ is odd and has the sign of its argument. The original binary-payoff version uses $g(A)=\operatorname{sign}A$. Linear-payoff variants use a scaled version of $A$.

The chapter occasionally calls $\operatorname{sign}A$ the winning group, although that is the majority action under its stated payoff. A reconstruction must fix this convention. Here “winning action” always means the minority action. Storing majority bits instead is possible, but strategy lookup tables and history transitions must then use that same convention throughout.

The public state is a history of $m$ binary outcomes. It has $P=2^m$ possible values. A strategy is a fixed lookup table mapping every state to an action, so there are $2^P$ possible strategies. Each agent is assigned a small number of tables at initialization, usually two in the examples and analytical work. These assignments remain fixed: this is quenched randomness, distinct from the randomness of tie breaking or public information during play.

It is unnecessary to enumerate the enormous full strategy space. Generate each assigned table directly by drawing its $P$ entries independently from equally likely signs. This produces the standard unrestricted random assignment. Restrictions to reduced strategy spaces are separate model choices.

Agent $i$ gives each table $r_{i,s}^{\mu}$ a virtual score $p_{i,s}$. At date $t$, the agent selects the table with the largest score and plays its prescription for the current state $\mu_t$. Ties require a specified random rule. All agents act using the same pre-update information. After calculating $A(t)$, update every assigned table, including unplayed alternatives:

$
p_{i,s}(t+1)=p_{i,s}(t)-r_{i,s}^{\mu_t}g(A(t)).
$

This counterfactual evaluation holds realized aggregate demand fixed. It does not recompute what demand would have been had the agent actually switched tables. That simplification is economically consequential: the agent evaluates an alternative without fully accounting for its own contribution to the market.

Initial scores are often all zero. They are not an innocuous implementation detail, because the low-information phase can retain memory of the initial bias. The payoff scale also matters when comparing a nonzero initial score with subsequent increments. A bias of 100 under binary payoffs is not automatically equivalent to a bias of 100 under increments proportional to $A/P$.

## A reproducible simulation specification

For an endogenous history, encode the latest $m$ outcomes as an integer $k_t\in\{0,\ldots,P-1\}$. Let $b_t$ be one when the winning action is $+1$ and zero otherwise. A consistent transition is

$
k_{t+1}=(2k_t+b_t)\bmod P.
$

The chapter's history example and modular expression mix indexing conventions; a zero-based implementation avoids that ambiguity. The choice of initial history, random seed, table assignments, score initialization, payoff function, and tie rule must be recorded.

A complete round consists of looking up prescriptions at the current state; selecting a highest-score table for every agent; collecting all actions; calculating the single aggregate demand; awarding virtual increments to all tables; and then advancing the public history. Updating some agents before choosing the actions of others would create an unintended asynchronous model. Updating only the selected table would create a different learning rule.

The random-information version replaces the history transition by an independent uniform draw from the $P$ states at each round. All agents still observe the same draw. This preserves a common coordination variable while removing feedback from previous winning outcomes. It is not equivalent to giving every agent independent private information.

Odd $N$ avoids $A=0$ in this binary-action game. Some chapter figures instead use even $N$ in particular variants. Reproducing those figures requires an explicit zero-demand convention; the review does not supply one universal convention covering every experiment. For new baseline code, odd $N$ is the simplest unambiguous choice.

The principal dimensionless control is

$
\alpha=\frac{P}{N}=\frac{2^m}{N}.
$

An experiment varies $N$ and $m$, performs a transient run, and measures the stationary-looking portion of the trajectory. It must also repeat independent table assignments. The chapter reports illustrative population sizes and memory lengths, but does not give a single universal burn-in, observation horizon, number of disorder realizations, seed list, or uncertainty calculation for all its figures. These inputs therefore remain replication choices rather than recoverable published constants.

A useful implementation audit verifies that $A$ has odd parity when $N$ is odd, minority actions receive positive payoff, virtual scores use the same realized demand, histories stay in range, and independent random actions give the benchmark variance discussed below. Such checks validate bookkeeping; they cannot demonstrate convergence in a phase with long memory.

## Performance, predictability, and what the figures establish

The main coordination statistic is the time variance $\sigma^2=\operatorname{Var}(A)$. Independent fair actions imply $\sigma^2=N$, giving a normalized benchmark $\sigma^2/N=1$. Smaller fluctuations mean a more balanced split and, typically, less waste. Distinguish the variance from the uncentered second moment if a finite run has nonzero mean demand.

Under the linear payoff $g(A)=A/P$, the sum of agents' realized payoffs is exactly

$
\sum_i -a_i\frac{A}{P}=-\frac{A^2}{P}.
$

This makes aggregate squared demand a collective loss. Under the sign payoff, the sum is instead $-|A|$. The number of winners is $(N-|A|)/2$. Consequently, the average winning fraction is $1/2-E|A|/(2N)$, not an exact function of variance alone. For odd $N$, the best feasible split has $|A|=1$ and winning fraction $(N-1)/(2N)$; the limiting statement “one half can win” suppresses this finite-population correction.

The introductory time series compare $N=301$, two strategies per agent, and memory lengths $m=2,7,15$ over an illustrative 500-step window (Figure 2, PDF page 6). Small memory exhibits conspicuous repeated structure; sufficiently large memory looks much closer to independent fluctuations. This window is an illustration, not a published universal estimation horizon.

Figure 3 compares populations $101,201,301,501,701$, again with two strategies, and shows approximate collapse when normalized variance is plotted against $\alpha$ (PDF page 7). At very large $\alpha$, agents scarcely exploit common opportunities and the independent-action benchmark is approached. At small $\alpha$, the usual zero-score initialization can yield volatility much greater than that benchmark, approximately scaling inversely with $\alpha$. Between these regimes there is a region of improved coordination.

The early numerical discussion places the volatility minimum broadly around $\alpha\simeq0.5$. Later analytical discussion identifies the symmetry-breaking critical point near $\alpha_c=0.33740$. These should not be silently treated as the same numerical claim. A finite-size volatility minimum, an approximate introductory description, and the analytically defined transition are different objects.

The chapter also measures conditional predictability of the outcome sign. With $W$ defined consistently as either majority or minority sign, its square-based statistic can be written

$
H_W=\frac1P\sum_{\mu=1}^{P}\left(E[W_{t+1}\mid\mu_t=\mu]\right)^2.
$

Reversing every sign leaves this statistic unchanged. The low-$\alpha$ symmetric phase has vanishing sign predictability, whereas the asymmetric phase has nonzero predictability. At sufficiently large information dimension predictability can decline again. These are conditional properties of the artificial game. They do not imply that a random information label forecasts an external asset return.

A related diagnostic is the frozen fraction: agents that persistently use one of their two tables. Its behavior changes across the transition and peaks near the critical region in the displayed results. Finite simulations need a declared operational definition of freezing, such as no switches over a specified window. A long finite spell does not prove permanent freezing. The usual statements about the frozen fraction also depend on initialization.

## Crowds, anticrowds, and the role of information

A table can be paired with its opposite. If equally sized groups follow these opposite prescriptions, their contributions to aggregate demand cancel state by state. Coordination depends on the population imbalance between such crowds and anticrowds, not simply on how many agents own a profitable-looking table.

There are $2^P$ possible tables, but their action vectors lie in a space of dimension $P$. Thus the relevant information-to-population comparison is $P/N$, not the total table count divided by $N$. Crowding is associated with many agents relative to the available information dimension. A strategy-space bullet in the review reverses the inequality for this crowded case; its surrounding explanation and phase plots make the intended small-$\alpha$ regime clear.

For signs, a normalized Hamming distance can be defined without ambiguous factors as $d(r,s)=(2P)^{-1}\sum_\mu(1-r^\mu s^\mu)$. Identical tables have distance zero, opposite tables distance one, and independent random tables have expected distance one half. These relationships explain cancellation geometrically. They do not by themselves calculate the adaptive occupation numbers of the tables.

Replacing endogenous history with common random information preserves much of the phase structure and normalized volatility behavior (Figures 6–7, PDF pages 10 and 12). However, the temporal pattern differs: the short-memory endogenous example retains periodic structure that the random-information trajectory does not. The lesson is that a shared information label can coordinate competing adaptive agents even when it contains no externally useful forecast. It is not a theorem that endogenous history is irrelevant to every observable or extension.

## Two-strategy reduction and batch dynamics

The analytical reduction concentrates on two tables per agent. Define

$
\omega_i^\mu=\frac{r_{i,1}^\mu+r_{i,2}^\mu}{2},\qquad
\xi_i^\mu=\frac{r_{i,1}^\mu-r_{i,2}^\mu}{2},\qquad
q_i=\frac{p_{i,1}-p_{i,2}}2.
$

Let $s_i=+1$ select table 1 and $s_i=-1$ select table 2. Away from ties $s_i=\operatorname{sign}q_i$. The action and aggregate demand are

$
a_i^\mu=\omega_i^\mu+\xi_i^\mu s_i,\qquad
A_\mu=\Omega^\mu+\sum_i\xi_i^\mu s_i,\qquad
\Omega^\mu=\sum_i\omega_i^\mu.
$

The factor of one half in the definition of $q_i$ matters. The review's displayed score-difference convention and update omit a corresponding factor, and its strategy-selector indexing is inconsistent with the stated difference. The definitions here make the selector and increments mutually consistent. From the virtual-score rule,

$
q_i(t+1)=q_i(t)-\xi_i^{\mu_t}g(A(t)).
$

For linear payoff $A/P$, the increment is $-\xi_i^{\mu_t}A(t)/P$. Averaging over public patterns motivates a batch description. Define a positive Gram matrix and a field by

$
K_{ij}=\frac1P\sum_\mu\xi_i^\mu\xi_j^\mu,\qquad
h_i=\frac1P\sum_\mu\xi_i^\mu\Omega^\mu.
$

A batch update, with its clock absorbed into a positive step parameter $\eta$, is

$
q_i(t+1)=q_i(t)-\eta\left[h_i+\sum_jK_{ij}s_j(t)\right].
$

The review uses an anti-Hebbian coupling with the opposite matrix sign. Calling the positive matrix $K$ here avoids confusing its sign with that convention. Factors involving $P$ can be absorbed into the batch clock, but doing so must be declared when initial biases, finite step sizes, or learning temperatures are compared.

This batch process is an analytically useful approximation or related model. It is not the exact sample path obtained by averaging an already adaptive online trajectory: the choices themselves evolve while public states arrive. Figure 9, using $N=100$ and two strategies, shows quantitatively different batch and online volatility. Agreement on a qualitative phase diagram does not license treating their time scales and paths as identical.

## Effective objective and limits of the optimization analogy

For a vector of mean choices $m_i\in[-1,1]$, define the normalized quadratic objective

$
\mathcal H(m)=\frac{1}{2P}\sum_\mu\left(\Omega^\mu+\sum_i\xi_i^\mu m_i\right)^2.
$

Its derivative is $\partial_i\mathcal H=h_i+\sum_jK_{ij}m_j$. The objective measures squared conditional mean demand, with an explicitly chosen normalization. It is distinct from the binary-sign predictability $H_W$ and from realized demand variance. The chapter uses related Hamiltonian notation with different normalizations; these quantities should not be substituted for one another without tracking factors.

A smooth choice approximation $m_i=\tanh(\Gamma q_i)$ and a suitably scaled continuous clock lead to

$
\dot m_i=-\Gamma(1-m_i^2)\partial_i\mathcal H.
$

Then

$
\frac{d\mathcal H}{dt}=-\Gamma\sum_i(1-m_i^2)(\partial_i\mathcal H)^2\leq0.
$

This is the mechanism behind the relaxation analogy: interior agents respond along a downward objective direction, while nearly frozen choices respond weakly. The normalization and smooth-choice assumptions are part of the derivation. The discontinuous original sign-choice game is not automatically ordinary gradient descent in the score vector, and this argument does not prove a unique stationary state throughout the phase diagram.

With common independent random information, one can separate the conditional mean contribution from fluctuations in choices. If $m_i=E[s_i]$, the uncentered demand second moment contains $2\mathcal H(m)$ plus terms involving the covariance of the strategy choices. Neglecting off-diagonal choice covariances gives the useful approximation

$
E[A^2]\approx2\mathcal H(m)+\sum_i\left(\frac1P\sum_\mu(\xi_i^\mu)^2\right)(1-m_i^2).
$

This expression is not a universal exact identity for endogenous history or correlated choice fluctuations. Its implication survives the qualification: minimizing predictable conditional demand need not minimize total volatility. Random switching by unfrozen agents contributes additional fluctuations, and cross-agent correlations can change them further.

The review connects this objective to disordered statistical mechanics. Replica calculations describe its stationary minima and reproduce the ergodic, higher-$\alpha$ region well (Figure 8). Extending that stationary minimization argument into the low-$\alpha$ region fails to describe the dependence on initial scores and the observed volatility branches. Analytical convenience must not erase a regime where the required assumptions break down.

## Adaptation horizons, memory, and nonergodicity

The finite-window update experiments interpolate between reacting to individual outcomes and averaging over many observations. Figure 10 compares windows $M=1,2,P,2P$ and the batch limit for $N=100$. Short windows can remain above the random benchmark, while substantially longer windows improve coordination in the displayed setting. This is evidence that noisy, aggressive adaptation can be collectively harmful; it is not a universally optimal numerical choice of $M$.

A consistent average over $M$ observations uses indices $0$ through $M-1$ and factor $1/M$. The review prints a sum whose endpoints include an additional observation. Replication should resolve this finite-window convention rather than copying the indexing literally.

Initial-score dependence is especially important below the critical point. Figure 11 contrasts an unbiased start with an initial score advantage of 100, at memory seven and two strategies. Low-$\alpha$ normalized volatility can follow a high-volatility branch approximately proportional to $\alpha^{-1}$ or a much lower branch with behavior approximately proportional to $\alpha^{1/2}$. These are alternative histories of the adaptive system, not two predictions for the same completely specified initialization.

Generating-functional methods retain two-time correlations and responses after averaging over the fixed random tables. A stationary treatment typically imposes time-translation invariance and a finite integrated response. The response diverges at the critical region, signaling the loss of those simplifying assumptions. The review explains this mechanism but does not supply every self-consistent kernel and numerical solver needed to reconstruct the full dynamical calculation from this chapter alone. The cited original analytical papers are required for that level of reproduction.

Hysteresis under slowly changing parameters is consistent with the same warning: the current population-to-information ratio may not completely identify the realized state. An empirical analogy would be path-dependent positioning, but the chapter supplies no direct measurement of such hysteresis in a financial market.

## Interpretation and replication boundaries

The strongest supported takeaway is conditional. A population of adaptive agents can improve on independent random decisions, yet common forecasts and rapid reactions can also create destabilizing crowds. The result depends on public-information structure, how alternative strategies are evaluated, adaptation horizons, and initial scores. Neither more memory nor faster updating is a monotone guarantee of better outcomes.

A serious reconstruction should report separate experiments for endogenous and independent random information; distinguish online, finite-window, and batch rules; and show multiple initial-score settings below the transition. Report normalized variance, mean demand, sign predictability, and a declared freezing diagnostic, together with uncertainty across independent table assignments. Long trajectories from one fixed assignment are not substitutes for that cross-assignment uncertainty.

Important ingredients of actual strategy deployment remain absent: continuous portfolio weights, heterogeneous capital, risk limits, costs, endogenous entry and exit, informational asymmetry, and realized wealth. The agents' virtual scores are cumulative hypothetical success measures rather than automatically self-financing account values. Extensions discussed in the review address some dimensions, including probabilistic choice and market applications, but do not validate the baseline as a realistic calibrated market model.

For quantitative research, the chapter is most valuable as a controlled warning about feedback. A strategy's standalone historical signal quality does not determine its equilibrium payoff once a competing population adapts to it. Reimplementing the specified game makes that externality observable. Turning the mechanism into a trading or allocation recommendation requires additional data, institutions, and identification that this introductory review does not provide.
