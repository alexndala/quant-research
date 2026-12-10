# Martingales and Arbitrage in Multiperiod Securities Markets

J. Michael Harrison and David M. Kreps, *Journal of Economic Theory* 20, 1979, pp. 381–408. Received May 24, 1978; revised February 9, 1979. [Source PDF](<../../Finance/MartingalesArbitrage_HarrisonKreps_1979.pdf>). The supplied PDF has 28 pages. Printed page numbers and the original theorem numbering are used below. This is a foundational theoretical paper, with a finite numerical example rather than an empirical experiment.

## Why this matters

The paper explains why contingent-claim prices can be computed under an alternative probability measure that makes traded prices martingales. It links that probability construction to an economic question: can the quoted prices support optimal choices by at least one agent with continuous, convex, strictly increasing preferences?

The resulting framework distinguishes existence of a viable price system, uniqueness of a particular claim's price, and exact attainability through the permitted strategies. This matters especially in continuous time. A claim may have a unique price because every admissible continuous positive pricing functional agrees on it, even when no finite sequence of trades generates it exactly. Conversely, enlarging the allowed strategy class carelessly can admit a doubling strategy that destroys viability.

The paper is therefore more than a recipe to replace physical drift by the risk-free rate. Its central contribution is to specify the claim space, topology, preferences, information, and trading restrictions under which that recipe is meaningful. These choices are part of the economic model, not dispensable technical decoration.

## Two-date economy and viability

Begin with a probability space $(\Omega,\mathcal F,P)$ and consumption dates zero and $T$. Terminal claims belong to $X=L^2(P)$, identifying random variables that agree almost surely. A net trade $(r,x)\in\mathbb R\times X$ means date-zero consumption $r$ and terminal consumption $x(\omega)$. Negative components are permitted; this is a net-trade formulation rather than a restriction to nonnegative consumption bundles.

Preferences are complete and transitive, with convex upper contour sets, continuity in the product of the ordinary real topology and the $L^2$ norm topology, and strict monotonicity. Adding strictly positive date-zero consumption is preferred; adding a nonnegative terminal claim positive with positive probability is also strictly preferred.

The class does not require expected utility, differentiability, or strict risk aversion. A linear positive preference functional is allowed. The probability measure specifies the null sets, the square-integrable claim space, and the topology of small payoff changes. It need not represent a single agreed physical forecast in every economic interpretation; equivalent beliefs can differ without changing which events are impossible.

A price system is $(M,\pi)$, where $M$ is a linear subspace of marketed terminal claims and $\pi$ is a linear date-zero price functional on it. Linearity and the subspace assumption encode frictionless trading and unrestricted short positions in marketed claims. The budget condition is $r+\pi(m)\le0$.

The system is **viable** if some agent in the stated preference class attains an optimal affordable net trade. By translating preferences around that optimum, an equivalent formulation has an agent content to choose zero net trade. This is existence of a supporting economy, not a claim that the observed prices support every possible agent or describe an empirically estimated representative household.

## Theorem 1: positive continuous extensions

Let $\Psi$ be the class of continuous linear functionals on all $X$ that are strictly positive on every nonnegative, nonzero claim. Theorem 1 states

$
(M,\pi)\text{ is viable}\quad\Longleftrightarrow\quad\exists\psi\in\Psi\text{ such that }\psi|_M=\pi.
$

Sufficiency is constructive: use preferences represented by $r+\psi(x)$. On the marketed budget set this quantity cannot exceed zero, so zero trade is optimal. Continuity, convexity, and monotonicity follow from the functional's properties.

For necessity, translate the optimal trade to zero. The strictly preferred set is open and convex, and disjoint from the affordable marketed set. A separating-hyperplane argument supplies a continuous linear functional. Strict preference for more current consumption makes its date-zero coefficient positive, allowing normalization to one. Strict monotonicity in terminal consumption then gives strict positivity on $X_+$, and affordability of a marketed claim and its negative forces the functional to agree with $\pi$ on $M$.

This proof explains the role of topology. Without continuity, the separating functional might not lie in the economically chosen dual space. Without strict positivity, an economically possible gain could receive zero price. Without convexity, the separation argument is unavailable. The theorem is not simply finite-dimensional no-arbitrage with those assumptions removed.

For a new claim $x$, augment the marketed space to $M+\operatorname{span}\{x\}$. Corollary 1 identifies its viable prices as

$
\{\psi(x):\psi\in\Psi,\ \psi|_M=\pi\}.
$

The claim is “priced by arbitrage” in the article's terminology when that set is a singleton. If several extensions disagree, existing prices alone leave an interval or set of consistent values. Its boundary need not be attained by a strictly positive extension, so an infimum or supremum should not automatically be labeled a viable price.

In finite dimensions, uniquely priced claims coincide with marketed claims. In infinite dimensions, the set of uniquely priced claims includes at least the norm closure of $M$ and can include more. Continuity means that all extensions agreeing on marketed claims also agree on their limits. Exact marketing and unique valuation are therefore different notions in this paper.

## Multiperiod market and permitted strategies

Section 3 adds trading dates $\mathcal T\subset[0,T]$, including endpoints; a filtration $(\mathcal F_t)$ with trivial initial information and $\mathcal F_T=\mathcal F$; and an adapted price process $Z=(Z_0,\ldots,Z_K)$. Initially, securities pay no interim dividends, $Z_0(t)=1$, and each risky price is square integrable at every trading date.

A simple strategy holds shares $\theta(t)$, may change positions only at finitely many **prespecified deterministic** dates, and uses only available information. It also satisfies integrability conditions on its position values. “Simple” does not require the same number of shares in all states: holdings at a trading date can depend on information then observed. What is fixed in advance is the finite date grid.

At a rebalancing date $t_j$, self-financing means

$
\theta(t_{j-1})\cdot Z(t_j)=\theta(t_j)\cdot Z(t_j).
$

Purchases are funded by contemporaneous sales; no intermediate consumption or capital infusion occurs. Initial cost is $\theta(0)\cdot Z(0)$ and terminal payoff $\theta(T)\cdot Z(T)$. Combining simple self-financing strategies gives a linear marketed space.

A simple free lunch has nonpositive initial cost and terminal payoff nonnegative almost surely and strictly positive with positive probability. If two strategies generate the same terminal claim at different costs, their difference produces an inconsistency of this kind, with the constant bond available to transfer a guaranteed surplus. Absence of simple free lunches makes the implicit marketed-claim price well defined.

For an infinite state space, absence of an individual simple free lunch is not by itself the paper's viability theorem. Viability additionally requires the corresponding positive continuous extension. One should not replace this distinction by an unqualified modern slogan equating every no-arbitrage condition with an equivalent martingale measure for every strategy class.

## Theorem 2: the martingale-measure correspondence

The article defines an equivalent martingale measure $Q$ by three requirements: $Q$ and $P$ have the same null sets, its density $\rho=dQ/dP$ lies in $L^2(P)$, and the primitive price processes are true $Q$-martingales relative to the specified filtration. With the bond normalized to one, $E_Q[Z_k(u)\mid\mathcal F_t]=Z_k(t)$.

Riesz representation gives every continuous linear functional on $L^2(P)$ the form $\psi(x)=E_P[\rho x]$. Strict positivity corresponds to $\rho>0$ almost surely, and the marketed unit bond imposes $E_P[\rho]=1$. Thus it becomes a probability density equivalent to $P$, not merely an arbitrary nonnegative state-price weight.

The correspondence is

$
\psi(x)=E_Q[x],\qquad Q(B)=\psi(1_B).
$

One direction uses self-financing and conditional expectation at each of finitely many trading dates. The value of a simple strategy has the same expected terminal value as initial cost, so the pricing functional extends marketed prices. Square integrability under $P$ and the $L^2$ density make the relevant products integrable under $Q$.

Conversely, fix $B\in\mathcal F_t$ and trade one share from $t$ to $u$ only if $B$ occurs, financing it through the bond. The zero-cost marketed terminal gain is $1_B[Z_k(u)-Z_k(t)]$. Its extension price is zero for every such event, forcing the conditional martingale equality. This elementary event-conditioned trade is the bridge from economic price consistency to a probabilistic martingale condition.

Combining Theorems 1 and 2 gives: viability is equivalent to existence of at least one such measure; a particular claim is uniquely priced exactly when $E_Q[x]$ is constant over all such measures; and all claims in $X$ are uniquely priced exactly when that measure is unique. The density's $L^2$ requirement is essential to these exact statements, not part of every later definition of a risk-neutral measure.

## Reconstructing the finite numerical example

Figure 1 has three dates, nine terminal states, a unit bond, and two risky securities initially priced at $(10,10)$. At date one the three observed nodes have prices $(11,9)$, $(11,10)$, and $(8,11)$. Requiring each current price to equal conditional expected next price gives first-step probabilities one third each. Physical probabilities need only be strictly positive on all nine states; their exact values do not enter the martingale probabilities.

The terminal nodes and conditional branch probabilities are:

| Date-one node | Terminal risky prices | Conditional martingale probabilities |
|---|---|---|
| $(11,9)$ | $(14,9)$; $(10,13)$; $(10,8)$ | $1/4$; $1/5$; $11/20$ |
| $(11,10)$ | $(14,9)$; $(8,13)$; $(11,9)$ | $1/4$; $1/4$; $1/2$ |
| $(8,11)$ | $(12,10)$; $(7,15)$; $(7,10)$ | $1/5$; $1/5$; $3/5$ |

Each node's linear system uses normalization plus two risky-price expectations, and has a unique positive solution. Multiplying by the one-third first-step probabilities gives terminal probabilities $1/12,1/15,11/60,1/12,1/12,1/6,1/15,1/15,1/5$. Positivity ensures equivalence, not just absolute continuity.

The deliberately path-dependent claim is

$
x=\left[2Z_1(2)+Z_2(2)-14-2\min_{0\le t\le2}\min\{Z_1(t),Z_2(t)\}\right]_+,
$

where the minimum is over the three available dates. Its terminal values are $(5,1,0,5,0,0,4,1,0)$. Identical terminal prices in two states can produce different payoff because their earlier prices differ. The expected payoff is $37/30\approx1.2333$, the paper's arbitrage value.

For implementation, a finite-tree routine can solve the positive conditional probability system at every node, verify current prices and normalization, then perform backward conditional expectations. Alternatively solve local replicating holdings; with full rank and no more than $K+1$ successor states for $K$ risky assets plus bond, completeness holds under the paper's viability/nondegeneracy qualifications. Counting branches alone is insufficient if payoff vectors are linearly dependent.

## Diffusion model, filtration, and drift removal

Section 5 has $K$ independent Brownian sources and $K$ risky prices satisfying

$
dY_t=\sigma(Y_t,t)dW_t+\mu(Y_t,t)dt,
$

with continuous coefficients, an everywhere nonsingular square volatility matrix, and the Brownian filtration. It assumes a well-defined original process and existence and uniqueness of the driftless comparison process $dY_t^*=\sigma(Y_t^*,t)dW_t$. These are substantive regularity and completeness inputs. The result does not cover arbitrary stochastic volatility, jumps, extra untraded Brownian factors, or filtration enlargement.

Define $a=-\sigma^{-1}\mu$, so $\sigma a+\mu=0$. The candidate density is

$
\rho_T=\exp\left(\int_0^T a(Y_t,t)'dW_t-\frac12\int_0^T\|a(Y_t,t)\|^2dt\right).
$

Under a legitimate density change, $W_t^Q=W_t-\int_0^t a(Y_s,s)ds$ is Brownian under $Q$, and substitution removes the original drift. Theorem 3 lists finite integrated squared $a$, square-integrability of the terminal density, and the true-martingale property of the driftless comparison process as conditions for the unique measure in this framework. Its proof invokes martingale representation, Girsanov, localization, and uniqueness of the driftless law.

In implementing a measure change, explicitly verify that the stochastic exponential is a true normalized martingale and that discounted prices are true martingales. A stochastic exponential is generally only a local martingale without additional conditions; a terminal moment calculation should not be substituted mechanically for all density-process regularity. The article invokes its cited results within its assumed diffusion setup. This note does not extend that sufficiency claim to arbitrary coefficients outside those assumptions.

Proposition 1 shows that observing the price history reveals the Brownian filtration: subtract the drift, invert the nonsingular volatility matrix, and recover Brownian increments through limiting stochastic sums. Consequently every terminal claim in the model can be represented as a measurable functional $f(Z)$ of the whole price path. This is why the uniqueness claim extends beyond vanilla terminal-price payoffs to path-dependent claims.

Martingale representation forces any candidate equivalent density process to have a Brownian-integral form. The requirement that prices have zero drift pins down its integrand uniquely through invertible $\sigma$. The corresponding risk-neutral price is $E_Q[f(Z)]$, equivalently the expectation of $f$ under the driftless comparison law, provided the claim lies in the chosen space. The theorem gives unique valuation; it does not construct a finite-date exact hedge for every such functional.

## Why admissible strategies cannot be ignored

Section 6 considers enlarging the strategy class. Allowing finitely many stopping-time rebalances can preserve the pricing correspondence in the Black–Scholes setting discussed. But allowing a random number of trades, finite on each realized path yet unbounded across states, can create an almost-simple doubling strategy.

The construction has opportunities at countably many deterministic times accumulating at $T$. After losses, increase stakes until a winning outcome occurs. Each path may use only finitely many trades, but the required borrowing is not bounded uniformly over states. In the model this can create zero initial cost and terminal wealth at least one almost surely. It is not an implementable profit opportunity with finite credit and realistic trading frictions; it is a counterexample to an inadequately restricted model.

Once strategies are enlarged, an equivalent martingale measure that prices all original simple strategies need not price every new strategy's terminal payoff by initial cost. Failure of integrability or limit interchange can break the familiar expectation argument. The paper leaves a full continuous-trading treatment for future work. It displays the stochastic-integral self-financing condition but does not prove all subsequent modern completeness or admissibility theorems.

## Numeraire, dividends, and exercise rights

Section 7 normalizes by a strictly positive traded security $B_t=Z_0(t)$, defining discounted prices $Z_k(t)/B_t$ and claim $x/B_T$. A uniquely valued claim then has original-unit price $B_0E_Q[x/B_T]$ under the appropriate normalized-market measure. For deterministic $B_t=e^{rt}$ and $B_0=1$, this becomes the familiar discounted expectation. Drift removal in the discounted stock means replacing its original drift by zero, or replacing the undiscounted drift by the risk-free rate; it is not removal of the geometric process's Ito correction by hand.

Changing units can change the claim-space norm if $B_T$ is unbounded or approaches zero. The normalized claim space has norm inherited from $E[(x'B_T)^2]$, and the relevant dual-density condition involves $(dQ/dP)/B_T$ in $L^2(P)$. If the numeraire is bounded above and away from zero, the ordinary $L^2$ topology is equivalent and this complication disappears.

With zero interest, interim cash flows can be accumulated in the bond to terminal time. This permits an informal reduction of dividend streams or random-date payments to terminal claims; the article explicitly leaves many process-space details to the reader. With a nonzero numeraire, discount each payment at its payment date before accumulation.

An option allowing a choice among claims $(x_\alpha)$ has bounds based on $\sup_\alpha\inf_QE_Q[x_\alpha]$ and $\sup_\alpha\sup_QE_Q[x_\alpha]$ in the discussion. The lower expression must not be silently replaced by an interchange of supremum and infimum. With a unique measure, exercise valuation becomes $\sup_\alpha E_Q[x_\alpha]$.

For an American put under the complete Black–Scholes setting, this is $\sup_{\tau\le T}E_Q[e^{-r\tau}(K-S_\tau)_+]$ over permitted stopping times. The discount and stock value must both correspond to exercise time, not terminal time. The article reduces valuation to optimal stopping; it does not supply a numerical grid, free-boundary algorithm, convergence rate, or empirical option-price comparison.

## Topology and limitations

For $X=L^p(P)$, continuous price functionals correspond to densities in the dual $L^q$ space, $1/p+1/q=1$, with appropriate topology choices at the endpoints. Enlarging the claim space can demand stronger density integrability. The paper notes that a nonzero-risk-premium Black–Scholes model's density is unbounded, so it need not be viable for an $L^1$ claim space requiring an essentially bounded dual density. This is a statement about the economic continuity class, not a claim that the ordinary Black–Scholes market has an executable arbitrage.

The framework assumes frictionless prices, unrestricted marketed-claim shorting, a finite collection of primitive assets, and carefully controlled strategies. Transaction costs, borrowing constraints, illiquidity, extra untraded risks, and alternative topologies require separate results. The primary practical lesson is to check exactly which measure, claim class, information filtration, and strategy class a valuation theorem uses. Under those conditions, martingale expectations provide a powerful route from primitive price dynamics to contingent-claim values; without them, uniqueness, replication, and no-arbitrage can diverge.
