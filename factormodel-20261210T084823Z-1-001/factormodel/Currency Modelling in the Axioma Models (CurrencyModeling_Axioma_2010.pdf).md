# Currency Modelling in the Axioma Models

Axioma, April 19, 2010, eleven-page technical note. Source: [CurrencyModeling_Axioma_2010.pdf](../../Finance/CurrencyModeling_Axioma_2010.pdf). Central references: return definitions and excess-return conversion, equations (1)-(12); covariance construction, equations (13)-(17); numeraire transformations, equations (18)-(30); diagnostic figures 1-8. The document describes risk-model infrastructure rather than an alpha strategy.

## Why this matters

A regional equity model estimated from local-currency returns separates country, industry, and style effects from exchange-rate changes. A global investor still experiences currency risk, including its covariance with equity factors. Appending a noisy currency covariance block can introduce spurious correlations and even negative eigenvalues into the combined covariance matrix.

The proposed solution models liquid currencies exactly in a statistical factor basis, projects other currencies onto that basis, and treats their remaining returns as mutually uncorrelated specific components. The contribution is this structured integration of currency and noncurrency risk, together with a consistent change of numeraire. A lower apparent correlation is not itself proof of greater forecast accuracy; the paper primarily supplies stability diagnostics.

## Return definitions and approximation boundary

Let $p_t^i$ be an asset's price in currency $i$, $x_t^{ij}$ the units of currency $j$ obtained for one unit of $i$, $r_t^i=p_t^i/p_{t-1}^i-1$, and $\xi_t^{ij}=x_t^{ij}/x_{t-1}^{ij}-1$. Then $p_t^j=p_t^i x_t^{ij}$ and the exact simple-return identity is

$
1+r_t^j=(1+r_t^i)(1+\xi_t^{ij}).
$

Log gross returns add exactly. The source then uses the daily small-return approximation $r_t^j\approx r_t^i+\xi_t^{ij}$, dropping the product term. If $\rho_t^i$ is the risk-free rate in currency $i$, excess returns satisfy

$
r_t^j-\rho_t^j\approx r_t^i-\rho_t^i+c_t^{ij},\qquad c_t^{ij}=\xi_t^{ij}+\rho_t^i-\rho_t^j.
$

Thus currency-factor returns include the interest-rate differential. They are not just spot-exchange-rate changes. The approximation is intended for short horizons, such as daily returns; it should not be silently substituted for exact cumulative simple-return compounding.

Let $n$ denote assets, $q$ noncurrency factors, and $m$ currencies. Write the local excess-return model as

$
r^L=X_q f_q+\delta.
$

For numeraire $N$, append the asset-currency exposure matrix $X_m$ and currency returns $c_m^N$:

$
r^N=X_qf_q+X_mc_m^N+\delta.
$

Ordinary single-currency equity exposures identify the currency in which each asset is quoted. The note initially sets aside cases in which quotation and economic home currency differ. This is an exposure convention, not a claim that an issuer's revenues or economic currency sensitivity are fully captured by its trading currency.

## Dense covariance model and its problem

With $F$ the combined factor covariance and $\Delta=\operatorname{Var}(\delta)$, the ordinary covariance forecast is

$
V^N=[X_q\ X_m]
\begin{bmatrix}V_q&V_{mq}^{\top}\\V_{mq}&V_m\end{bmatrix}
[X_q\ X_m]^{\top}+\Delta.
$

Axioma estimates the currency block separately and inserts it into different regional models, seeking consistency of currency risk across products. Cross-covariances with regional factors must still be estimated. Blocks computed with different settings need not combine into a positive-semidefinite matrix. Separately reasonable covariance estimates can therefore become inconsistent when assembled.

Figures 1-2 motivate the noise problem using GBP, PKR, OMR, EUR, and INR. Liquid GBP has substantial information; a pegged OMR series carries very little movement; PKR is relatively illiquid. Rolling 30-day correlations of EUR-GBP show much more interpretable structure than INR-PKR. The dense currency covariance estimates can show persistent apparent correlations and abrupt changes for the noisier pair. These examples motivate regularization; they do not establish the population correlations as known zero.

## Statistical currency construction

Collect currency excess returns in $C\in\mathbb R^{m\times T}$. The statistical model is

$
C=ZG+\Theta,
$

where $Z\in\mathbb R^{m\times p}$ contains exposures, $G\in\mathbb R^{p\times T}$ contains statistical factor returns, and $\Theta$ contains residual currency returns.

The estimation set is thirteen named currencies: USD, JPY, GBP, EUR, CHF, AUD, CAD, BRL, MXN, PLN, TWD, SGD, and ZAR. The document calls this a twelve-currency estimation universe because the numeraire has identically zero returns and is excluded. This twelve-dimensional specification presumes that the numeraire is one of the listed currencies; another numeraire would require making the dimension convention explicit.

The model uses twelve principal components for twelve nonzero estimation-currency series. Hence it is an exact basis transformation for that estimation universe, not a low-rank truncation of its covariance. Its regularization occurs when mapping the other roughly fifty to sixty total currencies onto the liquid basis and restricting residual covariances. SEK, NOK, and NZD are omitted from the named basis despite trading actively because of their strong similarity to included currencies.

First obtain

$
C_E=Z_EG.
$

Then regress each remaining currency on $G$. With the dimensions defined above, the least-squares exposure formula is

$
Z_O=C_OG^{\top}(GG^{\top})^{-1}.
$

This is a dimensionally corrected expression. Printed equation (16) uses $(G^{\top}G)^{-1}$, which is $T\times T$ and generally singular when $T>12$; it cannot be the stated ordinary least-squares formula. The correction follows directly from minimizing $\|C_O-Z_OG\|_F^2$. A pseudoinverse would be needed if the retained factor rows were not independent. The source does not specify its numerical solver or conditioning threshold.

Stack $Z_E$ and $Z_O$. Impose $\operatorname{Cov}(\Theta)$ diagonal, $\operatorname{Cov}(\Theta,f_q)=0$, and zero covariance between residual currencies and their systematic components. Then

$
V_m=Z\operatorname{Var}(G)Z^{\top}+D_\Theta,
\qquad
\operatorname{Cov}(f_q,c_m)=\operatorname{Cov}(f_q,G)Z^{\top}.
$

The diagonal residual block retains unexplained volatility while discarding unexplained cross-currency and currency-equity correlation. This is a modeling restriction. A residual need not be economically independent merely because its fitted covariance is set to zero. Pegged currencies are additionally coded with zero exposures during their peg; the MYR example explicitly notes this intervention.

## Reported diagnostics

Figures 3-4 compare dense and statistical-model correlations for MYR-PKR and INR-PKR. MYR was pegged until 2005. Before the peg ended, statistical-model zero correlation partly follows mechanically from zero exposure coding. Afterward, the structured model shows smaller and more stable correlations. The distinction matters: pre-peg success cannot be interpreted as an entirely data-driven discovery.

Figures 5-6 average PKR correlations with styles, industries, countries, other non-estimation currencies, and estimation-universe currencies. Both their average magnitudes and time variability generally decline outside the liquid estimation set. Correlations with estimation currencies are preserved more closely and can become slightly more variable. Figure 7 repeats the comparison for the global market factor against currencies: effects are concentrated in currencies outside the liquid core.

Figure 8 counts negative eigenvalues in the composite global-model covariance matrix. Both methods perform worse early in the history, when return histories are insufficient. The dense version continues to exhibit several negative eigenvalues; the statistical version generally has fewer than one on average except at some turbulent times. The note attributes a recurring near-zero negative value to roundoff on the zero-return numeraire direction. Negative eigenvalues are typically of order $10^{-5}$ or smaller. This is a numerical-scale statement in the model's covariance convention, not a universal economically negligible threshold.

No portfolio backtest, realized-risk forecast loss, formal significance test, or independent test-period comparison is reported. The graphs demonstrate changed covariance structure and greater numerical stability. They do not quantify improved portfolio returns or risk forecast calibration.

## Numeraire transformation without refitting the equity factors

Within the additive daily approximation,

$
c^{ij}=c^{iN}-c^{jN}.
$

Define $e_j$ as the unit vector for currency $j$ and $A_j=I_m-\mathbf1_me_j^{\top}$. Then $c^j=A_jc^N$. Hold the old covariance fixed and replace currency exposures by $X_mA_j$, or hold exposures fixed and transform the factor covariance with

$
B_j=\operatorname{diag}(I_q,A_j),\qquad \widehat F=B_jFB_j^{\top}.
$

This makes the transpose and dimensions explicit. The source's description below equation (25) calls the currency transformation's repeated-column matrix $n\times m$; in this multiplication it must be $m\times m$. For ordinary assets with currency exposures summing to one, changing base subtracts the new numeraire return once per asset. Positions with different financing or currency-exposure conventions require checking this condition.

For cumulative returns, the last page instead assumes multiplicative currency carry returns and transitive exchange rates. Under that convention the exact rebasing rule is

$
1+f^{ik}=\frac{1+f^{iN}}{1+f^{kN}}.
$

The last page contains inconsistent superscripts in intermediate interest-rate and exchange-return symbols. The economic requirement is to use the same financing convention in numerator and denominator. Mixing spot-only cumulative returns with carry-adjusted daily factors would not implement the stated transformation. The document leaves complications involving currencies that disappear from a model unresolved.

## Replication inputs and limits

Reconstruction requires timestamped exchange rates with a common closing convention, currency-specific daily risk-free rates, the listed estimation set, a peg calendar, local equity factor returns and exposures, and specific risk. Compute excess currency returns consistently, fit the twelve-dimensional basis, regress other currencies, estimate systematic covariance and diagonal residual variances, then integrate with equity risk and apply any base-currency change through the linear map.

The note does not disclose data vendors, exact sample dates, covariance half-lives, return normalization for PCA, outlier treatment, missing-rate policy, exposure updating frequency, regression weighting, peg-transition rules, or eigenvalue-repair procedure. Those omissions prevent exact reproduction of the figures and vendor forecasts. They also make it inappropriate to supply a particular rolling window or decay parameter as if Axioma reported it.

The main useful result is architectural: regularize weak currency relationships while retaining liquid-currency structure and keeping denomination changes internally consistent. The main failure mode is discarding real residual dependence, especially during devaluations, peg breaks, or coordinated emerging-market stress. Smoother correlations and fewer negative eigenvalues help implementation; they do not remove that economic model risk.
