# Three Models of Market Impact

Jim Gatheral, presentation at *Market Microstructure and High-Frequency Data*, Chicago, 19 May 2016. Page references use PDF page numbers. [Source PDF](<../../Finance/Chicago2016OptimalExecution_Gatheral.pdf>). For the paper underlying the locally linear order book, see [Donier, Bonart, Mastromatteo and Bouchaud](https://doi.org/10.1080/14697688.2015.1040056).

## Why this matters

A transaction-cost model can match the average cost of historical trades and still choose a poor schedule when the optimizer is allowed to vary trading intensity. Gatheral compares three models that can generate square-root cost under some conditions. The nonlinear propagator rewards intermittent bursts and can even give profitable round trips. A resilient order book gives blocks at the start and finish with continuous trading between them. A locally linear latent order book gives a mildly U-shaped low-participation schedule, while its leading high-participation cost depends only on total executed quantity. Those differences emerge even when the historical size-cost curve looks similar.

The central calibration choice is what to fit. A single curve for expected cost versus fraction of daily volume leaves duration, participation, intratrade price trajectories and reversals weakly identified. Comparing those objects separately reveals which parts of the model can support execution design beyond quoting the expected cost of a conventional order.

## Cost and admissibility

Use a buy program with signed rate $v(t)$ and target $Q=\int_0^T v(t)dt>0$. A sale reverses all signed conventions. If the unaffected price is a martingale $S^0$ and price enters cost only through $\int_0^T S_t^0v(t)dt$, integration by parts using remaining inventory $x_t=Q-\int_0^t v(s)ds$ gives
$
\int_0^T S_t^0 v(t)dt=S_0^0Q+\int_0^T x_t\,dS_t^0
$
when $x_T=0$. Under predictability and sufficient integrability, the martingale integral has mean zero. The expected cost relative to the arrival value is then the impact cost in the illustrated deterministic models. Stochastic liquidity, explicit variance aversion or drift can make adapting to market conditions valuable. The argument here is about one martingale term with a fixed terminal constraint (PDF pp. 3–6).

A profitable round trip is a strategy with target zero and negative expected implementation cost under the chosen conventions. In a scalable model, that undermines unrestricted optimization because repeating or scaling the strategy can reduce cost independent of the actual target. Transaction-triggered manipulation is weaker. A buy target can cost less with intermediate sales, even if no zero-target round trip makes a profit. For any discrete implementation, test both properties under the impact function, kernel, trade bounds, spreads and terminal constraints actually used by the optimizer (PDF pp. 13–14, 19–21).

Historical implementation shortfall should be matched to the correct model statistic. For a metaorder, the volume-weighted average price concession, the midpoint move at completion, and price decay after completion are different. The initial slide gives $\Delta P\approx\mathrm{Spread}+\alpha\sigma_d\sqrt{Q/V_d}$, using daily volume and volatility. Figure 1 reproduces the Tóth et al. result for about 500,000 CFM futures trades from June 2007 to December 2010. The slide reports agreement over roughly two to three orders of magnitude in size while warning that the sample contains strategies with practical participation. A time-specific average market rate $V$ and volatility per square-root time $\sigma$ can replace daily inputs with a common time unit. Then $\sigma_d\sqrt{Q/V_d}=\sigma\sqrt{Q/V}$ for a constant rate and time-homogeneous price variation. Using a daily volume with an hourly volatility and the unscaled $Q$ would change the coefficient (PDF pp. 7–12).

## Nonlinear propagator

The first model specifies impacted price and arrival-relative cost as
$
y_t=\int_0^t f(v_s)G(t-s)\,ds,\qquad
C[v]=\int_0^T v_t y_t\,dt.
$
For allowing reversals make $f$ odd, so the model uses $f(v)=\tfrac34\sigma\operatorname{sgn}(v)\sqrt{|v|/V}$ with $G(u)=u^{-1/2}$. For constant buying $v=Q/T$, $y_t=\tfrac32\sigma\sqrt{v/V}\sqrt t$. The average execution concession is $C/Q=\sigma\sqrt{Q/V}$, while terminal impact is $\tfrac32\sigma\sqrt{Q/V}$. At $t>T$, the frozen order gives $y_t=2 f(v)(\sqrt t-\sqrt{t-T})$. The peak-normalized profile is $\sqrt{t/T}$ before completion and $\sqrt{t/T}-\sqrt{t/T-1}$ after. This reproduces the shape of the theoretical slide. The singular lag integrand is integrable. For a constant rate on $[a,b]$, the contribution at $t$ is $2f(v)(\sqrt{t-a}-\sqrt{t-\min(b,t)})$ for $t>a$. Integrate that expression over each trade bin to retain self-impact and compare grid resolutions (PDF pp. 15–21, 47–48).

More generally, for $f(v)=k v^\delta$ on buy rates and $G(u)=u^{-\gamma}$ with $0\le\gamma<1$, integrate twice to obtain
$
C/Q=\frac{k Q^\delta T^{1-\gamma-\delta}}{(1-\gamma)(2-\gamma)}.
$
A size-only law for constant participation trades at fixed $Q$ across durations therefore requires $\delta+\gamma=1$ in this family. For a general decay kernel use $H(T)=\int_0^T(T-u)G(u)du$, so $C=v f(v)H(T)$. At fixed duration, vary rate to learn $f$ up to scale. At fixed rate, vary duration to learn $H(T)$ and thus $G(T)=H''(T)$ where the derivatives exist. This identification argument takes the separable propagator specification and approximately constant flow as given. Endogenous trade timing and concurrent order flow can move the estimated profiles even if no kernel parameter changes. The normalized impact path of a fixed power-law kernel is $t^{1-\gamma}$ during a constant-rate order and cannot vary with duration except by scale. A more general $G$ creates additional duration dependence (PDF pp. 38–48).

The source reports both manipulation types for the square-root propagator. The brute-force figure shows intense buy spikes interspersed with small sales, and the author reports bursts even with nonnegative trades. Concave instantaneous impact helps explain why an optimizer can prefer concentrated flow. The figures are numerical examples, and switching the discretization or capping participation can change the spikes. A spread charge proportional to $\int|v|dt$ increases the cost of reversals. Making impact convex beyond a high-rate threshold increases the cost of concentrated bins. The slides describe mitigation and do not provide a general proof that either repair excludes all profitable round trips. Repeat the round-trip and monotonicity checks before interpreting an optimizer's nominal improvement (PDF pp. 19–21).

## Resilient displayed order book

In the Alfonsi–Fruth–Schied volume-resilience model, the ask book above an unaffected ask has density $f_{\mathrm{book}}(D)>0$, and $F(D)=\int_0^D f_{\mathrm{book}}(u)du$ is cumulative shares. The depletion state is $E=F(D)$. A block buy of $q$ raises $E$ to $E+q$. Its impact cost relative to the unaffected ask is $\int_E^{E+q} F^{-1}(u)du$. Between trades, $\dot E=-\rho E$. Continuous flow thus satisfies $\dot E=v-\rho E$. For constant $v$ from a recovered book, $E(t)=v(1-e^{-\rho t})/\rho$ and $D(t)=F^{-1}(E(t))$. The cost expression on PDF p. 49 prints $\rho$ inside the convolution for the constant-rate case, while substituting its own immediately preceding formula uses the actual trading rate $v$. After completion $E$ decays exponentially, and price impact follows the inverse shape. With $F^{-1}(E)=k\sqrt E$, the price after completion decays at rate $\rho/2$. For short duration $\rho T\ll1$, cost per share is approximately $\tfrac23 k\sqrt Q$. For large $\rho T$ and fixed $Q$, the result depends on how quickly the book recovers compared with the rate of execution (PDF pp. 22–25, 49–50).

The optimal volume-resilient schedule in the cited result holds depletion at a constant level $e$ between two blocks. Buy $e$ at time zero, execute $\rho e$ per unit time to balance recovery, and finish with block $Q-(1+\rho T)e$. To recover the block sizes when the solution is interior, write $D(E)=F^{-1}(E)$ and $\Psi(E)=\int_0^E D(u)du$. Its cost across initial block, continuous trading and final block reduces to
$
C(e)=\rho T e D(e)+\Psi(Q-\rho T e).
$
Hence $D(Q-\rho T e)=D(e)+eD'(e)$ for $\rho T>0$. For a flat book with linear $D$, the two blocks are equal at $Q/(2+\rho T)$. For $D(e)=k\sqrt e$, $Q-\rho T e=2.25e$ and the terminal block is $1.25e$. These are reproducible within the stated volume-resilience, constant-$\rho$ case. If resilience acts on price rather than volume or changes with state, re-derive the law between trades and the first-order conditions. One-sided optimality in this example should be assessed together with how a two-sided book defines fills and replenishment during a reversal. The slides cite broader no-manipulation results under their own model conditions (PDF pp. 22–25, 49–50, 56–60).

## Locally linear latent order book

The third model represents latent signed buy-minus-sell density $\varphi(y,t)$ relative to an unaffected price. Start from a linear profile $-\mathcal L y$, let intentions diffuse with coefficient $D>0$, and add the trader's signed flow at the clearing price $y_t$. The PDE is $\partial_t\varphi=D\partial_{yy}\varphi+v_t\delta(y-y_t)$ with $\varphi(y_t,t)=0$. The heat kernel gives
$
y_t=\frac1{\mathcal L}\int_0^t
\frac{v_s}{\sqrt{4\pi D(t-s)}}\exp\!\left[-\frac{(y_t-y_s)^2}{4D(t-s)}\right]ds.
$
The realized price trajectory appears in the kernel. Reversing trades therefore acts on a book affected by the prior path. The cost $C=\int_0^T v_ty_tdt$ is nonnegative under the model's assumptions. One way to see the mechanism is to symmetrize its kernel and Fourier-expand the heat density. At fixed frequency $\xi$, $e^{-D\xi^2|t-s|}$ is a positive semidefinite time kernel and multiplication by the phases $e^{i\xi y_t}$ and $e^{-i\xi y_s}$ preserves the nonnegative quadratic form. Integration over frequencies yields nonnegativity under integrability or a suitable regularization of the diagonal. This property of the cost does not imply that every admissible optimal target schedule is monotone (PDF pp. 26–32).

Under $D=\sigma^2/2$, $\mathcal L=V/\sigma^2$, normalized time $u=t/T$, $z_u=y_{Tu}/(\sigma\sqrt T)$ and $\eta_u=v_{Tu}/V$, the clearing equation becomes
$
z_u=\frac1{\sqrt{2\pi}}\int_0^u\frac{\eta_s}{\sqrt{u-s}}
\exp\!\left[-\frac{(z_u-z_s)^2}{2(u-s)}\right]ds.
$
When participation is small, the exponential tends to one and the linear kernel gives $\eta_s=A[s(1-s)]^{-1/4}$ for fixed $Q/(VT)$. Normalize by $A=Q/[VT\operatorname{B}(3/4,3/4)]$. Integrate this density over each finite bin. It has integrable singularities, so a strategy with edge bins of finite mass has no block at the exact endpoints. At high participation with smooth monotone buying, local expansion $z_u-z_s\approx\dot z_u(u-s)$ gives $z_u\dot z_u\simeq\eta_u$, or $z_u^2\simeq2\int_0^u\eta_sds$. The leading average execution cost is $(2/3)\sqrt2\,\sigma\sqrt{Q/V}$. It depends only on cumulative quantity within this asymptotic regime. Schedule differences in the transition region, post-trade decay or inventory risk require separate analysis (PDF pp. 31–37).

At constant participation, insert $z_u=A(\eta)\sqrt u$ and solve the scalar equation
$
A=\frac{\eta}{\sqrt{2\pi}}\int_0^1\frac{1}{\sqrt{1-x}}
\exp\!\left[-\frac{A^2(1-\sqrt x)}{2(1+\sqrt x)}\right]dx.
$
The substitution $x=1-z^2$ removes the integrable endpoint singularity. For a buy choose the nonnegative root. The left-hand side increases and the right-hand side decreases with $A\ge0$, so bisection is sufficient. A numerical check gives $A\approx .01596, .7664, 1.406, 4.154$ at $\eta=.02,1,2,10$. The low-rate limit is $\sqrt{2/\pi}\eta$ and the high-rate limit is $\sqrt{2\eta}$. Even at the normalized $\eta=2$, the exact amplitude is about 70% of the high-rate formula. Since $C/Q=(2/3)\sigma\sqrt T A(\eta)$, this is linear in $Q$ at fixed $T$ in the low-rate regime and square root at high rate. The intermediate expressions on PDF p. 53 omit the $2/3$ prefactor, which equation (14) and the rightmost expressions include. The source discusses lowering effective diffusing volume to reach the high-participation regime at ordinary reported participation. Such a reparameterization changes the mapping of latent depth to market volume and requires its own empirical evidence (PDF pp. 51–55).

## Evaluation against impact trajectories

The Bacry–Iuga–Lasnier–Lehalle figure discussed on pp. 39–41 reports average impact paths for metaorders near 1–3% of daily volume but with different durations. The printed table gives fitted intra-execution time exponents .80, .66, .62 and .55 for duration groups 3–15, 15–30, 30–60 and 60–90 minutes. Its participation entries are 1.16, .38, .18 and .11, using the deck's $Q/(VT)$ conversion. The caption near the source figure calls the held-fixed 2% quantity a participation rate, whereas the next slide defines it as size relative to daily volume. The interval participation changes as duration changes. Preserve both denominators. A fixed-exponent propagator and the constant-rate LLOB trajectory both miss such changes in intratrade curvature under otherwise fixed parameters. A resilient book with $F^{-1}(E)=k\sqrt E$ illustrates another possible profile, tending to flatten as depletion approaches equilibrium. The talk's initial discussion allows flexibility in choosing the book shape and its conclusion judges the displayed example insufficient to match empirical paths (PDF pp. 38–43, 49–58).

The Zarinelli et al. slides add another identification issue. Market prices during a metaorder include concurrent orders, which may have autocorrelated signs. Conditioning on a broker's own size and duration cannot by itself remove this contribution. As an empirical design, compare like-signed fill-price shortfall and midpoint moves separately, form bins by size relative to daily volume, interval participation and duration, and distinguish negligible participation where the linear approximation may apply. Validate round trips, sample alignment and post-completion decay against the same price definition. The talk is a comparison of models using cited original studies and comparative calculations. It supplies neither proprietary order records nor the brute-force optimization seed, grid and bounds needed to exactly reproduce the figure. Its clearest implication is to validate a simulator on the dimensions the execution optimizer can vary (PDF pp. 38–60).
