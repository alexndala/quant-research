# Stocks as Lotteries: The Implications of Probability Weighting for Security Prices

Nicholas Barberis and Ming Huang, *American Economic Review* 98(5), December 2008, pp. 2066–2100. DOI: 10.1257/aer.98.5.2066. [Source PDF](<../../Finance/Stocks as Lotteries- The Implications of Probability Weighting.pdf>). The supplied 35-page article includes its mathematical appendix. Printed page numbers are used below.

## Why this matters

A stock's positively skewed payoff can command a premium even when the stock is tiny relative to the market and independent of aggregate risks. That is the paper's central equilibrium result. It differs from the familiar pricing of coskewness: here a security's own lottery-like payoff matters because some investors optimally concentrate in it, rather than because it contributes an unusual payoff in aggregate bad states.

The mechanism operates with identical preferences and identical correct beliefs. Investors evaluate **portfolio-level** gains and losses using cumulative prospect theory (CPT). Nonconvex preferences permit several equally good global portfolio choices. Some investors choose a diversified portfolio, while others choose a sufficiently large lottery exposure to make their total wealth distribution positively skewed. Assigning investors across those global optima clears the small lottery-security market. Its holders value the skewness enough to accept a negative expected excess return.

This is a theoretical and numerical equilibrium paper, not an empirical estimation of a skewness premium. It supplies a mechanism linking underdiversification to prices and offers interpretations of several anomalies. It neither tests those interpretations causally nor shows that realized historical skewness can be profitably traded after costs.

## Preferences and reference point

There are two dates. An investor starts with wealth $W_0$ and ends with $\widetilde W$. The gain or loss is measured relative to investing initial wealth at the gross risk-free return $R_f$:

$
\widehat W=\widetilde W-W_0R_f.
$

Thus a positive nominal wealth change can still be a loss relative to the chosen reference point. The evaluation horizon matters: the numerical example treats the period as one year. The paper does not estimate investors' actual reference points or evaluation frequencies.

The value function is

$
v(x)=\begin{cases}x^\alpha,&x\ge0,\\-\lambda(-x)^\alpha,&x<0,\end{cases}
$

with $0<\alpha<1$ and $\lambda>1$. Gains are concave, losses convex, and the loss-aversion kink makes an equal-sized loss more painful than a gain is attractive. The main analysis sets the gain and loss exponents equal, rather than retaining the separate $\alpha$ and $\beta$ in the original CPT specification.

The common gain/loss probability weighting function is

$
w(P)=\frac{P^\delta}{[P^\delta+(1-P)^\delta]^{1/\delta}},\qquad 0.28<\delta<1.
$

The lower restriction ensures monotonicity for this functional form. Smaller $\delta$ increases the overweighting of tails. The paper initially reviews separate gain and loss weighting parameters but then sets them equal. These transformed probabilities are decision weights, **not distorted beliefs** about jackpot frequency.

For discrete ordered outcomes, apply $w$ to cumulative tail probabilities and take differences. A gain's decision weight is the weighted probability of obtaining that gain or more minus the weighted probability of a strictly greater gain. A loss's decision weight is constructed from the lower cumulative tail. Applying $w$ separately to each point probability would reproduce the older prospect-theory rule, violate the intended formulation, and potentially violate first-order stochastic dominance.

For a gain/loss random variable $X$ with CDF $F$, the integration-by-parts representation in Lemma 1 is

$
V(X)=-\lambda\alpha\int_{-\infty}^{0}w(F(x))(-x)^{\alpha-1}\,dx+\alpha\int_0^\infty w(1-F(x))x^{\alpha-1}\,dx.
$

Assumptions include a finite mean and variance, with $\alpha<2\delta$ ensuring the relevant boundary terms vanish under the paper's general moment bound. Normal and lognormal cases have sufficiently light tails that this additional restriction is not needed. Numerically, the integrands have an integrable singularity at zero when $\alpha<1$. A solver must handle it explicitly rather than evaluate a naive equally spaced quadrature at zero.

The baseline is $\alpha=0.88$, $\delta=0.65$, and $\lambda=2.25$, motivated by experimental estimates. These are imposed preference parameters; they are not estimated from security prices in this article.

## Homogeneity and the unusual equilibrium condition

A crucial property is positive homogeneity:

$
V(cX)=c^\alpha V(X),\qquad c\ge0.
$

For a risky excess-return direction $X$, an investor with unrestricted borrowing and scaling chooses zero exposure if $V(X)<0$, is indifferent among every nonnegative scale if $V(X)=0$, and wants unbounded exposure if $V(X)>0$. This is why the market-clearing risky directions must have utility exactly zero. A finite optimum cannot generally be obtained by locating an ordinary smooth interior risk–return trade-off in portfolio scale.

The risk-free position also delivers zero gain/loss and zero utility. References to two or several global optima concern distinct **risky composition directions**, not a finite list of uniquely determined portfolios including leverage. Scaling any optimal direction and putting the balance in the risk-free asset remains optimal. The model therefore leaves substantial individual leverage and participation indeterminacy. Market clearing selects feasible aggregate allocations from that indifference set.

This structure is central to the result, but it is also a limitation. Small changes to preference specification, borrowing constraints, background risk, or an additional consumption-utility term could alter the selection and existence problem. The paper notes that heterogeneous preference parameters may induce unbounded demands and leaves broader specifications for future work.

## Normal securities: CAPM survives under stated assumptions

Section II has a perfectly elastically supplied risk-free asset and $J$ risky assets in positive supply, with multivariate Normal one-period payoffs and positive-definite covariance matrix. Investors are price takers with positive initial net wealth, homogeneous CPT parameters, homogeneous beliefs, and no trading frictions or constraints. The proof assumes positive equilibrium asset prices and explicitly ignores the limited-liability problem caused by Normal payoffs having negative support.

Proposition 1 establishes a CAPM equilibrium:

$
E[\widetilde R_j]-R_f=\beta_j(E[\widetilde R_M]-R_f),\qquad \beta_j=\frac{\operatorname{Cov}(\widetilde R_j,\widetilde R_M)}{\operatorname{Var}(\widetilde R_M)}.
$

The market excess return $\widehat R_M$ satisfies $V(\widehat R_M)=0$ and has positive mean. Under Normality, CPT utility depends only on mean and variance. The appendix proves monotonicity in the mean, and variance aversion at a fixed nonnegative mean, using a restricted stochastic-dominance argument. Investors therefore choose the mean–variance efficient frontier; market clearing identifies its tangency portfolio with the market.

The appendix's second-order dominance result is deliberately restricted: distributions have the same nonnegative mean, are symmetric, and satisfy a single-crossing CDF condition. It is not a claim that CPT is globally concave or respects all mean-preserving spreads. Its proof pairs symmetric gain and loss regions, uses the loss-aversion kink and gain concavity, and exploits the monotonic behavior of $w(p)+w(1-p)$ below probability one half.

Lemma 1 is justified by integration by parts: a Chebyshev tail bound and $\alpha<2\delta$ make the boundary products vanish. Proposition A1 supplies first-order stochastic dominance from increasing $w$ and $v$. Proposition A3 then applies the restricted spread result to Normal distributions. Homogeneity forces the tangency direction's utility to zero; positive risky supply requires a positive market premium. These steps explain why a nonexpected-utility model can retain CAPM under the strong Normality and homogeneity assumptions.

The authors credit De Giorgi, Hens, and Levy for the earlier CPT–CAPM result. Their distinct additions include a different proof and the restricted dominance result. The paper's principal new economic mechanism appears when Normality is relaxed.

## Add a small independent lottery security

Section III adds a security independent of all original risky payoffs, with a payoff small relative to total original-market payoff. It initially cannot be shorted; the original Normal assets remain unconstrained. Later sections allow lottery short sales.

A unit of the lottery pays $L$ with probability $q$ and zero otherwise. At price $p_n$, its gross return is $L/p_n$ on success and zero on failure; its excess return $\widehat R_n$ is $L/p_n-R_f$ or $-R_f$. Its expected excess return is

$
E[\widehat R_n]=\frac{qL}{p_n}-R_f.
$

“Small supply” concerns the security's aggregate economic size, not the position of each holder. Some holders must take a nontrivial exposure relative to their market holdings for the lottery to change the shape of their total wealth distribution.

The original risky assets can still be summarized by their tangency portfolio, called the $J$-market: it excludes the lottery security. Independence and Normality mean that, conditional on a chosen lottery exposure, replacing an inefficient Normal component with a mean–variance efficient one improves the relevant distribution. The search therefore reduces to the risk-free asset, the $J$-market, and the lottery.

Let $x$ denote lottery investment divided by $J$-market investment, not lottery investment divided by total wealth. Define

$
H(x)=V(\widehat R_M+x\widehat R_n).
$

The proposed no-short equilibrium has two optimal composition directions, $x=0$ and $x=x^*>0$. Conditions (23–25) require

$
V(\widehat R_M)=H(x^*)=0,\qquad H(x)<0\ \text{for }x>0,\ x\ne x^*,\qquad V(\widehat R_n)<0.
$

The final condition rules out a stand-alone lottery direction with positive or zero utility. The global inequality is essential: a local derivative condition at a tiny position does not rule out a more attractive concentrated position. Assigning investors between the zero-lottery and concentrated directions can then clear supply.

## Baseline numerical construction

The annual baseline uses $\sigma_M=0.15$, $R_f=1.02$, $L=10$, and $q=0.09$, with the preference parameters above. The market excess return is Normal with unknown mean $\mu_M$. Solving $V(\widehat R_M)=0$ gives $\mu_M\approx0.075$. This 7.5% premium is a model output conditional on annual evaluation and imposed loss aversion, not an empirical estimate of a historical premium.

For any candidate lottery price and position, the distribution required for quadrature is an explicit two-Normal mixture:

$
F_x(r)=q\Phi\left(\frac{r-x(L/p_n-R_f)-\mu_M}{\sigma_M}\right)+(1-q)\Phi\left(\frac{r+xR_f-\mu_M}{\sigma_M}\right).
$

Insert this CDF into the integral for $V$ and search jointly over price and the nonzero optimum. The authors report $p_n=0.925$ and $x^*=0.085$. At this price both the market-only direction and the concentrated direction have utility zero; intermediate positions are worse. Initially adding the lottery lowers utility through its negative premium and diversification loss. At larger exposure its positive skewness becomes consequential and utility rises to the second maximum. Still larger exposure becomes unattractive again.

Expected gross return is $0.9/0.925\approx0.97297$. Expected **net** return is about −2.70%, and expected **excess** return is about −4.70%. The distinction matters because the risk-free net return is 2%. The zero-premium price is $qL/R_f\approx0.88235$, so 0.925 is above that benchmark. “Overpriced” in this discussion means high relative to a concave expected-utility benchmark, not a violation of no-arbitrage.

The relative lottery-to-market exposure 0.085 is not an 8.5% universal wealth allocation: wealth allocation also depends on the chosen scale of market exposure and risk-free borrowing or lending. For a single small lottery, its aggregate market value must not exceed 8.5% of the $J$-market value for this particular positive-market-exposure construction to clear.

Figure 3 contrasts the equilibrium price with a price near 0.882 that makes the derivative at zero vanish. At the latter price, a substantial positive position gives strictly higher utility than the infinitesimal candidate. Thus a homogeneous-holdings equilibrium fails the global test even though its local first-order condition is satisfied.

## Reconstructing the numerical method

A reproducible implementation can work directly with the deterministic CDF mixture and numerical integration; Monte Carlo is unnecessary for the one-lottery example. First fix $\alpha,\delta,\lambda,\sigma_M,R_f,L,q$. Root-find the market mean using the zero-utility equation. Next, for each candidate $p_n$, evaluate $H(x)$ over a broad positive range, locate every local maximum, refine those maxima, and adjust price until the nonzero maximum has utility zero alongside $H(0)=0$. Finally check all other directions, including the pure lottery and large-position tails.

This describes how to reconstruct the published conditions; it is not a claim that the authors used a particular optimizer or tolerance. They state that they use numerical integration and searches, but do not give source code, quadrature order, integration bounds, convergence tolerances, position-grid resolution, or a numerical certificate of global optimality. Reported prices and means are rounded. Requiring literal zero utility from those rounded values would be inappropriate.

A stable integration strategy can remove the zero singularity by substituting $u=|r|^\alpha$ separately on losses and gains, leaving weighted CDF integrals in $u$. This is an implementation implication of the displayed utility formula, not a numerical method documented in the paper. Tail checks must remain accurate because overweighting small tail probabilities is precisely the mechanism being studied. Ordinary Gaussian survival probabilities should be computed with numerically stable routines rather than subtracting a rounded CDF from one.

For multiple lotteries, enumerate their joint payoff states and condition on the Normal market component. For independent identical Bernoulli lotteries, counts or symmetry can sometimes reduce the enumeration for proposed symmetric portfolios, but a global portfolio comparison must still admit asymmetric concentrated holdings. Merely imposing equal weights would exclude the predicted optimum by construction.

## Comparative statics and their scope

The main numerical findings in Sections III.B–C are conditional on the baseline parameters, varying one input at a time:

| Input | Reported outcome |
|---|---|
| Jackpot probability $q\le0.1035$ | Heterogeneous-holdings construction; negative excess return, becoming more negative as $q$ falls |
| $q>0.1035$ | Homogeneous-holdings construction; excess return tends to zero as supply becomes infinitesimal |
| Weighting parameter $\delta$ above about 0.677 | Tail weighting too weak for the concentrated construction; homogeneous regime |
| Loss aversion $\lambda$ above about 2.48 | Concentration is too painful; homogeneous regime |
| Curvature $\alpha<0.845$ | Greater gain concavity weakens lottery demand; homogeneous regime |
| $\lambda$ very close to one | An equilibrium may fail to exist; example $\lambda=1.01$ gives zero or unbounded desired exposure |

At $q=0.2$, the paper gives a lottery price of approximately 1.96, near $qL/R_f$, and a homogeneous optimum. Proposition 2 explains the infinitesimal-supply result: the marginal utility effect of a small **independent** added position equals its expected excess return times a strictly positive integral. A homogeneous equilibrium's infinitesimal optimum therefore requires an infinitesimally positive expected excess return. This is not a theorem that every finite-supply independent security has exactly zero premium.

Probability weighting is indispensable to the proposed lottery-pricing mechanism. Some loss aversion is also needed to avoid unbounded demands in their example. The gain/loss curvature is not indispensable: the authors obtain heterogeneous holdings even with a piecewise-linear value function, $\alpha=1$. The effect should therefore not be attributed simply to risk seeking over losses.

For a Bernoulli payoff, standardized skewness is $(1-2q)/\sqrt{q(1-q)}$, independent of positive payoff scaling. The paper's footnote uses a scale-dependent skewness-related expression $(L/p_n)(1-2q)$, which corresponds to the third central moment divided by variance rather than the conventional standardized third moment. Its comparative ranking by lower $q$ is the relevant idea; numerical skewness definitions should be made explicit when testing it.

## Several lotteries and unrestricted short sales

With two independent identical lotteries, the proposed optimum directions are $(0,0)$, $(x^*,0)$, and $(0,x^*)$. Baseline numerical prices remain 0.925, with $x^*=0.085$. Investors prefer a concentrated long position to a diversified lottery basket: diversification removes desirable positive skewness as well as volatility, and the former effect dominates for this payoff distribution.

For lotteries with $q_1=0.09$ and $q_2=0.06$, both paying either zero or ten, reported prices are 0.925 and 0.712. Numerical searches extend to ten independent lotteries with baseline identical parameters, retaining the negative expected premium and concentrated long choices. This is computational evidence up to $N=10$, not an analytical theorem for arbitrary $N$ or arbitrary payoff dependence.

Finite supplies also require joint market clearing. Each selected direction uses positive $J$-market exposure. If its lottery-to-market ratio is $x_j^*$, aggregate lottery values $S_j$ require at least $\sum_jS_j/x_j^*$ of original-market exposure. This total must fit available $J$-market value for the simple no-short construction. The paper's discussion of each security's small size should not be read as a sufficient independent per-security bound when their combined supply is large.

Allowing one lottery to be shorted changes the two composition directions to a concentrated long $x^*>0$ and a small short $-x^{**}$. Both must have utility zero and dominate every other composition; both pure long and pure short lottery directions must be unattractive. Baseline reported values are $p_n=0.9245$, $x^*=0.085$, and $x^{**}=0.0013$, with expected excess return about −4.65%. The market mean remains approximately 0.075 but changes slightly before rounding. Shortability therefore modestly reduces the price premium without eliminating it in this example.

With several lotteries and short sales, proposed optima hold one concentrated long and spread shorts across the others, or hold shorts in all lotteries. The searches again extend only to ten. Expected excess returns remain below −4% there. A diversified short basket still has undesirable negative skewness, limiting demand. The authors conjecture that hundreds of independent opportunities could materially reduce the premium but do not numerically establish that large-$N$ equilibrium.

## Limits to arbitrage and applications

CPT respects first-order dominance, so the equilibria do not contain riskless arbitrage opportunities. A negative expected excess return is not itself arbitrage. Shorting the lottery exposes the trader to rare large losses; actual shorting may also involve fees, recalls, and liquidation risk. The paper discusses those practical frictions but does not price them or solve a mixed economy containing both CPT and concave expected-utility investors. The claim that conventional arbitrageurs may fail to remove overpricing is reasoned conjecture rather than an estimated quantitative result.

Section IV interprets IPO underperformance, low returns to undiversified private businesses, distressed-stock underperformance, the conglomerate diversification discount, option smiles, and household underdiversification through demand for lottery-like returns. These examples draw on external studies. No new dataset, stock universe, sample period, signal estimation, portfolio rebalancing, transaction-cost test, or regression table is produced in this article.

Several qualifications are explicit. The model cannot explain **negative** equity-stub values, although it may rationalize unusually low positive ones. The option-smile argument assumes static put–call parity while allowing risky dynamic hedging to fail to enforce Black–Scholes prices exactly. It fits the suggested individual-stock-option story more naturally than a downward-sloping index-option volatility curve. The authors suspect institutional preferences differ from household CPT preferences, but do not estimate that difference.

The direct empirical prediction concerns **perceived future** positive skewness. Historical sample skewness is a poor proxy if it forecasts little future skewness. The paper discusses an industry cross-sectional-return-skewness proxy from Zhang, but does not validate it in its own data. An empirical test must separate expected idiosyncratic skewness from coskewness, distress, volatility, price level, and limits to arbitrage, and avoid using realized future jackpots to define the ex ante signal.

The central takeaway is a logically specific equilibrium possibility: correct beliefs, portfolio-level probability weighting, and nonunique global optima can jointly price a small security's own skewness. The price effect is neither guaranteed for all CPT parameters nor demonstrated for all real-world lottery-like stocks. Its strongest contribution is the explicit construction showing how a locally unattractive infinitesimal position can coexist with a globally attractive concentrated position, allowing heterogeneous portfolios and a negative expected premium without heterogeneous beliefs.
