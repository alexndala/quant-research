# Presidential Address: Sophisticated Investors and Market Efficiency

Jeremy C. Stein, *Journal of Finance* 64(4), August 2009, pp. 1517–1548. Presidential address delivered January 4, 2009.

Source: [Crowding_Stein_2009.pdf](<../../Finance/Crowding_Stein_2009.pdf>). The complete 32-page article, numerical table, two figures, and both appendices were inspected. Printed page equals PDF page plus 1516.

## Why this matters

Competition can eliminate a trading rule's expected profit without making prices equal fundamental value. Similarly, a fund can choose leverage rationally and still contribute to a destabilizing fire sale. This paper gives two tractable equilibrium models separating private optimization from market-wide pricing quality.

For a quantitative investment process, the first model warns against interpreting a disappearing anomaly as proof that the market has become fundamentally correct. Price-based or price-insensitive strategies may respond to other funds' demand rather than information. The second explains why managers who understand liquidation risk may nevertheless choose high leverage: permanent equity has a cost, and each manager takes the market's liquidation price as given when comparing financing choices.

These are mechanism models, not calibrated forecasts of a particular fund crisis. Their useful reproducible outputs are equilibrium equations, parameter regions, and comparative statics. The MSCI rebalance discussion is an illustration drawn from external research reports, not a large-sample empirical identification exercise.

## Distinct contributions and limits of the claim

The crowding model combines unobserved aggregate arbitrage capacity with strategies lacking an independent fundamental anchor. All traders understand the distribution of crowding, but cannot observe its current realization. Even unlimited expected arbitrage capacity does not necessarily eliminate fundamental mispricing; it eliminates expected profit within the restricted linear-strategy class.

The leverage model allows unlimited entry funded with permanent equity and lets arbitrageurs choose capital structure before a possible adverse shock. This addresses a limitation of models that simply fix scarce arbitrage capital and assume funds must borrow. Here leverage-induced crashes can persist in a long-run equilibrium despite access to equity. Their persistence depends on the wedge between equity and debt financing costs.

The models are separate. The leverage model uses fundamental-based demand and does not require the crowding model's informational confusion. Conversely, random crowding can produce price overshooting without borrowing. Treating the two mechanisms as a single estimated equation would conflate their assumptions.

## Model 1: news underreaction and a fundamental anchor

There are dates zero, one, and two. A stock pays terminal value $V=F+\varepsilon$, where $F$ and $\varepsilon$ are independent zero-mean normal variables with unit variance. Initial expected fundamentals, asset net supply, and initial price are zero. Returns in this model are price changes, not percentage returns on an initially positive price.

At date one, “newswatchers” observe $F$ but underreact, valuing the payoff at $(1-\delta)F$, with $0<\delta<1$. They have mean–variance preferences and unit aggregate risk tolerance, so demand is $(1-\delta)F-P_1$. With no arbitrageurs,

$
P_1=R_1=(1-\delta)F,\qquad R_2=\delta F+\varepsilon.
$

Thus $E[R_2\mid R_1]=\delta R_1/(1-\delta)$: announcement returns predict continuation. This supplies the stylized post-earnings-announcement-drift opportunity. It is a model of biased reaction to news, not a fitted empirical PEAD signal.

Suppose arbitrageurs observe $F$ and have aggregate risk tolerance $n$. Their demand is $n(F-P_1)$. Market clearing gives

$
P_1=F-\frac{\delta F}{1+n}.
$

Greater arbitrage capacity then monotonically reduces underreaction and sends price to fundamentals as $n$ grows. The observed spread $F-P_1$ mediates congestion: if many traders enter, each sees a smaller opportunity and buys less.

If arbitrageurs cannot observe $F$ but $n$ is fixed and known, they can infer $F$ from price. A linear technical demand $D_a=n\phi P_1$ implements the same equilibrium when $\phi=\delta/(1+n-\delta)$. Market clearing yields $P_1=(1-\delta)F/(1-n\phi)$. This is an increasing demand response to price, but with known capacity price still reveals the fundamental signal exactly. Lack of a direct fundamental observation alone does not create the problem.

## Unobserved crowding and the zero-profit equilibrium

Now aggregate capacity is $n=N\theta$, with $E\theta=1$, bounded support $[\theta_L,\theta_H]$, and independence from $F$ and $\varepsilon$. Increasing expected capacity $N$ also increases absolute uncertainty about deployed capacity. Each infinitesimal arbitrageur uses a linear rule proportional to $P_1$, with its coefficient chosen optimally within that class.

The linear-class restriction is substantive. The author explicitly states that a nonlinear price-conditioned rule might do better. Rational expectations here do not imply full-information or unrestricted globally optimal trading. The limiting zero-profit statement should not be expanded to every conceivable strategy.

Take $N\to\infty$ and define aggregate intensity $\Phi=\lim N\phi$. Then

$
P_1=F\frac{1-\delta}{1-\theta\Phi},\qquad R_2=F\frac{\delta-\theta\Phi}{1-\theta\Phi}+\varepsilon.
$

Select a positive equilibrium root with $\Phi<1/\theta_H$, keeping the price/fundamental ratio positive and avoiding poles. The expected return to a linear trading rule is proportional to $E[R_1R_2]$. Because the means are zero, risk-neutral entry drives the covariance to zero:

$
f(\Phi)=E_\theta\left[\frac{(1-\delta)(\delta-\theta\Phi)}{(1-\theta\Phi)^2}\right]=0.
$

This equation is sufficient to reproduce the crowding table numerically. For discrete distributions use the probability-weighted sum; for a uniform distribution integrate over its support. Solve inside the admissible interval, checking the expectation residual and ruling out other roots that cross the pole. The appendix also provides cubic and closed-form expressions, but direct solution of the expectation equation avoids ambiguity from extraction of their notation.

For a symmetric two-point distribution, $\theta=1-h$ or $1+h$ with equal probability, the appendix's cubic is

$
(h^2-1)\Phi^3+(\delta+\delta h^2-2h^2+2)\Phi^2-(1+2\delta)\Phi+\delta=0.
$

Use its smallest positive admissible root, not an arbitrary polynomial root. Table I varies $h=0.5,0.6,0.7,0.8,0.9$ and $\delta=0.1,0.2,0.3,0.4,0.5$. Uniform capacity uses the same support and parameter grid, but variance is $h^2/3$ rather than $h^2$. The skewed two-point case puts probability $q$ on $\theta=1/q$ and $1-q$ on zero, with $q=0.1,0.2,0.3,0.4,0.5$. This note uses $q$ to avoid confusing this probability with the second model's bad-state probability $p$.

## Why no predictable profit does not imply correct prices

Let $A(\theta)=(1-\delta)/(1-\theta\Phi^*)$. Price is $FA$ and next return is $F(1-A)+\varepsilon$. The zero-profit equation becomes $E[A(1-A)]=0$, or $E[A]=E[A^2]$. Hence, if $m=E[A]$,

$
m(1-m)=\operatorname{Var}(A)>0
$

for a nondegenerate capacity distribution and positive intensity. Therefore $0<E[P_1/F]<1$. This equivalent reconstruction of Proposition 1 makes the proof mechanism explicit. It is a statement about the average fundamental-response coefficient; since $F$ can have either sign, it should not be paraphrased as an unconditional positive price discount in currency units.

Low-capacity states underreact; high-capacity states can overshoot. Linear traders take larger positions when the observed announcement move is large, precisely when crowding may have caused overreaction. A smaller adverse movement applied to a larger position can offset gains on smaller positions in underreaction states. Aggregate crowding is therefore a source of endogenous price noise even though every arbitrageur knows its distribution.

The appendix proves the same result through the law of total covariance: conditional on fundamentals, more crowding raises the first return and lowers the subsequent one. The negative conditional covariance offsets positive continuation associated with fundamentals. Zero unconditional return covariance can conceal both effects.

Table I distinguishes average response, extreme response, and mean absolute relative pricing error. With symmetric two-point capacity, $\delta=0.4$ and $h=0.5$ give intensity 0.326, mean price/fundamental ratio 0.945, minimum 0.717, maximum 1.173, and mean absolute relative error 0.228. With uniform capacity at the same $h$ and $\delta$, intensity is 0.365, the maximum ratio rises to 1.324, and mean absolute error is 0.147. The different variances and tail probabilities matter; equal support widths do not mean equal crowding risk.

For a more striking comparison, use $\delta=0.4$, with capacity zero 80% of the time and five 20% of the time. Equilibrium intensity is approximately 0.125, average response 0.800, minimum 0.600, maximum 1.600, and mean absolute relative error 0.440. With no arbitrage that last error is only $\delta=0.400$. Thus unlimited expected arbitrage makes this particular pricing-error metric worse. This is a constructive example, not a theorem that more arbitrage always worsens pricing or every measure of volatility.

## MSCI illustration and unresolved learning problem

MSCI announced in December 2000 that it would switch its indices toward free-float weighting, with implementation dates November 30, 2001, and May 31, 2002. The paper cites Lehman estimates of more than \$54 billion in required passive trading. The illustrative arbitrage buys stocks with expected additions to index demand and shorts those expected to face sales before implementation.

Lehman's particular long–short strategy selected stocks with expected net demand exceeding ten days of normal buying or selling volume. The paper reports an implementation-day loss of 6.18% on the first date and a gain of 6.30% on the second. Their arithmetic average is close to zero, but substantial nonfundamental volatility remains. Two event dates cannot estimate a general expected return, validate the full model, or identify crowding as the sole cause. The article does not supply constituent-level positions, weighting, cost assumptions, or an independent replication dataset for those reports.

Dynamic learning about crowding is proposed rather than solved. Strong recent strategy performance could mean few competitors were present initially, leaving cheap positions, or that new entrants pushed prices up over the interval. Without more structure, the direction of the update to estimated crowding is ambiguous. The paper therefore does not deliver a crowding filter inferred from trailing PnL.

## Model 2: financing choice, entry, and liquidation

The second model has dates one, two, and three, with known terminal value $V>0$ at date three. A date-one noise shock $\delta_1$ depresses price. Arbitrageurs' aggregate dollar investment is $a_1$, and the reduced-form pricing rule is $P_1=V-\delta_1+a_1$.

At date two, with probability $1-p$ all noise disappears and price reaches $V$. With probability $p$, the noise shock deepens to $\delta_2>\delta_1$, giving $P_{2d}=V-\delta_2+a_2$. The model assumes positive relevant prices and a relatively small $p$. To rule out a symmetric all-waiting equilibrium it imposes

$
\frac{\delta_1}{V-\delta_1}>p\frac{\delta_2}{V-\delta_2}.
$

Each risk-neutral arbitrageur can raise one unit of permanent equity at upfront incremental cost $c$. Equity cannot be withdrawn at date two. Borrowing supports an initial position $0\le I\le L$ per equity unit. Debt must be repaid at date two; there is no fresh equity issuance then. The cap $L$ is gross position/equity, so maximum debt is $L-1$, not $L$.

Lenders are risk neutral and require zero expected return. When default is possible this does not mean they lend at a fixed riskless contractual rate without compensation. The paper works with the arbitrageur–lender coalition's aggregate payoff, allowing a default premium to transfer profits between its members without explicitly solving that contract. Its simple wealth bookkeeping should be read together with that coalition break-even convention.

After repayment, date-two equity at price $P_2$ is $w_2=1+I(P_2/P_1-1)$. If negative, the fund is wiped out, lenders bear a loss, and no arbitrage capital remains from that fund in the bad state. Otherwise the surviving equity can be invested at the bad-state discount until terminal convergence. The absence of new bad-state equity is a central friction, despite unlimited initial entry.

Define $\Delta_1=(V-P_1)/P_1$, $\Delta_2=(V-P_{2d})/P_{2d}$, and the wipeout threshold $I_W=P_1/(P_1-P_{2d})$. The appendix gives coalition profits net of equity cost as

$
\Pi_W(I)=I[(1-p)\Delta_1+p(P_{2d}/P_1-1)]-c,\quad I>I_W,
$

$
\Pi_{NW}(I)=I\Delta_1+p(1-I)\Delta_2-c,\quad I\le I_W.
$

These expressions include liquidation losses when wiped out and reinvestment of surviving capital otherwise. They are piecewise linear in $I$. The upward slope change at wipeout prevents a generic optimum exactly at that kink. Optimal strategies reduce to maximum leverage $I=L$, waiting $I=0$, or a cautious interior allocation when the nonwipeout slope is zero. This supplies the capital-structure result rather than simply assuming that all funds borrow maximally.

## Equilibrium regions and complete solution formulas

For cautious investors, indifference between investing now and preserving capital requires $\Delta_1=p\Delta_2$. Free entry requires both equal the equity cost $c$. Thus

$
P_1=\frac{V}{1+c},\qquad P_{2d}=\frac{V}{1+c/p}.
$

The appendix allows initial cautious investment to be recovered as

$
I^*=\frac{\delta_1-cV/(1+c)}{(1+c)(V-\delta_1)/(1+c/p)-(V-\delta_2)+\delta_1-cV/(1+c)}.
$

Then entrant count is $n=(P_1-V+\delta_1)/I^*$ when positive. Verify positive entry, $0<I^*<L$, and no wipeout rather than applying formulas outside their feasible region. A cautious fund may still borrow modestly; “cautious” does not necessarily mean all equity.

For a candidate all-max-leverage equilibrium with wipeout in the bad state,

$
P_{2d}=V-\delta_2,\qquad P_1=\frac{V-p\delta_2}{1+c/L},\qquad n=\frac{P_1-V+\delta_1}{L}.
$

The expected coalition trading return covers $c$. This is not sufficient by itself: an entrant must also prefer maximum leverage to holding cash for a fire sale. The high-leverage parameter restriction used in the paper is

$
L>\frac{V(1+c)-\delta_2(p+c)}{\delta_2(1-p)}.
$

This ensures that the max-leverage position actually loses all equity in the bad state. The paper's clean region characterization is conditional on this restriction and active-entry feasibility, not every possible low-$L$ economy.

Define three thresholds:

$
c^- =\frac{p}{(1-p)L-1},\qquad c^+=\frac{p\delta_2}{V-\delta_2},\qquad c^{dp}=\frac{p(\delta_2-\delta_1)}{(V-\delta_2)-p(V-\delta_1)}.
$

Under the maintained high-$L$ assumptions, $c^-<c^+$. If $c<c^-$, the cautious equilibrium obtains. Within it, $c\le c^{dp}$ yields $I\le1$: funds retain dry powder and do not borrow. If $c>c^+$, all funds choose maximum leverage. Cheap permanent capital makes it profitable to hold a reserve for rare distress; sufficiently expensive reserves instead make that deviation unattractive.

For $c^-\le c\le c^+$, maximally levered and waiting funds coexist. Waiting funds' entry condition remains $p\Delta_2=c$, while leveraged funds cover $c$ through the good-state return and bad-state liquidation loss. Prices are

$
P_{2d}=\frac{V}{1+c/p},\qquad P_1=\frac{V[1-cp/(c+p)]}{1+c/L}.
$

Recover their masses from $n_W=P_{2d}-V+\delta_2$ and $n_L=(P_1-V+\delta_1)/L$. This is coexistence of different strategies, not a representative fund borrowing an intermediate amount. Prices are continuous at the region boundaries even though the structure of active strategies changes.

The proof checks deviations to the competing strategies. The waiting deviation invalidates all-max leverage when $c$ is too small; a maximum-leverage deviation invalidates cautious investment when $c$ becomes too large. An all-waiting symmetric outcome fails because the uncorrected initial discount is too attractive under the maintained probability condition. Together with the piecewise payoff argument, these checks produce Proposition 5's region map.

## Numerical experiment and leverage restrictions

Figures 1 and 2 use $V=100$, $\delta_1=15$, $\delta_2=20$, and $p=0.05$. Figure 1 varies $L$ from six to twenty and $c$ from zero to 0.02. Figure 2 fixes unregulated $L=10$ and varies $c$ up to 0.05. These are illustrative parameter choices, not estimates from hedge-fund data.

For $L=10$, thresholds are approximately $c^{dp}=0.0033$, $c^-=0.0059$, and $c^+=0.0125$. Because $c$ is a per-unit equity cost, 0.0125 is 1.25% of equity, not a 1.25-currency-unit price discount. At zero equity cost, cautious funds with spare capital drive both prices to fundamentals; unlimited equity access does eliminate crashes in that limiting case.

A complete ban on borrowing sets $L=1$. For $c\le c^{dp}$ it does not bind. Above that threshold, entrants invest their whole equity at date one, so

$
P_1^{reg}=\frac{V}{1+c},\qquad P_{2d}^{reg}=\frac{V(V-\delta_2)}{(1+c)(V-\delta_1)}.
$

The appendix specifies an additional participation condition: if $c$ exceeds $\delta_1/(V-\delta_1)$, no unlevered arbitrageurs enter. Extending the displayed price formula to arbitrarily high equity costs would therefore be incorrect.

At $c=0.0125$, unregulated and regulated initial prices are approximately 98.88 and 98.77, while bad-state prices are 80.00 and 92.96. A leverage ban greatly mitigates the crash at little initial-pricing cost in that example. At $c=0.05$, initial prices are about 98.51 and 95.24, so regulation now has a material cost in foregone initial correction. Figure 2 illustrates the trade-off rather than an unconditional welfare dominance claim.

## Implications and practical limits

The fire-sale externality arises because one fund's borrowing and liquidation affect prices faced by others. Competitive lenders can price their own expected losses correctly while this spillover remains. The regulatory motivation therefore does not require deposit insurance, irrational leverage choices, or a claim that creditors are systematically fooled. Conversely, the model's comparison of price gaps is not a complete welfare analysis including all investors, funding frictions, and policy implementation costs.

Stein suggests that capital requirements focused on spillovers should consider common leveraged ownership and likely distress selling, rather than only standalone asset volatility. He also discusses liquidity support in extreme states and reducing the wedge between permanent equity and short-term debt. These are implications of the model, not an optimized regulatory formula or evidence that a particular intervention is always desirable.

For portfolio research, the first model calls for distinguishing fundamental anchoring from a rule that buys a characteristic irrespective of price. The second calls for jointly modeling initial sizing, maturity of funding, and available capital after a shock. A fund's plan to buy in a fire sale is credible only if it retains resources in that same state. Neither model supplies actual borrow terms, a calibrated market-impact curve, or an empirical liquidation horizon for a specific portfolio.

A reproduction can solve the first model by bounded root finding and quadrature, then compute the table's response ratios and absolute error. For the second, compute the thresholds, select the valid equilibrium branch, recover entrant masses and positions, verify payoff equality and all deviations, and compare regulated prices subject to entry constraints. No statistical estimation or held-out simulation validation is reported. The central result is structural: vanishing trading profits and individually optimal financing do not, by themselves, guarantee accurate or stable market prices.
