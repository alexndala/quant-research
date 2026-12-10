# Research Progress on the Kelly Game

Liang Zhang, *Physics Procedia* 3 (2010), pp. 1957–1965, DOI 10.1016/j.phpro.2010.08.178. [Source PDF](<../../Finance/UniversalPortfolios_Zhang_2010.pdf>). All nine pages were inspected, including equations, eight figures, and references. Printed page references equal PDF page plus 1956. The manuscript retains some production placeholders, but its first and last pages give the published volume, page range, and DOI.

## Why this matters

Kelly optimization is simple when probabilities are known and bets are costless. Its practical difficulty lies in the assumptions behind those probabilities, diversification, correlations, and rebalancing. This short review connects four extensions: the mean–variance approximation, simultaneous bets, proportional transaction fees, and Bayesian learning of the win probability.

The contribution is a compact synthesis of earlier studies, not a new theorem, trading strategy, or empirical validation. Most figures are explicitly reproduced from the cited research. The note below reconstructs the models that are specified in this review and separates them from the further details that would require reading its underlying references. Several printed formulas or interpretations need correction before implementation, particularly the logarithm convention, diversification approximations, and constrained betting rule.

The recurring distinction is between expected terminal wealth and typical long-run growth. Maximizing the former can encourage an all-in bet with eventual ruin, whereas maximizing expected logarithmic return controls multiplicative growth. That does not make the Kelly allocation optimal for every investor objective or finite horizon.

## Binary game and admissible fractions

The baseline game has independent repeated net returns $R_t\in\{-1,+1\}$, with $P(R_t=+1)=p$. The win probability is fixed and known. Cash earns zero, and there are no dividends, costs, deposits, or withdrawals. A constant fraction $f$ of current wealth goes into the bet every period. Thus

$
W_N=W_0\prod_{t=1}^N(1+fR_t)
=W_0(1+f)^{N_+}(1-f)^{N-N_+}.
$

With long-only investment, $0\leq f\leq1$. If both outcomes have positive probability, finite log growth requires $f<1$. An extension that permits signed bets requires $-1<f<1$ for strictly positive wealth in both states. This is a payoff-admissibility condition, not a general financial borrowing constraint.

For fixed $f$ under independent returns,

$
E[W_N]=W_0[1+(2p-1)f]^N.
$

For $p>1/2$, this is increasing in $f$, so expected-wealth maximization selects $f=1$. The probability of ruin by period $N$ is then $1-p^N$, approaching one for $p<1$. A large mean is supported by increasingly rare surviving paths. This example illustrates why the mean of wealth is not the same object as a typical compound growth rate.

Using natural logarithms consistently, the strong law gives

$
\frac1N\log(W_N/W_0)\longrightarrow
g(f)=p\log(1+f)+(1-p)\log(1-f)
\quad\text{almost surely}.
$

The source initially writes a base-two logarithm in equation (1) and later switches to natural logarithms. The maximizing fraction is unchanged by log base, but numerical growth rates and the conversion back to returns must use the same base. With natural logs the typical per-period compounded return is $e^{g(f)}-1$; with base-two growth it is $2^{g_2(f)}-1$.

The first and second derivatives are

$
g'(f)=\frac{p}{1+f}-\frac{1-p}{1-f},\qquad
g''(f)=-\frac{p}{(1+f)^2}-\frac{1-p}{(1-f)^2}<0.
$

Hence the unconstrained signed optimum is $f^*=2p-1$. The long-only optimum is $\max(0,2p-1)$ for $0\leq p<1$, with the deterministic-win boundary considered separately. The review's equation (7) has $1+p$ in one denominator of the second derivative; it must be $1+f$. Its suggestion that $p>1$ would justify borrowing is outside the probability model. With a possible −100% asset return, an allocation above one can generate negative wealth and does not belong to the log-growth problem.

At the interior optimum,

$
g^*(p)=\log2+p\log p+(1-p)\log(1-p),
\qquad e^{g^*(p)}-1=2p^p(1-p)^{1-p}-1.
$

For the article's $p=0.6$ example, the asset's arithmetic expected return is 20% and the optimal fraction is 20%. The portfolio's typical compounded return is approximately 2.03% per period. Its arithmetic expected one-period return is instead $fE[R]=4%$. These three numbers describe different objects; none should be substituted for another.

For $1/2<p<1$, strict concavity, $g(0)=0$, and divergence to negative infinity as $f\uparrow1$ imply a unique second zero $f_c\in(f^*,1)$. Fractions above $f_c$ lose wealth exponentially almost surely despite positive arithmetic expected returns. Fractions slightly above $f^*$ already sacrifice growth even before reaching the negative-growth region.

## What the long-run optimality claim establishes

Section 2 cites Breiman and Thorp for asymptotic wealth dominance and favorable asymptotic goal-reaching times. The review does not reproduce the underlying theorem assumptions and proofs in full. Its informal description of an “essentially different” competitor should therefore not be used as a complete theorem for arbitrary adaptive strategies.

For two distinct fixed admissible fractions in the specified independent game, a precise narrower result is immediate:

$
\frac1N\log\frac{W_N(f^*)}{W_N(f)}
\longrightarrow g(f^*)-g(f)>0.
$

Thus the wealth ratio tends to infinity almost surely. This argument needs the fixed positive log-growth gap and the strong law. Merely showing that an expected difference dominates a standard deviation usually gives a probability statement, not an almost-sure conclusion without further control. It also does not cover a competitor approaching the optimum so quickly that cumulative log disadvantage stays bounded.

Expected time to reach a distant wealth goal is a different objective from the probability of meeting a fixed near-term liability. The review itself emphasizes that the time required for Kelly to dominate a close competitor with high confidence can be arbitrarily long. It supplies no universal practical horizon, finite-time guarantee, maximum-drawdown bound, or bankruptcy rule under margin constraints.

The source contrasts the growth criterion with utility-based choice. Mathematically, maximizing expected logarithmic terminal wealth is still an expected-utility objective with log utility. Its interpretation as a long-run growth criterion does not alter the optimization formula. Other preferences, consumption requirements, and drawdown constraints can justify a different allocation without contradicting the asymptotic result.

## Connection to mean–variance analysis

Section 3.1 reviews a model with independently evolving lognormal assets. Figure 1 compares an ordinary mean–variance efficient frontier, a no-short-sale frontier, and constrained Kelly portfolios for three assets. The caption gives parameter pairs $(m_i,D_i)=(0.1,0.04),(0.15,0.09),(0.2,0.25)$. The review does not fully define the stochastic dynamics and parameter conventions needed to reconstruct that figure from the caption alone; one should not silently equate every printed $D_i$ with an annual variance without checking the underlying study.

The reported conclusion is proximity of Kelly portfolios to the efficient frontier when returns and volatilities are small and borrowing is forbidden. A transparent reason is the local expansion

$
E\log(1+f'R)\approx f'E[R]-\frac12E[(f'R)^2].
$

The second moment includes both variance and squared mean. Replacing it solely with variance is an additional small-mean approximation, and higher-order terms matter for large exposures, skewed payoffs, or mass near ruin. This explanatory expansion is not a claim that the review proves exact equivalence between discrete-time Kelly and mean–variance optimization for arbitrary returns.

The same section describes an alternative frontier using moments of logarithmic wealth rather than ordinary wealth. The cited experiment found little difference relative to its additional complexity. This is evidence about that illustrative model, not a general theorem that log moments and ordinary moments always produce the same efficient set.

## Diversification across independent simultaneous games

Section 3.2 replaces one game with $M$ independent identical simultaneous games. The same fraction $f$ of total wealth is allocated to each. If $w$ games win, the number of wins is binomial and next-period wealth is multiplied by $1+(2w-M)f$. The review's prose omits the leading one in one sentence, but equation (9) correctly includes it.

With $B_w={M\choose w}p^w(1-p)^{M-w}$,

$
g_M(f)=\sum_{w=0}^M B_w\log[1+(2w-M)f].
$

For $p<1$, the all-loss outcome has positive probability. Long-only finite log growth therefore requires $0\leq f<1/M$. Total risky allocation is $Mf$, not $f$. A useful deterministic implementation evaluates the binomial probabilities, maximizes this concave scalar function over its admissible interval, and checks boundaries. It does not require a Monte Carlo simulation.

For an interior optimum,

$
\sum_{w=0}^M B_w\frac{2w-M}{1+(2w-M)f}=0.
$

Using the identity $f(2w-M)/[1+f(2w-M)]=1-1/[1+f(2w-M)]$ yields the review's equation (10),

$
\sum_{w=0}^M\frac{B_w}{1+(2w-M)f}=1.
$

That transformed equation also holds at $f=0$ regardless of $p$, because multiplication by $f$ introduced a trivial solution. A root finder applied indiscriminately to equation (10) can falsely return zero for a profitable game. The derivative form is safer: $g'_M(0)=M(2p-1)$, and the derivative tends toward negative infinity near $1/M$ for an interior profitable case.

The survey prints two proposed asymptotic fractions as equations (11) and (12), then describes joining them near weak and strong edges. As printed, both formulas are identical:

$
f_{\mathrm{approx}}=\frac{2p-1}{M(2p-1)^2+4p(1-p)}.
$

This prevents reproducing the asserted intersection-based piecewise approximation. It is also unsafe as a global formula. For example, with $M=3$ and $p=0.9$, it gives $0.8/2.28\approx0.351$, exceeding the admissible $1/3$ boundary. That is an explanatory check, not an author-reported numerical result. Use the exact concave objective, or obtain the corrected asymptotic formulas from the cited research.

Figure 2 compares $M=1,3,10$ and shows total allocations approaching one with more independent opportunities, together with higher optimized growth. The economic benefit is the reduced chance of simultaneous loss. The experiment does not establish that adding correlated stocks or duplicating one signal gives the same diversification benefit.

## Information advantage versus breadth and correlation

Figure 3 compares an informed investor who observes the current win probability of one game with an outsider who knows its time-average probability but can diversify across several games. The instantaneous probability varies between $p-\Delta$ and $p+\Delta$. Curves for $M=2,3,4$ mark where information and diversification give equal growth. The review supplies the qualitative setup but not every distributional and timing detail needed to regenerate those curves. Equal likelihood of the two probability states and their temporal dependence should not be assumed to be fully documented here.

This is a comparison between different opportunity sets, not proof that diversification renders information worthless. Information about the same available bets has nonnegative optimized value if it can be ignored. The outsider's possible superiority arises because the outsider is given more simultaneous opportunities.

Figure 4 summarizes a separate study of correlation misspecification and effective portfolio size. It illustrates that understating correlation can materially reduce achieved growth by producing excessive exposure. The review does not provide its joint-return model, precise effective-breadth formula, or complete simulation settings. A numerical estimate of independent bets cannot be reconstructed just by copying the plotted number of assets.

The important modeling distinction is cross-sectional independence of games in a period versus independence across repeated periods. The binomial aggregation uses the former; the long-run frequency argument also needs a suitable temporal law. Real assets can fail both assumptions. Correlation estimates, common tail events, and changing opportunities affect admissibility and growth even when marginal expected returns appear attractive.

## Proportional fees and constant rebalancing

Section 3.3 changes the asset returns to $+r$ or $-r$, with probabilities $1/2+P$ and $1/2-P$, where $0<r<1$ and $0<P<1/2$. Here $P$ denotes an edge above one-half, whereas earlier $p$ denoted the win probability itself. In this model the frictionless interior fraction is $2P/r$, subsequently constrained to the allowed interval.

Let $\alpha$ be the fee rate charged on a gross amount transferred from cash to the asset or in the reverse direction. Equation (14) gives post-rebalancing wealth multipliers

$
A_+(f)=1+fr-\frac{\alpha rf(1-f)}{1-\alpha f},
\qquad
A_-(f)=1-fr-\frac{\alpha rf(1-f)}{1-\alpha(1-f)}.
$

These denominators can be reconstructed if a gross transfer is removed from the sending account and the receiving account gets the amount net of its fee. After an up move, selling gross risky value $T_+$ restores fraction $f$ when $T_+/W=rf(1-f)/(1-\alpha f)$. After a down move, transferring gross cash $T_-$ gives $T_-/W=rf(1-f)/[1-\alpha(1-f)]$. Fees are deducted from total wealth in either direction. Defining cost per unit of net purchased asset instead would change the apparent denominator convention.

The exact constant-rebalancing objective is

$
g_\alpha(f)=(1/2+P)\log A_+(f)+(1/2-P)\log A_-(f).
$

One can maximize this scalar function numerically, requiring positive wealth multipliers and denominators. At $f=0$ and $f=1$ the rebalancing transfer vanishes. Initial acquisition and final liquidation costs are not separately specified in this long-run formula. Neither market impact nor a bid–ask spread varying with trade direction is modeled.

The cited small-return approximation is

$
f^*\approx\frac{2P-\alpha}{r-2\alpha}.
$

The review obtains thresholds $P_{\mathrm{low}}=\alpha/2$ and $P_{\mathrm{up}}=(r-\alpha)/2$ for an interior allocation. These expressions should only be used within the approximation's regime, with a positive denominator and proper boundary comparison. They are not reliable when $r-2\alpha$ is zero or negative. A numerical optimizer of the exact objective avoids extrapolating that singular approximation.

Fees may increase the optimal fraction even while decreasing achievable growth. For the approximation, the sign of $\partial f^*/\partial\alpha$ is the sign of $4P-r$. At a sufficiently favorable edge, moving toward all-risky investment reduces the need to rebalance. This is a change in optimal behavior, not a claim that paying fees makes an unchanged strategy more profitable. Figure 5 uses $r=10%$ and compares several fee rates and edges; its numerical points are attributed to the underlying study rather than newly estimated from market data.

## Rebalancing frequency and missing numerical inputs

The fee study also considers rebalancing only every $T$ asset-return steps. In the absence of costs, the constant-mix policy is implemented each step. With costs, saving turnover can outweigh the loss from drifting away from the target fraction. Figure 6 shows the optimal interval increasing with fees and decreasing with the edge and return magnitude. Its examples use $(r,P)=(10%,1%),(10%,2%),(20%,1%)$.

The review describes approximately linear interval growth and a rapid decline in optimal fraction for those numerical examples. It does not provide a universal closed-form $T^*$, a search grid, sample length, random seed, replication count, or uncertainty estimate. These graphical tendencies cannot be used as a general rule to rebalance any portfolio at a chosen calendar frequency.

Figure 7 introduces two return time scales, with parameters $P_1=-0.01,r_1=0.05,P_2=0.05,r_2=0.5$, comparing fee rates 0%, 2%, and 5%. It shows irregularities when rebalancing periods interact with the slower process. The exact timing and composition law of the two processes is not fully reproduced, so matching this figure requires the cited original model. The survey's conclusion is that optimal frequency depends on temporal structure as well as fees, not merely on unconditional volatility.

## Bayesian learning from a finite memory

Section 3.4 returns to the original ±1 game. Suppose $p$ is unknown, a window of $L$ independent past outcomes contains $w$ wins, and the prior for $p$ is uniform on $[0,1]$. The posterior is

$
\pi(p\mid w,L)=\frac{(L+1)!}{w!(L-w)!}p^w(1-p)^{L-w},
\qquad E[p\mid w,L]=\frac{w+1}{L+2}.
$

The posterior-predictive one-period log objective is linear in $p$, so its signed optimum is $2E[p\mid w,L]-1$. With the review's no-short-sale restriction, the complete decision rule is

$
\widehat f(w,L)=\max\left(0,\frac{2w-L}{L+2}\right).
$

The maximum is necessary. Equation (18) prints the interior expression and discusses the $w\geq L/2$ condition, but equation (19) sums across every possible $w$. Using negative values below that threshold would introduce shorting into a supposedly long-only experiment. With no observations the symmetric prior gives zero exposure, and even all wins in a finite sample gives $L/(L+2)<1$, preventing an all-in bet from a finite history.

For a genuinely fixed true $p$, expected steady-state growth of this rolling-window rule is

$
g(p,L)=\sum_{w=0}^L{L\choose w}p^w(1-p)^{L-w}
\left[p\log(1+\widehat f(w,L))+(1-p)\log(1-\widehat f(w,L))\right].
$

The future outcome is independent of the past window under this model. Overlapping windows make consecutive allocations dependent, but do not invalidate this unconditional expected per-step calculation. A simulation should update the window before the next outcome and avoid leaking that outcome into the count used to place its bet.

Figure 8 compares the growth gap and compounded-return ratio for $p=0.52,0.60,0.70$ as memory increases. A weak edge can require a long history before the estimated strategy becomes profitable. The figure also shows nonmonotone small-window behavior; the broad convergence statement should not be turned into a guarantee that every additional observation improves every finite-window result.

The posterior is appropriate for a constant probability and independent observations. A long window may be harmful when probabilities change, but the review does not supply a change-point model, forgetting factor, or optimal window-selection algorithm. Bayesian estimation does not eliminate model uncertainty simply by producing a posterior mean.

## Applications and evidential boundaries

Section 4 cites gambling applications and an application to the NYSE composite in which estimated allocations vary rapidly, depend strongly on starting date, and are often at boundaries. It provides no market-data sample dates, investable universe, actual holdings, financing convention, transaction-cost calibration, or out-of-sample return table for that application. It therefore offers a caution about estimation sensitivity rather than a reproducible stock-trading result.

Fractional Kelly and drawdown control are mentioned as responses to that sensitivity, with references for further study. The survey does not derive an optimal fractional multiplier or a complete constrained drawdown policy. A fraction below full Kelly can reduce modeled exposure, but the article supplies no theorem that a particular fraction solves every estimation-error or solvency problem.

The strongest reproducible content is the fixed-probability binary objective, exact binomial diversification objective, explicit proportional-fee wealth accounting, and finite-memory beta-posterior rule. The weakest components for replication are the duplicated diversification approximation, incomplete underlying figure settings, and thinly specified market application. For implementation, use exact scalar objectives when available, enforce positive wealth in every modeled state, distinguish arithmetic returns from compound growth, and treat uncertainty and costs as model inputs. The review's principal value is to show where the elementary Kelly fraction ceases to be a complete portfolio method.
