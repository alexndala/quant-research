# Stress Testing

Barry Schachter, five-page encyclopedia entry; the supplied file does not display a publication year. [Source PDF](<../../Finance/EncyclopediaQuantFinance/StressTesting.pdf>). References and examples extend through the 2007–2008 crisis. This is a methodological and critical review, without a newly estimated model or portfolio experiment. Historical regulatory examples are descriptions of the source period, not current requirements.

## Why this matters

A portfolio can satisfy a historical VaR limit and still fail under a regime shift absent from the estimation sample. Stress testing makes specific vulnerabilities visible, but a severe scenario loss is not automatically a probability estimate. The entry's strongest contribution is to separate the mechanics of revaluation from the judgments that select shocks, define plausibility, and determine what the result means for decisions.

The article uses “stress test” mainly for a one-factor or parameter perturbation and “scenario analysis” for coordinated changes in several factors, while acknowledging that usage overlaps. Its criticism is not that valuation under a specified shock cannot be computed; it is that the shock's selection and interpretation are often less formally justified than the resulting precise-looking loss number suggests.

## Factor-push: exact procedure and dimensional choices

The basic procedure chooses a shock magnitude for each factor, values the portfolio under positive and negative shocks to each factor separately, retains the adverse direction for each, and finally revalues under all retained directions together. In source equation (1),

$
f_i^+=f_i(1+cs_i),\qquad f_i^-=f_i(1-cs_i).
$

Here $c$ is a chosen multiple and $s_i$ must be interpreted consistently with a **relative** shock. If $s_i$ is instead the standard deviation of factor-level changes, an additive specification $f_i\pm cs_i$ has the correct units. A rate shock in basis points, an equity return and a volatility-point shock cannot be inserted indiscriminately into the same multiplicative formula. The source leaves the convention and shock multiple to judgment.

Let $V(f)$ be current portfolio value and $L(\delta)=V(f)-V(f+\delta)$. The algorithm identifies each coordinate's adverse sign from $L(\pm a_ie_i)$ and then computes one joint loss. It is not a global maximization over all feasible joint changes. Cross sensitivities can reverse the initially chosen directions. For instance, if valuation includes an $f_1f_2$ term, the marginal effect of factor 1 depends on factor 2. This explanatory example reconstructs the source's warning about second-order cross effects.

The chosen joint shock can also be economically implausible. Independently adverse rate, FX and credit moves need not fit one coherent macro state or valid arbitrage relationship. Conversely, imposing historical correlations too rigidly can exclude a real structural break. A factor-push result should therefore carry its shock definition and consistency checks rather than being presented as a measured tail probability.

Nonlinear payoffs create a further issue: increasing the shock magnitude need not increase loss. A long straddle may lose most near its strike rather than at the farthest endpoint. A barrier or digital payoff can change discontinuously. “More standard deviations” is therefore not a general ordering of portfolio severity.

## Cartesian grids and sensitivity ladders

A grid version allows each factor to take values at $-c,-c+1,\ldots,0,\ldots,c$ standard deviations and evaluates every combination. With integer $c$ and $n$ factors it requires $(2c+1)^n$ revaluations. The entry briefly says “$2c$ alternative values” despite including zero; its subsequent formula correctly uses $2c+1$. Zero is necessary because the worst point need not move every factor to a nonzero extreme.

The method is reproducible once factor units, grid points, portfolio positions and valuation date are fixed. But the combinatorial cost is substantial: seven values for each of 20 factors produce $7^{20}\approx7.98\times10^{16}$ combinations. This calculation is illustrative, not a benchmark reported by the author. A sparse grid or random sample changes the search guarantee; evaluating many points does not prove that the most damaging narrow region has been found.

Sensitivity ladders revalue positions and often recompute first derivatives along selected factor shifts. They help expose changes in hedge ratios, but a collection of one-dimensional ladders does not automatically capture joint nonlinearities. For path-dependent or early-exercise instruments, the revaluation model and elapsed time remain part of the specification.

## Maximum loss within a feasible set

The Studer approach chooses the factor vector that maximizes loss subject to a plausibility set:

$
L^*=\sup_{\delta\in\mathcal A}\{V(f)-V(f+\delta)\}.
$

The source describes $\mathcal A$ through a joint factor distribution and a likelihood threshold. With continuous factors, the probability of one exact point is zero, so the phrase “likelihood above a probability” requires clarification. A density level set or a region with specified probability content is a coherent implementation; point probability itself is not. Those conventions can produce different feasible sets and must be stated.

A useful reconstruction takes centered Gaussian shocks with covariance $\Sigma$ and ellipsoidal set $\delta'\Sigma^{-1}\delta\leq k$. If linearized value change is $g'\delta$, the worst loss and its shock are

$
L^*=\sqrt{k}\sqrt{g'\Sigma g},\qquad
\delta^*=-\sqrt{k}\frac{\Sigma g}{\sqrt{g'\Sigma g}},
$

provided the denominator is positive. Whitening the shocks turns the constraint into a Euclidean ball; Cauchy–Schwarz gives the solution. If the set has Gaussian probability content $p$, choose $k$ as the $p$-quantile of $\chi_n^2$, not a univariate normal quantile. These equations supply an explicit solvable special case beyond the entry's qualitative description.

For nonlinear portfolios the maximum may lie inside the set, and one cannot search only its boundary. The source suggests random/quasirandom sampling and instrument-informed searches, but supplies no general convergence certificate, optimizer, parameter values or test portfolio. A numerical loss is a lower bound on the true feasible maximum unless the search is globally certified. Its economic relevance still depends on the chosen model and region.

## Correlation stress and matrix validity

The entry discusses replacing estimated correlations with a stressed matrix and then repairing invalid matrices. A correlation matrix must be symmetric, positive semidefinite and have unit diagonal. Positive definiteness is needed for ordinary Cholesky inversion, but a singular positive-semidefinite matrix can still define valid degenerate risks. Setting selected pairwise correlations near one can violate those joint restrictions.

Eigenvalue clipping alone generally changes diagonal elements. One reconstruction first forms a positive-semidefinite matrix $C_+$ and then normalizes $R=D^{-1/2}C_+D^{-1/2}$ with $D=\operatorname{diag}(C_+)$. This restores unit diagonal when entries are positive, but is not automatically the closest correlation matrix under every norm or constraint. A nearest-matrix problem needs its distance function, weights and any fixed entries. The source cites methods rather than prescribing one calibrated repair.

Changing correlation while holding factors fixed may not change the current price of a purely linear cash portfolio; it changes its modeled loss distribution. It can directly change prices of correlation-sensitive instruments. The object being stressed—current valuation, future loss quantile or counterparty exposure—must therefore be explicit.

## Historical and hypothetical scenarios

A historical replay takes a chosen interval's joint factor moves, maps them onto current levels, fills missing factors with proxies, and revalues the **current** portfolio. This is not the portfolio's actual historical loss. The beginning/end dates, additive versus proportional moves and proxy choices materially affect the result. Nonsynchronous market troughs should not silently be combined into an alleged single observed episode.

The source warns that market structure, instruments, liquidity and price levels change. A historical shock may become inappropriate, and a factor nonexistent during the event requires an estimated proxy. Merely saying that a scenario once happened does not establish its present probability or its suitability for today's positions.

Hypothetical scenarios use a structural or reduced-form economic model for some factors and judgment for the remainder. The author distinguishes extremeness in factor space from extremeness in portfolio loss: a dramatic move can benefit a particular portfolio. Relevance depends on actual exposures. A scenario name such as “oil embargo” cannot determine its impact without specifying rates, currencies, volatility and other transmission channels.

The source mentions negative Treasury yields as an example of stress challenging simple restrictions. Negative yields are not negative prices and do not themselves violate no-arbitrage; the text's grouping of these ideas should not be interpreted as permission to use mathematically invalid prices without explanation. Funding and trading constraints can widen practical cash/futures bounds without removing all pricing consistency requirements.

## Static losses, dynamic liquidity and decision meaning

A static replay holds positions fixed. It often omits cash flows, theta, expiration and reinvestment unless the horizon is explicitly long enough for these effects to be modeled. It can be a useful inability-to-trade thought experiment, but it does not calculate the costs of deleveraging or dynamic hedging. Those require a path, execution policy, bid/ask and impact model, financing constraints and feedback between trades and prices.

The article criticizes claims that a few scenarios provide an objectively quantified increment of risk knowledge. Its point-probability argument should be treated carefully: the fact that one point has zero probability in a continuous distribution does not make a deterministic sensitivity or a neighborhood calculation informationally worthless. The valid limitation is that a scenario loss alone does not establish frequency, expected loss or confidence coverage. Those require probabilities or an explicitly nonprobabilistic decision criterion.

For a fixed finite scenario set $\mathcal S$, the risk functional $\rho(L)=\max_{s\in\mathcal S}L(s)$ is monotone, translation-equivariant, positively homogeneous and subadditive. The last property follows from $\max_s(L_1(s)+L_2(s))\leq\max_sL_1(s)+\max_sL_2(s)$. This reconstructs the coherent-risk connection cited on p. 4. It says nothing about omitted scenarios being impossible. Portfolio-specific scenario selection can also complicate comparisons and aggregation if portfolios are not evaluated on the same set.

## Reproduction boundary

The entry specifies several algorithms and their weaknesses, but no real portfolio dataset, numerical study, calibrated scenario probabilities or experimental performance comparison. Exact implementation requires factor definitions, valuation functions, position timestamps, shock units, feasibility constraints, matrix-repair conventions and treatment of time and liquidity. It provides neither a universal shock multiple nor an empirically optimal scenario library.

Its practical implication is to report a stress loss together with the scenario construction and the decision it supports. A valuation result can be exact conditional on the chosen shocks while the shocks' plausibility remains uncertain. A coherent worst-case measure can be mathematically sound while its finite event set remains incomplete. Stress testing is most useful when those two levels of uncertainty remain visible.
