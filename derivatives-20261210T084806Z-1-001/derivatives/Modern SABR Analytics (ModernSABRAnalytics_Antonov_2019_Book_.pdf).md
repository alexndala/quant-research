# Modern SABR Analytics

Alexandre Antonov, Michael Konikov and Michael Spector, *Modern SABR Analytics: Formulas and Insights for Quants, Former Physicists and Mathematicians*, SpringerBriefs in Quantitative Finance, 2019. The monograph develops exact method cases for SABR, maps a correlated model to a solvable one, and compares negative-rate models using swaption and constant-maturity swap calibration. References below are PDF page numbers. [Source PDF](<../../Finance/ModernSABRAnalytics_Antonov_2019_Book_.pdf>) · [Book DOI](https://doi.org/10.1007/978-3-030-10656-0)

## Why this matters

A satisfactory swaption calibration near today's forward rate can imply very different option values farther out, or an unsuitable distribution near zero. That matters for a constant-maturity swap because its convexity adjustment depends on option values across strikes. The authors show two routes for making the tails explicit. One prices a boundary-consistent, zero-correlation model exactly and uses a short-time mapping to approximate nonzero correlation. The other builds a mixture of two exact component models, permitting a second volatility-of-volatility parameter to influence the wings. They compare both routes against simulated option values and use dated CHF smiles to show what near-forward quotations alone identify. [Source PDF, pp. 19–23 and 94–129](<../../Finance/ModernSABRAnalytics_Antonov_2019_Book_.pdf>)

## Model and units

Under the swap annuity measure, the classical stochastic alpha beta rho system for one forward is

$
dF_t=v_tF_t^\beta\,dW_t^1,\qquad
dv_t=\gamma v_t\,dW_t^2,\qquad
d\langle W^1,W^2\rangle_t=\rho\,dt.
$

$F_0$ is the given forward rate, $v_0$ is the initial volatility coefficient, $\beta$ controls the level dependence of instantaneous volatility and $\gamma$ is volatility of volatility. The local absolute volatility at inception is $v_0F_0^\beta$. The local relative volatility for positive $F_0$ is $v_0 F_0^{\beta-1}$. Distinguish absolute normal volatility from Black volatility whenever comparing numerical errors. The undiscounted call is $C(T,K)=E[(F_T-K)^+]$ under the annuity measure. Multiplying by the initial swap annuity gives the price in currency units for unit notional. The option time value is $O(T,K)=C(T,K)-(F_0-K)^+$. It equals the out-of-the-money put price when $K<F_0$ if the forward is a true martingale. Chapter 1 discusses short-maturity expansion and its limits for arbitrage and tail-sensitive payoffs. Keep the boundary condition together with the diffusion coefficient when defining a model. A grid or simulation that happens to keep rates positive can still implement the wrong behavior at zero. [Source PDF, pp. 10–25](<../../Finance/ModernSABRAnalytics_Antonov_2019_Book_.pdf>)

## Constant elasticity, Bessel kernels and the zero boundary

For positive $F$ and $0\le\beta<1$, use the transform $q=F^{1-\beta}/(1-\beta)$ and $x=q^2$. For a constant $v$ measure time in units $v^2t$. For a time-changed CEV process write $\tau$ for that variance time. Itô's formula gives

$
dX_\tau=\delta\,d\tau+2\sqrt{X_\tau}\,dB_\tau,\qquad
\delta=\frac{1-2\beta}{1-\beta},\qquad
\nu=\frac{\delta}{2}-1=-\frac{1}{2(1-\beta)}.
$

The forward equation has current $j=2\nu p-2x\partial_xp$ for a density $p$ in $x$. Integrating this equation over the positive half-line makes the change in its total probability equal to the current at zero, assuming no flow at infinity. In the classical absorbing case, positive density integrates to less than 1 and the residual mass sits exactly at zero. In the reflecting case the boundary current vanishes and the continuous distribution is normalized. Reflection is an available boundary choice for the CEV transform with $0\le\beta<1/2$. For $\beta\ge1/2$ and $\beta<1$ the ordinary nonnegative CEV process is absorbed at the accessible origin. The distinction matters even at parameter values permitting both. Reflection on the positive half-line makes the reflected forward a submartingale because of the boundary contribution. An absorbing CEV forward with $\beta<1$ preserves its mean when the atom is included, and the moment check should use the full distribution.

For $\tau>0$ the density of the positive part of $X_\tau$ has the form

$
p_{\pm}(\tau,x\mid x_0)
=\frac{1}{2\tau}
  \left(\frac{x}{x_0}\right)^{\nu/2}
  \exp\!\left(-\frac{x+x_0}{2\tau}\right)
  I_{\pm|\nu|}\!\left(\frac{\sqrt{xx_0}}{\tau}\right).
$

Here $I$ is the modified Bessel function, $p_+$ is the absorbing density and $p_-$ is the reflecting density when $-1<\nu<0$. The absorbing probability at zero is $\Gamma(|\nu|,x_0/(2\tau))/\Gamma(|\nu|)$ with $\Gamma(a,z)$ the upper incomplete gamma function. This provides a test independent of numerical integration of the density. Evaluate the reflected law with the noncentral chi-square CDF at $x/\tau$, degrees of freedom $2+2\nu$ and noncentrality $x_0/\tau$. For the absorbed law, the survival probability at $x>0$ is instead the noncentral chi-square **CDF** at $x_0/\tau$ with degrees of freedom $2|\nu|$ and noncentrality $x/\tau$. Use the source equations (2.38) and (2.41) to check the swapped roles of the argument and noncentrality. Use scaled Bessel functions or CDFs to reduce cancellation at very short maturities. The book also shows how to apply the conditional-CEV method with a separate stochastic-variance clock, for example a CIR clock. A marginal clock approximation has its own errors independent of the CEV kernel. [Source PDF, pp. 25–46](<../../Finance/ModernSABRAnalytics_Antonov_2019_Book_.pdf>)

## Exactly solvable SABR components

For $\rho=0$ the Brownian motion driving $F$ is independent of the volatility process. Set

$
A_T=\int_0^T v_t^2\,dt,\qquad
v_t=v_0\exp\!\left(\gamma W_t^2-\tfrac12\gamma^2t\right).
$

Conditional on the volatility path, the forward is a CEV process observed after time $A_T$. The full call price is $E[C_{\rm CEV}(A_T,K)]$ with the intended boundary. This provides an independent Monte Carlo benchmark using exact volatility draws at each grid time, a numerical quadrature for $A_T$, and a conditional CEV price, including the point mass when applicable. Refine both time resolution and sample size. Conditional transition sampling avoids an Euler approximation in the forward, while the numerical clock still needs convergence. Chapter 3 works analytically with the joint law of the clock and terminal volatility, reduces its inverse-clock transform to the hyperbolic CDF $G(t,s)$, and evaluates the corresponding option integrals. The dimensionless time is $\gamma^2 T$ in this treatment, and the transformed volatility coefficient is $v/\gamma$. The integral formulas give an alternative to volatility path simulation and a benchmark for approximation errors. The appendix on the treatment of integrals containing $\sqrt{\cosh s-\cosh u}$ explains the changes of representation used in deriving the kernels. Use the correct Jacobian when converting these invariant densities back to a density in the rate.

The free normal model ($\beta=0$ with the rate supported on the real line) is tractable at nonzero $\rho$ too. Conditionally on the volatility path,

$
F_T=F_0+\frac{\rho}{\gamma}(v_T-v_0)+\sqrt{(1-\rho^2)A_T}\,Z,\qquad Z\sim N(0,1).
$

The $\rho$ term follows from $\int v_t\,dW_t^2=(v_T-v_0)/\gamma$, and the independent Brownian term supplies the remaining variance. A conditional Bachelier expectation provides a second simple independent benchmark for the chapter's exact normal price formulas. For the $\beta=1$ case the analogous log transform adds $-A_T/2$ in $\log(F_T/F_0)$ and preserves the conditional Gaussian mean shift and variance. In any case, check that proposed pricing formulas obey the intended martingale convention before imposing parity or interpreting all moments as finite. Free normal and positive normal with absorption have different joint laws even at zero correlation. [Source PDF, pp. 48–93](<../../Finance/ModernSABRAnalytics_Antonov_2019_Book_.pdf>)

## Map from nonzero correlation to exact zero-correlation pricing

In the interior of the positive-rate model, the joint diffusion in $(q,v)$ determines a hyperbolic metric. A short-maturity saddle point for the option integral at the exercise boundary minimizes the geodesic distance over terminal volatility at fixed strike. The density exponent scales like $-\mathrm{distance}^2/(2\gamma^2T)$ in the source's distance units. The construction calibrates a different zero-correlation model at each strike and maturity. It takes the same $\beta$, sets a fixed $\widetilde\gamma$ from the approximation to local smile curvature in (4.42), and matches the leading exponent and the next finite prefactor by setting $\widetilde v_0=\widetilde v_0^{(0)}+T\widetilde v_0^{(1)}$. The first component is explicit from the leading exponent. With $\Delta q=(K^{1-\beta}-F_0^{1-\beta})/(1-\beta)$ and $\varphi$ as the positive correlation-dependent distance ratio in (4.31), set $\Phi=\varphi^{\widetilde\gamma/\gamma}$ and

$
\widetilde v_0^{(0)}=\frac{2\Phi\,\widetilde\gamma\,\Delta q}{\Phi^2-1}.
$

Use (4.40) for the next term, including both terminal saddle volatilities and the transport contribution. Use the ATM limits on PDF pp. 103–104 for nearly equal $K$ and $F_0$ to avoid a $0/0$ evaluation. Check that the mapping yields real positive parameters and approaches the base model as $\rho$ goes to zero. Feed the mapped parameters into the exact zero-correlation pricing engine. Exact pricing of each mimicking model does not ensure that all strike prices together are convex, because the parameters vary with strike. Check $C'(K)\in[-1,0]$, nonnegative second derivatives away from atoms, forward parity and moment convergence. Chapter 4 reports small negative values in some approximated densities and notes their limited effect on the particular second-moment comparisons.

For the 20-year classic example with $F_0=1$, $v_0=0.25$, $\gamma=0.3$, $\beta=0.6$ and $\rho=-0.2$, Table 4.2 gives ATM Black vols of 22.73% from simulation, 27.61% from both Hagan and Paulot and 22.59% from the zero-correlation map. At $K=0.1$ the map still misses the simulation by 167 volatility basis points. Its error is far below those of Hagan and Paulot there. In a different exercise using $\rho=-0.5$ and $\beta=0.6$, the 20-year centered second moments are 1.028 for simulation, 1.255 for Paulot, 1.733 for Hagan and 1.065 for the map. Keep those correlation inputs separate when reproducing Tables 4.1–4.3. Long-horizon and far-wing moments are sensitive to Monte Carlo sampling, strike integration cutoffs and full distribution validity. [Source PDF, pp. 94–106](<../../Finance/ModernSABRAnalytics_Antonov_2019_Book_.pdf>)

## Signed rates and the mixture

Shifting the CEV coefficient to $(F+s)^\beta$ moves the imposed floor to $-s$. It creates sensitivity to changing the shift when new market inputs approach that limit. The free-boundary alternative uses $|F|^\beta$ for $0\le\beta<1/2$ and chooses the signed continuation which preserves normalization and the martingale property. Let $p_A(f)$ and $p_R(f)$ be the densities on $f>0$ for absorbing and reflecting CEV, transformed from the Bessel density, with positive initial $F_0$. Then away from zero the signed density is

$
p_F(f)=\tfrac12\bigl[p_R(|f|)+\operatorname{sign}(f)p_A(|f|)\bigr].
$

The reflecting component assigns total normalized mass. The absorbing component records the part that has remained on the starting side. The singularity near zero behaves as $|f|^{-2\beta}$ and is integrable for the stated $\beta$. This is a continuous density concentration. Include neither two reflected components nor the atom from the absorbed kernel in the signed mixture of densities. Starting at a negative rate can be mapped to a positive initial rate by reflecting signs and reversing the Brownian correlation for the single signed branch. When using a strike-specific correlation map for the free model, the experiments floor the strike used in the parameters at $0.1F_0$ in the positive-start representation, then price at the actual strike. That boundary approximation and its smoothing can affect Greeks and should be tested explicitly.

The separate mixture model picks a branch once at origin, with constant probability $p$ of the free zero-correlation branch $(v_{01},\beta,0,\gamma_1)$ and $1-p$ of the free normal branch $(v_{02},0,\rho_2,\gamma_2)$. Both start at the same $F_0$, so call prices are the convex combination of the two call prices. The fit links $v_{02}=v_{01}|F_0|^\beta$, matching the instantaneous local volatility scale. This relation by itself does not force equality of all finite-expiry ATM option values. The full model can vary $\gamma_1$, $\gamma_2$ and the mixture weight to change the wings, including the density concentration at zero. Equation (5.16) expresses the weight using an exponential tilt and its dependence on $\beta$ and $\gamma_2\rho_2$. The reduced model shares a large-strike asymptotic constraint $\gamma_2=\gamma_1/(1-\beta)$ and fixes the tilt at zero. Price the exact components separately before mixing. An approximate kernel used in a component merits numerical arbitrage checks even though the exact mixture has valid prices when both exact components do. [Source PDF, pp. 107–117 and 124–129](<../../Finance/ModernSABRAnalytics_Antonov_2019_Book_.pdf>)

## Swaption calibration and the CMS check

For a martingale with a finite second moment, integrate calls above $F_0$ and puts below $F_0$, so that

$
E[(F_T-F_0)^2]=2\int_{\mathbb R} O(T,K)\,dK,\qquad
\sigma_{\rm CMS}=\sqrt{\frac{2}{T}\int_{\mathbb R}O(T,K)\,dK}.
$

This normal-equivalent second-moment quote isolates a model input for the CMS convexity adjustment. A full payment has the discount-bond-to-annuity ratio in its payoff and needs the source's measure adjustment. Interpolate the dated normal vol quotes between quoted strikes, convert to option time values and integrate over those strikes. The truncated integral gives a lower bound on variance for an entire smile that agrees with that interpolation since omitted option time values are nonnegative. With sparse market nodes and a different no-arbitrage interpolation, it is an indicative bound and its exact value can change. Optimize a documented calibration functional with errors in consistent volatility units, then evaluate the tail integral on wider grids until it converges.

On February 10, 2015 the CHF 1Y15Y case has a 0.56% forward and target ATM normal vol of 59.3 bps. The free and shifted versions return 59.2 and 58.7 bps, with fitted $\rho$ of 0.990 and 0.999. Both fit the steep smile, but such correlation values near 1 merit calibration stability checks. On July 1, 2015 the 1Y4Y CHF forward is negative at $-11$ bps, with six strikes from $-0.30\%$ to 1.89%. The authors' truncated and interpolated integral yields about 60 bps for the moment-based lower bound. They try CMS targets from 50 to 100 bps. At the 100 bps target and 1.89% strike, the shifted, free, reduced mixture and full mixture normal vol errors are 12.15, 3.62, 6.14 and 0.57 bps respectively. At the ATM strike for that target the full mixture error is 1.13 bps. These rows clarify the approximate scale of the full mixture's errors even though the text characterizes its fit as below one bp. Near-bound and infeasible fits require changing the smile materially.

The Table 5.8 numerical check compares exact and approximate evaluations of $G(t,s)$ for a 10-year mixture. The normal vol differences are about 0.01 bps across the reported grid, and the authors estimate that replacing the inner integral with the approximation reduces work by a factor of about 20–30 in their implementation. Those numbers characterize one parameter set and their quadrature. Verify mass, mean, strike derivatives, tail moments and calibration sensitivity on different states before applying it elsewhere. The mixture is a single-forward model and supplies no full joint term-structure fit. A good one-date fit to a moment target can leave dynamic hedging behavior underidentified. [Source PDF, pp. 118–129](<../../Finance/ModernSABRAnalytics_Antonov_2019_Book_.pdf>)
