# Asset Pricing: Time-Series Predictability

David E. Rapach and Guofu Zhou, *Oxford Research Encyclopedia of Economics and Finance*, June 20, 2022. The authors cite their 2013 handbook survey as further reading. This article updates the forecast experiments through 2020 and treats supervised dimension reduction, shrinkage, and elastic-net selection of forecast combinations. [Local PDF](../../Finance/predictability_RapachZhou_2022.pdf) · [DOI](https://doi.org/10.1093/acrefore/9780190625979.013.777)

## Why this matters

In the 1957–2020 monthly experiment, a full 14-predictor regression increases squared forecast error by 8.04% relative to the historical mean. Averaging 14 separately fitted forecasts reduces it by 0.33%, and emphasizing forecasts with lower past errors improves that to 0.39%. The comparison isolates how the same information can help or hurt depending on how coefficients are estimated. Other experiments show where a single common predictor component is too coarse, how to extract components directed at returns, and how to select which forecasts enter a simple average. The portfolio calculations make the effects more meaningful by using the forecast to size an equity allocation under a common risk model.

## Predictability, inference, and the allocation target

Gross excess return predictability can arise from time-varying covariance with the stochastic discount factor. Behavioral models and information frictions can also produce predictive signals. The same positive out-of-sample result can therefore be consistent with different economic mechanisms. The article evaluates realized forecasts against the historical mean, which tests forecast accuracy under a particular protocol.

The variance-ratio example is useful for immediately distinguishing a distributional restriction from a trading rule. For an even sample of length $T$, let $e_t=\Delta p_t-\overline{\Delta p}$. The one-period estimate is $T^{-1}\sum e_t^2$ and the two-period nonoverlapping equivalent is $T^{-1}\sum_{j=1}^{T/2}(e_{2j-1}+e_{2j})^2$. The ratio $J_T$ converges to one under iid Gaussian increments. The article's printed equation (9) has an incorrect centering. The centered statistic is $\sqrt T(J_T-1)\Rightarrow N(0,2)$. Subtracting one leaves $2\sum e_{2j-1}e_{2j}/\sum e_t^2$, which gives the variance-two scale under the iid null. Overlapping horizons and conditional heteroskedasticity require appropriate alternative inference.

The standard predictive regression is $r_{s+1}=\alpha+\beta'x_s+\varepsilon_{s+1}$ for the market excess return. At date $t$, training pairs end with target $r_t$ and forecast evaluation starts at $r_{t+1}$. Persistence of $x$ and correlation of its innovation with $\varepsilon$ can bias a finite-sample OLS slope and invalidate ordinary inference. The article discusses persistence-robust tests and compares a contemporaneous market regression's high explanatory fit with the much smaller forecastable component in one-step returns.

Use the expanding historical mean $\bar r_t$ as the benchmark and calculate

$
R_{\rm OS}^2
=1-\frac{\sum_t(r_{t+1}-\hat r_{t+1\mid t})^2}
{\sum_t(r_{t+1}-\bar r_t)^2}.
$

The Clark–West comparison corrects for the extra parameter noise from a larger nested model. With benchmark error $e_{0t}$ and competing error $e_{1t}$, form $d_t=e_{0t}^2-e_{1t}^2+(\bar r_t-\hat r_{t+1\mid t})^2$ and test whether the mean is positive with appropriate sampling uncertainty. Report both the realized loss difference and the adjusted test. The adjustment neither changes realized forecast errors nor controls multiplicity across many tried models. For an expansion or recession subset, compute both numerator and denominator on that subset. The whole-sample statistic weights regimes by benchmark squared loss, not simply by the number of months.

For the allocation comparison, use forecast weight $w_t=\operatorname{clip}(\hat r_{t+1\mid t}/(\gamma\hat v_{t+1\mid t}),-0.5,1.5)$. Take $\gamma=5$ in Table 1 and estimate $\hat v$ by the previous 60 realized monthly excess returns. The same variance and weight bounds apply to the benchmark-mean rule. Realized portfolio return is $r_{f,t+1}+w_t r_{t+1}$ and monthly certainty equivalent is $\overline r_p-\gamma\widehat{\operatorname{Var}}(r_p)/2$. Annualize the difference against the benchmark in the same units. A realized improvement is conditional on the specified risk aversion, constraints, and risk model. A live implementation should additionally account for turnover, financing at leverage, and any spread or borrowing constraints. [PDF pp. 2–10 and 34](../../Finance/predictability_RapachZhou_2022.pdf#page=2)

## Combination forecasts with updated fundamental data

Table 1 starts its training data in December 1926 and evaluates January 1957–December 2020, 768 monthly forecasts. For each predictor, estimate a separate intercept and slope using an expanding window and generate $\hat r^{(j)}_{t+1\mid t}$. Use the unweighted mean of these forecasts in C-Mean. With complete aligned inputs its representation is a common rolling intercept given by the historical mean plus the sum of centered predictor values times $1/N$ times the respective univariate slopes. The method uses univariate covariances and shrinks the aggregate contribution. Fitting the variables jointly can increase estimation noise when valuation and interest-rate predictors are correlated. The DMSFE version computes inverse discounted historical mean squared loss weights, normalized to sum to one. Starting losses must come from a genuine holdout or archived chronological one-step forecasts. For losses through $t$, one implementation uses $L_{jt}=\sum_{s\le t}\delta^{t-s}(r_s-\hat r^{(j)}_{s\mid s-1})^2$ over the available holdout and weights proportional to $L_{jt}^{-1}$. Confirm the precise discount and initialization against the 2010 paper before claiming exact reproduction of DMSFE. The article refers there for details.

The fundamental panel includes log dividend-price, log dividend yield with lagged price, log earnings-price, log dividend payout, monthly squared daily returns summed, Dow book-to-market, NYSE net equity expansion, Treasury bill yield, long government yield and return, term spread, corporate default yield and return spreads, and CPI inflation. Lag inflation an additional month in the forecast equation to reflect the release delay. The valuation ratios use trailing 12-month dividend or earnings sums. Keep monthly flow definitions and index timestamps consistent across sites and data vintages.

Only Treasury bill yield (0.21%) and term spread (0.02%) have positive overall $R_{\rm OS}^2$ among the 14 individual forecasts. The full joint OLS model has −8.04%. C-Mean and DMSFE yield 0.33% and 0.39%, both with reported 5% Clark–West significance, and annualized certainty-equivalent gains of 104 and 127 bps. Relative to the historical mean, their gains during realized recessions are 513 and 674 bps, versus 31 and 30 bps in expansions. These are separate evaluations of the same chronological forecasts with retrospective business-cycle dates. A trading rule conditional on the current state would require real-time indicators and a prior policy. [PDF pp. 10–16 and 34, Table 1](../../Finance/predictability_RapachZhou_2022.pdf#page=10)

## Principal components and partial least squares

At forecast origin $t$, standardize predictor columns with training means and standard deviations, compute the leading eigenvectors of the training correlation matrix, and form training and new-data scores in this same basis. Regress the historical target on the scores. The article's principal component regression (PCR) includes up to four components and chooses the number by training adjusted $R^2$, re-evaluating the choice with data available at forecast formation. It joins the 14 fundamental series with 14 binary technical measures. The volume and price families each use short windows 1, 2, or 3 and long windows 9 or 12. Two momentum indicators compare current with 9- and 12-month lagged prices. The volume family applies its moving-average comparison to on-balance volume. The updated technical panel uses the modified RVOL measure in place of SVAR. The starting data are December 1950, and forecasts are evaluated from January 1966 to December 2020, or 660 months. Table 2's full-sample PCR $R_{\rm OS}^2$ is 1.19%. It is −2.07% in expansions and 9.14% in recessions. The best displayed individual technical value is 0.43% overall, tied by MA(2,12) and VOL(3,12). Check the source Neely et al. article for exact indicator definitions, especially volume treatment and tie conventions.

PLS extracts a direction with the target in mind. For centered target $y$ and standardized training matrix $X$, single-component PLS forms $a=X'y/T$, $u=Xa$, and predicts via a regression of $y$ on $u$. The direction maximizes squared sample covariance between the component and target over unit-length weights. This is different from maximizing the component's own variance. To iterate, after extracting a score $u_j$ from residual predictor matrix $X_{j-1}$, set $p_j=X_{j-1}'u_j/(u_j'u_j)$ and update $X_j=X_{j-1}-u_jp_j'$. For a new standardized row apply the same transformation at each stage and add each fitted score contribution to the target mean. Cap the number of components and avoid unstable steps when the score variance is nearly zero. Centering, scaling, covariance estimation and deflation all belong inside the date-$t$ fit.

For sentiment the article updates Huang et al. (2015). Six proxies measure closed-end fund discounts, turnover, IPO count, IPO initial returns, dividend premium, and the equity share in new issues. The forecast period is January 1985–December 2020. The first principal component yields −0.10% $R_{\rm OS}^2$, C-Mean yields 0.50%, and one-component PLS yields 1.00%, with reported 1% significance for the latter two. The comparison illustrates how correlated variation among predictors can differ from the direction that forecasts returns. [PDF pp. 16–22 and 34, Table 2](../../Finance/predictability_RapachZhou_2022.pdf#page=16)

## Elastic net and selection of forecast inputs

For centered training target and standardized predictors, fit an elastic net by minimizing

$
\frac{1}{2}\lVert y-Xb\rVert^2+
\lambda\left[\delta\lVert b\rVert_1+
\frac{1-\delta}{2}\lVert b\rVert^2\right].
$

This uses a half-squared-loss convention, so match penalty scaling when reproducing equation (41) or translating to software that divides loss by training size. LASSO uses $\delta=1$ and gives a univariate soft-threshold update $\hat b=\operatorname{sign}(x'y)(|x'y|-\lambda)_+/(x'x)$. Ridge uses $\delta=0$ and regularizes the normal matrix. Elastic net fits correlated groups with more stability than a pure sparsity penalty can provide. Tune on chronological splits or with a specified information criterion. A shuffled cross-validation used within a forecast origin can modify the model chosen under dependence. Never use evaluation-period outcomes from later forecast origins to tune the model.

The combined elastic-net method (C-ENet) regularizes at the **forecast** layer. First preserve genuinely out-of-sample univariate forecasts $\hat r^{(j)}_{s\mid s-1}$ from earlier forecast origins. Regress the corresponding realized $r_s$ on that archive with an intercept and nonnegative elastic-net coefficients, through $s=t$. Use the positive-coefficient set $\mathcal S_t$ for selection. For the next forecast take

$
\hat r_{t+1\mid t}^{\rm CEN}
=\frac{1}{|\mathcal S_t|}\sum_{j\in\mathcal S_t}
\hat r^{(j)}_{t+1\mid t}.
$

The estimated coefficient sizes set the support and each retained forecast receives the same final weight. If the support is empty, predefine a fallback such as the historical mean and report how often it occurs. The article gives the algorithm and nonnegativity restriction but does not supply every hyperparameter and sample split of the underlying experiment.

For the cited 12-variable 1957–2018 experiment, C-Mean delivers 1.11% $R_{\rm OS}^2$ and C-ENet delivers 2.12%, with 375 bps annualized certainty-equivalent gain for C-ENet. In Dong et al.'s separate 100-anomaly experiment, reported $R_{\rm OS}^2$ is 1.25% for PCR, 2.06% for PLS, 2.03% for direct elastic net and 2.81% for C-ENet. Their reported annualized gains are 328, 638, 626, and 606 bps respectively. The ranking changes with the loss function. Those results use different predictors and dates from Tables 1 and 2, which limits comparisons across the experiments. For a common-sample comparison fix inputs and variance forecast, recreate historical-mean, combination, PCR, PLS, direct elastic net and forecast-selection predictions in a single expanding loop, and report the model-selection history alongside statistical and economic loss. [PDF pp. 22–28 and 34](../../Finance/predictability_RapachZhou_2022.pdf#page=22)
