# Infinite-dimensional VARs and factor models

Alexander Chudik and M. Hashem Pesaran, *Journal of Econometrics* 163 (2011), pp. 4–22, DOI 10.1016/j.jeconom.2010.11.002. Source: [VAR_ChudikPesaran_2011.pdf](<../../Finance/VAR_ChudikPesaran_2011.pdf>). All 19 PDF pages were inspected, including the ten appendix lemmas, theorem proofs, Monte Carlo design, and house-price illustration. References below use the publication's equation and table numbers.

## Why this matters

An unrestricted large VAR has too many coefficients to estimate. Setting most links exactly to zero is often economically unrealistic, while treating all cross-unit co-movement as latent factors can hide local spillovers. This paper supplies an intermediate framework: a fixed number of important neighborhood effects plus many individually small non-neighbor effects. Whether the small effects can be ignored depends on the strength of cross-sectional dependence.

The main econometric contribution is cross-section augmented least squares, CALS. For a fixed unit, regress its outcome on a small local lag vector and current and lagged cross-sectional averages. Under suitable granularity, rank, stationarity, and moment conditions, those averages proxy unobserved common factors, allowing consistent estimation of local dynamic coefficients. The goal is not recovery of every element of a large VAR or automatic discovery of the network.

## Model sequence and local structure

For each cross-sectional dimension $N$, consider

$
x_t=\Phi x_{t-1}+u_t,\qquad u_t=R\varepsilon_t,
$

where $x_t$ is $N$-dimensional and innovations have zero means and identity covariance in the baseline normalization. “Infinite-dimensional” denotes a sequence of finite systems as $N$ grows; finite-sample implementation still uses a finite panel. Adding units can change coefficients and covariances, unlike adding observations to the end of a time series.

For a fixed unit $i$, decompose the row vector as

$
\phi_i=S_i\delta_i+\phi_{bi}.
$

The known $N\times h_i$ matrix $S_i$ selects neighboring units or predefined local weighted combinations. Dimension $h_i$ is fixed and small; the coefficients $\delta_i$ are the estimands and do not change with $N$. The paper assumes bounded $\|S_i\|_1$, bounded $\|\delta_i\|$, and individually small residual coefficients $\max_j|\phi_{bij}|\leq K/N$.

This allows a non-neighbor coefficient sum of order one. It is therefore not enough to say “every omitted coefficient is small.” If all non-neighbor outcomes share a common factor, their weighted sum can remain economically important. If their dependence is weak, averaging can make the same sum vanish in mean square. The distinction provides the link between local-parameter shrinkage and factor/data shrinkage.

A two-neighbor example uses own lag and the immediately adjacent units' lags. More generally, physical borders, trade networks, or economic similarity can define $S_i$. The matrix must be specified in advance; the method does not justify selecting neighbors after inspecting dependent-variable outcomes without accounting for that selection.

## Weak dependence, strong dependence, and uniform stability

For granular weights with $\|w\|=O(N^{-1/2})$ and no dominant component, weak cross-sectional dependence means $\operatorname{Var}(w'x_t)\to0$. Strong dependence means at least one such average retains positive limiting variance. Equal weights satisfy the intended granularity conditions.

Sufficient baseline assumptions include independent primitive innovations across units and time, bounded row and column sums of $R$, and a uniform spectral-norm contraction

$
\|\Phi\|\leq1-\epsilon,\qquad \epsilon>0.
$

The last condition is stronger than placing every finite-$N$ eigenvalue inside the unit circle. A nonnormal system can have stable eigenvalues while propagating shocks with increasingly large variance as dimension grows. The paper illustrates this with a bidiagonal matrix: bounded eigenvalues alone do not control its growing network amplification.

Under the sufficient conditions,

$
\Omega=\sum_{\ell=0}^\infty\Phi^\ell RR'(\Phi')^\ell
$

has bounded spectral norm. Then $\operatorname{Var}(w'x_t)\leq\|\Omega\|\|w\|^2=O(N^{-1})$. Proposition 1 establishes weak dependence; Corollary 1 applies the same bound to $\phi_{bi}'x_{t-1}$. This is the proof's key mechanism: omitted diffuse links become second order only after dependence and propagation are controlled.

The paper also discusses weaker conditions sufficient for the approximation, but uses stronger regularity assumptions for estimator inference. It does not provide a general result for arbitrary dominant nodes or highly concentrated weights. Such cases can produce strong dependence and are left to related work.

## Factor-augmented specification

The analyzed common-factor model is

$
(I-\Phi L)(x_t-\alpha-\Gamma f_t)=u_t.
$

Here $\alpha$ contains bounded fixed effects, $f_t$ is a fixed-dimensional unobserved stationary factor vector, and rows of $\Gamma$ are bounded. Factors are linear processes with absolutely summable coefficients, finite fourth moments, positive-definite covariance, and innovations independent of all idiosyncratic innovations at every lead and lag. The primitive idiosyncratic shocks also have bounded fourth moments. Initial states are drawn from the stationary representation.

This particular model differs from simply appending factors to the contemporaneous error of an arbitrary VAR. It implies $x_t=\alpha+\Gamma f_t+v_t$, with $v_t=\sum_{\ell\geq0}\Phi^\ell u_{t-\ell}$. Consequently, expanding the dynamics creates both current factor terms and lagged factor terms. That is why the augmentation includes both dates rather than only a current average.

Choose a predetermined $N\times m_w$ weight matrix $W$ with $\|W\|=O(N^{-1/2})$ and granular rows. Define $x_{Wt}=W'x_t$ and $\Gamma_W=W'\Gamma$. Then

$
x_{Wt}=W'\alpha+\Gamma_Wf_t+O_p(N^{-1/2}).
$

To estimate unit-specific coefficients, $\Gamma_W$ must span all factor directions: it must have full column rank, with at least as many useful averages as factors. One global mean cannot recover factors whose average loadings cancel or more independent factors than it spans. The distinction between unit-specific inference and mean-group parameters is explicit in the paper.

## CALS implementation and inference

Let $Z_i$ contain the $T$ observations of local lag vectors $S_i'x_{t-1}$, and let

$
H=[X_W,X_{W,-1},\mathbf1],\qquad M_H=I-H(H'H)^+H'.
$

The Moore–Penrose inverse handles redundant augmentation columns. Estimate

$
\hat\delta_i=(Z_i'M_HZ_i)^{-1}Z_i'M_Hx_i.
$

Operationally, regress both the outcome and each local lag on the augmentation, then regress the residualized outcome on residualized lags. QR/SVD residualization avoids building a dense $T\times T$ projector. Local residual variation must remain nondegenerate: the paper assumes a bounded inverse of its limiting covariance and finite-sample identification once $N,T$ are sufficiently large.

With the number of useful averages equal to the factor dimension and the full regressor moment matrix boundedly invertible, Theorem 1 gives consistency jointly as $N,T\to\infty$ without an ordering restriction. For centered root-$T$ inference it additionally imposes $T/N\to c<\infty$. Under an unknown but fixed factor count and enough factor-spanning averages, Theorem 2 gives

$
\sqrt T(\hat\delta_i-\delta_i)\Rightarrow N(0,\sigma_{ii}^2\Omega_{v_i}^{-1}),
$

when the stated limits exist. Here $\sigma_{ii}^2=\operatorname{Var}(u_{it})$ and $\Omega_{v_i}=E[(S_i'v_t)(S_i'v_t)']$. A feasible covariance estimator follows from the residual variance and residualized local Gram matrix under the maintained homoskedastic, temporally independent innovation structure. This is not a theorem for arbitrary serially correlated or conditionally heteroskedastic errors.

The common averages contain contemporaneous outcomes and hence are not exactly exogenous in finite samples. Their own-unit contamination becomes negligible through granularity and large $N$. The theorem does not authorize treating a heavily concentrated aggregate as exogenous at small $N$, or assuming standard inference remains valid when $T$ grows arbitrarily faster than $N$.

## Proof logic and limits of the theorem

The appendix first establishes uniform laws of large numbers for weighted idiosyncratic processes using mixingale bounds and geometric decay of $\Phi^\ell$. It then controls products with factors, local regressors, and the approximation error. Current and lagged averages span the factor space up to small errors, allowing the CALS residualization to approach an infeasible projection using observed factors.

The leading score becomes $T^{-1/2}\sum_t(S_i'v_{t-1})u_{it}$. Temporal independence and finite fourth moments permit a martingale-array central limit theorem. The approximation and factor-proxy terms vanish at the root-$T$ scale under the joint rate restriction; a bounded inverse local covariance completes the estimator expansion. The unknown-factor-count case uses projection-space arguments and generalized inverses rather than requiring all nuisance augmentation coefficients to be individually identified.

This is a stationary large-panel theory with fixed local dimension and fixed factor count. Nonstationary levels, growing factor dimension, estimated network weights, dominant nodes, or network selection require additional theory. The later house-price error-correction illustration is empirically motivated and should not be mistaken for a proof of all those extensions.

## Monte Carlo design and numerical findings

The simulation uses $x_t-\gamma f_t=\Phi(x_{t-1}-\gamma f_{t-1})+u_t$. One factor has AR coefficient 0.9 and innovation variance $1-0.9^2$, giving unit unconditional variance. In the no-factor experiment $\gamma=0$. In the factor experiment loadings have mean one, variance one, and spatial dependence parameter 0.4.

Own coefficients are uniform on [0.4,0.6], and two symmetric neighbor coefficients are uniform on [−0.1,0.1]. Unit 2 is fixed at own coefficient 0.5 and neighbor coefficient 0.1. Diffuse coefficients outside the local band equal $\lambda_i\omega_{ij}$, with $\lambda_i\sim U(-0.1,0.2)$ and row-normalized independent $U(0,1)$ weights. Local-band diffuse entries are zero. The row denominator includes the full drawn row before those entries are removed, as specified by Equation 52.

Errors follow a bilateral spatial autoregression with parameter 0.2: interior rows weight the two neighbors by one-half each and endpoint rows weight their sole neighbor by one. Scale primitive error variance to $N/\operatorname{tr}(R_uR_u')$, where $R_u=(I-0.2S)^{-1}$, so mean marginal error variance is one. Discard 50 temporal burn-in observations. Cross-sectional loading generation also uses 50 burn-in positions. Vary $N,T$ independently over 25, 50, 75, 100, 200, with 2,000 replications.

There is a reproduction caveat in the printed unilateral AR(2) loading recursion: it omits the intercept even though nonzero mean $\mu_\gamma=1$ is intended. Use centered loadings, $\gamma_i-\mu_\gamma=\psi_1(\gamma_{i-1}-\mu_\gamma)+\psi_2(\gamma_{i-2}-\mu_\gamma)+\eta_i$, to implement that stated mean, documenting the correction. The source's root formulas give the AR(2) coefficients, and its variance formula sets the innovation scale. Copying the zero-intercept recursion literally would change the factor-spanning behavior of the simple average.

The fitted unit-2 regression includes its own lag, the sum of its two neighbors' lags, current and lagged global means, and an intercept. Compare with LS omitting the two means. At $N=T=200$ with a common factor, Table 1 gives LS own-coefficient bias 0.1094 and RMSE 0.1751, with a 44.05% rejection rate for a nominal 5% size test. CALS gives bias −0.0194, RMSE 0.0653, and size 5.30%. Table 2's neighbor estimate gives LS bias 0.0658 and size 58.05%, versus CALS bias 0.0034 and size 4.95%.

At $N=200,T=25$, CALS own-coefficient bias is −0.2030 and size 13.65%, so large cross sections do not remove short-time-series dynamic bias. Without factors, the two estimators perform similarly and augmentation has modest finite-sample costs. Power improves with $T$; the reported tests evaluate alternatives 0.60 for the own coefficient and 0.20 for the neighbor coefficient. No random seed or executable simulation code is supplied, and rounded parameter conventions can affect exact replication.

## House-price illustration and practical takeaway

The empirical panel contains 49 U.S. states over 1975–2003, 29 annual observations, using log real house prices $p$ and log real per-capita disposable income $y$. It extends a prior error-correction specification with cointegrating residual $p_{i,t-1}-y_{i,t-1}$, own lagged price growth, current income growth, and lagged neighboring price growth. Common effects are proxied by national averages of price growth, income growth, and the lagged error-correction term.

Neighborhood weights are stated as border-contiguity indicators with zero diagonal. The paper does not explicitly document a row-normalization step here; using a row-normalized average instead of the stated binary sum changes coefficient scale. The exact state list, raw-data vintage, deflators, and weight file are referred to the earlier study rather than fully reproduced in this PDF.

Table 3's common-correlated-effects mean-group estimates change own price-growth persistence from 0.449 to 0.188 when the spatial term is added. The spatial coefficient is 0.350 with standard error 0.085, while the income-growth coefficient changes little, from 0.277 to 0.284. Average fit rises from 0.70 to 0.79. The pooled common-effects spatial coefficient is 0.431, standard error 0.105. These are statistically significant conditional dynamic associations, not identified structural effects of a state's policy or a demonstrated investment forecast improvement.

The practical lesson is to retain a small economically specified local system while controlling factor-driven aggregates explicitly. Before applying CALS, verify that averages are granular and span relevant common variation, that local residual variation identifies the coefficients, and that the temporal and cross-sectional dimensions support the approximation. The paper explains when decoupling a large system is defensible; it does not make every small regression a consistent substitute for a large VAR.
