# Maximum Likelihood from Incomplete Data via the EM Algorithm

A. P. Dempster, N. M. Laird, and D. B. Rubin (1977). *Journal of the Royal Statistical Society, Series B (Methodological)* 39(1), 1–38, including discussion and authors' reply. [Source PDF](<../../Finance/EM_DempsterLairdRubin_1977.pdf>). Printed page numbers below are one less than PDF page numbers. The article proper occupies printed pp. 1–21, followed by references, discussion, and reply. This note includes the discussion's substantive qualifications; it does not attribute discussants' examples to the three authors.

## Why this matters

Many difficult likelihoods become easy if unobserved quantities are temporarily treated as complete data: missing observations, mixture memberships, random effects, latent factors, or even parameters in a hierarchical model. EM alternates conditional expectation under the current model with optimization of an expected complete-data log likelihood. It converts a difficult observed-data optimization into repeated, often familiar complete-data calculations.

The innovative contribution is a common formulation and ascent argument covering procedures previously derived separately, together with a local information-based account of convergence speed and new application proposals. The authors acknowledge substantial earlier work, including Hartley, Baum and collaborators, Orchard and Woodbury, and Sundberg. The accompanying discussion disputes some priority and generality characterizations. EM should therefore be understood as a unification and extension, rather than a claim that every constituent update originated in 1977.

For quantitative research, the method provides an estimation architecture for incomplete return panels, latent regimes, factor models, and robust heavy-tail models. Those financial uses are applications of the mathematical framework, not investment experiments reported in this paper. The source has no trading backtest, asset universe, portfolio construction, transaction-cost experiment, or financial performance estimate. Its validation consists of theory, one small numerical illustration, application derivations, and practical counterexamples in the discussion.

## Observed model, augmentation, and objective

Let $y$ denote observed data and $x$ complete data, related through a many-to-one map $y=y(x)$. The compatible complete-data set is $\mathcal X(y)$. The model specifies $f(x\mid\theta)$ and implies

$
g(y\mid\theta)=\int_{\mathcal X(y)}f(x\mid\theta)\,dx,\qquad \ell(\theta)=\log g(y\mid\theta).
$

Integration includes summation for discrete latent variables. The observed likelihood is the optimization target. The augmentation is not unique: different complete-data models can integrate to exactly the same $g$. This choice affects computational convenience and convergence speed without changing the intended observed-data maximum.

Conditional on observed $y$ and a current parameter $\theta^{(k)}$, define

$
k_\theta(x\mid y)=\frac{f(x\mid\theta)}{g(y\mid\theta)},\qquad Q(\theta'\mid\theta)=E_\theta[\log f(X\mid\theta')\mid y].
$

The E-step constructs the function $Q(\theta'\mid\theta^{(k)})$ or the finite collection of conditional moments sufficient to evaluate its parameter-dependent part. The M-step sets

$
\theta^{(k+1)}\in\operatorname*{arg\,max}_{\theta'\in\Theta}Q(\theta'\mid\theta^{(k)}).
$

Expectation is over the current conditional law, not over the candidate parameter being optimized. The function averaged is the complete-data **log** likelihood, not the likelihood itself. Substituting a conditional mean for a latent variable inside a nonlinear log likelihood is generally not the E-step. Conditional second moments and other nonlinear sufficient statistics must be computed separately.

The general formulation assumes appropriate common support, existence of the conditional expectations, and a well-defined maximization. The paper first develops regular exponential families, then curved exponential families, then arbitrary complete-data models. This order matters operationally: the broad definition is a principle, whereas finite sufficient statistics often make it an implementable algorithm. The reply explicitly accepts that generic continuous models may require an inner numerical optimization interleaving conditional-expectation evaluations and maximization, rather than two neatly separated calculations.

## Exponential families and moment matching

For natural parameter $\eta$, write the complete-data density as

$
f(x\mid\eta)=b(x)\exp\{\eta^\top t(x)-A(\eta)\}.
$

The complete-data sufficient statistic is $t(x)$. The E-step computes $\overline t_k=E[t(X)\mid y,\eta^{(k)}]$, and the M-step maximizes $\eta^\top\overline t_k-A(\eta)$. At an interior optimum,

$
\nabla A(\eta^{(k+1)})=\overline t_k,
$

equivalently $E_{\eta^{(k+1)}}[t(X)]=E[t(X)\mid y,\eta^{(k)}]$. Fractional expected counts are valid even when actual complete-data counts must be integers; they enter the objective through sufficient statistics. A noninteger expectation need not correspond to any single realizable complete dataset.

For a regular identifiable exponential family on its natural convex domain, the complete-data log likelihood has the relevant concavity and an interior solution is unique. That does not make the observed likelihood concave. Nor does it ensure that moment matching has a finite interior solution. If the optimum is on the boundary, the constrained maximization definition replaces the score equation. For a curved family, optimize over its allowed parameter submanifold rather than solving unconstrained natural-parameter equations.

Equations (2.13) and (2.16), printed pp. 5–6, express observed-data derivatives as differences of unconditional and conditional cumulants:

$
\nabla\ell(\eta)=E[t(X)\mid y,\eta]-E_\eta[t(X)],
$

$
\nabla^2\ell(\eta)=\operatorname{Var}[t(X)\mid y,\eta]-\operatorname{Var}_\eta[t(X)].
$

At a converged interior fixed point, matching the two means gives a zero observed-data score. The second identity supplies an information calculation, but it requires conditional covariance, not merely conditional means. Efron's discussion notes that the corresponding general score identity has an earlier Fisher precedent. The computational lesson is independent of priority: estimating missing sufficient statistics and estimating uncertainty are related but distinct tasks.

## Why likelihood increases

Introduce $H(\theta'\mid\theta)=E_\theta[\log k_{\theta'}(X\mid y)\mid y]$. Then $Q(\theta'\mid\theta)=\ell(\theta')+H(\theta'\mid\theta)$. Subtracting at the current and proposed parameters gives

$
\ell(\theta')-\ell(\theta)=Q(\theta'\mid\theta)-Q(\theta\mid\theta)+D_{\mathrm{KL}}(k_\theta\Vert k_{\theta'}).
$

The conditional-distribution divergence is nonnegative by Jensen's inequality. Consequently any update increasing $Q$ also increases or preserves the observed log likelihood. A generalized EM, or GEM, update needs only $Q(\theta^{(k+1)}\mid\theta^{(k)})\ge Q(\theta^{(k)}\mid\theta^{(k)})$; it need not find the exact global maximizer of $Q$ at each iteration.

Theorem 1 establishes this monotonicity. Equality in the observed likelihood requires both equality in the $Q$ comparison and equality, almost everywhere, of the old and new conditional complete-data distributions. A strict global maximum is a fixed point; a nonunique maximum can map to another equally good parameter subject to these conditions. These facts do not show that arbitrary starts reach the global maximum.

The decomposition also supplies a diagnostic for approximate implementations. A numerical E-step or M-step that fails to increase the true expected complete-data objective need not retain ascent. A Monte Carlo expectation, aggressive extrapolation, or inaccurate inner solver introduces errors outside the exact theorem. Monitoring only a surrogate evaluated under a changing approximation is insufficient. This is an implementation implication of the theorem, not a numerical error-control scheme supplied by the paper.

## Convergence claims, local speed, and a proof qualification

The paper distinguishes monotonic likelihood values, convergence of parameter iterates, and stationarity of a limit. If likelihood values are nondecreasing and bounded above, their numerical values converge. Parameters can still behave differently, particularly on ridges, at boundaries, or with multiple stationary points. Theorems 2–4 add conditions involving sufficient improvement, negative curvature of $Q$, differentiability, and a converged sequence.

Theorem 2's stated sufficient-improvement condition is

$
Q(\theta^{(k+1)}\mid\theta^{(k)})-Q(\theta^{(k)}\mid\theta^{(k)})\ge\lambda\|\theta^{(k+1)}-\theta^{(k)}\|^2,\qquad \lambda>0,
$

along with bounded likelihood values. The source claims parameter convergence. There is, however, a gap in its displayed proof: equation (3.13) bounds the sum of squared increments, and equation (3.14) replaces that by the squared displacement across an arbitrary number of increments without the necessary factor depending on their number. In general $\|\sum_{j=1}^{r}d_j\|^2\le r\sum_j\|d_j\|^2$, not $\le\sum_j\|d_j\|^2$. Square-summable increments alone do not establish a Cauchy sequence. This is a direct mathematical qualification of the printed argument; it does not affect Theorem 1's separate ascent proof. A reimplementation should not cite bounded likelihood and this argument as an unconditional certificate of parameter convergence.

Under appropriate differentiability and a genuinely converged interior stationary solution, the local derivative of the EM update is governed by missing information relative to complete information. Using column-vector conventions, let $I_c$ be negative curvature of $Q$ in its first argument at the solution and $I_m$ the conditional missing-information matrix. The local update derivative is $J=I_c^{-1}I_m$, with $I_o=I_c-I_m$ the observed information. The paper uses row vectors, producing the transposed multiplication order. In an exponential family, $I_c=\operatorname{Var}_\eta(t)$ and $I_m=\operatorname{Var}(t\mid y,\eta)$.

Near a strict regular maximum, error contracts approximately by $J$ per iteration; its largest eigenvalue sets the slowest linear convergence factor. Small information loss means rapid convergence. An eigenvalue near one means weak observed information relative to the augmented problem and slow progress. Different parameter combinations can converge at very different rates. Rotationally unidentified factor models can have likelihood ridges, so movement and curvature must be interpreted in identified directions. A stationary point can also be a saddle; the authors explicitly discuss that possibility.

Discussants report practical failures of simplistic convergence interpretations: Sundberg encountered local factors above 0.98, making EM impractically slow, and Murray's examples converge to distinct local maxima from different starts. A small update can therefore indicate slow contraction rather than proximity to a unique best solution. Acceleration can help but requires an ascent safeguard; EM's proof does not automatically apply to a stretched step.

## Fully reproducible numerical example

The introductory genetics example observes 197 animals in four cells, with counts $(125,18,20,34)$ and probabilities

$
\left(\frac12+\frac{\pi}{4},\frac{1-\pi}{4},\frac{1-\pi}{4},\frac{\pi}{4}\right),\qquad 0\le\pi\le1.
$

The augmentation splits the first cell into a constant-probability component $1/2$ and a parameter-dependent component $\pi/4$. The latent five-cell counts satisfy $x_1+x_2=125$, $x_3=18$, $x_4=20$, and $x_5=34$. At current $\pi_k$,

$
E[x_1\mid y,\pi_k]=125\frac{2}{2+\pi_k},\qquad E[x_2\mid y,\pi_k]=125\frac{\pi_k}{2+\pi_k}.
$

Only $x_2$ carries the unknown-parameter part of the split cell. The maximization is a binomial-style update:

$
\pi_{k+1}=\frac{E[x_2\mid y,\pi_k]+34}{E[x_2\mid y,\pi_k]+34+18+20}.
$

Starting at 0.5 gives 0.608247423, 0.624321051, 0.626488879, and 0.626777323 at the next four iterations. The fixed point is $(15+\sqrt{53809})/394=0.6268214980$. At iteration eight the value is approximately 0.626821484. Successive errors eventually contract by approximately 0.132778, matching the local derivative calculation. These are deterministic iteration results, not repeated-sampling performance estimates.

Smith's discussion uses the limiting contraction factor to inflate the complete-data variance estimate by $1/(1-\lambda)$ and obtains an approximate standard error of 0.051. The standard error cannot be read as the binomial standard error of fractional completed counts without this missing-information adjustment. This small example provides a useful unit-level reference for an implementation: reproduce both the iteration path and the observed-likelihood maximum before extending to more complex models.

## Incomplete multivariate normals: retain conditional variance

Section 4.1 covers missing-data multinomials, Gaussian linear models, and multivariate normals. The authors require an ignorable missingness specification: roughly, missing at random and appropriate separation of parameters governing values and missingness. This is not missing completely at random, nor does the computational method make informative missingness harmless. In financial data, missing values related to distress or trading suspension can violate a casually assumed observation mechanism.

For multivariate normal rows $Y_i\sim N(\mu,\Sigma)$, partition coordinates into observed $O$ and missing $M$. The following explicit formulas reconstruct the paper's described conditional-normal calculations:

$
m_{i,M}=\mu_M+\Sigma_{MO}\Sigma_{OO}^{-1}(y_{i,O}-\mu_O),\qquad C_{i,MM}=\Sigma_{MM}-\Sigma_{MO}\Sigma_{OO}^{-1}\Sigma_{OM}.
$

Set observed entries of $m_i$ equal to observed data and other entries of $C_i$ to zero. Then accumulate $E[Y_i\mid y_{i,O}]=m_i$ and $E[Y_iY_i^\top\mid y_{i,O}]=m_i m_i^\top+C_i$. The M-step is

$
\mu_{k+1}=\frac1n\sum_i m_i,\qquad \Sigma_{k+1}=\frac1n\sum_i(m_i m_i^\top+C_i)-\mu_{k+1}\mu_{k+1}^\top.
$

These are maximum-likelihood denominators, not unbiased complete-sample corrections. Cache matrix factorizations by missingness pattern, as the source recommends. The conditional covariance term is essential: filling each blank with its conditional mean and calculating an ordinary covariance discards uncertainty and biases the completed second moments downward. The paper's sufficient-statistic perspective is what prevents that mistake.

The source does not give a universal standard-error recipe for all incomplete Gaussian models. Observed-information evaluation or an appropriate alternative must accompany estimates when uncertainty matters. Beale's fractional-observation proposal matches first and second moments using multiple weighted completed observations; it does not justify ordinary complete-data standard errors for them.

## Mixtures and latent memberships

Section 4.3 represents observation $y_i$ as belonging to one of $R$ unobserved states. If state probability is $\alpha_r$ and component density is $u_r(y_i;\psi_r)$, the conditional membership weight is

$
w_{ir}=\frac{\alpha_r u_r(y_i;\psi_r)}{\sum_{s=1}^{R}\alpha_s u_s(y_i;\psi_s)}.
$

The complete log likelihood is linear in membership indicators, so the E-step replaces each indicator by this probability. The M-step maximizes $\sum_{ir}w_{ir}[\log\alpha_r+\log u_r(y_i;\psi_r)]$. With independent unrestricted mixing proportions, $\alpha_r^{new}=n^{-1}\sum_iw_{ir}$, and component parameters come from weighted complete-data fits. Gaussian component means and covariances therefore use weighted first and second moments. These explicit updates unpack the paper's general weighted-estimation description.

Assigning each observation exclusively to its highest-probability state is a different algorithm: it changes the E-step and loses this exact ascent argument. Constraints linking components likewise require a constrained M-step. The source discusses multiple solutions and small-sample estimation problems; optimization success is not evidence that the mixture model is statistically well estimated.

The Markov-state extension requires conditional state and transition expectations given the entire observed sequence. Independent-observation responsibilities are not sufficient because neighboring latent states are dependent. Baum's discussion emphasizes the extra inductive computation needed for that E-step. The paper identifies the connection but does not provide a full forward–backward implementation, initialization scheme, or numerical scaling prescription; those details must be supplied separately for a regime-switching application.

## Grouping, censoring, and truncation

Section 4.2 partitions the original sample space into fully observed, grouped/censored, and truncated regions. For a grouped observation, conditional expectations integrate sufficient statistics over its known region under the current parameter, normalized by that region's probability. This retains the distinction between knowing a value lies in an interval and observing its midpoint.

Truncation is harder because even the count outside the observed region is unknown. Let $P(\theta)$ be the probability of falling in the retained region and $n$ the retained count. The proposed augmentation introduces a negative-binomial count $M$ of omitted observations, with

$
E[M\mid y,\theta_k]=n\frac{1-P(\theta_k)}{P(\theta_k)},\qquad E[n+M\mid y,\theta_k]=\frac{n}{P(\theta_k)}.
$

For each sufficient statistic, add observed contributions, conditional grouped contributions, and expected omitted-count times the conditional moment in the truncated region. The M-step can then use the original untruncated complete-data family. Without this second augmentation, one may still face a difficult truncated-family maximization inside every EM iteration.

This is a deliberate computational construction; the hypothetical omitted observations need not be actual historical records. It preserves the intended retained-data likelihood. The reply notes the trade-off: introducing an unknown number of observations simplifies the M-step while increasing missing information and potentially slowing convergence. Reproduction requires specifying the original density, regions, retained-count sampling scheme, and numerical integration of conditional moments. No generic quadrature grid is supplied.

## Random effects, hierarchical priors, robust estimation, and factors

For random effects, Section 4.4 writes $y=Ax$, with independent blocks $x_j\sim N(0,\sigma_j^2I_{r_j})$. Let $V=\sum_j\sigma_j^2 A_jA_j^\top$. Standard Gaussian conditioning gives $m_j=\sigma_j^2A_j^\top V^{-1}y$ and $C_j=\sigma_j^2I-\sigma_j^4A_j^\top V^{-1}A_j$. The sufficient statistic is $x_j^\top x_j$, and

$
(\sigma_j^2)^{new}=\frac{m_j^\top m_j+\operatorname{tr}C_j}{r_j}.
$

These formulas make the paper's conditional-moment prescription explicit. Fixed effects require the mixed-model extension, not applying zero-mean conditioning unchanged. The source relates a diffuse fixed-effect treatment to restricted likelihood, but does not fully derive every mixed-model update. Near-zero variance components can converge painfully slowly; very large random-effect dimensions can make a naive conditional covariance computation expensive.

For hierarchical models, take complete data $(y,\vartheta)$ with $f(y\mid\vartheta)h(\vartheta\mid\xi)$. Estimating hyperparameter $\xi$ by marginal likelihood averages $\log h(\vartheta\mid\xi)$ over the current posterior of $\vartheta$, then maximizes in $\xi$. An exponential-family prior reduces this to posterior expectations of its sufficient statistics. Plugging in the resulting hyperparameter estimate is empirical Bayes; it does not integrate hyperparameter uncertainty as a fully Bayesian analysis would. For posterior-mode optimization, add a fixed log prior $G(\theta')$ to the M-step objective, and ascent applies to $\ell+G$ rather than to likelihood alone.

Section 4.6 derives iteratively reweighted least squares from latent precisions. With $Y_i\mid q_i\sim N(\mu,\sigma^2/q_i)$ and $q_i\sim\operatorname{Gamma}(a,b)$ in shape–rate notation, the posterior mean precision is

$
w_i=\frac{a+1/2}{b+(y_i-\mu_k)^2/(2\sigma_k^2)}.
$

Update $\mu$ as the weighted mean and $\sigma^2$ as $n^{-1}\sum_iw_i(y_i-\mu_{new})^2$. Large residuals receive less weight. Unknown mixing-distribution parameters require additional expected sufficient statistics and maximization; this is not an arbitrary robust weighting rule chosen independently of a likelihood.

Section 4.7 proposes factor analysis using latent Gaussian factor scores. A precise reconstruction for centered observations is $y_i=Bz_i+\epsilon_i$, $z_i\sim N(0,I)$, $\epsilon_i\sim N(0,\Psi)$, with diagonal $\Psi$. At current parameters, set $C=(I+B^\top\Psi^{-1}B)^{-1}$ and $m_i=CB^\top\Psi^{-1}y_i$. Accumulate $S_{yz}=n^{-1}\sum_i y_i m_i^\top$ and $S_{zz}=C+n^{-1}\sum_i m_i m_i^\top$. The unrestricted-loading M-step is $B_{new}=S_{yz}S_{zz}^{-1}$, with uniquenesses the diagonal of $S_{yy}-B_{new}S_{yz}^\top$. These formulas expand the source's back-and-forth regression description for the identity factor-covariance case; the printed paper itself sketches the algorithm rather than listing this matrix implementation.

Prespecified zero loadings require separate permitted-factor regressions. Estimated factor correlations impose further constraints, and zero uniquenesses are boundary solutions, often called Heywood cases. Orthogonal rotations can produce equivalent loadings and identical observed covariance. Compare covariance fits and identified quantities rather than demanding identical loading matrices across starts. Neither a prior preventing zero uniqueness nor a preferred identification convention is supplied as a universal default.

## Practical reproduction and conclusions

A source-faithful implementation should specify the observed likelihood first, then prove that the selected augmentation integrates to it. Derive conditional sufficient statistics, constrain the M-step correctly, preserve conditional variance terms, and evaluate observed likelihood each iteration. Record initial values, stopping tolerances, boundary handling, solver accuracy, and multiple-start comparisons. These operational details are not uniformly specified by the paper and must be documented as implementation choices.

The discussion and reply favor a pragmatic comparison with Newton or scoring methods. EM often provides inexpensive stable initial progress and avoids repeated large information-matrix inversion, while Newton can be faster near a regular maximum. No blanket computational winner is established. Likelihood monotonicity is an optimization property, not protection against model misspecification, informative missingness, small-sample bias, weak identification, or multimodality. The durable contribution is the separation of those issues: incomplete-data computation can be organized through conditional expectations, while statistical uncertainty and model validity still require their own analysis.
