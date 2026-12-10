# Latent Variable Models for Stochastic Discount Factors

René Garcia and Éric Renault, CIRANO Scientific Series 99s-47, December 1999. The local text is the working-paper version of the chapter published in *Option Pricing, Interest Rates and Risk Management* in 2001. Page references below use the local working paper. [Local PDF](../../Finance/StochasticDiscount_Garcia_1999.pdf) · [CIRANO edition](https://cirano.qc.ca/files/publications/99s-47.pdf) · [Published chapter](https://doi.org/10.1017/CBO9780511569708.006)

## Why this matters

One set of latent variables can explain the joint movement of many returns today. Another can determine which conditional means, covariances and discount rates are in force tomorrow. Garcia and Renault connect these two reductions through a stochastic discount factor (SDF). The distinction matters for risk models and derivatives. A cross-sectional covariance fit identifies neither the compensation for a factor nor the state transitions that enter a contingent-claim price. A Gaussian return innovation conditional on the next state can also produce non-Gaussian returns conditional on today's information. This allows a single model to generate time-varying factor exposures, asymmetric return–volatility dependence and option values that depend on how investors value state transitions.

## Conditional information and payoff projections

Let $J_t$ be investors' date-$t$ information, $p$ a one-period payoff, and $\pi_t(p)=E[m_{t+1}p\mid J_t]$. Feasible payoff combinations can use $J_t$-measurable weights. Under the stated closedness, continuity and nondegeneracy conditions, a conditional Riesz representation gives a unique pricing payoff in the feasible span. Other admissible kernels can differ by components conditionally orthogonal to every traded payoff. A positive solution requires the appropriate arbitrage restrictions. Linearity alone gives the pricing representation, which leaves positivity to be checked separately.

The econometric representation distinguishes asset variables $Y_t$, across-asset factors $F_t$, and time-series state $U_t$. The paper uses conditional independence over dates given the state path, no dependence of a current emission on future states once the relevant current and past states are given, and a homogeneous Markov transition after suitable state augmentation. With an emission depending on two adjacent states this becomes

$
p(u_{0:T},y_{1:T},f_{1:T})
=p(u_0)\prod_{t=1}^T
p(u_t\mid u_{t-1})p(y_t,f_t\mid u_{t-1},u_t).
$

This timing allows a return realized at $t$ to reveal $U_t$. An investor observing $U_t$ prices using its realized value. An econometrician whose information consists of prices and returns generally needs the filtering distribution over $U_t$. With $S_t$ ex-dividend and $D_t$ the dividend level, write $G_{t+1}=D_{t+1}/D_t$, solve $\phi(u)=E[m_{t+1}G_{t+1}(1+\phi(U_{t+1}))\mid U_t=u]$, then $S_t=D_t\phi(U_t)$ and $R_{t+1}=G_{t+1}[1+\phi(U_{t+1})]/\phi(U_t)$. It is growth, rather than the dividend level, that can be stationary in this representation. A finite positive, fundamental solution requires an appropriate contraction or transversality condition. [PDF pp. 5–16](../../Finance/StochasticDiscount_Garcia_1999.pdf#page=5)

## Linear pricing and conditional factor analysis

For each fixed $U_t=u$, regress a payoff or gross return affinely on $F_{t+1}$ in the conditional inner product. For a payoff this gives $p=a+b'F+\epsilon$ with $E_u[\epsilon]=E_u[\epsilon F]=0$. If an admissible SDF is affine in $F$, the residual’s price is zero. A more general sufficient condition is that the kernel is measurable given $(U_t,F_{t+1})$ and the conditional mean $E[p\mid U_t,F_{t+1}]$ equals the affine regression. In that case iterated expectations directly imply zero pricing for the residual even for a nonlinear kernel. The paper’s Theorem 2 links an affine spanning SDF, no price on affine projection residuals, and multibeta expected returns, under its nondegeneracy and conditioning assumptions.

Let $a_m=E_u[m]$, $\Phi=\operatorname{Var}_u(F)$, and write the affine kernel as $m=a_m+d'(F-E_u[F])$. In gross-return units $1=E_u[mR]=a_m E_u[R]+b_R'\Phi d$, so

$
E_u[R]=a_m^{-1}+b_R'\lambda,\qquad
\lambda=-\Phi d/a_m .
$

If the constant payoff is traded, $a_m^{-1}$ is the gross safe return. A factor payoff with nonzero assigned price can be divided by that price. In unit-price units its mean in excess of $a_m^{-1}$ is its own beta premium. A zero-price payoff has no such normalization. A factor-mimicking portfolio requires additional spanning by feasible payoffs. Rotations and rescaling carry over through the factor-price vector, so a particular factor-coordinate decomposition does not identify independent economic shocks.

The exact factor analysis restriction is $\Sigma(u)=B(u)\Phi(u)B(u)'+D(u)$ with diagonal $D(u)$. For an equally weighted cross section of $n$ assets and conditionally uncorrelated bounded-variance residuals, the diversifiable variance is at most $\max_i D_{ii}(u)/n$. This supports an approximate APT argument as the span grows under appropriate no-arbitrage restrictions; imposing the covariance decomposition on a finite panel alone leaves an independent pricing restriction. Under conditional joint Gaussianity, the factor-score estimate and its remaining variance are

$
E[F\mid u,R]=\mu_F+\Phi B'\Sigma^{-1}(R-\mu_R),\qquad
\operatorname{Var}(F\mid u,R)=\Phi-\Phi B'\Sigma^{-1}B\Phi .
$

The remaining variance quantifies factor indeterminacy. With fixed conditional loadings, letting $a(U_t)=E[R\mid U_t]-B E[F\mid U_t]$ yields $R=a(U_t)+BF+\epsilon$. The unconditional regression slope equals $B$ if $\operatorname{Cov}(a(U_t),F)=0$. The requisite covariance is unconditional and equals $\operatorname{Cov}(a(U_t),E[F\mid U_t])$. Conditioning it on $U_t$, as in the printed equation (50), would always give zero. The stronger assumption of exact conditional factor pricing in normalized excess-return units sets $a(U_t)=0$, and delivers an unconditional multibeta restriction with the same $B$. [PDF pp. 14–27](../../Finance/StochasticDiscount_Garcia_1999.pdf#page=14)

## Recursive utility and a finite-state implementation

Define $X=\log(C_{t+1}/C_t)$ and $Y=\log(D_{t+1}/D_t)$. Let $\alpha$ be the power in the isoelastic certainty equivalent, $1-\alpha$ relative risk aversion, $\rho$ the CES power, $1/(1-\rho)$ the elasticity of intertemporal substitution, and $\beta$ the time discount. Set $\theta=\alpha/\rho$ for nonzero powers, with an appropriate limiting construction for zero values. Then the recursive-utility Euler equation gives $m=\beta^\theta e^{\theta(\rho-1)X}R_w^{\theta-1}$. The wealth return equals $e^X[1+\ell(U_{t+1})]/\ell(U_t)$ where $C_t\ell(U_t)$ is the ex-dividend value of the aggregate endowment. Substitution gives

$
m=\beta^\theta
\left[\frac{1+\ell(U_{t+1})}{\ell(U_t)}\right]^{\theta-1}
e^{(\alpha-1)X}.
$

The text immediately below its equation (55) prints the inverse ratio of preference powers. Using $\theta=\alpha/\rho$ gives $\theta\rho-1=\alpha-1$, as required by the subsequent bond, stock, and option equations and the recursive aggregator.

Take a finite state transition matrix $P$ and specify the bivariate normal law of $(X,Y)$ for each transition $i\to j$ with means $\mu_{X,ij},\mu_{Y,ij}$, variances $v_{X,ij},v_{Y,ij}$, and covariance $s_{XY,ij}$. Enforce $|s_{XY,ij}|\le\sqrt{v_{X,ij}v_{Y,ij}}$. Applying the Euler equation to wealth gives the nonlinear fixed point

$
\ell_i^\theta
=\sum_j P_{ij}\beta^\theta(1+\ell_j)^\theta
\exp\left(\alpha\mu_{X,ij}+\tfrac12\alpha^2 v_{X,ij}\right).
$

Use positive initialization, monitor the residual of the original equation and, for near-unit discounting, check stability across starting guesses and initialization values. Define the one-transition average kernel $b_{ij}=E[m\mid i,j]$ by multiplying the deterministic state-ratio term in $m$ by $\exp((\alpha-1)\mu_{X,ij}+(\alpha-1)^2v_{X,ij}/2)$. Then define

$
K^B_{ij}=P_{ij}b_{ij},\qquad
K^D_{ij}=K^B_{ij}\exp\big(\mu_{Y,ij}+\tfrac12v_{Y,ij}+(\alpha-1)s_{XY,ij}\big).
$

The conditional price vector of an $n$-period zero coupon is $(K^B)^n\mathbf{1}$. The ex-dividend equity ratio for a perpetual dividend claim is $\phi=K^D(\mathbf{1}+\phi)$. When the spectral radius of $K^D$ is below one, solve $(I-K^D)\phi=K^D\mathbf{1}$. The mixed covariance term comes from the Gaussian joint exponential moment and changes sign with relative risk aversion and the covariance. Current levels and future dividend growth must be kept distinct. A term claim paying the terminal stock price alone is also distinct from a stock position that receives interim dividends. [PDF pp. 28–36](../../Finance/StochasticDiscount_Garcia_1999.pdf#page=28)

For implementation it can be more stable to write $a_i=\ell_i^\theta$ and solve
$
a_i=\sum_j P_{ij}\beta^\theta
(1+a_j^{1/\theta})^\theta
\exp\left(\alpha\mu_{X,ij}+\tfrac12\alpha^2v_{X,ij}\right)
$
in positive log coordinates. The fixed-point derivative in those coordinates depends on the destination ratios. Even if the data transition matrix is stable, the discounted pricing operator can have different persistence and a near-singular equity solve. For a one-state model with $G=\beta^\theta\exp(\alpha\mu_X+\alpha^2v_X/2)$, define $q=G^{1/\theta}$. The wealth ratio should be $\ell=q/(1-q)$ for $0<q<1$. With the computed $K^D$ in a single state, equity independently reduces to $\phi=K^D/(1-K^D)$ when $K^D<1$. These limiting checks distinguish incorrect power ratios from numerical problems in the state grid.

For the term structure, define the one-period pricing transition from $i$ by $\widehat P_{ij}=K^B_{ij}/\sum_k K^B_{ik}$. Under shared support this is a valid Markov law and the sum in its denominator is the short discount bond. A two-step forward discount, $B_i(2)/B_i(1)=\sum_j\widehat P_{ij}B_j(1)$, differs from the physical expectation $\sum_jP_{ij}B_j(1)$ by $\operatorname{Cov}_{P_i}(b_{ij},B_j(1))/B_i(1)$. This derives the two-period form of the term-premium argument in the text. It is a difference in discounts; taking logs or reciprocals introduces Jensen adjustments when reporting premiums in yield or return units. The one-step physical and pricing transitions coincide when $b_{ij}$ is constant across reachable destination states. For example, if $P_{i1}=P_{i2}=1/2$ and $b_{i1}=0.9,b_{i2}=1.1$, the risk-adjusted destinations have probabilities 0.45 and 0.55. Given next short bond prices 0.98 and 0.94, the forward discount is 0.958 rather than the physical mean of 0.960. These are illustrative numbers, not a fit reported by the authors.

## Pricing along state paths

For a European call with strike $K$ and terminal underlying $S_T=D_T\phi(U_T)$, condition on a full future state path. Let $\widetilde B$ be the product of its $b_{ij}$. Define $V$ as the sum of its $v_{Y,ij}$ and take $A=\log[D_t\phi(U_T)]+\sum\mu_{Y,ij}$. Conditional Gaussian exponential tilting by the discount factor shifts the conditional log price mean to $A^*=A+(\alpha-1)\sum s_{XY,ij}$ and leaves $V$ unchanged. Its conditional mean terminal price under that tilt is $F^*=\exp(A^*+V/2)$. The path's discounted call contribution is

$
\widetilde B\,[F^*\Phi_{\rm N}(d_1)-K\Phi_{\rm N}(d_2)],\qquad
d_1=\frac{\log(F^*/K)+V/2}{\sqrt V},\qquad
d_2=d_1-\sqrt V .
$

Here $\Phi_{\rm N}$ is the standard-normal CDF. Use $\widetilde B(F^*-K)_+$ when $V=0$. Average with the physical path probabilities or sample transitions from $P$ and average the contributions. The adjustment $Q_{XY}$ in the source corresponds to $\widetilde B F^*/S_t$ for the terminal equity claim in the formula. If there are interim cash distributions, the corresponding discounted expectation of terminal ex-dividend stock plus dividends equals the current stock price. The normalization for terminal stock alone must reflect that difference. Test put–call parity using the model's discounted terminal underlying and bond value. Neither conditional path coefficient needs to be observable as a function of $S_t$ and the current zero coupon alone.

The no-state-news simplifications hold directly when the relevant one-step integrated discount and normalized underlying-price quantities are already determined at the beginning of each interval. Then the option price reduces to a mixture of standard call prices with path-specific accumulated variance and rolling discount rates, with ordinary Black–Scholes as the deterministic variance-and-rate case for a non-dividend-paying claim. For replication, check predictability on the computed path coefficients. Allowing the raw consumption-growth distribution to depend only on $U_t$ is insufficient on its own under recursive utility if $\ell(U_{t+1})$ is stochastic and $\theta\ne1$. The same issue can arise for the equity ratio $\phi(U_{t+1})$. In the validated formulation it is the full kernel and underlying-price combination that must lose unpredictable transition dependence. A two-state calculation can isolate its source by holding growth emissions fixed while varying next-state price ratios. [PDF pp. 32–39](../../Finance/StochasticDiscount_Garcia_1999.pdf#page=32)

## Leverage, higher moments, and estimation

Let $a_j$ be a conditional emission mean for a given transition out of $i$, $v_j$ the corresponding variance, and $\bar a=E[a_j\mid U_t=i]$. The one-step forecasting variance is $E[v_j\mid i]+\operatorname{Var}(a_j\mid i)$. The fourth central moment is

$
E[(Y-\bar a)^4\mid i]
=E[3v_j^2+6v_j(a_j-\bar a)^2+(a_j-\bar a)^4\mid i].
$

The local equation (74) drops the last two terms, which are zero under the constant-transition-mean restriction in equation (75). In that case kurtosis is $3[1+\operatorname{Var}(v_j\mid i)/(E[v_j\mid i])^2]$. With equal transition probabilities, fixed mean and variances 1 and 4, the variance is 2.5, the fourth moment 25.5, and the kurtosis 4.08. In the general mixture even conditional Gaussianity at the finer information set does not force skewness to zero at the coarser one.

Write $h(U_{t+1})$ for the next forecast variance. Then the leverage covariance of today's innovation and that variance is $\operatorname{Cov}(a_j,h(U_{t+1})\mid U_t=i)$. It can be negative because a disappointing transition forecasts high within-transition variance or high uncertainty about the next mean. For actual stock returns use the log price-ratio adjustment in the state-dependent mean, since a shock to volatility can change equity valuation even without a shift in expected dividend growth.

The work is theoretical. An estimable finite-state version can use an edge-emission filter $\pi_{t+1}(j)\propto\sum_i\pi_t(i)P_{ij}g_{ij}(Y_{t+1},F_{t+1})$, with the normalizer equal to the one-period data likelihood. With Gaussian latent factors integrate the within-date factor analytically when possible. Separate rotations of the return factors from label permutations of the dynamic states before interpreting results. Pricing observations add restrictions beyond the likelihood of realized returns and can help discipline transition premia. Verify one-state recovery, model-implied negative leverage when specified, bond and equity Euler residuals, and option monotonicity across strikes. The chapter discusses simulation-based and Bayesian inference approaches but supplies no fitted data or unique inference protocol for jointly latent factors and states. [PDF pp. 39–43](../../Finance/StochasticDiscount_Garcia_1999.pdf#page=39)
