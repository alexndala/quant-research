# Generalized Method of Moments: Applications in Finance

Ravi Jagannathan, Georgios Skoulakis and Zhenyu Wang, *Journal of Business & Economic Statistics* 20(4), October 2002, pp. 470–481, DOI 10.1198/073500102288618612. The PDF basename says 2003, but the article itself is dated 2002. Source: [GMMSDF_JagannathanSkoulakisWang_2003.pdf](../../Finance/GMMSDF_JagannathanSkoulakisWang_2003.pdf).

## Why this matters

Economic models often identify orthogonality restrictions much more credibly than a complete probability distribution. An asset-pricing model may imply that a discounted return forecast error is uncorrelated with information available before trading, without specifying a Gaussian likelihood. Generalized method of moments turns those restrictions into estimates and specification tests while allowing suitable forms of heteroskedasticity and serial dependence.

This article is a methodological survey, not a new investment backtest. Its substantive contribution is an integrated account of consumption Euler equations, factor pricing, mean–variance efficiency, alternative measures of pricing error, diffusion estimation and market microstructure. Its discussion of SDF-versus-beta estimation also corrects a misleading efficiency comparison: comparable parameters and comparable information sets are necessary before comparing standard errors. The formulas below make the principal constructions implementable; numerical results from cited studies remain attributed to those studies.

## Common estimation and inference machinery

Let $h_t(\theta)$ be an $m$-vector of moment functions and $\theta$ a $k$-vector of parameters. Under the model,

$
E[h_t(\theta_0)]=0,\qquad g_T(\theta)=T^{-1}\sum_{t=1}^Th_t(\theta),\qquad \hat\theta=\arg\min_\theta g_T(\theta)'W_Tg_T(\theta).
$

Choose a consistent initial estimate, often by setting $W_T=I$. Estimate the long-run covariance

$
S=\sum_{\ell=-\infty}^{\infty}E[h_t(\theta_0)h_{t-\ell}(\theta_0)'],
$

and use $W_T=\hat S^{-1}$ for asymptotically efficient GMM within the chosen moment set. If the moments are martingale differences, the nonzero-lag terms vanish. Otherwise a heteroskedasticity-and-autocorrelation-consistent estimator is required. The survey references Newey–West and Andrews procedures but does not prescribe a universal kernel, bandwidth or prewhitening rule for every application.

With $D=E[\partial h_t/\partial\theta']$ of full column rank and appropriate stationarity, ergodicity, moments and central-limit conditions,

$
\sqrt{T}(\hat\theta-\theta_0)\ \Rightarrow\ N\!\left(0,(D'S^{-1}D)^{-1}\right).
$

The covariance of $\hat\theta$ itself has an additional factor $1/T$. For nonoptimal $W$, the corresponding sandwich is

$
(D'WD)^{-1}D'WSWD(D'WD)^{-1}.
$

The optimized criterion $Tg_T(\hat\theta)'\hat S^{-1}g_T(\hat\theta)$ is asymptotically $\chi^2_{m-k}$ under correct specification and identification. This is a joint test of the economic restriction, measurement choices and instrument validity, not a test that distinguishes those failure sources. Nonrejection does not establish that a model's dynamics are correctly specified; the survey specifically notes weak rejection of some misspecified conditional-beta models.

Identification and asymptotic regularity remain necessary. Distribution-free here means avoiding a fully specified parametric likelihood, not immunity to heavy tails without adequate moments, nonstationarity, weak instruments or small-sample problems.

## Consumption Euler equations

An agent maximizes discounted expected time-additive utility with discount factor $\beta$ and CRRA coefficient $\gamma>0$. For gross asset return $R_{i,t+1}$ and consumption growth $c_{t+1}/c_t$, optimality implies

$
E_t[m_{t+1}R_{i,t+1}]=1,\qquad m_{t+1}=\beta(c_{t+1}/c_t)^{-\gamma}.
$

For $N$ assets and a $K$-vector of observable instruments $z_t$ in the date-$t$ information set, form

$
h_{t+1}(\beta,\gamma)=\left[\mathbf1_N-m_{t+1}R_{t+1}\right]\otimes z_t.
$

There are $NK$ restrictions and two parameters, giving $NK-2$ overidentifying restrictions when rank and regularity hold. Instruments can include lagged returns and consumption growth. They must actually precede the outcome; multiplying the pricing error by future variables would not follow from the conditional Euler equation.

The survey's notation switches between gross returns and net-return notation in one vector expression. A rebuild should choose one convention consistently: use $R$ for gross returns, or $1+r$ for net returns, and never add one twice. The sign of the pricing error can be reversed without changing the quadratic criterion if all moments and covariances are changed consistently.

The survey extends the construction to nonseparable preferences. Multiplicative external habit based on prior aggregate consumption gives equation 13's SDF,

$
m_{t+1}=\beta(c_t/c_{t-1})^{\gamma-1}(c_{t+1}/c_t)^{-\gamma}.
$

With additive external habit, define surplus-consumption ratio $s_t=(c_t-x_t)/c_t$; the SDF depends on growth in surplus consumption, $m_{t+1}=\beta[(s_{t+1}/s_t)(c_{t+1}/c_t)]^{-\gamma}$. Internal habit changes marginal utility through future consequences of current consumption, so the convenient moment equation may involve additional consumption leads rather than a simple one-period observable SDF. This illustrates why GMM is broader than one particular SDF parametrization.

Recursive Epstein–Zin preferences separate relative risk aversion from intertemporal substitution. With elasticity $\psi$ and $\vartheta=(1-\gamma)/(1-1/\psi)$, the displayed SDF is

$
m_{t+1}=\left[\beta(c_{t+1}/c_t)^{-1/\psi}\right]^{\vartheta}R_{m,t+1}^{\vartheta-1}.
$

Here the return is the appropriate aggregate wealth return in the model. Substituting a convenient equity index is an empirical approximation, not supplied by the preference formula itself.

## Linear, nonlinear and spanning restrictions

A linear factor beta-pricing model says expected returns are an intercept plus factor risk prices times betas. Under the conditions reviewed in Section 3, it has an affine SDF representation $m_t=\theta_0+\theta_f'f_t$. CAPM is the single-market-factor case. The associated pricing moments are $E[m_tR_t-\mathbf1]=0$.

Nonlinear pricing can be approximated by polynomial basis terms or logistic-network transformations of pervasive factors, then estimated through the same moments. Adding basis functions changes parameter count and identification; it does not automatically produce a positive discount factor or a well-estimated model. The survey presents the functional forms, not a universal choice of polynomial order or neural-network architecture.

Mean–variance spanning asks whether a benchmark asset subset already spans the frontier available from the enlarged menu. If an affine SDF in benchmark returns correctly prices the other assets, the corresponding GMM restrictions provide a route to testing spanning without the iid normal return assumption used by older exact tests. This is a restriction on the specified asset menu and information structure, not a guarantee of dominance once portfolio constraints or costs change.

## Beta representation and efficiency testing

For excess returns $R_t$ on $N$ assets and candidate portfolio excess return $R_{p,t}$, write

$
R_t=\alpha+\beta R_{p,t}+u_t,\qquad E[u_t]=0,\quad E[R_{p,t}u_t]=0.
$

Mean–variance efficiency implies $\alpha=0$. Stacking each residual and its product with $R_{p,t}$ gives $2N$ moments. The unrestricted model has $2N$ parameters, so the sample moment equations reproduce asset-by-asset OLS. GMM's role is then robust covariance estimation and a joint Wald test of the $N$ alpha restrictions.

Alternatively, impose $\alpha=0$ and estimate only the $N$ betas from the $2N$ moments. The efficient GMM criterion becomes a test with $N$ overidentifying restrictions. These two routes distinguish unrestricted-estimate/Wald testing from restricted-estimate/criterion testing. The article motivates them with stationary ergodic excess returns having finite fourth moments rather than iid Gaussian returns.

For conditional CAPM, allow betas and expected returns to depend on date-$t$ information. The Harvey example assumes conditional market mean divided by conditional market variance equals a constant $\delta$ and writes the conditional market mean as $\theta_m'z_{m,t}$. A valid residual is then

$
u_{i,t+1}=r_{i,t+1}-\delta r_{i,t+1}(r_{m,t+1}-\theta_m'z_{m,t}),\qquad E[u_{i,t+1}z_{i,t}]=0.
$

This residual is a moment-generating device, not an ordinary regression innovation assumed independent of everything. The chosen instruments and the assumed dynamics are substantive restrictions. The survey notes evidence that a conventional overidentification test can miss incorrect beta dynamics; separate parameter-stability analysis can therefore address a different failure mode.

## Weighting matrices and economic model comparison

An efficient GMM criterion depends on the model's own moment covariance. Two models can have different minimized criteria partly because one has noisier pricing errors, not because its average dollar errors are smaller. Comparing those raw criteria as if they were the same economic loss can be misleading.

The Hansen–Jagannathan alternative uses $G=E[R_tR_t']$ and weighting matrix $G^{-1}$. For affine SDF $m_t=F_t'\theta$, define $D=E[R_tF_t']$. The sample solution is explicit:

$
\hat\theta=(D_T'G_T^{-1}D_T)^{-1}D_T'G_T^{-1}\mathbf1.
$

The distance is the square root of $g'G^{-1}g$. It equals the least-squares distance from the candidate SDF to the set of valid discount factors, and the maximum pricing error per unit payoff norm in the tested asset span. The payoff normalization is essential; an unnormalized maximum could be increased arbitrarily by leverage.

Because $G^{-1}$ is generally not the efficient moment-covariance inverse, $Tg'G^{-1}g$ does not automatically have the standard chi-square distribution. Equation 39 gives a weighted sum of independent one-degree-of-freedom chi-squares, with $N-K$ positive weights determined by a covariance/projection matrix. Computing its eigenvalues is part of inference, not an optional cosmetic adjustment. The survey reports that Hodrick and Zhang reject several candidate multifactor models on common assets using this approach, but supplies no new full empirical dataset or calibration in this article.

## Comparing SDF and beta estimation fairly

Section 5 discusses Kan–Zhou's claim that SDF estimation has roughly forty times the sampling error of beta estimation under a special normalization. The authors explain two problems: the methods' risk-premium parameters are not the same function, and treating factor mean and variance as known gives one method extra information. Equality of two parameter values at one population point does not make their estimators interchangeable for a variance comparison.

The reviewed Jagannathan–Wang result incorporates parameter transformations and equal information. It finds asymptotic efficiency equivalence for the relevant risk-premium estimates, with comparable finite-sample precision in their simulations. Beta-method pricing-error estimates can have smaller asymptotic variance, yet the associated Hansen $J$ specification tests have the same power in the comparison described. These are qualified results for the stated linear-model comparison; they are not a theorem that every GMM moment choice is as efficient as a correctly specified full likelihood.

## Short-rate estimation: approximate and exact moment routes

The nested diffusion family is

$
dr_t=(\alpha+\beta r_t)dt+\sigma r_t^{\gamma}dW_t.
$

It includes constant-volatility Vasicek when $\gamma=0$ and square-root CIR when $\gamma=1/2$, with appropriate drift restrictions. The discrete approximation at a unit sampling interval sets $\epsilon_{t+1}=r_{t+1}-r_t-\alpha-\beta r_t$ and uses four moments:

$
E\!\left[\epsilon_{t+1},\ r_t\epsilon_{t+1},\ \epsilon_{t+1}^2-\sigma^2r_t^{2\gamma},\ r_t(\epsilon_{t+1}^2-\sigma^2r_t^{2\gamma})\right]'=0.
$

Four unrestricted parameters make this exactly identified; fixing parameters creates testable overidentifying restrictions. With a general interval $\Delta$, drift and variance approximations must be scaled by $\Delta$ consistently. This is an Euler-style approximation, not an exact transition density. GMM validates the approximate moments supplied to it, not the approximation's accuracy at any sampling frequency.

The Hansen–Scheinkman route derives moments directly from stationarity and the diffusion generator. For $dr_t=\mu(r_t)dt+\sigma(r_t)dW_t$ and an admissible smooth test function $\phi$,

$
E[\mathcal L\phi(r_t)]=0,\qquad \mathcal L\phi=\mu\phi'+\tfrac12\sigma^2\phi''.
$

The proof applies Itô's formula, takes expectations, makes the stochastic integral vanish using its martingale and integrability properties, then uses stationarity. The article's displayed equations 44–45 and 47 print the diffusion coefficient without its square. Given equation 43's definition of the coefficient, the generator requires $\sigma^2$; the CIR examples themselves use the square. The corrected expression above is therefore deliberate.

For CIR, $dr=a(b-r)dt+\sigma\sqrt r\,dW$, polynomial tests yield mean $b$, second moment $b^2+\sigma^2b/(2a)$ and third moment $b^3+3\sigma^2b^2/(2a)+\sigma^4b/(2a^2)$ under the requisite stationary moment conditions. Marginal moments alone do not identify all transition-speed information: common rescaling of $a$ and $\sigma^2$ leaves important ratios unchanged.

A second class uses reversibility of stationary scalar diffusions and bivariate test functions. In corrected generator notation, it imposes

$
E\!\left[\mu(r_t)\{\psi_1(r_t,r_s)-\psi_2(r_s,r_t)\}+\tfrac12\sigma^2(r_t)\{\psi_{11}(r_t,r_s)-\psi_{22}(r_s,r_t)\}\right]=0.
$

These joint restrictions exploit temporal information without discretizing the SDE. The article discusses parameter-dependent and stationary-density-score test functions, plus a smooth function of successive-rate differences with scale parameter $\delta$. Its full five-moment construction is in Section 6.2, printed p. 479. Choosing functions, checking their domains and obtaining identification remain necessary; the method is not an automatic black box. The survey does not supply a universal $\delta$, sampling interval, sample period or numerical solver for a new dataset.

## Scope and implementation takeaway

The microstructure section cites applications to quote revisions, public-information shocks, adverse selection and bid–ask-spread decomposition. It motivates robust moments by the serial dependence and conditional heteroskedasticity of transaction data, but does not reproduce each cited structural model. Those original sources would be needed to rebuild their experiments.

A reproducible GMM study must record the precise economic residual, instruments and timing, data units, parameter domain, moment dimension and Jacobian rank, initial weighting, long-run covariance estimator, optimizer and test calibration. This survey supplies the mathematical framework and many examples, rather than those inputs for one empirical benchmark. Its enduring contribution is to keep three questions separate: whether the moments follow from the economic model, whether the estimator uses them efficiently, and whether the resulting statistical criterion measures the economic pricing discrepancy of interest.
