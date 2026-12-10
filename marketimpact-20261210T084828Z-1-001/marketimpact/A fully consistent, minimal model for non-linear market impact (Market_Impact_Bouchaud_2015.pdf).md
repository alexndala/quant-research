# A fully consistent, minimal model for non-linear market impact

J. Donier, J. Bonart, I. Mastromatteo, and J.-P. Bouchaud. Source manuscript dated March 3, 2015, arXiv:1412.0141v4: [Market_Impact_Bouchaud_2015.pdf](../../Finance/Market_Impact_Bouchaud_2015.pdf), 20 pages. References below are PDF pages and manuscript equation numbers. This is a theoretical model with illustrative numerical solutions, not a new statistically estimated execution-cost dataset.

## Why this matters

A square-root formula for terminal impact does not specify what happens when a trader pauses, changes speed, or reverses direction. Applying a nonlinear function of each child trade inside an otherwise linear propagator can also create profitable mechanical round trips. This paper derives path-dependent impact from an evolving latent liquidity field instead. It recovers linear propagation for small trading rates and square-root terminal impact at high rates, while providing a nonnegative mechanical trading-cost result.

The innovative object is a self-consistent heat-kernel equation for the moving transaction price. The nonlinearity comes from depositing the metaorder at its own impacted price, not from inserting an arbitrary concave function of trading rate. The same construction predicts liquidity depletion behind a rapidly moving price and a particularly strong response to subsequent reversal.

## Latent liquidity assumptions

The latent book represents reservation prices and potential trading intentions of slower participants, rather than all currently displayed exchange orders. Let $\rho_B(x,t)$ and $\rho_A(x,t)$ be buy and sell volume densities per price unit. Intentions revise price, cancel, arrive, and transact when opposite sides meet. The coarse-grained dynamics are

$
\partial_t\rho_B=-V_t\partial_x\rho_B+D\partial_{xx}\rho_B-\nu\rho_B+\lambda\Theta(p_t-x)-\kappa R_{AB},
$

$
\partial_t\rho_A=-V_t\partial_x\rho_A+D\partial_{xx}\rho_A-\nu\rho_A+\lambda\Theta(x-p_t)-\kappa R_{AB}.
$

Here $D$ has units price squared/time, $\nu$ is cancellation rate, $\lambda$ is volume/(price time), and $V_t$ is a common reservation-price shift. The reaction rate tends to infinity in the analyzed market-clearing limit. The microscopic derivation assumes finite low-order moments for small reservation-price changes, short temporal correlations, and finite mean intention sizes. Discrete order fluctuations are suppressed in the continuum approximation.

The price is the zero of the average imbalance $\varphi=\rho_B-\rho_A$. Subtracting the two equations eliminates the uncertain reaction term because a transaction removes equal buy and sell quantity:

$
\partial_t\varphi=-V_t\partial_x\varphi+D\partial_{xx}\varphi-\nu\varphi+\lambda\operatorname{sign}(p_t-x).
$

The zero is assumed unique. This is a useful conservation-law simplification, not a general theorem that arbitrary nonlinear order-book dynamics have a unique clearing price. Common shifts define an unimpacted reference $\hat p_t$; prices are then measured in coordinates $y=x-\hat p_t$.

For a symmetric stationary book, put $\gamma=\sqrt{\nu/D}$. On $y\le0$,

$
\varphi_{st}(y)=\frac\lambda\nu(1-e^{\gamma y}),\qquad
\varphi_{st}(y)=-\varphi_{st}(-y)\quad(y\ge0).
$

Near zero, $\varphi_{st}(y)\simeq-\mathcal L y$, where

$
\mathcal L=\frac\lambda{\sqrt{D\nu}}=J/D,\qquad J=D|\varphi_{st}'(0)|=\lambda/\gamma.
$

$\mathcal L$ is latent slope in volume/price squared; $J$ is background one-sided transaction current in volume/time. It should describe slow liquidity capable of absorbing a metaorder, rather than mechanically equaling total exchange volume that includes rapid offsetting intermediation.

The locally linear order book, or LLOB, takes $\nu,\lambda\to0$ keeping $J$ fixed. The central calculation requires duration much shorter than $1/\nu$ and impact small relative to $\gamma^{-1}$. The paper suggests latent memory of hours to days and a linear region around 1% of price, but these are order-of-magnitude arguments, not fitted universal constants.

## Diffusion and the common-information component

Appendix A derives the diffusion coefficient from individual revisions $\beta_i\xi_t+\eta_{it}$. With mean sensitivity $E\beta=1$, common news variance $\sigma^2dt$, and independent idiosyncratic variance $2D_0dt$, the moving-frame diffusion is

$
D=D_0+\frac{\sigma^2}{2}E[(\beta-1)^2].
$

The common translation must be removed with the appropriate stochastic-coordinate correction. Simply adding common-news variance to $D$ in both frames double-counts movement. If all agents react identically and $D_0=0$, the book translates without this relative diffusion. A heterogeneous reaction can generate transactions as well as a price shift.

The model permits diffusive unimpacted prices through common random reassessments. That does not imply $D$ must equal observed price variance per unit time. Such an identification is an additional calibration approximation. Broad “universality” claims concern local shape and scaling under regularity, rather than a proof that every observed market shares identical microscopic dynamics.

## The self-consistent impact equation

Let $m_t$ be signed executed volume per time, positive for buying, beginning at a random time independent of the initial book state. With $y_t=p_t-\hat p_t$, the added source is $m_t\delta(y-y_t)$. Then

$
\partial_t\varphi=D\partial_{yy}\varphi+m_t\delta(y-y_t),\qquad
\varphi(y,0)=-\mathcal L y,\qquad\partial_y\varphi(\pm\infty,t)=-\mathcal L.
$

The heat-kernel solution and clearing condition give Equations 8–9:

$
\varphi(y,t)=-\mathcal L y+\int_0^t\frac{m_s}{\sqrt{4\pi D(t-s)}}
\exp\!\left[-\frac{(y-y_s)^2}{4D(t-s)}\right]ds,
$

$
y_t=\frac1{\mathcal L}\int_0^t\frac{m_s}{\sqrt{4\pi D(t-s)}}
\exp\!\left[-\frac{(y_t-y_s)^2}{4D(t-s)}\right]ds.
$

The nonlinearity is explicit: the unknown current price is inside the exponential. The market parameters remain unchanged by the metaorder. This does not mean its impact is small compared with the book's short-term diffusion scale; it means the order is not so disruptive that it changes cancellation, deposition, or liquidity response parameters.

When $(y_t-y_s)^2\ll D(t-s)$ over the relevant history, the exponential is approximately one and

$
y_t\simeq\frac1{\mathcal L}\int_0^t\frac{m_s}{\sqrt{4\pi D(t-s)}}ds.
$

This is a linear propagator with inverse-square-root decay. Its domain is small trading rate relative to $J$, not merely small total order quantity without reference to duration. Using it outside that regime loses the depleted-book asymmetry.

## Constant-rate execution and scaling

For $m_t=m_0>0$ over $[0,T]$, the full nonlinear equation has the exact LLOB solution $y_t=A\sqrt{Dt}$ during execution. Set $\eta=m_0/J$. The amplitude solves

$
A=\eta\int_0^1\frac{\exp[-A^2(1-\sqrt u)/(4(1+\sqrt u))]}{\sqrt{4\pi(1-u)}}du.
$

For $\eta\ll1$, $A\simeq\eta/\sqrt\pi$; for $\eta\gg1$, $A\simeq\sqrt{2\eta}$. If $Q=m_0T$, terminal mechanical impact is therefore

$
I(Q,T)=A\sqrt{DT}\simeq
\begin{cases}
\sqrt{\eta/\pi}\sqrt{Q/\mathcal L},&\eta\ll1,\\
\sqrt{2Q/\mathcal L},&\eta\gg1.
\end{cases}
$

The distinction between holding trading rate fixed and holding duration fixed is crucial. At fixed $m_0$, increasing quantity extends duration and produces square-root dependence even in the low-rate propagator regime. At fixed $T$, low-$Q$ impact is linear in $Q$, crossing to square-root behavior at larger $Q$. The paper's Figure 2 shows this crossover. A claim of square-root dependence at arbitrarily small quantities for a fixed execution window would be wrong.

To connect to $Y\sigma\sqrt{Q/V}$, identify $V=JT_d$ and relate daily price variance to $DT_d$. Then $Y$ scales as $\sqrt\eta$ at low rate and approaches a rate-independent constant at high rate. These identifications are hypotheses about background liquidity and volatility, rather than consequences of the PDE alone. No estimated confidence interval for $Y$ is provided in this paper.

## Pauses, decay, and reversals

After execution stops at $T$, the integral retains source times only up to $T$, but the transaction price continues to move as the distorted book diffuses. In the linear regime the normalized relaxation is exactly

$
\frac{y_t}{y_T}=\frac{\sqrt t-\sqrt{t-T}}{\sqrt T},\qquad t>T.
$

Immediately after stopping it is $1-\sqrt{(t-T)/T}+O((t-T)/T)$, with an infinite initial slope in continuous time. At long times it is $\tfrac12\sqrt{T/t}$. This singular slope is a continuum prediction, not a claim of an observable instantaneous discontinuity or a practical latency-free reversal opportunity.

A striking nonlinear result is that the same leading normalized short-time decay holds at every $m_0/J$. Appendix C finds the book's self-similar shape, linearizes its two one-sided slopes around the final transaction price, evolves that kink by diffusion, and shows the displaced zero has the same leading coefficient $A$. The complete nonlinear decay curve is not equal to the linear formula at all times. Its far tail still decays as $t^{-1/2}$, with rate-dependent normalized amplitude. Directly from the kernel, $y_t\sim Q/(\mathcal L\sqrt{4\pi Dt})$.

An equal-rate buy-then-sell trajectory exposes the main path dependence. The high-rate buy consumes liquidity ahead of the price and leaves little behind. Reversing then moves the price down much faster than an independent fresh sell metaorder would suggest. For $m_0\gg J$, the text gives an initial-price crossing delay of approximately $JT/(2m_0)$ after reversal.

There is a numerical discrepancy in the linear comparison on p. 8. From Equation 10, during the reversal leg,

$
y_{T+u}=\frac{m_0}{\mathcal L\sqrt{\pi D}}
\left(\sqrt{T+u}-2\sqrt u\right),\qquad0\le u\le T.
$

The zero is at $u=T/3$, since $T+u=4u$. The prose states $T/4$. The former follows directly from the specified equal buy/sell rate and linear kernel; it is the appropriate reproducibility check. This correction does not change the qualitative conclusion that high-rate reversals can cross much sooner.

Volume-dependent latent bid/ask levels can also be defined by integrating positive bid or negative ask density until quantity $q$ is reached. In the undistorted book they are $y_t\pm\sqrt{2q/\mathcal L}$. After a metaorder these quantities need not be symmetric around the clearing price. They are modeled latent execution levels, not a prediction of a constant quoted exchange spread.

## High-rate arbitrary schedules and cost

For positive, sufficiently smooth, high-rate trading, a saddle-point expansion concentrates the kernel near $s=t$. The leading balance is $\mathcal L y_t|\dot y_t|=m_t$, implying

$
y_t\simeq\sqrt{\frac{2Q_t}{\mathcal L}},\qquad Q_t=\int_0^t m_sds.
$

The leading impact depends on cumulative volume, independent of the detailed monotone schedule. Cost relative to the unimpacted reference is

$
C=\int_0^T m_ty_tdt\simeq\frac23\sqrt{\frac2{\mathcal L}}Q^{3/2}.
$

Thus average paid impact is two-thirds of terminal impact in this limit. These relations do not apply unchanged through a pause or sign reversal: the expansion assumes a regular high-rate monotone leg, and derivatives divided by $m_t$ become problematic near zero rate.

Appendix D introduces a small parameter multiplying diffusion, equivalently scaling trading intensity upward. To first order its integrated result, setting the bookkeeping parameter to one, is

$
\frac{\mathcal L y_t^2}{2}\simeq Q_t+J\left(-t-\frac{2Q_t}{m_t}\right),
\qquad
C\simeq\frac23\sqrt{\frac2{\mathcal L}}Q^{3/2}
\left(1-\frac{3JT}{2Q}\right).
$

At fixed $Q,T$, this cost is also schedule-independent to the displayed order. It is not independent of execution duration: increasing $T$ reduces the correction because liquidity can diffuse toward the order. Negative cost from extrapolating the truncated expression to $JT/Q$ of order one is an invalid use of the asymptotic series. The paper does not solve the general nonlinear optimal schedule, include risk aversion, or report a cost-minimization numerical experiment.

## Why mechanical round trips cannot profit

For a schedule starting and ending with zero inventory, $\int_0^T m_tdt=0$, mechanical cost is $C=\int_0^T m_ty_tdt$. No terminal mark-to-market term remains. Substituting the price equation expresses cost as a symmetric quadratic form in $m$ whose kernel depends on the resulting price path.

The proof on pp. 10–11 uses a Fourier representation of the heat kernel. The symmetric kernel factors, up to a positive Fourier-normalization constant, into an integral of $z^2 K_z(s,u)K_z(s',u)^*$, with

$
K_z(s,u)=\mathbf1_{s\ge u}\exp[-Dz^2(s-u)+izy_s].
$

Consequently cost is an integral of nonnegative squared magnitudes. Even though $y$ is itself nonlinear in $m$, for every resulting path the kernel is positive semidefinite, giving $C\ge0$. A naive linear-impact argument would miss this dependence; the factorization establishes the relevant property path by path.

The conclusion excludes a mechanical profit from a closed execution loop in the specified LLOB with unchanged liquidity and no predictive information. It does not exclude profit from forecasting news, providing liquidity under other compensation mechanisms, or exploiting departures from the assumptions. The authors indicate that homogeneous Markovian jump dynamics admit related Fourier arguments, without developing a complete calibrated jump-market model.

## Informational impact and apparent permanence

Observed signed price changes combine $\hat p_t$ and $y_t$. If order flow predicts or induces collective reservation-price reassessment, its conditional contribution to $\hat p_t$ is nonzero. The paper deliberately does not identify a causal direction: predictive information and collective learning from trades can generate similar conditional correlations.

For an exponential lag kernel $C(u)=\Gamma\zeta e^{-\zeta u}$ and a constant-rate order, after completion the expected total impact is

$
I_{tot}(Q,t)=I_{mech}(Q,t)+\Gamma Q-
\frac{m_0\Gamma}{\zeta}(1-e^{-\zeta T})e^{-\zeta(t-T)}.
$

Mechanical impact tends to zero; the informational component tends to $\Gamma Q$. Figure 7 uses $D=J=\zeta=m_0=T=1$ and $\Gamma=0.1$ as an illustration, not an estimate. The relative contribution changes over time, so fitting a permanent fraction immediately after execution can confound components.

The permanent term can counter the mean-reverting mechanical contribution generated by random order flow, permitting diffusive long-horizon prices with short-horizon mean reversion. It is not proven that arbitrary parameter choices yield an efficient price process or eliminate every market-making profit. Empirical separation requires controlling information and correlated metaorders; terminal signed price movement alone is not a clean estimate of mechanical liquidity cost.

## Reconstruction and limitations

To reproduce the model numerically, specify compatible price/volume/time units, positive $D,\mathcal L$, and a signed rate schedule. Either solve the self-consistent Volterra equation with a quadrature treating its integrable square-root endpoint singularity, or evolve the diffusion PDE and locate its zero each time step. The latter is explicitly suggested for complex schedules. Grid extent, time step, source discretization, root interpolation, and tolerances are not given in the source; they must be recorded as numerical choices. Convergence should be checked against the constant-rate amplitude equation, weak-rate linear solution, monotone high-rate cost, and nonnegative round-trip cost. These are model verification targets, not validations already carried out here on market data.

The illustrative figures vary $m_0/J$ across values such as 0.1, 1, 10, 100, and 1,000; Figure 4 uses a volume-defined quote quantity $q=10^{-3}Q$. There are no security identifiers, empirical sample dates, out-of-sample trading results, cost-error estimates, fitted latent slopes, or transaction-level inference procedures in this source. Its references to CFM observations and other markets are motivation and qualitative agreement, not a reproducible empirical test within this manuscript.

Appendix B argues that regular deposition profiles preserve a finite linear slope near the clearing point. Its sign convention differs from the main imbalance convention, so the invariant economic statement is a locally linear crossing with positive liquidity magnitude, rather than a sign copied without defining buy-minus-sell. Appendix C's self-similar profile concerns the perturbation relative to the background linear book; reading it as the entire density would lose that boundary slope.

Finite cancellation and deposition, a nonlinear book far from price, finite latent-to-visible conversion time, endogenous liquidity withdrawal, and discrete-order fluctuations are all omitted from the central equation. Large orders may change those very parameters and trigger feedback, contrary to fixed $\mathcal L$. At durations much longer than book memory the authors expect a crossover toward additive/linear impact, while convex latent depth farther away can make large-quantity impact grow more slowly than a square root. These are proposed extensions, not established results of the solved LLOB limit. The framework is most useful as a coherent baseline for nonlinear transient impact, with its domains and information decomposition kept explicit.
