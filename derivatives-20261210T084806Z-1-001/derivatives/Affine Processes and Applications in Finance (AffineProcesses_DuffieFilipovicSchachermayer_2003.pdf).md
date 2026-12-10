# Affine Processes and Applications in Finance

Darrell Duffie, Damir Filipović and Walter Schachermayer, *The Annals of Applied Probability* 13(3), pp. 984–1053, 2003. DOI 10.1214/aoap/1060202833. Page references use the journal pagination, which starts on PDF page 2. [Source PDF](<../../Finance/AffineProcesses_DuffieFilipovicSchachermayer_2003.pdf>). [DOI](https://doi.org/10.1214/aoap/1060202833).

## Why this matters

An exponential-affine bond price or characteristic function is useful only if the proposed dynamics support it. The paper gives exact restrictions on the diffusion, drift, jumps and killing that generate a regular affine process on a product of nonnegative and real-valued coordinates. It also proves that the associated ordinary differential equations construct the unique transition law. Those results let a researcher specify the model directly in increments or characteristic functions and verify that the two descriptions agree.

The same transform solver can then price bonds, compute survival probabilities, and supply the weighted distributions required by options. Two checks remain important throughout. A process can lose mass through explosion even when its explicit killing coefficient is zero. And a valid characteristic function at imaginary arguments does not guarantee that the real arguments needed for discounting or option valuation have finite moments.

## Transform and generator conventions

Write $X=(Y,Z)$, $D=\mathbb R_+^m\times\mathbb R^n$, $x=(y,z)$, and $u=(v,w)$. A substochastic transition kernel allows a cemetery state, where test functions are assigned zero. For conservative models this convention has no effect on probabilities. The affine transform is

$
P_t e^{u^\top\cdot}(x)=\exp[\phi(t,u)+\psi(t,u)^\top x].
$

Pairings in this formula are bilinear, with no complex conjugation. The definition begins on $u\in i\mathbb R^{m+n}$. The bounded Laplace–Fourier domain is $\mathcal U=\{\operatorname{Re}v\le0,\ w\in i\mathbb R^n\}$. Regularity as defined in the paper combines stochastic continuity with existence of a right time derivative at the origin on the bounded exponential tests, continuous at the zero transform argument. Stochastic continuity alone is distinguished from regularity in the statement as published. The characteristic-function logarithm follows a continuous branch. At $u=0$, $\phi(t,0)$ is the real log of the transition mass at $x=0$, which is zero for a conservative process (pp. 988–993).

Use $I=\{1,\ldots,m\}$ and $J=\{m+1,\ldots,m+n\}$. The paper's generator diffusion coefficient is $A(x)=a+\sum_i y_i\alpha_i$, so instantaneous covariance is $2A(x)$. Define $\chi_k(\xi)=\operatorname{sign}(\xi_k)\min(|\xi_k|,1)$, taking zero at a zero coordinate. Denote the immigration jump measure by $m_0$ and the state-dependent jump measures by $\mu_i$ to avoid confusion with the coordinate dimension. On smooth compactly supported $f$, the generator is

$
\begin{aligned}
\mathcal Af(x)
={}&\operatorname{tr}(A(x)\nabla^2 f(x))
+(b+\beta x)^\top\nabla f(x)-(c+\gamma^\top y)f(x)\\
&+\int\!\left[f(x+\xi)-f(x)-\chi_J(\xi)^\top\nabla_J f(x)\right]m_0(d\xi)\\
&+\sum_{i\in I}y_i\int\!\left[f(x+\xi)-f(x)-
\chi_{\{i\}\cup J}(\xi)^\top\nabla_{\{i\}\cup J}f(x)\right]\mu_i(d\xi).
\end{aligned}
$

The jump integrals use $D\setminus\{0\}$. To parameterize an admissible generator, impose all of the following (Definition 2.6, Theorem 2.7, pp. 990–992).

- The matrices $a,\alpha_i$ are positive semidefinite. The $I$ block of $a$ vanishes. The $I$ block of $\alpha_i$ can have a nonzero diagonal entry only at $i$. Positive semidefiniteness forces all rows and columns associated with zero diagonal entries to vanish, so a nonnegative factor's own noise can covary with real coordinates.
- The drift has $b_I\ge0$, $\beta_{IJ}=0$ and nonnegative off-diagonals in $\beta_{II}$. At a face $y_i=0$, the drift in that coordinate points inward in the generator's truncation convention. Real-coordinate drift can load on all states.
- Killing $c+\gamma^\top y$ has $c\ge0$ and $\gamma\ge0$. Covariance, jump intensity and killing have no $z$ dependence. An affine function that is nonnegative for every real $z$ cannot have a nonzero slope there.
- Jumps take increments in $D$ so they can only increase nonnegative coordinates. For $m_0$, integrate $\sum_{j\in I}\chi_j(\xi)+\|\chi_J(\xi)\|^2$; for $\mu_i$, integrate $\sum_{j\in I\setminus\{i\}}\chi_j(\xi)+\|\chi_{\{i\}\cup J}(\xi)\|^2$. The first-order terms concern directions where the jump activity must have finite variation at the boundary.

The generator uses coordinate-specific jump compensation. Converting to one full truncation vector moves $\int\chi_I\,dm_0$ into the corresponding constant drift components and moves $\int\chi_j\,d\mu_i$ into $\beta_{ji}$ for $j\in I\setminus\{i\}$. Jump compensators and covariance remain $(m_0+\sum_iY^i\mu_i)dt$ and $2A(X_t)dt$. In a conservative model Theorem 2.12 makes these characteristics sufficient to identify the law, provided the process starts in $D$ and has the stated characteristics. This is a way to check whether an SDE simulator and a transform implementation use the same model (pp. 994–996, 1030–1032).

## Deriving and solving the Riccati equations

Apply the generator to $e^{u^\top x}$ and divide by the exponential. Collect constant and linear terms as $F(u)+R(u)^\top x$. Here

$
\begin{aligned}
F(u)&=u^\top a u+b^\top u-c+
\int(e^{u^\top\xi}-1-u_J^\top\chi_J(\xi))m_0(d\xi),\\
R_i(u)&=u^\top\alpha_i u+\beta_{\cdot i}^\top u-\gamma_i+
\int(e^{u^\top\xi}-1-u_{\{i\}\cup J}^\top\chi_{\{i\}\cup J}(\xi))\mu_i(d\xi),\quad i\in I,\\
R_J(u)&=\beta_{JJ}^\top w.
\end{aligned}
$

The transformed semigroup solves
$
\dot\phi=F(\psi),\qquad \dot\psi=R(\psi),\qquad
\phi(0,u)=0,\quad\psi(0,u)=u.
$
Compute $\psi_J=e^{t\beta_{JJ}^\top}w$ separately and integrate $m$ nonlinear equations for $\psi_I$ along with $\phi$. At $w=0$, $\psi_J=0$, so the marginal law of $Y$ is independent of the initial $Z$. This is the continuous-state branching process with immigration component. If $m=0$, the full process is of Ornstein–Uhlenbeck type with linear drift and state-independent diffusion and jumps (pp. 991–993).

The paper proves the construction in both directions. Differentiate the time-semigroup transform at the origin to obtain its constant and affine coefficients. On the coordinate axes, small-time transition laws admit Lévy–Khintchine-type representations. The geometry and positivity of these laws imply the parameter restrictions. For the reverse direction, comparison for the real part of $\psi_I$ keeps interior initial arguments in the negative half-space and a Grönwall estimate prevents finite-time blowup there. Composition and limits preserve the cone of exponents of infinitely divisible subprobability laws, so the ODE solutions define positive transition kernels. The flow identities $\psi(t+s,u)=\psi(s,\psi(t,u))$ and $\phi(t+s,u)=\phi(t,u)+\phi(s,\psi(t,u))$ then give Chapman–Kolmogorov. Approximation on smooth tests supplies the Feller property and the generator core. This route is stronger than guessing a formal PDE solution with an affine exponent (pp. 997–1028).

The path-law decomposition in Theorem 2.15 has a practical interpretation. For an integer $k$, divide $a,b,c,m_0$ and the starting state by $k$, while keeping $\alpha_i,\beta,\gamma,\mu_i$ fixed. The sum of $k$ independent copies has the original conservative process law; the statement allows cemetery paths under the paper's addition convention. The Riccati state coefficient stays the same and each constant coefficient is divided by $k$. This is a property of joint path laws, not just of one-time marginals. It provides a second Monte Carlo check when exact or high-quality transition simulation is available (pp. 995, 1031–1033).

## Probability mass and moment checks

Conservativity requires $P_t1(x)=1$ for every $t,x$. Turning off $c$ and $\gamma$ removes explicit killing. Proposition 9.1 also uses uniqueness of the zero solution to $\dot g=\operatorname{Re}R_I(g,0)$ in the nonpositive cone with $g(0)=0$. A sufficient condition for local Lipschitz continuity at the boundary is the paper's additional integrability of $\|\eta\|\wedge\|\eta\|^2$ under each $\mu_i$, where $\eta$ is the nonnegative-coordinate part of the jump. An ODE solver initialized exactly at zero can return zero even when this is an invalid transform selection. The semigroup picks the continuous limit from the strict interior (pp. 1029–1030).

Example 9.3 supplies a regression test. In one nonnegative dimension choose uncompensated branching jump intensity $x(2\sqrt\pi\,\xi^{3/2})^{-1}d\xi$ for $\xi>0$, with no immigration. Then $F=0$ and $R(v)=-\sqrt{-v}$. For $v<0$ the solution is $\psi(t,v)=-(\sqrt{-v}+t/2)^2$. Letting $v\uparrow0$ gives $\psi(t,0)=-t^2/4$ and mass $e^{-xt^2/4}$. The origin is absorbing but positive starting states lose mass through explosion. This example isolates failure of conservativity despite a valid affine transition law. Any implementation that hard-codes $P_t1=1$ for all zero-killing parameters misses it (p. 1030).

Theorem 2.16 and the appendix connect transform regularity to moments. Existence of appropriate even derivatives at zero gives finite even-coordinate moments. Absolute moments allow differentiation under the characteristic-function integral. Exponential moment finiteness defines a convex domain. Analytic extension of the affine coefficients on an open convex neighborhood of zero supplies sufficient conditions for positive exponential moments inside that neighborhood. Lemmas 5.3 and 6.5 support this check through integrability of the large-jump tails and continuation of the Riccati path. If a real tilt falls outside a verified domain, an ODE integrator returning finite numbers does not by itself justify the financial transform. Keep imaginary-axis and tilted-contour test suites distinct (pp. 996–997, 1010, 1016, 1046–1049).

## Discounting, defaults and options

For the affine rate $L(x)=\ell+\lambda^\top x$, write $Q_t f(x)=E_x[e^{-\int_0^tL(X_s)ds}f(X_t)]$. For $L\ge0$ this acts like killing, and Proposition 11.1 gives generator $\mathcal A-L$. Use the replacements $F\mapsto F-\ell$ and $R\mapsto R-\lambda$. The zero-coupon price uses terminal argument $u=0$. For a rate with an unrestricted negative component, adjoin $H_t=\int_0^t L(X_s)ds$ as a real coordinate whose dynamics are drift only. Its transform argument $q$ remains constant along the ODE, adding $q\ell$ and $q\lambda$ to the original right-hand sides. The discount factor comes from $q=-1$ after verifying integrability and extension beyond the imaginary axis (pp. 1033–1038, 1043).

For a CIR short rate $dY=\kappa(\theta-Y)dt+\sigma\sqrt Y\,dW$ with $L(Y)=Y$, this gives $F(v)=\kappa\theta v$ and $R(v)=-\kappa v+\sigma^2v^2/2$. Solve $\dot\psi=R(\psi)-1$ from $\psi(0)=0$ and $\dot\phi=\kappa\theta\psi$. For a Gaussian OU example, the same recipe gives $\psi(t)=-(1-e^{-\kappa t})/\kappa$ with $L(Y)=Y$ and $F(v)=\kappa\theta v+\sigma^2v^2/2$. The integrated Gaussian rate has a finite exponential moment for finite $t$. These two cases test the factor-of-two convention, discount sign and real-coordinate extension without needing to fit a time series (pp. 1034–1038, 1043).

For Cox default with affine intensity $\Lambda(X_{t-})\ge0$, conditional survival to $t$ is $\exp(-\int_0^t\Lambda(X_s)ds)$ given the state path. The unconditional survival transform uses rate $\Lambda$, and the zero-recovery bond uses $L+\Lambda$. They need no assumption of independence between $L$ and $\Lambda$. With several clocks independent conditional on $X$, first-to-default survival uses $\sum_i\Lambda_i$. For joint survival at different times, order the deadlines, integrate over each interval with the sum of intensities whose observation deadlines have yet to pass, and work backward. Feed each interval's terminal affine exponent into the preceding interval. The dependence of the clocks after integrating out $X$ is precisely what this recursion retains (pp. 1043–1045).

Consider a put on $f(X_t)=k e^{b^\top X_t}$. Set $q_*=\log(K/k)$ and $G_a(q)=E_x[e^{-\int_0^t Lds+a^\top X_t}\mathbf1_{\{b^\top X_t\le q\}}]$. Then its price is $K G_0(q_*)-kG_b(q_*)$. Evaluate the Fourier transform of each finite weighted measure at argument $a+i\omega b$, invert the projected distribution, and check the sign and total mass at $\omega=0$. Respect the continuity convention at atoms. For a bond put the underlying factor $b$ comes from the residual-maturity bond Riccati solution. For Heston-type stock pricing, the driving state can be variance and log spot, whose covariance is proportional to variance and thus admissible. A zero-recovery defaultable option can use $L+\Lambda$ in this same transform (pp. 1045–1046).

## Scope and validation

The canonical product domain is broad but does not characterize all possible affine state spaces. The nonlinear example in Section 12 uses $Z_t=z+W_t$ and $Y_t=Z_t^2+U_t$, where $U$ independently solves $dU=2\sqrt U\,dB$, $U_0=y-z^2$. Its covariance in $(Y,Z)$ is $\left(\begin{smallmatrix}4y&2z\\2z&1\end{smallmatrix}\right)$, positive semidefinite exactly when $y\ge z^2$. The transform comes from the independent squared-Bessel and Gaussian quadratic factors. Thus the epigraph of a parabola is the maximal affine domain in this example. This does not contradict the canonical result, whose restrictions depend on the boundary geometry. A covariance matrix that is valid on observed paths may fail to be valid on the larger state space specified by a modeler (pp. 1038–1042).

These results are theoretical. The paper cites empirical term-structure and options studies without supplying a new calibration or panel. A replication of the mathematics can start from the CIR and OU benchmarks, check semigroup composition at several maturities and complex arguments, then test the mass loss in Example 9.3 and the joint survival recursion under shared factor risk. For model estimation use the transition law under the physical measure, and use the separately validated pricing law for discounted claims. Both laws need admissible parameters and a defensible measure-change relation if jointly specified. Admissibility of a pricing generator alone does not establish that a particular traded price process is a true discounted martingale (pp. 1033–1046).
