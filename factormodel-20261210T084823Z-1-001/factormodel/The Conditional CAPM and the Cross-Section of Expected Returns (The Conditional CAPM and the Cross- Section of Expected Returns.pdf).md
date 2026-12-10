# The Conditional CAPM and the Cross-Section of Expected Returns

Ravi Jagannathan and Zhenyu Wang. *Journal of Finance* 51(1), 1996, pp. 3–53. [Library PDF](../../Finance/The%20Conditional%20CAPM%20and%20the%20Cross-%20Section%20of%20Expected%20Returns.pdf) · [Journal DOI](https://doi.org/10.1111/j.1540-6261.1996.tb05201.x) · [University of Houston copy](https://www.bauer.uh.edu/rsusmel/phd/Jagannathan_Wang_JF_1996.pdf)

## Why this matters

A stock's average beta can be a poor measure of its long-run risk premium if its exposure is concentrated in months when investors demand unusually high compensation for market risk. Jagannathan and Wang show how this interaction can produce multiple unconditional betas even when the market beta is the only priced exposure conditional on investors' information. They also test what happens when one adds a human-capital proxy to the market portfolio. These are separate explanations for the static stock-index CAPM's weak fit.

The paper gives an implementable benchmark for asking whether a size effect survives economically motivated exposures. On 100 size–beta portfolios, adding the credit-spread and labor exposures increases cross-sectional fit from 1.35% to 55.21% and raises the specification-test p-value from 0.22% to 19.38%. The market slope is weak even in the expanded model and the zero-beta rate is high. This is evidence on unconditional implications for a particular asset span and market proxy. A direct test of conditional pricing would require richer information about changing betas, risk premia, and the return on aggregate wealth.

## Conditional beta and long-run premia

Write $R_{it}$ for gross asset returns, $R_{mt}$ for gross returns on aggregate wealth, and $\mathcal I_{t-1}$ for the information shared by investors. The model assumes
$
E[R_{it}\mid\mathcal I_{t-1}]=q_{t-1}+p_{t-1}\beta_{i,t-1},\qquad
\beta_{i,t-1}=\frac{\operatorname{Cov}(R_{it},R_{mt}\mid\mathcal I_{t-1})}
 {\operatorname{Var}(R_{mt}\mid\mathcal I_{t-1})}.
$
Here $q$ is the conditional zero-beta return and $p=E[R_m\mid\mathcal I]-q$ is the conditional premium. The use of a Black zero-beta return avoids assuming access to riskless borrowing at the T-bill rate. The maintained model also abstracts from intertemporal hedge demands that would appear as additional conditional betas in an ICAPM. See pp. 7–10, equations (2)–(13).

Average the relation over dates and project the conditional beta on the conditional premium. Let $\bar\beta_i=E[\beta_{i,t-1}]$, $\bar p=E[p_{t-1}]$, and $\theta_i=\operatorname{Cov}(\beta_{i,t-1},p_{t-1})/\operatorname{Var}(p_{t-1})$. Then
$
\begin{aligned}
\beta_{i,t-1}&=\bar\beta_i+\theta_i(p_{t-1}-\bar p)+\eta_{i,t-1},\\
E[R_{it}]&=E[q_{t-1}]+\bar p\,\bar\beta_i+
 \operatorname{Var}(p_{t-1})\,\theta_i .
\end{aligned}
$
The residual beta $\eta$ is mean zero and orthogonal to $p$ by projection. Only the direction of beta movement associated with the market premium affects the pricing relation. Dispersion in rolling beta alone gives no test of this mechanism. In the authors' two-date example, the market premia are 10% and 20%. A stock with betas 0.5 and 1.25 earns mean excess return 15%, as does a stock with betas 1.5 and 0.75. The two mean betas are 0.875 and 1.125. The product expectation gives the same premium because each stock loads differently in the high-price-of-risk state.

The econometric basis replaces $\bar\beta_i,\theta_i$ by two unconditional quantities. Let $b_{im}=\operatorname{Cov}(R_i,R_m)/\operatorname{Var}(R_m)$ and $b_{ip}=\operatorname{Cov}(R_i,p)/\operatorname{Var}(p)$. To see the conditions for the replacement, write
$
R_{it}=q_{t-1}+(R_{mt}-q_{t-1})\beta_{i,t-1}+\epsilon_{it}.
$
By construction $\epsilon_i$ has conditional mean zero and is orthogonal to the market return. In Appendix A, the residual beta appears in the market covariance through $E[\eta_i(v+p^2+pq)]$, where $v=\operatorname{Var}(R_m\mid\mathcal I)$, and in the premium covariance through $E[\eta_i p^2]$. Assumption 3 imposes zero expectations for the three terms $\eta_i v,\eta_i p^2,\eta_i pq$. This gives an affine map from $(\bar\beta_i,\theta_i)$ to $(b_{im},b_{ip})$. If the two unconditional betas vary in independently identifiable directions across assets, its $2\times 2$ slope matrix is invertible and unconditional expected returns are affine in the two betas. If $\theta_i$ is an affine function of $\bar\beta_i$ across assets, the unconditional one-beta case can obtain despite changing conditional betas. The theoretical $\theta_i$ and the observed return-on-spread regression slope are distinct objects.

## Proxy construction and test portfolios

The first proxy assumes $p_{t-1}$ is affine in the lagged yield difference between Baa and Aaa corporate bonds. The premium beta can then be replaced by a return covariance with the lagged spread divided by the spread variance, with its scaling absorbed into the fitted cross-sectional coefficient. The lagged yield spread is a predetermined instrument for changing prices of risk. Its role differs from the return of a traded credit portfolio.

For the market return, assume $R_{mt}$ is affine in the contemporaneous CRSP value-weighted equity index and a proxy $Y_{Lt}$ for human-capital returns. Wages and salaries account for roughly 63% of monthly personal income in the 1959–1992 comparison, compared with under 3% for dividends. This motivates allowing a source of wealth outside listed equity. The income-flow shares do not identify the weights on wealth returns. For motivation, a constant human-capital discount rate and an AR(1) labor-income level make the present value of future labor income affine in current income. At the special proportional case, the human-capital capital gain follows income growth. Time-varying discount rates or richer labor-income dynamics can break the connection. In the empirical proxy, aggregate labor income is personal income less dividend income, with a population adjustment. For a month-$t$ stock return, the authors use the gross growth ratio
$
Y_{Lt}=\frac{L_{t-1}+L_{t-2}}{L_{t-2}+L_{t-3}},
$
where $L_s$ is monthly per capita labor income. The one-month lag represents availability and the two-month moving average reduces measurement noise. Contemporary replication requires checking historical release vintages, since a fixed lag does not remove subsequent revisions. The sources are Federal Reserve Bulletin Table 1.35 for the yields and NIPA Table 2.2 for income and population. See pp. 11–15, 21–23.

Use nonfinancial NYSE and AMEX common stocks in CRSP. Each June from 1963, sort by market equity into ten groups. Estimate each stock's pre-ranking beta against the monthly CRSP value-weighted index using 24–60 prior months. Within each size group, sort on the pre-ranking betas into ten bins. Equal-weight stocks within each cell for the following twelve calendar months. The resulting panel spans July 1963 to December 1990, a total of 330 monthly observations for 100 portfolios. The authors avoid requiring COMPUSTAT coverage, which they regard as a possible source of selection bias. They compare with book-to-market factor exposure but do not directly sort these tests on book-to-market characteristics. A parallel five-by-five exercise gave qualitatively similar results. See pp. 18–21 and 34, Table I.

The post-ranking exposures entering the model use the entire 330-month sample. For each portfolio $i$, regress its return separately on each factor plus an intercept. The size characteristic is the time average of the portfolio's mean of individual log market caps in millions of dollars. Table I's displayed premium beta and labor beta residualize across portfolios to illustrate variation beyond the earlier columns. Use raw univariate slopes for the pricing regressions. Table I reports means from 0.51% to 1.71% per month, equity-index betas from 0.57 to 1.70, and log-size values from 2.34 to 8.26. The pronounced cross-size return differences alongside dispersion in post-ranking beta make this more informative than a simple size sort.

## Cross-sectional and stochastic discount factor tests

Fit $\bar R_i=c_0+c_M\widehat b_{iM}+c_P\widehat b_{iP}+c_L\widehat b_{iL}$, with and without log size. Dropping columns gives the three nested versions in Table II. Regress each month's cross-section on the same matrix $\widehat X$ of exposures and characteristics, then average the slope estimates as in Fama–MacBeth. These averages equal the slopes from a regression of mean returns because the design is fixed.

The conventional variance across monthly slopes ignores estimated first-pass covariances. Appendix B derives a Shanken-style correction for separate simple regressions. Let $P_X=(X^\top X)^{-1}X^\top$, $\omega_{kl}=\operatorname{Cov}(Y_k,Y_l)$, and $\Sigma_{kl}$ be the cross-asset covariance of the residual vectors from the separate regressions on factors $k$ and $l$. Let $c_k$ be the risk price on the $k$th beta, excluding characteristics. The addition to the asymptotic covariance of $\sqrt T(\widehat c-c)$ is
$
W=P_X\left[\sum_{k,l} c_kc_l\frac{\omega_{kl}}{\omega_{kk}\omega_{ll}}\Sigma_{kl}\right]P_X^\top .
$
Use sample analogues and divide the corrected asymptotic covariance by $T$ for coefficient standard errors. The theorem imposes conditional mean and covariance restrictions on proxy regression errors and a covariance limit. A modern joint-moment HAC or time-series block bootstrap should carry both passes, spanning each cross-section at a date. Reporting the published correction first makes it possible to assess changes in inference due to the estimator.

The alternative test prices gross returns via a linear affine SDF, $E[R_t d_t]=\mathbf 1$ with $d_t=\delta^\top Y_t$ and $Y_t$ now including a constant. This follows by writing the beta-pricing relation as $E[R_i]=c_0+\operatorname{Cov}(R_i,Y_{-0})^\top q_Y$ with $[q_Y]_k=c_k/\operatorname{Var}(Y_k)$, and rearranging to $E[R_i(1-q_Y^\top(Y_{-0}-E[Y_{-0}]))]=c_0$. Gross-return units are essential in the pricing moments. The sample implementation uses $D=T^{-1}\sum R_t Y_t^\top$, $G=T^{-1}\sum R_tR_t^\top$, and $\widehat m(\delta)=D\delta-\mathbf 1$:
$
\widehat\delta=(D^\top G^{-1}D)^{-1}D^\top G^{-1}\mathbf 1,\qquad
\widehat{\mathrm{HJ}}=\sqrt{\widehat m(\widehat\delta)^\top G^{-1}\widehat m(\widehat\delta)} .
$
Hansen–Jagannathan weighting fixes the metric across SDFs on the same test assets. For a unit-second-moment payoff $x^\top R_t$, the worst absolute pricing error occurs along $x\propto G^{-1}\widehat m$. This follows by maximizing the linear pricing error subject to $x^\top Gx=1$. The result is invariant under an invertible transformation of the asset basis. Cross-sectional OLS $R^2$ can change under the same transformation even when the priced span is identical. Appendix B gives an example in which it falls from 95% to zero. The HJ metric itself also depends on the chosen asset span.

Appendix C obtains the reference law by projecting moment estimation error onto the complement of the fitted SDF directions in the HJ metric. With $W_G=G^{-1}$ and $M=I-D(D^\top W_GD)^{-1}D^\top W_G$, use the nonzero eigenvalues of $\Omega^{1/2}M^\top W_GM\Omega^{1/2}$, where $\Omega$ is the asymptotic moment covariance and its square root is symmetric. Simulate weighted independent $\chi^2_1$ draws with these eigenvalues, and compare the upper tail to $T\widehat{\mathrm{HJ}}^2$. With a general HJ weight the basic $\chi^2_{N-K}$ reference distribution is inappropriate. Use consistent covariance estimates under the dependence assumptions chosen for replication and document their numerical rank, estimation bandwidth, and simulation settings.

## Empirical results

Table II, pp. 22–23, reports these gross-return comparisons. The last column gives the corrected size t-statistic from the specification augmented with log size.

| Betas in baseline | Cross-sectional $R^2$ | HJ distance | HJ p-value | Residual size t-statistic |
|---|---:|---:|---:|---:|
| Equity index | 1.35% | 0.6548 | 0.22% | -2.30 |
| Equity index and premium | 29.32% | 0.6425 | 0.98% | -1.84 |
| Equity index and labor | 30.46% | 0.6422 | 1.94% | -2.11 |
| Equity index, premium, and labor | 55.21% | 0.6184 | 19.38% | -1.30 |

In the premium–labor model, $c_M=-0.40$, $c_P=0.34$, and $c_L=0.22$ in the table's units. The respective corrected t-statistics are $-0.88$, $2.48$, and $1.73$. Thus the positive labor coefficient loses 5% significance when estimated beta error is accounted for, while the spread coefficient remains significant. For the affine SDF's premium and labor loadings the HJ-GMM tests report p-values of 0.20% and 0.33% respectively. Adding size still lifts raw $R^2$ to 64.73%, but the corrected p-value for the size slope is 19.29%, so the improvement in fit does not translate to strong evidence on a separate size effect. Figures 1–4, pp. 26–29, show nearly horizontal fitted returns for the equity-only CAPM, broad dispersion in fits around the diagonal for the premium–labor model, and comparatively similar scatter after adding size.

Table III compares an equity index plus four Chen–Roll–Ross-style factors, namely a term return spread, credit return spread, industrial production growth, and inflation changes. That specification gives $R^2=38.96\%$, HJ 0.6529 and p-value 0.16%. Adding the four factors to the premium–labor model yields 57.87%, distance 0.6152, and p-value 22.06%. None of those four incremental slopes is individually significant. The authors' UPR and inflation inputs are approximations to the earlier study's series.

Table IV compares an equity-index beta plus SMB and HML. It has similar cross-sectional fit, $R^2=55.12\%$, but HJ distance 0.6432 and p-value 0.65%. Adding both factors to the proposed model lifts in-sample $R^2$ to 64.04% and yields HJ distance 0.6123, while the corrected individual CSR p-values for SMB and HML are 49.49% and 46.11%. This is suggestive of overlapping explanatory content in the 100 portfolios. It cannot establish which factors represent aggregate risks, or rule out performance differences on portfolios selected to vary book-to-market.

For Table V, subtract the T-bill return from the test portfolios. Retain the gross equity market index and the original macro factors for the premium–labor model. Use the market's excess return in the Fama–French comparison. The estimated CSR intercepts are 0.79% and 0.86% per month with corrected t-statistics of 2.66 and 3.71. The accompanying text on p. 34 describes the intercept as exceeding 1% per month, whereas the displayed excess-return estimates are below that threshold. Both readings indicate a large discrepancy from zero. The excess-payoff HJ exercise gives distances of 0.1443 and 0.5348, with p-values of 96.49% and 26.48%. These distances use different payoffs and moment normalization from the gross-return specification, so compare them within Table V. The excess-payoff test omits pricing the T-bill itself.

## Replication and interpretation

Start by reproducing Table I's ranges before fitting the second pass. Align portfolio and release windows separately, use stable formation dates, and document delisting handling, data-vintage choices, and any missing histories. Recreate the four Table II columns and both weighting metrics, then repeat with the size control and on the 25 portfolios. Check that basis transformations preserve HJ distance and can change OLS fit. For gross and excess moments, keep return scales and pricing targets explicit. The article's first-page footnote identifies an original data and Fortran archive at the University of Minnesota FTP path. The article does not provide modern database identifiers or a full release-vintage protocol.

The return on aggregate wealth remains latent. The inference relies jointly on the conditional CAPM, stationarity, the auxiliary orthogonality in Appendix A, and the chosen spread and labor proxies. The reported nonrejection applies to the estimated unconditional restrictions in this sample. The simple regressions and all-month exposures are appropriate for the historical pricing test but would require point-in-time estimation for a predictive trading experiment. The portfolio design also limits power and economic scope. A specification can fit historical size–beta portfolios and still miss large zero-investment pricing spreads or other economically relevant payoffs. The paper's method provides a way to measure these differences while making the connection to the timing of risk exposures explicit.
