# Quasi-arbitrage and Price Manipulation

Gur Huberman and Werner Stanzl, Columbia Business School and Yale School of Management. Working paper dated May 24, 2001. [Source PDF](<../../Finance/TransactionCosts_HubermanStanzl_2001.pdf>). This note concerns the supplied 62-page working-paper version, including Appendices A–C. PDF page numbers equal printed page numbers plus two after the cover and abstract.

## Why this matters

An execution-cost model can fit observed trades and still offer an optimizer a profitable round trip generated solely by its own impact assumptions. Huberman and Stanzl ask which price-response rules survive that consistency test when execution prices are uncertain at order submission. Their central distinction is between the immediate transaction-price response and the permanent revision to subsequent prices. The permanent component is highly constrained by the absence of scalable manipulation; the immediate component has considerably more freedom when modeled separately.

The main result is conditional. In a stationary market with the specified trading opportunities, noise assumptions, admissibility conditions, and access to arbitrarily many trades, absence of quasi-arbitrage requires **expected permanent impact to be linear**. With Gaussian residual order flow, an additional convolution argument strengthens expected linearity to linearity of the underlying function almost everywhere. The result does not say that every observed nonlinear market-impact curve is impossible. It does not identify temporary effects with permanent effects, cover all transient-impact models, or allow one to ignore participation limits and changing liquidity.

For a quantitative implementation, the transferable contribution is a set of round-trip tests and quadratic-form conditions. Before optimizing execution, check whether the fitted model rewards unnecessary trading, whether cross-impact is symmetric in consistent units, and whether time-varying slopes permit buy-then-sell manipulation. This is a theoretical paper: there is no new empirical dataset, calibrated execution backtest, or estimated net trading alpha.

## Trading, information, and prices

There are $K$ assets and $N$ trading rounds within a fixed short interval, such as a day or week. The risk-free rate is set to zero. Signed order $q_n$ is positive for a purchase and negative for a sale. Other investors' net order flow is $\eta_n$; public value-relevant news is $\epsilon_n$. The latter is known before the trader chooses the current order, while current residual order flow is not. Orders are submitted simultaneously and filled by competitive liquidity providers.

Let $\widetilde p_n$ be the pretrade quote and $p_n$ the actual execution price. Equation (2) gives

$
\widetilde p_n=\widetilde p_{n-1}+U_{n-1}(q_{n-1}+\eta_{n-1})+\epsilon_n,\qquad p_n=\widetilde p_n+P_n(q_n+\eta_n).
$

$U_n$ is the permanent price-update function. $P_n$ is the immediate price-impact function, including whatever permanent and temporary components are reflected in execution. The difference $P_n-U_n$ is the temporary component under this convention. A trade is charged its entire quantity times the execution price; there is no separate integration down a marginal limit-order-book schedule. Importing a different execution-price convention changes the half-impact conditions derived below.

The residual-flow and news sequences are IID, zero mean, mutually independent, and defined on symmetric supports. Traders can condition orders on the public history, but not current unobserved $\eta_n$. Impact functions are known rather than estimated with error. Price uncertainty therefore remains even with perfect knowledge of the impact law. Symmetric trade domains admit positive, negative, and zero positions; rational approximation assumptions support parts of the linearity argument. Some propositions use real-valued unbounded orders, while others allow discrete symmetric domains.

A special case sets $U_n=(I-\alpha)P_n$, with diagonal $\alpha$ entries between zero and one. Quotes then blend the previous quote and transaction price. When $\alpha=0$, all impact is permanent and transaction prices follow $p_n=p_{n-1}+U_n(q_n+\eta_n)+\epsilon_n$. When permanent and immediate impact are linked by a nonzero proportionality factor, restrictions on permanent impact transfer to immediate impact. The purely temporary boundary requires separate care.

The framework permits additive price processes that can become negative under unbounded shocks. Where the paper imposes trading admissibility, it frequently uses nonnegative **expected** prices. That is weaker than pathwise nonnegative prices, a margin constraint, or a real trading institution's position limit. Those distinctions matter when assessing whether a theoretical manipulation can actually be scaled.

## Arbitrage concepts and market assumptions

A round trip satisfies $\sum_{n=1}^Nq_n=0$, ending with no risky inventory. Its revenue is

$
\pi_N^0=-\sum_{n=1}^Np_n'q_n-c(N),
$

where $c(N)$ is the fixed cost of $N$ transactions. Costs are zero or grow as $O(N^\kappa)$ with $\kappa<2$. Proportional per-share costs can also be incorporated in the immediate execution-price function. These cost assumptions are important: the manipulative constructions often have expected gains of quadratic order in trade count, overwhelming subquadratic fixed costs.

The paper distinguishes four notions:

| Concept | Requirement |
|---|---|
| Price manipulation | A round trip with positive expected revenue |
| Unbounded manipulation | A sequence of round trips with expected revenue tending to infinity |
| $\delta$-arbitrage | A round trip whose expected revenue divided by its standard deviation exceeds a chosen positive bound $\delta$ |
| Quasi-arbitrage | A sequence with both expected revenue and that ratio tending to infinity |

A quasi-arbitrage need not have vanishing absolute risk. Risk may diverge, provided expected profit grows faster. If the payoff opportunity is divisible, scale each payoff by a suitable positive weight to make expected profit diverge while standard deviation vanishes. Divisibility is an additional assumption: scaling a payoff is not automatically equivalent to scaling orders inside a nonlinear impact model.

The basic market class $\mathcal M_1$ assumes finite first moments of the impact functions. $\mathcal M_2$ additionally controls the growth of per-period variances as trading frequency rises. For fixed order sizes, immediate-impact variance, permanent-impact variance, and news variance have orders $N^{a},N^{b},N^{c}$ with all exponents below one. This permits substantial growth of total risk over the fixed horizon but prevents it from overwhelming the constructed quadratic expected gains. The strengthened classes $\mathcal M_1^0,\mathcal M_2^0$ assume $\widehat U(q)\geq-\widehat U(-q)$ for purchases, where $\widehat U(q)=E[U(q+\eta)]$.

Proposition 1 uses different classes for different exclusions: no quasi-arbitrage in $\mathcal M_2^0$, no unbounded manipulation in $\mathcal M_1^0$, no $\delta$-arbitrage in $\mathcal M_2$, and no manipulation in $\mathcal M_1$. They should not be collapsed into an unconditional equivalence across arbitrary markets. Stronger growth and symmetry assumptions are introduced again for the multi-asset quasi-arbitrage proof.

## Stationary permanent impact: result and proof mechanism

A function is quasi-linear in the paper's terminology if

$
U(y)=\Lambda y+S_U(y),\qquad E_n[S_U(q_n+\eta_n)]=0
$

for every admissible history-measurable order, with $\Lambda$ positive semidefinite. In one dimension, $\Lambda=\lambda\geq0$. The supplementary function can be nonzero pointwise while disappearing after averaging over residual flow. Thus quasi-linearity is stronger than a regression looking approximately linear on a few order sizes, but weaker than exact pointwise linearity.

Proposition 1 requires stationary permanent impact to have this form under each of its specified no-manipulation conditions. The proof, outlined on PDF pages 19–20 and developed in Appendix A, has three economic steps.

First, asymmetry between expected buy and sell updates permits a long sequence of purchases followed by offsetting sales, or its reverse. The leading expected profit is proportional to

$
\tfrac12m^2q[\widehat U(q)+\widehat U(-q)].
$

The appropriate sign generates a positive quadratic term. Immediate execution penalties contribute lower-order terms when order size is held fixed, and fixed costs grow more slowly than $m^2$. Under the stated variance bounds, standard deviation grows at an exponent strictly below two, making the profit/risk ratio diverge. The assumptions restricting expected prices explain why upward versus downward price drift cannot always be treated identically for the weaker quasi-arbitrage condition.

Second, jumps or discontinuities in expected impact can be exploited by buying and selling nearby quantities at substantially different per-unit update rates. Rational approximation and continuity arguments prevent the irregularity from evading the trade-splitting construction.

Third, unequal expected permanent impact per share at two positive sizes permits a round trip using different purchase and sale lot sizes. For rational $q$ with $mq$ integral, buy $q$ units in each of $m$ rounds and sell one unit in each of $mq$ rounds, or reverse the construction. Leading expected gains are proportional to $m^2q[\widehat U(q)-q\widehat U(1)]$. Avoiding both directions requires $\widehat U(q)=\lambda q$. Independence of current residual flow then extends this unconditional convolution identity to all history-measurable orders.

The mechanism is not a forecast of the asset's fundamental value. It exploits path dependence: different decompositions of the same net quantity leave different cumulative permanent price moves. A concave positive permanent curve can reward many small buys followed by a large sale. A purely temporary nonlinear curve need not have that defect because it does not create the same persistent price path.

Proposition 2 strengthens the result when residual flow is zero or normally distributed on the real line. Zero flow makes expected and pointwise functions identical. With Gaussian flow, a convolution/Fourier uniqueness argument, under the appendix's integrability assumptions, eliminates the supplementary function. Hence $U(q)=\lambda q$ almost everywhere. This distributional strengthening is not valid for arbitrary residual-flow laws.

Appendix B gives explicit exceptions. With symmetric two-point flow at $\pm a$, the supplementary function can satisfy $S(x)=-S(x-2a)$. With uniform flow on $[-s,s]$, it can be $2s$-periodic with zero average over a period, subject to the specified regularity. For triangular flow on $[-s,s]$, the stated form is $S_1(q)+qS_2(q)$ with $s$-periodic components and zero-mean restrictions. These examples explain why the general result is about a convolution of impact with the noise distribution.

## Immediate costs and safe special cases

Permanent linearity alone is not sufficient: execution costs can still be too small or have the wrong sign. Proposition 4 requires the expected buy/sell execution-price spread to be at least the expected permanent update for a purchase, and rules out constant immediate impact when the permanent component is nonzero. The strongest simple characterization is obtained when $U=(1-\alpha)P$ with a nonzero link. Then the paper connects quasi-linearity of both functions to its corresponding no-manipulation conditions.

For an implementable scalar benchmark, take $U(q)=\lambda q$ and $P(q)=\mu q$, with zero-mean independent shocks. For deterministic round trips, direct expansion gives

$
E\sum_np_nq_n=(\mu-\tfrac12\lambda)\sum_nq_n^2+c(N).
$

Here the fixed cost is included on the cost side. The identity uses $\sum_{j<n}q_jq_n=-\tfrac12\sum_nq_n^2$. Thus $\mu\geq\lambda/2$ rules out positive expected round-trip revenue. The half factor arises from the paper's entire-order execution-price convention. With a required nonzero net purchase $Q$, the corresponding cost before fixed fees is

$
p_0Q+\tfrac12\lambda Q^2+(\mu-\tfrac12\lambda)\sum_nq_n^2.
$

When the last coefficient is positive and orders are unrestricted, equal trades $Q/N$ minimize this quadratic component. These are direct algebraic reconstructions of the displayed price process. The general cost expression printed in the appendix's Lemma 1 proof does not coincide with this identity for arbitrary distinct $\mu$ and $\lambda$, although it agrees in the pure-permanent case $\mu=\lambda$. The round-trip sign conclusion is best verified directly rather than by reusing that printed nonzero-$Q$ expression.

Proposition 6 states a broader sufficient pointwise condition: $P(x)\geq U(x)/2$ for $x\geq0$ and $P(x)\leq U(x)/2$ for $x<0$, with quasi-linear permanent impact. The paper illustrates a spread-like function $P(x)=[A\operatorname{sign}(x)+U(x)]/2$. In using this claim with general asymmetric nonlinear execution functions and random aggregate order flow, explicitly check the **conditional expected own-order cost**, because a pointwise inequality in total order $q+\eta$ is not automatically the same inequality after multiplying by the trader's own $q$. For zero residual flow, the sign condition directly ensures nonnegative incremental cost.

There is also a boundary qualification to the proportional-impact characterization: at $\alpha=1$, $U=0$ regardless of the shape of $P$. Purely temporary functions such as $P(q)=cq^3$, $c>0$, have nonnegative deterministic costs $cq^4$ and need not be linear to exclude manipulation. Thus the source's linearity statement should not be extended to that degenerate boundary. The robust modeling lesson is to distinguish a nonzero permanent component from general immediate costs.

## Market viability and gain/loss alternatives

Market viability means that investors do not want to take infinite trading positions over the finite horizon. Proposition 7 relates it to no unbounded manipulation for a least-risk-averse risk-neutral investor, and to no quasi-arbitrage under mean/standard-deviation preferences with asymptotically moderate risk aversion. If $\psi$ is the largest variance-growth exponent, the paper bounds the growth of required expected return along indifference curves by a power strictly below $(3-\psi)/2$. The condition ensures that the constructed opportunities eventually dominate the investor's required compensation.

Figure 1, PDF page 25, illustrates the preference curves and opportunity frontiers schematically; it is not a calibrated utility estimation. With divisible quasi-arbitrages, the paper extends the viability connection beyond its moderate-risk-aversion bound. Without the relevant preference, divisibility, and admissibility assumptions, a high-Sharpe opportunity alone does not establish the existence or nonexistence of a competitive equilibrium.

Section VII replaces standard deviation by a gain/loss measure $E[(\pi_N^0)^+]/E[(\pi_N^0)^-]$. It studies sequences for which both expected profit and this ratio diverge, under corresponding controls on negative payoff components. The same general impact-shape restrictions emerge under those revised assumptions. This avoids some failures of standard deviation as a measure of a desirable positively skewed payoff, but the paper does not establish an equally simple utility-based viability theorem for the gain/loss formulation.

## Time-varying impact and a matrix test

For linear but time-varying impact, let permanent slope be $\lambda_n$ and immediate slope $\mu_n$. Section V initially allows random slopes known when the order is chosen, independent over time and of the other shocks, and sets fixed costs to zero. It normalizes the first-period slopes to agree in expectation; the deterministic characterization uses $\mu_1=\lambda_1$.

For deterministic slopes and orders, eliminate $q_1=-\sum_{n=2}^Nq_n$, write $r=(q_2,\ldots,q_N)'$, and obtain $E\pi_N^0=-r'\mathcal A_Nr/2$. The symmetric matrix has diagonal entries $2\mu_n$ for $n=2,\ldots,N$ and off-diagonal entry $\lambda_{\min(i,j)}$ when its rows/columns are indexed by actual dates $i,j\geq2$. With three periods, its entries are $\mathcal A_{11}=2\mu_2$, $\mathcal A_{22}=2\mu_3$, and $\mathcal A_{12}=\mathcal A_{21}=\lambda_2$. Therefore no manipulation requires $\mu_2,\mu_3\geq0$ and $4\mu_2\mu_3\geq\lambda_2^2$.

Proposition 9 characterizes absence of manipulation by positive semidefiniteness for every permitted horizon. Its weaker no-quasi-arbitrage condition is boundedness below of this quadratic cost over the admissible round-trip set, which also imposes nonnegative expected execution prices. An indefinite matrix can allow a profitable small round trip while quantity/price constraints prevent its unbounded scaling. Checking an eigenvalue and checking unboundedness on that constrained set are different tasks.

For stochastic observable slopes, positive semidefiniteness of the **expected** matrix is only necessary. Adaptive orders can select favorable realized states even when a fixed unconditional strategy cannot. The paper gives such a counterexample; pathwise positive semidefiniteness and an adequate first-period immediate slope provide a stronger sufficient condition.

A transparent instability example has $\lambda_n=\mu_n=(1,1,0)$ over three periods. Buy $q$ twice and sell $2q$ in the last period. Expected profit is $q^2$, while noise-induced standard deviation scales linearly in $q$ under fixed finite shock variance. The profit/risk ratio diverges. Liquidity improves too abruptly: prices are pushed up at earlier trades and liquidation occurs with no immediate downward impact.

For pure permanent deterministic impact, the paper gives a determinant recursion and sufficient restrictions on slope paths. A numerical implementation should also inspect eigenvalues of the projected full trading-cost matrix, particularly near singularity. When the first-period normalization is absent, construct the full quadratic cost with diagonal $\mu_n$ and off-diagonal $\lambda_{\min(i,j)}/2$, then project onto the zero-net-trade subspace. That direct construction avoids incorrectly applying the simplified matrix outside its assumptions.

## Cross-impact, Kyle examples, and practical limits

With multiple assets, the permanent expected-impact matrix must be linear, symmetric across asset pairs, and positive semidefinite under the stated extensions. Symmetry follows from a loop that buys asset $i$, buys $j$, sells $i$, and sells $j$: unequal cross-responses make the two loop orientations have different costs. Additive separability prevents basket trades from creating updates inconsistent with their constituent trades. Negative quadratic directions permit manipulation along a portfolio rather than a single stock. The multi-asset quasi-arbitrage proof strengthens variance-growth exponents to be below zero and adds symmetry assumptions; it is not literally assumption-free reuse of the scalar proof.

A symmetric positive-semidefinite permanent matrix can be diagonalized into orthogonal eigenportfolios with nonnegative impact eigenvalues. That transformation removes cross-impact in portfolio coordinates. It does not mean that cross-impact vanishes economically in the original securities, nor that every empirical asymmetric estimate is exploitable once estimation error, units, and constraints are considered.

The paper applies its tests to Kyle-style pricing schedules. It argues that the monopolistic-insider linear schedule is viable, but some multiple-insider schedules fail the matrix test. Its numerical illustration uses two insiders, twenty auctions, and unit fundamental and noise variances, with reported impact slopes $\lambda_2=1.69$ and $\lambda_7=0.4$. A purchase/purchase/liquidation deviation then produces a positive quadratic profit term at least $0.09q^2$ plus linear terms. This is a theoretical consistency critique under the maintained schedule and admissible deviations, not an empirically measured manipulation return.

Proposition 10 considers a restricted class of smooth, symmetric, time-monotone impact functions in an increasing-auction limit. Absence of quasi-arbitrage forces approximate linearity of expected permanent impact away from the endpoints of the trading horizon. It is not a theorem about arbitrary nonlinear, history-dependent order books. Market and limit orders traded together are explicitly left for further work.

An execution researcher can reproduce the essential tests without simulated alpha: build the stated causal price process; compute expected round-trip costs directly; compare split and block orders; test temporal quadratic forms; and test multi-asset loops. Simulation of the theoretical examples additionally requires choosing a residual-flow law, shock variances, trade-frequency scaling, initial price, and admissibility rule. The paper supplies example-specific choices but no general empirical calibration, software, or numerical tolerances. The central safeguard is economic consistency before optimization: an optimizer should not earn unlimited expected revenue by exploiting a bookkeeping inconsistency between temporary and permanent price responses.
