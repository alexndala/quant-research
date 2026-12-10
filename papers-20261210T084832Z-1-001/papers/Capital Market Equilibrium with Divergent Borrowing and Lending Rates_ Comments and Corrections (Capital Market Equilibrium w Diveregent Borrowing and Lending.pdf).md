# Capital Market Equilibrium with Divergent Borrowing and Lending Rates: Comments and Corrections

Jesus H. Chua, University of Michigan Graduate School of Business Administration, Division of Research Working Paper 118, August 1975. [Source PDF](<../../Finance/Capital Market Equilibrium w Diveregent Borrowing and Lending.pdf>). This twelve-page scan contains a cover, eight pages of argument, two pages of notes, and references. References below use the manuscript’s printed page numbers. The source is a theoretical comment on Brennan (1971), not Brennan’s original article. Its principal negative conclusion has an algebraic gap, explained below.

## Why this matters

The paper asks whether divergent borrowing and lending rates destroy the linear relation between expected risky-asset returns and market covariances. It is useful as an exercise in separating a first-order characterization from an explicit solution, and in checking whether apparent nonlinearities survive matrix simplification. Its portfolio-demand derivation can be reconstructed directly. Its claim that quadratic utility generally prevents a linear covariance-pricing equation does not follow from that derivation.

Chua argues that Brennan implicitly treats a marginal risk–return tradeoff as constant and that making quadratic utility explicit leads to return expressions containing quadratic terms. The first observation identifies the need to track endogenous preference coefficients carefully. The second is not a proof of failure of linear pricing. A rank-one inverse in Chua’s own solution simplifies to a scalar times the familiar inverse-covariance direction. The distinction is important if this working paper is used to motivate a different asset-pricing model: the source supplies neither a valid impossibility theorem nor an estimated nonlinear alternative.

## Object of the criticism

Pages 1–2 consider expected utility as a function of portfolio expected return and variance. The maintained local preferences satisfy positive marginal utility of expected return and negative marginal utility of variance. Brennan’s risk parameter is a ratio of those partial derivatives, with a factor of two and a sign chosen to make the portfolio-demand coefficient positive under risk aversion.

The risky holdings are expressed using the inverse return-covariance matrix, expected returns, the vector of ones, and a financing rate. A lender faces the lending rate $\ell$, a borrower the higher borrowing rate $b$, and a non-borrower/non-lender has an intermediate supporting rate. Chua objects that the utility-derivative ratio generally depends on the very portfolio being solved for. A formula containing that ratio is then an implicit demand characterization, rather than a completely explicit function of primitive preferences and prices.

That observation is correct as a distinction between implicit and explicit solutions. It does not by itself invalidate an equilibrium restriction. First-order conditions routinely contain endogenous marginal utilities. They can still be evaluated at an optimum, aggregated under appropriate conditions, and used to establish common portfolio spans. Constancy across all conceivable portfolios is a stronger condition than constancy of an investor-specific scalar at the realized equilibrium.

The source uses the same letter for the number of investors and the number of risky securities in parts of the exposition. This note instead uses $N$ securities and investor index $i$. It also follows the switch described in note 5: the later derivation uses risky-asset proportions of wealth, whereas Brennan’s earlier holdings were dollar amounts. Aggregation must restore wealth weights; simply adding heterogeneous investors’ percentage portfolios would be incorrect.

## Utility restrictions and the source’s argument

Pages 3–4 argue that a constant marginal tradeoff corresponds to straight indifference curves in mean–variance space. The source gives an affine function of mean and variance and an exponential transformation with the same indifference-curve direction as examples. It criticizes such expressions for not generally being expectations of one fixed outcome-utility function over unrestricted return distributions.

There is a legitimate domain issue here. A mean–variance objective $\alpha+\beta\mu+\gamma v$ includes variance $v=\mathbb E[R^2]-\mu^2$. The $-\gamma\mu^2$ term is nonlinear in the distribution, so the objective is not generally equal to $\mathbb E[u(R)]$ for one fixed utility function over arbitrary distributions. By contrast, expected quadratic utility contains the raw second moment and therefore includes both variance and squared mean. Restricted distribution families, or a mean–variance objective adopted directly rather than derived from unrestricted expected utility, require separate treatment.

Chua’s displayed constructions are not a general classification of all expected-utility representations under every distributional restriction. Nor does the constancy of a mean–variance tradeoff equal constancy of Arrow–Pratt absolute risk aversion; note 2 explicitly distinguishes those concepts. The empirical acceptability of preferences cannot be inferred solely from whether indifference curves look more natural in mean–variance or mean–standard-deviation coordinates.

A related footnote distinguishes a downside target fixed independently of the evaluated distribution from a target reset to each distribution’s mean. A utility term proportional to $\min(R-h,0)^2$ uses a fixed threshold $h$. Replacing $h$ by the distribution’s own mean generally changes the functional being evaluated. This is a useful warning about defining downside risk, although the note does not supply an empirical comparison of semivariance estimators.

## Reconstructing the quadratic-utility portfolio solution

On pp. 5–7, Chua explicitly assumes

$
u_i(R)=M_i+n_iR+p_iR^2,\qquad n_i>0,\quad p_i<0.
$

Here $u_i$ denotes utility; the leading symbol is not a stochastic disturbance. Quadratic utility is concave but only increasing below its satiation point $-n_i/(2p_i)$. Any economic application must keep relevant returns in the intended increasing region or explain why this local representation is adequate.

Let $r$ be the $N$-vector of expected risky returns and $\Omega$ their common covariance matrix. For a lender with risky proportions $x_i$, residual wealth $1-\mathbf1'x_i$ earns $\ell$. Write $z_\ell=r-\ell\mathbf1$. Expected portfolio return and variance are

$
\mu_i=\ell+x_i'z_\ell,\qquad v_i=x_i'\Omega x_i.
$

Expected utility is $M_i+n_i\mu_i+p_i(\mu_i^2+v_i)$. Its first-order condition, source Eq. (13), is

$
(n_i+2p_i\mu_i)z_\ell+2p_i\Omega x_i=0.
$

After substituting for $\mu_i$, source Eqs. (15)–(16) give

$
[\Omega+z_\ell z_\ell']x_i=-\left(\frac{n_i}{2p_i}+\ell\right)z_\ell,
$

$
x_i=-\left(\frac{n_i}{2p_i}+\ell\right)[\Omega+z_\ell z_\ell']^{-1}z_\ell.
$

For a borrower, replace $\ell$ with $b$ throughout. This reproduces Eq. (21). These are unconstrained solutions within a financing regime. The lender candidate must satisfy $\mathbf1'x_i\leq1$ and the borrower candidate $\mathbf1'x_i\geq1$. An optimizer inconsistent with its assigned regime cannot simply be accepted. At the kink where risky proportions sum to one, solve the fully invested risky problem and check the supporting marginal financing rate.

If $\Omega$ is positive definite, the expected-utility Hessian is $2p_i[\Omega+z_qz_q']$, which is negative definite for either rate $q$. The regime-specific stationary point is then unique. The paper’s note 8 states the corresponding positive-definiteness requirement. Singular covariance matrices need additional treatment; the source provides no pseudoinverse or redundant-asset procedure.

## Why the claimed failure of linear pricing does not follow

The last paragraph on p. 7 points to the quadratic term in $r$ inside the matrix inverse and concludes that expected returns cannot generally be linear functions of market covariances. The following simplification is this note’s derivation, not a claim established by Chua.

For nonsingular positive-definite $\Omega$, the Sherman–Morrison identity implies

$
[\Omega+zz']^{-1}z=\frac{\Omega^{-1}z}{1+z'\Omega^{-1}z}.
$

Therefore each regime-specific demand is

$
x_i=t_i\Omega^{-1}(r-q_i\mathbf1),\qquad t_i=-\frac{n_i/(2p_i)+q_i}{1+(r-q_i\mathbf1)'\Omega^{-1}(r-q_i\mathbf1)}.
$

The denominator is an endogenous scalar shared by all security coordinates for that investor. It does not introduce a new asset-by-asset direction. Each demand remains in the span of $\Omega^{-1}r$ and $\Omega^{-1}\mathbf1$. The nonlinear dependence of $t_i$ on the equilibrium vector $r$ is compatible with a linear relation across securities at a given equilibrium.

To see the aggregation issue explicitly, let $\theta_i$ be each investor’s share of aggregate wealth, normalized consistently with market risky holdings. Under the same common-belief interior-demand representation, and treating a fully invested investor’s supporting rate in the same way, aggregate risky holdings satisfy

$
x_M=\sum_i\theta_i x_i=T\Omega^{-1}r-Q\Omega^{-1}\mathbf1,
$

where $T=\sum_i\theta_it_i$ and $Q=\sum_i\theta_it_iq_i$. If $T\ne0$, then

$
r=\frac{Q}{T}\mathbf1+\frac{1}{T}\Omega x_M.
$

This is linear in the vector of covariances with the aggregate risky portfolio. If $x_M$ sums to one, define $r_0=Q/T$, market mean $\mu_M=x_M'r$, market variance $\sigma_M^2=x_M'\Omega x_M$, and $\beta=\Omega x_M/\sigma_M^2$. Then $r=r_0\mathbf1+\beta(\mu_M-r_0)$ when $\sigma_M^2>0$. With positive $t_i$, $r_0$ is a weighted average of supporting financing rates and lies between $\ell$ and $b$.

This reconstruction is conditional on the stated aggregation, feasibility, nondegeneracy, and common-belief assumptions. It is not a complete general-equilibrium existence theorem, and additional constraints can alter the demand representation. It is enough to show why merely seeing a quadratic term inside Chua’s inverse cannot establish his negative conclusion. The source’s pp. 7–8 inference should therefore not be reused as a theorem.

## Replication scope, absent evidence, and takeaway

A symbolic replication can verify the utility gradient, substitute the mean into the first-order condition, recover both matrix-inverse formulas, and apply the rank-one inverse identity. A numerical check would specify a positive-definite $\Omega$, expected returns, financing rates, preference coefficients, and investor wealth shares, then enforce financing-regime consistency before aggregation. The source supplies none of these numerical inputs, no calibration, no dataset, no estimation window, and no statistical test. There are no tables of model performance or simulations to reproduce.

Chua cites earlier empirical work as support for linear covariance relations and frames his conclusion as an objection to quadratic utility rather than a proposal to estimate nonlinear pricing. That is the author’s interpretation, not evidence generated in this working paper. Its useful contribution is the explicit treatment of the squared-mean term in expected quadratic utility and the warning that an endogenous marginal tradeoff cannot be silently treated as a primitive constant. Its principal limitation is that the final pricing inference does not survive a basic algebraic check. For implementation, retain the portfolio first-order conditions, financing-regime checks, and utility-domain qualifications; do not infer a new cross-sectional pricing law from the unsimplified inverse.
