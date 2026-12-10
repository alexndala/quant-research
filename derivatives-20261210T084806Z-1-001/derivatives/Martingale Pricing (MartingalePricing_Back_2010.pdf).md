# Martingale Pricing

Kerry Back, *Annual Review of Financial Economics* 2, pp. 235–250, 2010. DOI 10.1146/annurev-financial-073009-104041. The library also carries this article as SDF_Back_2010.pdf. Page references use printed pagination. [Source PDF](<../../Finance/MartingalePricing_Back_2010.pdf>). [Publisher's record](https://www.annualreviews.org/content/journals/10.1146/annurev-financial-073009-104041).

## Why this matters

The drift restrictions used to price a derivative establish local stochastic properties. Applying an expectation to the terminal payoff requires a further check. A candidate change of measure may lose probability mass by maturity. Even when the measure is valid, a discounted traded asset can be a strict local martingale, so its market price can exceed its discounted terminal expectation. This distinction matters in models with a pinned endpoint, a boundary-sensitive change of drift, or strongly state-dependent volatility.

Back supplies three continuous-time examples that fail at different steps. They make effective model-validation benchmarks. The bridge loses the positive pricing density at its endpoint. The square-root model retains a positive density process but fails to produce an equivalent risk-neutral probability. The CEV example has an equivalent pricing measure but exhibits a strict local martingale asset. In the last case a position with a sure terminal profit would require capacity to bear unbounded interim losses.

## Pricing representations and their conditions

Let $P$ denote the physical probability, $R_t=\exp(\int_0^t r_s\,ds)$ the value of a self-financing cash account with $R_0=1$, and $S_t$ a dividend-reinvested asset price. Start from the total-return process for computations. Deflating ex-dividend marks alone omits part of the gain. A positive stochastic discount factor process $M$ satisfies $M_0=1$ and makes $MR$ and $MS$ local $P$-martingales in continuous time. The defining property is a true martingale property in the discrete-time framework of the paper. If $MW$ is a true martingale for self-financing wealth $W$, the conditional valuation identity is

$
W_t=E^P_t[(M_T/M_t)W_T].
$

The risk-neutral measure follows if $Z=MR$ is a true $P$-martingale. Define $dQ/dP|_{\mathcal F_T}=Z_T$. For a random variable $X$ integrable under $Q$, Bayes' rule gives $E^Q_t[X]=E_t^P[Z_TX]/Z_t$. With $X=W_T/R_T$, this makes $W/R$ a true $Q$-martingale exactly when $MW$ is a true $P$-martingale, subject to integrability. The date-$t$ price is then $R_tE_t^Q[W_T/R_T]$. At a finite horizon, $Z_T>0$ gives equivalence on terminal events. True martingales at every finite date can yield only local equivalence between infinite-path laws (pp. 237–239).

Back's discrete illustration takes a zero rate and gross stock returns $1+m\pm d$ equally likely under $P$. Assume $0<m<d$ and positive gross returns. The risk-neutral up probability is $(d-m)/(2d)$, which gives conditional expected gross return one. For a finite tree, price each step with this strictly positive probability and the complementary down probability. Along infinite paths the average gross return converges almost surely to $1+m$ under $P$ and one under $Q$. Thus finite-horizon simulation checks should compare date-specific laws and cash flows, avoiding inferences that require equivalence on tail events whose resolution takes infinite time (pp. 238–239).

For a strictly positive self-financing numeraire $N$, the density under $P$ is $M_tN_t/N_0$ if it is a true martingale. Relative to the cash measure it is $(N_t/R_t)/(N_0/R_0)$. Under this measure price via

$
W_t=N_t E_t^{Q^N}[W_T/N_T].
$

For a non-dividend-paying share numeraire the asset-or-nothing call has price $S_0Q^S(S_T\ge K)$, the $S_0\Phi(d_1)$ term in Black–Scholes. For a maturity-$T$ zero coupon $B(t,T)$ the strike-or-nothing obligation has price $K B(0,T)Q^T(S_T\ge K)$. Subtract to value the vanilla call. Under stochastic rates the relevant lognormal assumption for the second probability concerns the maturity forward $S_t/B(t,T)$ under the bond measure, not spot conditional on a fixed drift. A numerical implementation can cross-check one claim under a cash, bond and stock measure wherever their densities and adjusted price processes are true martingales (pp. 239–240).

## Testing an Itô specification

Use $n$ risky assets and $k$ Brownian factors with $n\le k$ in the paper's full-row-rank setting. Write $dS_i/S_i=\mu_i\,dt+\sigma_i^\top dB$, and assemble the volatility rows into $\sigma$. The cash deflator's candidate measure density satisfies

$
dZ_t=-Z_t\lambda_t^\top dB_t,\qquad
Z_t=\exp\left(-\int_0^t\lambda_s^\top dB_s-\frac12\int_0^t\|\lambda_s\|^2\,ds\right).
$

Applying Itô to $MS_i$ gives the drift condition $\sigma\lambda=\mu-r\mathbf1$. The minimum-norm solution is $\lambda_*=\sigma^\top(\sigma\sigma^\top)^{-1}(\mu-r\mathbf1)$, and all other solutions add a component in the kernel of $\sigma$. The minimum-norm solution need not be a globally valid measure. Its squared norm equals the maximum feasible squared instantaneous Sharpe ratio in the unconstrained span of the risky positions. Consequently, finite $\int_0^T\|\lambda_*\|^2\,dt$ almost surely is exactly the square-integrability condition for existence of a positive local SDF in this Brownian setting. It controls cumulative squared instantaneous risk compensation over the actual horizon. When $n=k$ and $\sigma$ is invertible, the candidate is unique (pp. 241–242).

Next test $E^P[Z_T]=1$. A positive local martingale is a supermartingale, so failure of this equality is mass loss rather than a normalizing convention. Novikov's sufficient criterion is $E^P[\exp(\tfrac12\int_0^T\|\lambda_s\|^2ds)]<\infty$. The article also points to Kazamaki and to nonexplosion tests for Markov models. When the measure is valid, $dB^Q=dB+\lambda\,dt$. Any diffusion with drift $a$ and volatility row $b^\top$ under $P$ has drift $a-b^\top\lambda$ under $Q$ with unchanged diffusion coefficient. Stock returns then have drift $r$ under $Q$. Check each needed numeraire and finally the claim's deflated price. For a traded asset with Brownian exposure $\sigma_i$, the integrand controlling $M S_i/S_{i,0}$ is $\lambda-\sigma_i$ and can fail a martingale test that $MR$ passes (pp. 242–243).

### A bridge whose density collapses at maturity

Let $dX_t=-X_t/(T-t)\,dt+dB_t$, $X_0=0$, $S_t=e^{X_t}$ and $r=0$. The endpoint is pinned at $X_T=0$ so that $S_T=1$. The unique candidate is $\lambda_t=\frac12-X_t/(T-t)$. On every closed subinterval $[0,u]$ with $u<T$ it gives a valid cash measure. The integral of $\lambda^2$ diverges as $u\uparrow T$ almost surely, and the density converges to zero. Thus a valuation on $[0,u]$ cannot be extended continuously to the pinned payment date using an equivalent measure (p. 244).

One can reproduce the subhorizon density without a discretized stochastic exponential. Relative to driftless Wiener path law on $[0,u]$, the bridge has density $p_{T-u}(X_u,0)/p_T(0,0)$, where $p_h$ is the Gaussian heat kernel. Under the desired cash law the same coordinate process has drift $-1/2$, giving density $\exp(-X_u/2-u/8)$ relative to Wiener law. Taking the ratio yields
$
Z_u=\sqrt{\frac{T-u}{T}}\exp\left(\frac{X_u^2}{2(T-u)}-\frac{X_u}{2}-\frac{u}{8}\right).
$
The ratio integrates to one at $u<T$, and illustrates increasingly concentrated mass as the horizon approaches $T$. A direct simulation can use $X_t=B_t-(t/T)B_T$ under the bridge law. This representation generates the correct joint path distribution. To reproduce the arbitrage in Section 10, trade at a fixed intermediate time only if $S_t<1$, borrow its purchase price at zero rate, and hold the bond to maturity. Interim wealth is bounded below by $-1$ and the payoff is positive on the event of purchase (pp. 244, 246).

### A square-root model with lost measure mass

Let $dr_t=\kappa(\theta-r_t)\,dt+\sigma\sqrt{r_t}\,dB_t$, $r_0>0$, and $\kappa\theta\ge\sigma^2/2$ under $P$. The positive boundary condition ensures pathwise finiteness on a compact horizon for a kernel $\lambda_t=\alpha/\sqrt{r_t}+\beta\sqrt{r_t}$. If a cash measure exists, shifting the Brownian drift changes the coefficients to $\hat\kappa=\kappa+\beta\sigma$ and $\hat\kappa\hat\theta=\kappa\theta-\alpha\sigma$. If this transformed constant drift drops below the Feller boundary $\sigma^2/2$, the origin is attainable under the proposed transformed dynamics. The original path law assigns zero probability to touching that boundary. Equivalence rules out that combination. The paper reports the converse in the specified square-root family and gives specifications with $M$ strictly positive and $E[Z_T]<1$ (pp. 244–245).

To distinguish the two cases in a benchmark, set $\kappa=1$, $\theta=0.6$, $\sigma=1$, $\beta=0$, and compare $\alpha=0$ with $\alpha=0.2$. The transformed Feller constants are 0.6 and 0.4. In the latter case forcing simulated rates to stay strictly positive under the new dynamics changes the problem. The paper constructs a bond as $S_t=E^P_t[M_T]/M_t$ so that $MS$ is a true martingale by construction even though $MR$ fails. Uniqueness of the candidate in the complete Brownian specification rules out replacing it by some other equivalent cash measure. Back cites a corresponding admissible arbitrage via distinct bond PDE solutions (pp. 245–246).

### A CEV asset under a valid measure

For $dS/S=\mu\,dt+\sigma S^\gamma\,dB$ set $\mu=r=0$. Then the pricing density is identically one, $Q=P$, and $S$ is a positive strict local martingale for $\gamma>0$. Hence $S_0>E^Q[S_T]$ for positive $T$. One explicit benchmark takes $\gamma=1$. Itô's formula gives $X_t=1/(\sigma S_t)$ as a three-dimensional Bessel process, after reversing the Brownian sign. The reciprocal expectation is

$
E[S_T]=S_0\left[2\Phi\left(\frac{1}{\sigma S_0\sqrt T}\right)-1\right].
$

This calculation can be implemented by sampling a Gaussian vector in three dimensions with covariance $T\,\mathrm{Id}$ and starting mean of norm $1/(\sigma S_0)$. Its norm has the Bessel endpoint law. At $S_0=\sigma=T=1$ the expectation is about 0.68269. An Euler sample mean with clipped extreme paths is a poor independent benchmark because the upper tail and discretization drive numerical error. A replication value based on $E_t[S_T]$ pays $S_T$ at maturity. Shorting the traded stock against that value exposes the wealth process to unbounded interim losses. The cost gap therefore survives the admissibility test and illustrates a bubble in the sense of the paper (pp. 245–249).

## Admissibility and superreplication

The wealth class matters even before choosing a risk-neutral measure. Allowing every Brownian-integrable strategy permits terminal wealth to be generated from zero under much weaker pathwise conditions than the martingale representation normally used for square-integrable claims. Back imposes a lower bound on discounted wealth $W/R$. In a valid cash measure the discounted self-financing wealth is then a lower-bounded local martingale and hence a supermartingale. Its discounted terminal expectation cannot exceed starting wealth. This rules out a zero-cost strategy with nonnegative terminal payoff and strictly positive payoff on an event of positive probability (pp. 245–246).

For locally bounded discounted semimartingale prices, the relevant general equivalence is no free lunch with vanishing risk and existence of an equivalent local martingale measure. The closure condition uses a sequence of admissibly attainable terminal gains that dominate bounded claims converging in $L^\infty$ to a nonzero nonnegative claim. The convergence is in essential supremum, so the negative parts eventually become uniformly small up to null sets. With each wealth process a supermartingale under a common $Q$, the dominated claims must have nonpositive $Q$ expectations, contradicting the limit. The unbounded semimartingale extension cited by Back uses equivalent sigma-martingale measures. Both results concern discounted prices and still permit strict local martingales in the locally bounded case (pp. 247–248).

For bounded claim $H$, the least admissible capital for a strategy satisfying $W_T\ge H$ is $\sup_{Q\in\mathcal Q}E^Q[H/R_T]$ under the stated superreplication theorem. Applying the result to $-H$ gives the lower bound from subreplication. These are dual valuation bounds. Infima and suprema are used because equivalence excludes zero-probability weights in a finite-state optimizer. To turn a quote outside those bounds into an arbitrage one must also check the interim mark of the purchased or sold claim. The new position changes the traded market, and a lower bound for the hedge alone says little about the combined liability. Back uses CEV to expose this gap for an unbounded terminal claim (pp. 248–249).

In a regular complete-market portfolio problem with nonnegative wealth and sufficient attainability, the same argument converts dynamic self-financing into a static budget $E^P[M_TW_T]\le W_0$. With differentiable strictly increasing utility the interior condition is $U'(W_T)=yM_T$ and $y$ is chosen so the budget binds. Recover the portfolio using the martingale representation of the deflated optimal claim. The paper gives a theoretical review with worked counterexamples rather than a panel or calibration. The benchmarks above test three independently checkable outputs from a pricing engine. Confirm positive density over the full horizon, test unit total mass, and reconcile each adjusted traded price with its terminal expectation only when its true martingale condition holds (pp. 242–249).
