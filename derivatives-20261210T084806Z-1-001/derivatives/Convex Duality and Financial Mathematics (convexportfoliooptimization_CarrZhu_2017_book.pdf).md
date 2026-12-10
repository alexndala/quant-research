# Convex Duality and Financial Mathematics

Peter Carr and Qiji Jim Zhu. The supplied manuscript is dated April 11, 2017. The book of the same title appeared in *SpringerBriefs in Mathematics* in 2018. Section and equation references below are to the manuscript. [Local PDF](<../../Finance/convexportfoliooptimization_CarrZhu_2017_book.pdf>). [Springer edition](https://doi.org/10.1007/978-3-319-92492-2).

## Why this matters

Several financial problems can be solved either in positions or in the variables that price their constraints. This distinction has concrete consequences. A portfolio optimization can be solved in a two-dimensional multiplier space even if there are thousands of securities. An incomplete-market upper price is at the same time a worst-case expectation over compatible state prices and the cost of the cheapest portfolio that covers the payoff in all states. In a one-factor diffusion, the cash borrowed to hedge a convex claim is the convex conjugate of its price, with hedge units as the conjugate variable. Carr and Zhu extend the latter observation to hedging with one derivative against another. A payoff with mixed curvature in the underlying may have a fixed curvature in the price of a different claim. Each construction yields a separate numerical check: primal–dual equality, positive state prices, scenario-by-scenario payoff coverage or self-financing replication.

## Perturb the problem, then price the perturbation

Let $v(y)=\inf_x F(x,y)$ be the minimum objective as a function of a constraint perturbation $y$. With the original problem at $y=0$, the classical convex dual is
$
d=v^{**}(0)=\sup_z\{-F^*(0,z)\}\le v(0).
$
For a finite optimum, a subgradient $z$ of $v$ at zero supports $v$ and realizes equality. The subgradient sign depends on whether the chosen perturbation relaxes or tightens the constraint. For an inequality written $g(x)\le y$, the standard nonnegative multiplier is associated with a nonpositive derivative of $v$ with respect to $y$. The Cartesian Fenchel split $F(x,y)=f(x)+g(Ax+y)$ produces the dual in the convention
$
\inf_x\{f(x)+g(Ax)\}
=\sup_z\{-f^*(A^\top z)-g^*(-z)\}.
$
In the finite-dimensional convex setting, $0\in\operatorname{ri}(\operatorname{dom}g-A\operatorname{dom}f)$ is a sufficient qualification for the finite equality and a dual optimizer. The chapter also develops polyhedral qualifications, which can hold with a feasible problem even if its constraints have empty ordinary interior. In infinite-dimensional settings one needs the appropriate strong-duality hypotheses. Weak duality gives lower bounds on the primal even without qualification. Section 1.4's finite-gap example minimizes $|x_2-1|$ subject to $\sqrt{x_1^2+x_2^2}-x_1\le y$. At $y=0$, $x_2=0$ and the objective is 1. For $y>0$ one can take $x_2=1$ and choose large $x_1$, making the objective zero. The closed convex value envelope at zero is zero. Routine numerical checks should distinguish such a gap from optimization tolerances (Sections 1.1–1.4).

The same construction yields LP duality and a low-dimensional entropy calibration. If the primal minimizes $\sum_i(x_i\log x_i-x_i+c_i x_i)$ with $Ax=b$, $x\ge0$, the dual objective is $b^\top z-\sum_i e^{(A^\top z)_i-c_i}$. With appropriately feasible moments and an interior solution, recover $x_i=e^{(A^\top z)_i-c_i}$, check $Ax=b$ and compare primal and dual objectives. A moment vector on the boundary can force some zero weights and challenge finite multiplier attainment. The authors also derive weighted analogues of Fenchel–Young inequalities from the inverse-curve area picture. The feature needed later in finance is the more general support family $c(x,n)-k$. For the generalized conjugate
$
f^c(n)=\sup_x\{c(x,n)-f(x)\}
$
the reverse conjugation $f^{cc}(x)=\sup_n\{c(x,n)-f^c(n)\}$ gives the largest minorant constructed as a supremum of those supports. Equality $f(x)+f^c(n)=c(x,n)$ means that the support at $n$ touches $f$ at $x$. For the hedge-price coupling $c(x,n)=p(x)n$ with $p$ invertible, this is ordinary convex duality in the coordinate $p$. The manuscript's derivation immediately after Theorem 1.5.11 has a sign slip: a positive constant added to $f$ is subtracted from $f^c$. The theorem states that property correctly (Sections 1.4–1.5).

## Portfolio, utility and state prices

For a covariance matrix $\Sigma\succ0$, expected payoffs $m$ and current prices $s$, set $A$ to the matrix with rows $m^\top,s^\top$ and $b=(r_0,w_0)^\top$ for target payoff and initial wealth. The budget-constrained minimum variance follows from a quadratic primal and a two-variable quadratic dual:
$
\theta^*=\Sigma^{-1}A^\top(A\Sigma^{-1}A^\top)^{-1}b,\qquad
\operatorname{Var}(\theta^{*\top}S_1)=b^\top(A\Sigma^{-1}A^\top)^{-1}b.
$
Implement with linear solves, not explicit inverses. The constraints must be independent for the displayed inverse. If expected payoff is proportional to price, check feasibility and drop the redundant equation. A singular covariance requires testing the null space and solving the constrained quadratic problem. At fixed wealth the vector $\theta^*$ is affine in $r_0$, which gives the two-fund frontier representation without extra inequality constraints. With a riskless asset and unrestricted borrowing and lending, the remaining risky holdings are along $\Sigma^{-1}(m-R_f s)$, where $R_f$ is its gross return. Standardizing exposure gives the tangency or maximum positive Sharpe portfolio. Market clearing and common distributional beliefs give a separate CAPM argument. Transaction costs, long-only restrictions and singularity can alter all of these representations (Section 2.1).

For one risky trade returning $g_i$ with probability $p_i$ and chosen leverage $a$, the growth objective is $\sum_i p_i\log(1+a g_i)$. Impose strictly positive terminal wealth in all positive-probability states and a leverage cap if the strategy has one. With returns of both signs and an interior unconstrained optimum, solve
$
\sum_i\frac{p_i g_i}{1+a g_i}=0.
$
The derivative is strictly decreasing, which makes bracketing more reliable than finding polynomial roots near the bankruptcy boundary. For two states the root is $-E[g]/(g_1g_2)$. In the two example strategies the optimal leverages are 49.23% for a 13% gain with probability 0.7 and a 25% loss otherwise, and 166.67% for a 6% gain with probability one half and a 5% loss otherwise. The optimized expected natural-log gains are 0.004024 and 0.004149 per trade respectively, about 0.402% and 0.415%. The text's Exhibit 2.5 graph is consistent with these orders of magnitude. Values 0.040 and 0.041 printed in nearby prose are inconsistent with the listed payoffs. A sample optimized in this way can overestimate the live attainable growth rate if estimated loss tails, costs, correlations or admissible leverage differ. In distinguishing risk preferences, the book gives generalized convexity tests for bounds on absolute and relative Arrow–Pratt risk aversion; the price-coordinate derivative rule below is the same differential comparison in another setting (Section 2.2).

For the one-period frictionless theorem, express attainable gains in numeraire units as a subspace $W$. Under the manuscript's finite-state and utility hypotheses, maximize $E_P[u(X)]$ over $X\in w_0+W$. An interior optimizer $X^*$ yields a positive marginal utility multiplier $z$ normal to $W$. In the differentiable case $z=u'(X^*)$, and stationarity yields $E_P[zG]=0$ for each $G\in W$. The normalized density $dQ/dP=z/E_P[z]$ prices discounted gains. With a nonsmooth admissible utility, use a positive subgradient in the corresponding sign convention. The utility program selects a compatible measure for the modeled preferences in an incomplete market. It does not make every claim's price unique across preferences. With complete payoff span, the state-price relation is unique. One numerical implementation first verifies feasibility of positive state prices, then solves the utility problem for the marginal state prices and verifies every traded discounted price (Section 2.3).

## Risk measures and hedging restrictions on the dual

For a payoff $X$, the coherent risk measure $\rho$ uses the convention $\rho(X+k)=\rho(X)-k$. A finite-state representation is $\rho(X)=\sup_{Q\in\mathcal Q}E_Q[-X]$ for a suitable closed convex set of probabilities. The acceptance cone $\mathcal A=\{X:\rho(X)\le0\}$ is the set of payoffs nonnegative under all those adverse valuations. With attainable gains $W$ and claim payoff $H$, the upper good-deal bound is $\inf\{c:c+G-H\in\mathcal A,\ G\in W\}$. The dual takes the largest value of $E_Q[H]$ among the adverse measures that price gains at zero, given feasibility. The lower bound is the negative upper bound on $-H$. Taking the nonnegative payoff cone gives the usual statewise hedge criterion for those bounds. Expanding the cone to accept some risky payoff vectors can narrow the interval. The narrowing relies on the additional risk tolerance built into the cone, rather than on a new observed market price (Section 2.4).

For scenario losses $\ell_i$ with weights $p_i$ and confidence $\alpha$, the expected shortfall (CVaR) LP and its dual are
$
\min_{r\in\mathbb R,\ u}\left\{r+\frac{\sum_i p_i u_i}{1-\alpha}:u_i\ge0,\ u_i\ge\ell_i-r\right\}
=\max_q\left\{\sum_i q_i\ell_i:\sum_iq_i=1,\ 0\le q_i\le\frac{p_i}{1-\alpha}\right\},
$
where the threshold $r$ is free. This implementation automatically uses the needed fraction of any point mass at the threshold. Compare the two formulations in the same loss convention. The sample formulas in the manuscript following Theorem 2.4.29 change sign between the primal and dual displays when $R^k$ is stated as a gain vector. Set $\ell_k=-\theta^\top R^k$ in both. Relevant checks are primal shortfalls nonnegative, dual mass normalized, bounds on each scenario weight, and equality of objective values under the same scenario data (Section 2.4.4).

In a multiperiod finite tree, define trading variables by information nodes or explicitly tie decisions on indistinguishable paths. Stack the terminal discounted gains of a basis of admissible self-financing strategies as columns of $G$. With a terminal claim $H$, the finite-state frictionless superhedge is
$
\min_{c,\theta}\{c:c\mathbf1+G\theta\ge H\}
=\max_{q\ge0}\{q^\top H:q^\top\mathbf1=1,\ G^\top q=0\}.
$
If a strictly positive compatible measure exists, the supremum over equivalent measures equals the maximum over the closure. A maximizer can put zero mass on states, so an attained bound does not assert that every bound price is itself admissible for extending the market. To add traded options, include their payoff less discounted cost as extra columns. The compatible set only shrinks and the bounds tighten. Exact replication is recovered when the columns and cash span the claim. A cross-asset version fixes both terminal marginals through single-asset option markets and optimizes over their joint probability $\pi_{ij}$. Dual functions $f_i,g_j$ must satisfy $f_i+g_j\ge H_{ij}$ and their marginal expectations are the hedge cost. Specifying only the two forwards instead of both full option-implied marginals leaves larger sets and restricts the dual hedge to affine functions of each price, as in the finite linear example following the book's general transport discussion (Sections 3.1–3.4).

An illustrative numerical check uses two equal-probability marginal supports $(80,120)$ and $(85,115)$, zero discount and payoff $(X-Y)^+$. The cost matrix by rows is $(0,0)$ and $(35,5)$. All couplings of the two fixed marginals are mixtures of the diagonal and antidiagonal assignments, giving payoff bounds 2.50 and 17.50. Dual upper hedge $f=(0,35)$, $g=(0,0)$ and dual lower hedge $f=(0,5)$, $g=(0,0)$ give the corresponding costs. Even if the price of every single-underlying claim is known, this spread option is dependent on the joint law. On a larger grid the same LP uses one variable per joint state and row and column sums from the two calibrated marginals.

With bid–ask spreads, the cash stream arising from selling an asset at bid is no longer the negative of the stream from buying it at ask. The generators consist of the separate buy and sell streams at each information node, with nonnegative multipliers. Their feasible gains form a convex cone $C$, and the dual normal is a positive state-and-time valuation $z$ satisfying $\langle z,c\rangle\le0$ for all $c\in C$. For a claim with stream $X_u$ sold before future dates, the polar inequalities at node $t$ imply
$
b_t z_t\le E_P\!\left[\sum_{u>t}z_uX_u\mid\mathcal F_t\right]\le a_t z_t .
$
For a cash bond paid at $u$, use only $z_u$ inside the conditional expectation. The book decomposes such deflators into a positive probability-density process and a discount factor process. In one period, use nonnegative state prices $\pi$ and solve a linear optimization over bid–ask inequalities $b_i\le\pi^\top S_i\le a_i$ and bond constraints on $\sum_j\pi_j$. The dual positions are nonnegative gross buy and sell quantities, and an expensive quote can be compared with an implementable upper hedge. The difference from frictionless pricing is the use of inequalities in the valuation of traded payoffs, even at exact optimizer tolerance (Section 3.5).

## Continuous rebalancing as a cash-borrowing dual

The final chapter develops the diffusion tools behind replication: Itô's rule, Girsanov change of measure and Brownian martingale representation. In a zero-rate one-factor risk-neutral diffusion $dS_t=\varsigma(S_t,t)dW_t$, assume a regular European payoff and the regularity needed for pricing PDE and hedge integrability. For its price $v(x,t)$,
$
v_t+\tfrac12\varsigma^2v_{xx}=0,\qquad v(x,T)=f(x).
$
Hedging a short claim with $n=v_x$ units of the underlying and borrowing $H=Sn-v$ gives cash account $-H$. With continuous self-financing rebalancing, $dv=n\,dS$ and $dH=S\,dn+d[S,n]$. If $v(\cdot,t)$ is proper convex and closed, then $H=v^*(n,t)$ along a hedge satisfying the Fenchel equality $v(x,t)+v^*(n,t)=xn$. For smooth prices with strictly positive gamma, inversion yields $x=v_n^*(n,t)$ and $v_{xx}v^*_{nn}=1$. At a fixed hedge $n$ the conjugate's calendar time derivative is $-v_t$. The dual PDE is therefore
$
-v_t^*(n,t)+\frac{\varsigma(v_n^*(n,t),t)^2}{2v_{nn}^*(n,t)}=0.
$
This form follows directly from substitution and also avoids confusion from the factors in the preliminary draft's equations. The local conjugacy does not imply that a time-reversed hedge is a martingale under its economically relevant reversed filtration. In the manuscript's time-reversal discussion, the reversed stock starts from $S_T$. Reversing Brownian increments without conditioning on this initial observable can incorrectly treat a bridge as ordinary Brownian motion. The forward self-financing identity and conjugacy above do not rely on that time-reversal claim (Sections 4.1–4.3).

An elementary payoff check is a Black–Scholes call with $r=0$. From $v=x\Phi(d_1)-K\Phi(d_2)$ and $n=\Phi(d_1)$, borrowing is $K\Phi(d_2)$. For a Bachelier call, $v=(x-K)\Phi(d)+b\phi(d)$ with $b$ the normal diffusion standard deviation over remaining time and $d=(x-K)/b$. Borrowing becomes $K\Phi(d)-b\phi(d)$. It may be negative, meaning cash is held. In both cases the budget check is $xn-H=v$ at every state. The PDE must use its own local variance, geometric or arithmetic respectively (Sections 4.2–4.3).

### Trade a different claim and change coordinates

Suppose the hedging instrument has price $p(x,t)$ and nonzero $p_x$ in the relevant region. Under the same zero-rate one-factor model it satisfies $p_t+\tfrac12\varsigma^2p_{xx}=0$. If $z=p(x,t)$ is invertible in $x$, write $u(z,t)=v(x(z,t),t)$. Then
$
u_t+\tfrac12\varsigma^2p_x^2u_{zz}=0,\qquad
N_t=u_z(p(S_t,t),t)=\frac{v_x}{p_x}(S_t,t),\qquad
H_t=p(S_t,t)N_t-v(S_t,t).
$
The transformed PDE follows by cancellation of the two terms multiplying $u_z$ because $p$ satisfies the pricing equation. Convexity of $u$ identifies $H$ with $u^*(N_t,t)$, equivalent to conjugacy with the coupling $c_t(x,n)=p(x,t)n$. For implementation, verify $u_{zz}=(v_{xx}p_x-v_xp_{xx})/p_x^3\ge0$ over the relevant region. A terminal payoff convex in the hedge coordinate can retain convexity under regular scalar diffusion dynamics. One way to check the smooth interior argument is to differentiate the transformed PDE twice. If $a(z,t)=\varsigma^2p_x^2/2$ and $w=u_{zz}$, then $w_t+aw_{zz}+2a_z w_z+a_{zz}w=0$. Under appropriate growth, integrability and boundary conditions the positivity-preserving representation gives the sign of $w$ from the terminal data. A zero or very small $p_x$ can undermine spanning or make the hedge numerically large. In a multifactor market a ratio of two equity deltas generally leaves other shocks unhedged (Section 4.4.1–4.4.2).

Under geometric Brownian motion $dS=\sigma S\,dW$ and $r=0$, the price of the power payoff $S_T^q$ is $v=S^q e^{q(q-1)\sigma^2(T-t)/2}$. A hedge power $p=S^k e^{k(k-1)\sigma^2(T-t)/2}$, $k\ne0$, gives
$
N=\frac qk\frac vp,\qquad H=\left(\frac qk-1\right)v .
$
In the hedge-price coordinate it is a positive constant times $p^{q/k}$, convex for $q/k\le0$ or $q/k\ge1$. A target $-S_T^q$ reverses the sign of this curvature. These conditions describe the conjugacy; the one-factor hedge itself can still exist for other exponents. For $q=4,k=2$, $H=v$, while using the underlying alone makes $H=3v$. Matching the hedge exposure more closely therefore scales down the funding process in this model. This example assumes continuously tradable power claims or equivalently normalized exposure dynamics in the stated constant-volatility model. Actual levered ETFs may reset discretely, have borrowing costs and fees and depend on realized variance. The normal-kernel example uses a quadratic hedge claim $P=S^2+\sigma^2(T-t)$ and a symmetric target. Although $P$ is not globally invertible, the target is explicitly single-valued as a function of $P$ and the hedge ratio has a continuous limit at $S=0$. The book's structural equity example uses power terms too. The non-unit characteristic root of its written equation $(\sigma^2/2)x^2S_{xx}+rxS_x-rS=0$ is $-2r/\sigma^2$. The draft prints $-r/\sigma^2$, which would require a different coefficient (Sections 4.4.3–4.4.4).

For a long target delta-hedged against the other claim using the market model, the idealized residual P&L over $[t,T]$ is
$
\frac12\int_t^T u_{zz}(p(S_s,s),s)\,p_x(S_s,s)^2S_s^2
(\sigma_s^2-\sigma_h^2)\,ds
$
when the model and realized underlying dynamics differ only in their instantaneous variance, $\sigma_h^2$ and $\sigma_u^2$. Positive transformed gamma gives the sign of the contribution where the variance difference has one sign. To exploit an overestimate of volatility one takes the opposite side of this long delta-hedged package. Comparing a simple average of realized variance against implied variance is insufficient because the integrand is gamma-weighted. For a replay, check prices and gradients independently, build the self-financing hedge using left-endpoint predictability, and compare discrete realized P&L with the weighted variance integral as the grid is refined. Bid–ask, market impact, discrete trading, jumps, stochastic funding, hedge liquidity and model inconsistency across the two claims can all break the ideal replication. The last chapter presents analytical examples, with no empirical transaction-cost or backtest validation. The source's distinctive result is an alternative hedge coordinate and its pricing and cash-funding identities (Section 4.4.5 and manuscript Comments).
