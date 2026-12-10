# Forecasting with VARMA Models

Helmut Lütkepohl. Chapter 6 in *Handbook of Economic Forecasting*, volume 1, edited by Graham Elliott, Clive W. J. Granger, and Allan Timmermann, 2006, pp. 287–325. DOI: 10.1016/S1574-0706(05)01006-2. Source: [original PDF](<../../Finance/ForecastingVARMA_Lutkephol_2006.pdf>). The original basename's spelling is preserved. Page references below are printed handbook pages; subtract 286 for the PDF page. This is a theoretical and methodological chapter, not a new dataset-based forecast competition.

## Why this matters

A finite vector autoregression need not remain a finite autoregression when variables are omitted, combined into an index, or sampled less frequently. Moving-average dynamics naturally appear after these transformations. VARMA models provide a finite representation of a much broader class of linear dynamics, potentially using fewer parameters than a long VAR approximation.

The chapter connects three problems that must be solved together: defining a uniquely estimable VARMA representation, forecasting it correctly, and choosing how much disaggregated information to use. Its most useful warning is that an information advantage under known parameters need not survive parameter estimation and model selection. A large system can contain more predictive information yet forecast worse than a simple model of the final aggregate.

The contribution is synthesis of existing representation, identification, estimation, and aggregation results. Many propositions and procedures are attributed to earlier research, including the author's work. This note distinguishes exact known-process statements from asymptotic approximations and practical recommendations. There are no new numerical out-of-sample performance estimates to report, and no basis for inventing a simulation design absent from the source.

## The stochastic model and required assumptions

For a $K$-vector $y_t$, the general process is

$
A_0y_t=\sum_{i=1}^{p}A_iy_{t-i}+M_0u_t+\sum_{j=1}^{q}M_ju_{t-j},\qquad E[u_t]=0,\quad E[u_tu_t']=\Sigma_u\succ0.
$

All coefficient matrices are $K\times K$, and $A_0,M_0$ are nonsingular. Define $A(L)=A_0-\sum_{i=1}^{p}A_iL^i$ and $M(L)=M_0+\sum_{j=1}^{q}M_jL^j$. The AR and MA sign conventions differ. Software conventions must be checked before transferring coefficients.

For the stationary, stable, invertible case, Eq. (2.3) requires

$
\det A(z)\ne0,\qquad\det M(z)\ne0,\qquad |z|\le1.
$

The first condition gives a causal stationary solution; the second allows innovations to be recovered from the observed history. Some aggregation results permit MA roots on the unit circle and do not require strict invertibility. That relaxation is specific to those results, not a universal permission to fit noninvertible models without consequence.

When $A_0=M_0$, the transfer function has leading identity:

$
y_t=\sum_{j=0}^{\infty}\Phi_ju_{t-j},\qquad \Phi_0=I_K,\qquad\Phi(L)=A(L)^{-1}M(L).
$

The inverse representation is $y_t=\sum_{i=1}^{\infty}\Xi_iy_{t-i}+u_t$, with $I-\sum_i\Xi_iL^i=M(L)^{-1}A(L)$. Under the stated conditions the relevant coefficients decay sufficiently rapidly. The distinction between a finite VARMA representation and its usually infinite VAR or MA expansion explains why replacing VARMA by a short unrestricted VAR can miss dynamics.

White noise here means uncorrelated innovations over time with constant covariance. It does not automatically mean independent noise. With independent innovations, the recursive forecast is the conditional expectation and minimizes mean squared error among all measurable functions of past observations. With merely uncorrelated innovations it remains the best **linear** forecast. Nonlinear predictability can survive in higher moments or conditional dependence even when these linear innovations are uncorrelated.

The basic model suppresses deterministic terms for clarity. In applications write $y_t=\mu_t+x_t$, where $x_t$ follows the stochastic model and $\mu_t$ can contain a mean, trend, seasonal dummies, or intervention terms. Known deterministic values are added to stochastic forecasts. Estimated deterministic coefficients add uncertainty; treating them as known understates forecast error.

## Forecast recursion, initialization, and uncertainty under known parameters

At origin $\tau$, set observed values $y_{\tau+j|\tau}=y_{\tau+j}$ for $j\le0$ and future innovation expectations to zero. Equation (2.11) gives the computable recursion

$
y_{\tau+h|\tau}=A_0^{-1}\sum_{i=1}^{p}A_iy_{\tau+h-i|\tau}+A_0^{-1}\sum_{j=h}^{q}M_ju_{\tau+h-j},\qquad h\ge1.
$

The second sum vanishes for $h>q$, but previous forecast levels still carry the MA effect forward. Dropping the MA terms even at short horizons would incorrectly ignore recent inferred shocks. Alternatively, use the infinite VAR recursion with future observations replaced by their earlier computed forecasts.

Neither method removes initialization. The infinite VAR formula presumes an infinite observed past; the finite recursion requires lagged innovations that are unobserved directly. Truncating the infinite past or initializing presample innovations at zero can approximate forecasts in a sufficiently long stable sample. Near-unit roots and roots near the invertibility boundary can make startup effects persist. The multivariate innovations algorithm is cited as a way to obtain finite-history forecasts more exactly; the chapter does not give its complete numerical implementation.

For the normalized innovation representation, the $h$-step error is

$
e_{\tau}(h)=y_{\tau+h}-y_{\tau+h|\tau}=\sum_{j=0}^{h-1}\Phi_ju_{\tau+h-j}.
$

Thus its exact known-process covariance is

$
\Sigma_y(h)=\sum_{j=0}^{h-1}\Phi_j\Sigma_u\Phi_j'.
$

The proof is a projection argument: past shocks generate the conditional forecast, future shocks generate the error, and temporal orthogonality removes cross terms in the covariance. Under Gaussian innovations the error is multivariate normal. A marginal interval for component $k$ is its forecast plus or minus the appropriate normal quantile times $\sqrt{[\Sigma_y(h)]_{kk}}$. Those componentwise intervals are not automatically a simultaneous joint region.

For a stationary zero-mean process, long-horizon forecasts converge to zero and error covariance tends to the unconditional covariance $\sum_{j\ge0}\Phi_j\Sigma_u\Phi_j'$. Forecast intervals therefore have bounded limiting width. Non-Gaussian innovations do not invalidate the linear point-forecast calculation, but Gaussian quantiles require justification. The chapter discusses bootstrap alternatives rather than offering a universal error-distribution assumption.

For implementation, transfer coefficients can be generated from $A(L)\Phi(L)=M(L)$: equate coefficients at each power of $L$. In normalized form, $\Phi_j=\sum_{i=1}^{\min(p,j)}A_i\Phi_{j-i}+M_j$, with $M_j=0$ beyond $q$. This is an algebraic implementation of the source's transfer relation. It gives a direct route to the covariance sum and is a useful check against forecast-recursion code.

## Integrated systems and cointegration

For I(1) variables, $\det A(1)=0$. Rewrite the model as

$
A_0\Delta y_t=\Pi y_{t-1}+\sum_{i=1}^{p-1}\Gamma_i\Delta y_{t-i}+M(L)u_t,
$

where $\Pi=-A(1)=-(A_0-A_1-\cdots-A_p)$ and $\Gamma_i=-(A_{i+1}+\cdots+A_p)$. Under the maintained I(1) regularity conditions, rank $r$ of $\Pi$ specifies the number of independent cointegrating relations. Rank deficiency alone is not a complete characterization excluding I(2) behavior; integration assumptions remain necessary.

Forecast differences recursively from the error-correction form, then accumulate $y_{\tau+h|\tau}=y_{\tau+h-1|\tau}+\Delta y_{\tau+h|\tau}$. Initial values must be explicitly specified since a stationary infinite-history level distribution does not exist. The chapter begins these processes at a finite time to avoid invalid infinite moments.

The finite-horizon forecast-error formula still applies through the formal transfer coefficients, but those coefficients need not decay. Level forecast uncertainty can grow without bound while uncertainty about stationary cointegrating combinations stays bounded. A simple example, Eq. (2.18), makes the mechanism transparent:

$
\begin{pmatrix}y_{1t}\\y_{2t}\end{pmatrix}=\begin{pmatrix}0&1\\0&1\end{pmatrix}\begin{pmatrix}y_{1,t-1}\\y_{2,t-1}\end{pmatrix}+\begin{pmatrix}u_{1t}\\u_{2t}\end{pmatrix}.
$

Both $h$-step conditional forecasts equal $y_{2,\tau}$. For $h\ge1$, covariance is $\Sigma_u+(h-1)\sigma_2^2\mathbf1\mathbf1'$. Each level accumulates common-trend uncertainty, whereas $z_t=y_{1t}-y_{2t}=u_{1t}-u_{2t}$ is white noise with forecast zero and constant error variance $\sigma_1^2+\sigma_2^2-2\sigma_{12}$. This is an exact illustration, not a calibrated economic application.

Differencing a genuinely cointegrated system without retaining its equilibrium relations can overdifference stationary combinations and introduce MA unit roots. More unit roots, including seasonal and I(2) cases, can be handled algebraically when the process is known, but require additional identification and inference theory during estimation. The chapter cites that literature without supplying a complete general-purpose higher-integration fitting recipe.

## Why an unrestricted VARMA parameterization is not identified

Different pairs $(A(L),M(L))$ can produce the same transfer function. Premultiplying both by a permissible matrix polynomial $D(L)$ leaves $A(L)^{-1}M(L)$ unchanged. Setting $A_0=M_0=I$ is insufficient: for example, a triangular polynomial with diagonal ones and off-diagonal $\delta L$ has constant determinant and still creates observationally equivalent representations.

First require $[A(L):M(L)]$ to be left-coprime: any factor common to both polynomial matrices must be unimodular, meaning its determinant is a nonzero constant. This removes genuine common dynamic factors but leaves equivalent unimodular transformations. Additional restrictions are needed to assign a unique finite parameter vector to the observable process.

The chapter presents a reverse echelon form, ARMAE, designed to work conveniently with error correction. Let $p_k$ be the maximum polynomial degree in row $k$ of the combined AR/MA polynomial. These are Kronecker indices. For off-diagonal entries define

$
p_{kl}=\begin{cases}\min(p_k+1,p_l),&k>l,\\\min(p_k,p_l),&k<l.\end{cases}
$

Impose

$
m_{kk}(L)=1+\sum_{i=1}^{p_k}m_{kk,i}L^i,\qquad m_{kl}(L)=\sum_{i=p_k-p_{kl}+1}^{p_k}m_{kl,i}L^i\quad(k\ne l),
$

and $\alpha_{kl}(L)=\alpha_{kl,0}-\sum_{i=1}^{p_k}\alpha_{kl,i}L^i$, with $\alpha_{kl,0}=m_{kl,0}$. Empty sums are zero. These formulas specify exactly which low-lag MA entries are absent and which shared contemporaneous entries remain free. The resulting $A_0=M_0$ is lower triangular; sorting indices from smallest to largest makes it identity. Variable ordering and index assignment must therefore be retained in a reproducible model specification.

For the three-variable $(1,2,1)$ example, only row two has second-order AR coefficients. The second-order MA matrix also has only row two, while its first-order entries in columns one and three are constrained to zero. The $(3,2)$ contemporaneous entry can remain free because $p_{32}=2$ despite row three's degree one. The source's prose accidentally refers to $m_{12}$ where the displayed row-two $m_{21,2}L^2$ example is intended; the general index rule and displayed matrices determine the correct restriction.

An echelon form does not prohibit additional zero coefficients. An ARMAE(1,2,1) can become VARMA(2,1) after zeroing its remaining second-order MA entries while keeping a row-two AR degree of two. The index vector describes row complexity and identification, not simply the pair of global lag orders.

For EC-ARMAE, the row-zero restrictions transfer to $\Gamma_i$ in the pattern of $A_{i+1}$. If $\varrho$ Kronecker indices are zero, then $\operatorname{rank}(\Pi)\ge\varrho$. The ARMAE(0,0,1) illustration has two stationary white-noise rows, forcing at least two cointegrating directions in the three-dimensional system. A rank-search procedure that ignored this lower bound could propose an incompatible model.

## Estimation, rank selection, and model checking

Given indices, use only free echelon coefficients in the parameter vector. Conditional Gaussian likelihood sums

$
\ell_t=-\frac K2\log(2\pi)-\frac12\log\det\Sigma_u-\frac12u_t'\Sigma_u^{-1}u_t,
$

where innovations satisfy

$
u_t=M_0^{-1}\left(A_0y_t-\sum_iA_iy_{t-i}-\sum_jM_ju_{t-j}\right).
$

The triangular unit-diagonal shared zero-order matrix has determinant one, consistent with this likelihood normalization. For a more general zero-order parameterization, the corresponding transformation/Jacobian must be accounted for rather than blindly using the formula.

Numerical maximization is nonlinear and must enforce MA invertibility and the maintained process restrictions. A practical initializer fits a long unrestricted VAR by OLS, uses its residuals as proxies for lagged innovations, and estimates the restricted ARMAE equations with those proxies. With nonidentity $A_0$, contemporaneous cross-equation innovation proxies are also needed. The chapter supplies the strategy, not a fixed optimizer, tolerance, search grid, or universally valid long-VAR order.

Under identification, stability, invertibility, and suitable moments, Gaussian ML is consistent and asymptotically normal at rate $\sqrt T$. Gaussian quasi-likelihood can retain standard asymptotic behavior under suitable non-Gaussian innovations. This is a regularity-dependent large-sample result, not assurance that every unconstrained numerical optimum in a short sample is valid or efficient.

In a cointegrated VAR, write $\Pi=\alpha\beta'$ and estimate rank-$r$ equilibrium relations by reduced-rank regression after projecting differences and lagged levels on short-run regressors. Normalize a nonsingular block of $\beta$ to identity, reordering variables if necessary. The normalized cointegration coefficients are superconsistent, with rate $T$ under the stated assumptions. Without normalization, individual $\alpha$ and $\beta$ are not uniquely identified even though their product is.

For VARMA, the chapter proposes estimating the cointegration space through a sufficiently long VAR/VECM approximation, then estimating the remaining EC-ARMAE coefficients conditional on that space. Under the cited conditions, superconsistency preserves asymptotic efficiency for the other parameters. This does not make cointegration-rank uncertainty disappear in finite samples.

Johansen-type rank tests compare $r=r_0$ with higher rank and sequentially stop at the first non-rejection. Critical values are nonstandard and depend on deterministic terms. Using a growing-order VAR approximation can justify rank testing without knowing the final VARMA structure, within the theory described in Section 3.3. The chapter notes that available results for that approach then concern nonzero means and do not establish all possible deterministic-trend extensions. Alternatively, identified VARMA likelihood-ratio tests require the echelon structure first and begin rank testing at the zero-index lower bound.

To choose indices, fit the long VAR and search candidate index vectors up to a chosen maximum. A less expensive equationwise approach minimizes

$
\Lambda_{k,T}(n)=\log\widehat\sigma_{k,T}^2(n)+C_Tn/T,\qquad n=0,\ldots,P_T.
$

Each auxiliary equation regresses $y_{kt}$ on contemporaneous cross-equation residual-minus-observation terms and lagged observations and residual proxies through $n$. Suggested penalties include $C_T=h_T\log T$ or $h_T^2$, with preliminary VAR order $h_T$. These penalties are not the ordinary scalar AIC formula with an arbitrary substitution. The chapter discusses consistent procedures and encouraging limited simulations, while acknowledging that general finite-sample performance is uncertain.

After estimation, check residual autocorrelations, cross-correlations, squared-residual dependence, nonnormality, nonlinearity, and structural shifts. Check both individual equations and the vector. Additional zero restrictions may be tested under the appropriate asymptotic theory. Automated model selection is an initial specification, not a substitute for diagnostics and future forecast evaluation.

## Aggregation: an exact information result with narrow equality conditions

For full-row-rank $F$ of dimension $M\times K$, set $z_t=Fy_t$. Finite VARMA is closed under this transformation. A stable invertible VARMA$(p,q)$ has an aggregate representation with bounds $\widetilde p\le(K-M+1)p$ and $\widetilde q\le(K-M)p+q$. These are upper bounds, not guaranteed minimal orders. A pure MA$(q)$ transforms to MA order at most $q$. The appearance of MA terms explains why fitting only a short VAR to selected aggregates can be restrictive.

Compare three known-process forecasts: the aggregate forecast from its own history, $\widehat z^a$; the transformed full-system forecast, $\widehat z^o=F\widehat y$; and the aggregation of separate univariate component forecasts, $\widehat z^u$. The full-system method has weakly smaller error covariance than either rival in the positive-semidefinite ordering. It uses the richest information set. Orthogonal-projection decomposition proves the result: the extra information adds a predictable component, whose covariance is precisely the improvement in error covariance.

There is no universal ordering between direct aggregate forecasting and aggregated univariate forecasts. They use different information restrictions. Proposition 1 provides exact equality conditions. If $\Phi(L)$ is the system's Wold operator, $\Psi(L)$ the aggregate's operator, and $\Theta(L)$ diagonal with the components' univariate Wold operators, then

$
\widehat z^o_{\tau+1|\tau}=\widehat z^a_{\tau+1|\tau}\quad\Longleftrightarrow\quad F\Phi(L)=\Psi(L)F.
$

Similarly, univariate aggregation equals direct aggregate forecasting iff $F\Theta(L)=\Psi(L)F$. With the relevant invertibility assumptions, full-system and univariate aggregation coincide iff $F\Phi(L)^{-1}=F\Theta(L)^{-1}$. These operator identities describe when discarded information contributes no extra predictive content, rather than merely when two estimated forecasts happen to be numerically close on one date. One-step equality under these conditions extends to all horizons.

For independent components summed with unit weights, separate forecasts strictly improve on forecasting the sum whenever component temporal correlation structures differ. Equality requires the same scalar Wold filter for every component. For the full vector, univariate forecasts match multivariate forecasts only when the Wold transfer is diagonal. In a bivariate system the absence of the upper-right Wold component characterizes no predictive contribution from series two to series one under the maintained representation. This is predictive Granger noncausality, not structural causal identification.

## Temporal aggregation and estimated-model reversals

Temporal aggregation can be represented by stacking $m$ consecutive high-frequency observations into a larger vector and applying a linear map. A stock variable is commonly sampled at the endpoint, $s_\vartheta=y_{m\vartheta}$; a flow is summed, $z_\vartheta=\sum_{i=0}^{m-1}y_{m\vartheta-i}$. Monthly-to-quarterly aggregation uses $m=3$. Returns compounded over months are nonlinear aggregates and are not automatically covered by a linear sum formula.

For endpoint sampling, the chapter's exact no-information-loss condition is

$
\Phi(L)=\left(\sum_{j\ge0}\Phi_{jm}L^{jm}\right)\left(\sum_{i=0}^{m-1}\Phi_iL^i\right).
$

It holds for a purely seasonal process with lags only at multiples of $m$, for an MA process of order less than $m$, and for a VAR(1). The VAR(1) example reflects the Markov property: the latest endpoint already contains the state needed for future endpoint prediction.

For a flow sum, the equality condition instead factors $(1+L+\cdots+L^{m-1})\Phi(L)$ into a filter with coefficients $\Phi_{jm}+\cdots+\Phi_{jm-m+1}$ at powers $jm$ and a within-block filter whose coefficient at $i$ is $\Phi_0+\cdots+\Phi_i$, taking negative-index coefficients as zero. Pure seasonality again gives equality in the homogeneous flow case; a low-order MA generally does not. Mixing stock and flow variables can restore an advantage to high-frequency data even when each homogeneous system separately has none.

For stationary processes the competing long-horizon forecasts eventually converge to the same mean, so information gains vanish asymptotically in the horizon. This argument does not carry over wholesale to I(1) levels, whose long-horizon forecasts do not generally settle at zero. Differencing can extend some operator results, but cointegration and MA unit roots must remain explicit.

With estimated parameters, Section 4 decomposes forecast error into the known-parameter innovation error and the error from estimating the conditional forecast. When estimation uses only information through the origin, these components are orthogonal under the stated assumptions. Hence

$
\operatorname{MSE}(\widehat y_{\tau+h|\tau})=\Sigma_y(h)+E[(y_{\tau+h|\tau}-\widehat y_{\tau+h|\tau})(y_{\tau+h|\tau}-\widehat y_{\tau+h|\tau})'].
$

A first-order approximation replaces the second term by $\Omega(h)/T$, where $\Omega(h)=E[D_h\Sigma_\theta D_h']$, $D_h$ is the forecast derivative with respect to parameters, and $\Sigma_\theta$ their asymptotic covariance. This correction is positive semidefinite. It covers parameter uncertainty for a given specification; it does not automatically incorporate selecting lag orders, selecting variables, estimating rank, misspecification, or breaks.

Consequently a large disaggregate system's smaller innovation MSE can be outweighed by its larger estimation term. When oracle forecasts are equal or nearly equal, a parsimonious aggregate model can be preferable. The chapter cites conflicting empirical aggregation results and conflicting AIC-versus-Schwarz findings rather than naming a universally best method. It also notes the absence, at the time of writing, of a comprehensive large-scale VARMA forecast competition known to the author.

A reproducible application should therefore specify the target and aggregation convention, data transformations and release vintages, deterministic terms, variable order, candidate indices and rank, preliminary VAR order, optimization and initialization rules, diagnostics, and forecast horizons. Compare direct aggregate, univariate-component, and multivariate forecasts on genuinely held-out origins with the same information cutoff. Include simple VAR and ARMA benchmarks. Record failures and unstable roots rather than silently dropping difficult fits. These are implementation consequences of the chapter's analysis; the source does not provide an empirical dataset, fixed training window, cost model, or ready-made hyperparameter configuration. Its strongest practical lesson is to match information richness to the sample's ability to estimate it.
