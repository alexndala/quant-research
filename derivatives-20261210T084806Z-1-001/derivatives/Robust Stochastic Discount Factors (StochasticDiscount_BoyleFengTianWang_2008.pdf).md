# Robust Stochastic Discount Factors

**Phelim Boyle, Shui Feng, Weidong Tian, and Tan Wang.** *The Review of Financial Studies* 21(3), 1077–1122, 2008. DOI 10.1093/rfs/hhm067. [Library PDF](../../Finance/StochasticDiscount_BoyleFengTianWang_2008.pdf). Page pointers use the journal's numbering.

## Why this matters

An incomplete model produces several option prices that pass the same stock and bond pricing tests. Choosing a volatility-risk premium from that set creates a second issue. A valuation calibrated under one specification might change materially under another specification that the underlying data cannot distinguish. The paper proposes ranking risk premiums by the sensitivity of the incremental derivative price to perturbations that preserve the prices of the traded primitives. It derives a small-noise pricing-error coefficient and an exponential probability score. Each is usable as a sensitivity diagnostic, conditional on the benchmark, the prescribed model neighborhood, and the feasible set of risk premiums.

## The selection criterion and the finite example

Let $m_\alpha$ be a positive discount factor pricing a stock and bond. Write $E_\alpha[\cdot]=E_P[m_\alpha\,\cdot]$ in the discrete section. The stock terminal payoff $p$ is uncertain at the model level. Write it $p_0(\alpha)+z_{\alpha,e}$, with a small perturbation indexed by $e\in E$ and $z_{\alpha,0}=0$. Require $E_\alpha[z_{\alpha,e}]=0$ so valuations of traded assets are preserved. Allowing dependence on $\alpha$ makes the preservation constraint easier to satisfy. It also means the perturbation and baseline need to be reported alongside any selected $\alpha$.

If the derivative payoff is $\phi(p)$, the first loss is the diameter of its price set over $e$, for a fixed $\alpha$. A computational substitute is the maximum absolute distance to the benchmark price. Including $0$ makes this a lower bound for the diameter, and twice this maximum is an upper bound by the triangle inequality. The second loss evaluates risk-neutral exceedance probabilities for differences in *conditional* prices. The conditioning information $\mathcal F$ must be defined in the model, and the different payoff descriptions must be compared on compatible events. One can compute a worst exceedance probability at a fixed tolerance $\delta$. For two perturbed models, the probability of an absolute difference over $2\delta$ is bounded by the sum of their probabilities of a deviation over $\delta$ from the reference. These are Eqs. (6)–(11). Taking a probability of the difference between the *unconditional* time-zero prices would return a deterministic indicator and lose this criterion's purpose. A small probability at one tolerance by itself bounds the expectation only with additional control of the tail sizes. European calls in the continuous example have bounded conditional prices.

In the four-state market of Section 2.2, the physical masses are $(1/3,1/3,1/6,1/6)$, the stock pays $(8,6,3,3)$ and costs 4, and the bond pays and costs 1. The displayed positive SDF family implies risk-neutral masses
$
q=(3\alpha/2-1,\ 2-5\alpha/2,\ \alpha/2,\ \alpha/2),\qquad 2/3<\alpha<4/5 .
$
These sum to one and price the stock at 4. The normalization to equal prices of the last two states is one representative per choice of $q_3+q_4$. More generally, the last two masses can split unequally, and this matters for arbitrary contingent payoffs or a conditioning partition that distinguishes those states. The authors use the symmetric family. A strike-7 call pays only in state 1 and its benchmark price ranges from 0 to 0.2 over the limiting endpoints. Under Eq. (12), add $-e q_2$ to state 1 and $e q_1$ to state 2. The stock price is preserved and the derivative's worst deviation for $0\le e\le1$ is $q_1q_2$. Its maximum occurs at $\alpha=11/15$, while both limits minimize its magnitude. That creates two very different robust prices. The positivity constraint excludes the exact endpoints.

In the second example $p_{0,1}=p_{0,2}=(4-3\alpha)/(1-\alpha)$ and the other two states pay 3. Interpolate linearly from this benchmark to $(8,6,3,3)$. The strike-6 benchmark price is $3\alpha-2$. For each $e$, compute the conditional prices on $\{\omega_1,\omega_3\}$ and $\{\omega_2,\omega_4\}$ by summing the discounted payoffs in each cell and dividing by the cell mass. Use those masses to sum the indicators of an exceedance. The paper compares each conditional price with the unconditional benchmark in this illustration. As $\alpha$ approaches $2/3$, the reference value and both conditional prices go to zero. This example shows how even the definition of the reference price can affect the minimizing parameter.

## Continuous model and pricing input

Use constant short rate $r$, no dividends, stock price $S_0$ and independent Brownian factors $W_1,W_2$. The physical stock drift is $\mu$. The instantaneous variance is $|v_t|$, as the Gaussian mean-reverting state $v_t$ can cross zero. The untraded risk source is $W_2$. Under the candidate risk-neutral measure, use
$
dS_t/S_t=r\,dt+\sqrt{|v_t|}\,dW_{1t}^{Q},\qquad
dv_t=(\kappa_1-\kappa_2v_t)\,dt+\epsilon\sigma\,dW_{2t}^{Q},\qquad v(0)=\sigma_0^2 .
$
In Eqs. (18)–(24) the volatility risk price $a+bv_t$ converts physical coefficients $(\kappa_{1,P},\kappa_{2,P})$ into $(\kappa_{1,P}-\sigma a,\ \kappa_{2,P}+\sigma b)$ at $\epsilon=1$. In the sensitivity calculations the converted coefficients stay fixed when varying $\epsilon$. Thus the exercise perturbs the risk-neutral dynamics conditional on a risk-price candidate. Symbolically, a Girsanov SDF is discounting times the stochastic exponential of the negative integrals of the two Brownian risk prices. The squared-integrand drift for *each* Brownian factor must carry the coefficient $-1/2$, and the stock loading is $\sqrt{|v_t|}$. The printed Eq. (19) does not consistently show those conventions. Direct work with Eqs. (23)–(24) avoids needing a change of measure through zeros of $v_t$. The pricing calculation under that model is well defined by conditioning on the independent variance path.

For $\kappa=\kappa_2>0$, write $\bar v=\kappa_1/\kappa$ and $v_b(t)=\bar v+(\sigma_0^2-\bar v)e^{-\kappa t}$. Put $V_b=\bar v T+(\sigma_0^2-\bar v)(1-e^{-\kappa T})/\kappa$ and $V_\epsilon=\int_0^T |v_t|\,dt$. Given the variance path, $\log (S_T/S_0)$ is normal with mean $rT-V_\epsilon/2$ and variance $V_\epsilon$. Thus the option is $E_Q[g(V_\epsilon)]$ where
$
g(V)=S_0\Phi(d_1)-Ke^{-rT}\Phi(d_2),\qquad
d_1=\frac{\log(S_0/K)+rT+V/2}{\sqrt V},\quad d_2=d_1-\sqrt V .
$
The input to this formula is integrated variance, without dividing by $T$. A Black–Scholes implementation taking annualized volatility instead uses $\sqrt{V/T}$. Conditional pricing reduces Monte Carlo variance because it integrates out $W_1$ analytically. Dependence between $W_1$ and $W_2$, or additional jumps, generally changes the conditional distribution and invalidates this particular substitution.

The same pricing expression can be simulated by exact Gaussian variance transitions for step $\Delta$ with mean $v_b(\Delta)$ evaluated at the current $v_t$, and innovation variance $(\epsilon\sigma)^2(1-e^{-2\kappa\Delta})/(2\kappa)$. Integrate the absolute variance over the mesh, refine the grid, and estimate both the mean of $g(V_\epsilon)$ and the distribution of its difference from $g(V_b)$. Use common normals for paired comparisons across $\epsilon$ and differentiate sampling error from quadrature error. This is a replication check for the asymptotic formulas. The published tables use closed-form scores and give no Monte Carlo seed or discretization.

## Mean price perturbations

Proposition 1 and Appendix B use the representation
$
V_\epsilon=V_b+\epsilon\sigma Y-2\int_0^T v_t 1_{\{v_t<0\}}\,dt,\qquad
Y=\int_0^T \frac{1-e^{-\kappa(T-u)}}{\kappa}\,dW_{2u}^{Q}.
$
Here $Y$ is centered Gaussian with variance
$
A_\kappa=\frac{T-2(1-e^{-\kappa T})/\kappa+(1-e^{-2\kappa T})/(2\kappa)}{\kappa^2}.
$
The limit at zero reversion is $T^3/3$. If $v_b$ stays uniformly positive on the finite interval, the sign correction's relevant moments vanish faster than any power of $\epsilon\sigma$. This follows from the Gaussian tail and moment bounds. The leading signed coefficient is then $F_{\rm signed}=A_\kappa g''(V_b)/2$. The first-order term vanishes by centering. For an absolute error band the score is $|F_{\rm signed}|$. Eq. (33) defines a signed limit and Eq. (34) prints its magnitude. The first derivative of the Black–Scholes call with respect to $w=\sqrt V$ is $S_0\varphi(d_1)$ and the second is $S_0\varphi(d_1)(m^2/w^3-w/4)$ where $m=\log(S_0/K)+rT$. Therefore
$
F_{\rm signed}=\frac{A_\kappa S_0\varphi(d_1)}{8w}
\left(\frac{m^2}{w^4}-\frac14-\frac1{w^2}\right)\quad\text{at }w=\sqrt{V_b}.
$
The expansion is local in $\epsilon\sigma$. For nonzero forward moneyness, derivatives of $g$ decay near zero variance, helping bound the Taylor remainder. At forward ATM the square-root dependence gives singular derivatives there. Appendix B splits off the rare event that perturbed integrated variance leaves a fixed neighborhood of the strictly positive benchmark. Gaussian concentration permits that event to be bounded faster than quadratic, and bounded call values control its contribution. The derivative approach can yield zero leading coefficient at special moneyness, in which case higher-order and finite-noise checks become comparatively important.

## Risk-neutral tail criterion and proof scope

Section 5 uses the pricing function conditional on variance to ask how likely it is that its deviation exceeds $\delta$. In the normalization $S_0=1$, the payoff-price function is Lipschitz with constant at most $1/\sqrt{2\pi}$ in $w$, and hence also 1. The weaker Lipschitz constant underlies the stated event inclusion from price gap to effective-volatility gap. For general $S_0$, normalize stock, strike and absolute tolerance by $S_0$ before applying the paper's formula. A relative tolerance $\eta$ handles this naturally if $\delta=\eta g(V_b)$ is computed in those normalized units.

For $0<\delta\le\sqrt{V_b}$, the published score in Proposition 2 is
$
J=J_1(\kappa)(2\sqrt{V_b}\delta-\delta^2)^2,\qquad
J_1(\kappa)=\frac{\kappa^3(e^{2\kappa T}-1)}
{(e^{\kappa T/2}-e^{-\kappa T/2})^4}.
$
The paper gives the asymptotic upper bound $\log Q(|g(V_\epsilon)-g(V_b)|\ge\delta)\le-cJ/(\epsilon\sigma)^2$ for fixed $0<c<1$ and sufficiently small noise. Study the score or optimize its negative logarithm to avoid underflow. For comparison across candidate measures at common relative price tolerance use $\delta=\eta g(V_b)$ separately per candidate. Proposition 3 reports that its $J$ increases with $\eta$ on its stated interval, decreases with strike, increases with $\bar v$, and increases with reversion speed when $\bar v>\sigma_0^2$. The latter two properties locate the optimizer on the upper or northeast frontier of the feasible set in Figure 1. The feasible set is an input. Expanding it may select a benchmark with a very different price, even if the ranking objective is smaller.

Appendix A gives the Freidlin–Wentzell path cost. At speed $(\epsilon\sigma)^{-2}$, for an absolutely continuous path $x$ starting at $\sigma_0^2$, the cost is $\int_0^T(\dot x-\kappa_1+\kappa x)^2dt/2$. For the OU state take real-valued paths and use the absolute value in the integrated-variance constraint. Appendix B replaces the price event with the effective-volatility event and studies admissible least-cost paths, with separate cases for crossing zero and for an increase or decrease in total variance. The explicit variational candidate in (B13)–(B16) solves an unconstrained Euler equation away from endpoints. An active integral constraint would generally require a multiplier in that equation. Thus the equality asserted for the path-event rate deserves a separate check before using it as an exact probability asymptotic.

One direct conservative check follows by writing $u=\dot x-\kappa_1+\kappa x$ and using
$
\left|\int_0^T |x_t|dt-V_b\right|
\le \int_0^T |x_t-v_b(t)|dt
\le \sqrt{A_\kappa}\left(\int_0^T u_t^2dt\right)^{1/2}.
$
An effective-volatility gap $\delta$ in the allowed interval then costs at least $(2\sqrt{V_b}\delta-\delta^2)^2/(2A_\kappa)$. This supplies a separately derived lower bound on the rate, with a potentially different coefficient than the published score. Use the stronger normalized Lipschitz constant to convert the price tolerance into an effective-volatility tolerance if desired. For the local upper-variance event where the optimal perturbation is nonnegative, the minimizing control is proportional to $(1-e^{-\kappa(T-u)})/\kappa$. These checks distinguish an implementable sensitivity ranking from a certified tail at finite noise.

## Numerical inputs, checks and limitations

Table 1 matches the first two terminal raw moments of the OU state $v_T$ to those of the square of a Stein–Stein volatility $z_T$ with $dz_t=(a-bz_t)dt+\theta dW_t$. For $z_T$ Gaussian with mean $m_z$ and variance $s_z^2$, the target pair is $(m_z^2+s_z^2,\ m_z^4+6m_z^2s_z^2+3s_z^4)$. Fix $\sigma=0.01$, $\sigma_0=0.2$, $T=0.25$ years, and vary $\bar v,\kappa_2$. The table crosses $a\in\{0.8,1.6,2.4\}$, $b\in\{4,8,12\}$ and $\theta\in\{0.1,0.2,0.3\}$. The printed target levels range from 0.00282 to 0.23453, with fitted speeds near 9.89. The fit is reported as flat in speed, and the optimization objective scaling and stopping tolerances are unspecified. Both terminal moments are conditional on the chosen initial level. This is moment matching to literature parameters without estimating an option panel. When target variance of $z_T^2$ exceeds the maximum $\sigma^2 T$ of the Gaussian state at fixed diffusion, exact matching of both moments is impossible, so inspect residuals of the fit.

Table 2 evaluates $\exp[-J/\sigma^2]$ at the contour normalization $c=1,\epsilon=1$, using three months, normalized $S_0=K=1$, $r=3\%$, $\sigma=0.01$, $\sigma_0=0.2$, reversion in $\{2,4,6,8,10\}$, target variance from 0.10 to 0.50 in increments of 0.10, and $\eta=1\%,\ldots,10\%$. At $(\bar v,\kappa)=(0.20,6)$, direct substitution returns 0.7131 at 1% and 0.04889 at 3%, matching 0.71 and 0.05 in the table. At $(0.10,2)$, the 5% result is 0.51344, matching 0.51. The theorem's $c<1$ asymptotic statement does not by itself certify the plotted $c=1$ number as a finite-noise probability bound. Table 3 fixes 1% tolerance and varies moneyness over $S_0/K$ from 0.90 to 1.10. For $(0.20,6)$ its tabulated score declines from 0.936 to 0.359, reflecting in part that a fixed relative loss represents a larger absolute move for a more valuable call. A value displayed as zero can simply be rounding.

Table 4 varies $\bar v$ from 0.05 to 0.25 and $\kappa$ from 1 to 3 across the same moneyness range. The text describes entries as $1000F/H$ while the caption includes $\sigma^2$ in the numerator with $H=g(V_b)$. Take care with that discrepancy. At $S_0=K=1$, $\bar v=0.05$, $\kappa=1$, $T=0.25$, $r=0.03$, and $\sigma_0=0.2$, evaluating Eq. (34) gives $1000\sigma^2 |F|/H\approx0.46446$ at $\sigma=0.01$, versus 1.863 in the table. The opposite interpretation $1000|F|/H$ would multiply the computed value by 10,000. The source values should therefore be recorded as reported. They are not a validated calibration from the stated Eq. (34) inputs. In the paper's comparisons the mean score is often small and can vary nonmonotonically in reversion or target level. The tail score's comparative statics are easier to exploit, but both objectives depend on payoffs and tolerances rather than identifying a universally preferred discount factor.

A broader model universe would need to test several stock and volatility quotes jointly before choosing among members. Robustness to rescaling the specified variance shock says little about jumps, leverage effects, misspecified spot drift, or the choice of reference dynamics. A stochastic benchmark also changes the small-noise proof because comparisons then require tracking a random reference path rather than convergence to a deterministic one. The paper's Section 5.1 explains why its expansions and path arguments are established for the deterministic benchmark. Finite differences against a consistently coupled stochastic reference are a separate numerical specification.
