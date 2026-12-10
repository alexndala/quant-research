# Variable Selection in Predictive Regressions

Serena Ng, Chapter 14 in *Handbook of Economic Forecasting*, Volume 2B (2013), 753–789. DOI 10.1016/B978-0-444-62731-5.00014-2. [Source PDF](<../../Finance/ModelSelection_Ng_2006.pdf>). Despite the filename, the supplied document is the 2013 chapter, with references and software information extending beyond 2006. Its 38 PDF pages include a section-divider page. References below use printed chapter pages.

## Why this matters

Selecting the true variables and producing the best forecast are different objectives. A procedure can identify the correct finite model with probability approaching one and still incur high prediction risk around weak signals. Conversely, a forecast can benefit from retaining variables that a consistent support-selection procedure would eventually discard. Ng develops this distinction across information criteria, shrinkage, factor extraction, and constructed predictors.

The chapter's contribution is an organized comparison of methods and their assumptions, supplemented by Monte Carlo risk curves. It does not introduce one universally preferred selector or establish an investment anomaly. For quantitative researchers, it explains why a clean-looking sparse model is not sufficient evidence of good prediction, why the dimension of a factor model is not automatically the appropriate dimension of a forecasting equation, and why choosing predictors using the target can create another estimation problem.

The practical message is conditional on data structure. Sparse direct effects suggest selection or regularization; diffuse predictive information in a highly correlated panel may favor factors or other low-dimensional combinations. The selection method itself restricts the candidate models. Comparing two tuning rules without matching their candidate sets can confound regularization quality with search flexibility.

## Forecasting setup and objectives

Write the regression as

$
Y=W\alpha+X\beta+\varepsilon,
$

where $Y$ has $T$ observations, $W$ contains $M$ mandatory regressors, and $X$ contains $N$ optional predictors. Mandatory variables can include an intercept, lags, and intervention controls. Optional variables are predetermined for the forecast horizon. Forecast notation suppresses the horizon in much of the chapter; a prospective implementation must align predictors with the date on which they were available.

The source demeans variables and scales regressor columns to unit sum of squares. This differs from unit sample variance by a factor involving $T$. Penalty values cannot be carried between these normalizations without adjustment. In a live exercise, means and scales must be estimated on training observations only and then applied to validation or forecast data.

Ordinary least squares is $\widehat\delta=(Z^TZ)^{-1}Z^TY$, with $Z=[W,X]$, when the design has full column rank. If $Z=UDV^T$, then

$
\widehat\delta_{LS}=\sum_j\frac{u_j^TY}{d_j}v_j,\qquad
\widehat Y_{LS}=UU^TY.
$

Small singular values amplify coefficient noise. A good training fit can therefore coexist with unstable extrapolation. When the design is rank deficient or the number of parameters exceeds the sample size, the ordinary inverse is unavailable; this does not imply that penalized regression is unavailable.

A sparse model has relatively few nonzero coefficients in the original predictor coordinates. A dense model can have many small effects, potentially organized by a factor structure. Sparsity is basis-dependent: a dense regression on observed series can be sparse in latent factors, and a sparse factor forecast can imply dense observed-variable coefficients.

The chapter distinguishes consistent selection, $P(\widehat m=m_0)\to1$, from asymptotic loss efficiency, $L_T(\widehat m)/\inf_mL_T(m)\to1$. Both differ from consistent estimation of the conditional mean. Pointwise statements fix the true coefficients while increasing $T$; uniform or minimax comparisons also examine difficult coefficients near the boundary between models. Weak signals are precisely where selection discontinuities can matter most.

The discussion assumes a linear predictive framework with white-noise regression errors for its initial formulas. Macro data, overlapping multi-period outcomes, and estimated factors require additional dependence and generated-regressor adjustments. Statistical prediction loss is not automatically an economic utility or after-cost portfolio criterion.

## Information criteria and ordered models

For a fitted model containing $p$ parameters, the generic criterion is

$
IC(p)=\log(SSR_p/T)+\frac{pC_T}{T}.
$

AIC uses $C_T=2$, BIC uses $C_T=\log T$. Count the intercept and mandatory regressors consistently. A shared mandatory component adds a common penalty across models, but changes in effective sample length or likelihood conventions can still change rankings.

Mallows' criterion is $C_p=SSR_p/\widehat\sigma^2-T+2p$, with an appropriate estimate of the noise variance. Its classic justification relies on fixed-design, homoskedastic assumptions. The chapter discusses extensions, but the unmodified expression is not a universal unbiased estimate under every serially dependent design.

For an autoregression with an intercept and $p$ lags, the final-prediction-error expression uses the ratio $(T+p+1)/(T-p-1)$ multiplying the residual variance. AIC and related prediction criteria arise from approximating the optimism of training fit. BIC's stronger growing penalty favors parsimonious finite models under the corresponding identification and regularity assumptions.

One implementation requirement is unusually consequential: fit every lag order on the same observations, dropping the maximum permitted lag from all regressions. Otherwise the goodness-of-fit component changes partly because the sample changes. Selecting an AR order with different start dates for different orders does not reproduce the intended criterion comparison.

A general-to-specific sequence starts at the maximum lag and drops insignificant terminal lags until the last retained lag is significant. An ordered lag search is computationally small. Arbitrary subset selection among $N$ predictors requires up to $2^N$ candidate regressions; at $N=20$, that is 1,048,576. Stepwise paths reduce computation but may miss the globally best subset.

Hard inclusion decisions can change abruptly when data or the candidate list change slightly, producing the chapter's coefficient-instability problem. A selected model's conventional standard errors also condition on a selection event they generally ignore. A predictor appearing after a stepwise search should not be assigned the same inferential interpretation as a prespecified coefficient.

In a local nested Gaussian comparison, adding one parameter is approximately favored when its squared t statistic exceeds $C_T$. The equivalent absolute t threshold is therefore $\sqrt{C_T}$. The printed discussion's mapping of a two-sided 5% test to $C_T=1.96$ is inconsistent with that relationship: the penalty is approximately $1.96^2$, while 1.96 is the t threshold. Matching test and criterion conventions is necessary before reproducing a selection path.

The chapter also reviews misspecification-aware penalties. Takeuchi's information criterion replaces parameter count by a trace involving expected negative Hessian and score covariance; when information equality holds, that trace reduces to the parameter count. Near cancellation or poor identification can make the effective complexity differ from nominal dimension. The substantive point is that the optimism penalty should reflect estimation uncertainty, not merely how many columns were typed into a regression.

AIC's prediction-efficiency results and BIC's consistency results concern different asymptotic experiments. They do not support a blanket rule that one criterion is always right for finance. An infinite-order process approximated by finite regressions is different from a finite model with strong coefficients and a candidate set containing the truth. Forecasting on the same time-series realization also differs from predicting an independent draw.

## Ridge, LASSO, and elastic net

Ridge solves squared error plus $\lambda\|\delta\|_2^2$, giving

$
\widehat\delta_R=(Z^TZ+\lambda I)^{-1}Z^TY
=\sum_j\frac{d_j^2}{d_j^2+\lambda}\frac{u_j^TY}{d_j}v_j.
$

This shrinks the ill-conditioned directions most. For $\lambda>0$, the penalized matrix is invertible even if the number of columns exceeds $T$. A sentence in the chapter suggesting ridge has a high-dimensional feasibility problem should not be reproduced as an algorithmic limitation; the ordinary unpenalized inverse is the problematic object. Ridge generally retains all variables, so it reduces variance without identifying a sparse support.

Mandatory coefficients can be exempted from the penalty. For LASSO, the objective is

$
\min_{\alpha,\beta}\frac12\|Y-W\alpha-X\beta\|_2^2+\lambda\|\beta\|_1.
$

Let $M_W=I-W(W^TW)^{-1}W^T$. Residualizing both $Y$ and $X$ against $W$ reduces the problem to penalized regression on $\widetilde Y=M_WY$ and $\widetilde X=M_WX$, after which recover $\alpha$ by regressing $Y-X\widehat\beta$ on $W$. Scaling after residualization changes the relative penalties, so a reproducer must specify which convention was used.

The optimality conditions are

$
\widetilde X_j^T(\widetilde Y-\widetilde X\widehat\beta)
=\lambda\operatorname{sign}(\widehat\beta_j)
$

for active coefficients, and absolute residual correlation at most $\lambda$ for inactive coefficients. These provide a useful numerical convergence check, stronger than merely stopping after a fixed number of iterations.

For a unit-norm single predictor, soft thresholding is $S(z,\lambda)=\operatorname{sign}(z)(|z|-\lambda)_+$. The absolute value is necessary: the chapter's printed single-variable formula omits it and would mishandle negative coefficients. In coordinate descent, update

$
\beta_j\leftarrow
\frac{S\!\left(X_j^T\{Y-\sum_{k\ne j}X_k\beta_k\},\lambda\right)}{X_j^TX_j}.
$

Cycle until the objective and optimality residuals converge, using the appropriate residualized data when mandatory regressors are present. A loss divided by $T$ requires a correspondingly rescaled penalty. The entire LASSO path is piecewise linear under the usual squared-loss setup; warm starts improve computation along a penalty grid.

The elastic-net objective combines $\lambda_1\|\beta\|_1$ with $\lambda_2\|\beta\|_2^2$. The second term makes the objective strictly convex in penalized coefficients and tends to stabilize correlated groups. Under the displayed half-squared-loss convention, a direct coordinate implementation adds $2\lambda_2$ to the coordinate denominator. This explicit normalization avoids ambiguity from augmented-data formulas that use different factors of two.

LASSO can choose one member of a strongly correlated group and omit others; support can be unstable even while predictions are similar. Elastic net can improve grouping, but choosing a group is not evidence that every member has an independently identified causal effect. The chapter's discussion is about prediction and coefficient selection, not causal identification.

## Stagewise paths, LAR, and support recovery

Forward stagewise regression initializes residuals at $Y$ and coefficients at zero. Select the predictor with largest absolute residual correlation, move its coefficient a small distance in the correlation's sign, update residuals, and repeat. Early stopping is its regularization parameter. Running to full residual orthogonality removes much of the intended regularization.

Least angle regression moves jointly along an equiangular direction after another predictor reaches the same absolute residual correlation as the active set. Ordinary LAR and LASSO paths are not identical. The LASSO modification removes a variable when its coefficient crosses zero, then updates the active direction. Forward stagewise paths impose further directional restrictions. Calling all three algorithms LASSO without these distinctions can produce different selected models.

Support recovery requires more than small prediction error. Conditions such as an irrepresentable or neighborhood-stability restriction limit how closely irrelevant variables can mimic the relevant set. A penalty selected for lowest forecast error may retain false positives. The chapter therefore warns against using prediction-optimal tuning as a support-consistency guarantee.

Adaptive LASSO uses variable-specific positive weights in the absolute penalty. The implementation needs an initial estimator, a transformation of its magnitudes into nonnegative weights, and regularization of zero initial coefficients. The brief chapter description does not specify those details fully; using signed initial coefficients directly as penalty weights would not define the intended convex weighted penalty. Post-LASSO OLS refits the selected predictors to remove shrinkage bias, provided the selected design is estimable. Its rate results are conditional on the cited sparse-model assumptions, not a universal improvement for every realized sample.

The oracle property concerns asymptotic identification and estimation as if the relevant model were known. It does not mean finite-sample post-selection uncertainty vanishes, nor does it settle minimax prediction behavior near small coefficients. This distinction links the regularization section back to the AIC–BIC dilemma.

## Principal components and factors

For $X=UDV^T$, principal-component scores are $XV=UD$. Regressing on the first $r$ scores gives the original-coordinate coefficient vector

$
\widehat\beta_{PCR}=V_rD_r^{-1}U_r^TY,
\qquad\widehat Y_{PCR}=U_rU_r^TY.
$

The score-coordinate coefficient is instead $D_r^{-1}U_r^TY$. The chapter's notation sometimes combines these dimensions; the distinction above is needed for implementing an out-of-sample prediction with original predictors. Ridge continuously shrinks singular directions, while PCR retains selected directions fully and discards others.

A factor interpretation writes $x_{it}=\lambda_i^TF_t+e_{it}$. Strong pervasive factors have eigenvalues growing with $N$, while idiosyncratic dependence remains suitably weak. Factor estimates identify a space up to rotation, not uniquely named economic factors. With normalization $\widehat F=\sqrt T U_r$, a regression on factors reproduces the same fitted projection as PCR when lag and mandatory-regressor specifications agree.

The number $r_X$ of pervasive factors in the predictor panel and the number $r_Y$ useful for forecasting a target are distinct. A high-variance common factor can explain much of $X$ while predicting little of $Y$. Conversely, predictive variation can lie in directions that are not among the largest principal components. Selecting the panel's factor dimension alone does not solve target prediction.

When the predictor panel also contains effects of observed controls $W_X$, the chapter describes alternating estimation. Initialize the residual panel, compute its leading factors and loadings, estimate the coefficients on $W_X$ after removing the factor space, subtract those fitted effects, and repeat until convergence. Finally regress the target on mandatory regressors and candidate factors. Identification, factor normalization, a convergence criterion, and a maximum iteration count must be specified; the chapter does not give a numerical tolerance.

Estimated factors are generated regressors. Under strong-factor asymptotics and sufficiently rapid growth of $N$, their first-stage error can be negligible for second-stage inference; the chapter gives $\sqrt T/N\to0$ as a relevant condition. That conclusion is not transferable to a small panel or a weak-factor design. When the ratio is not negligible, bias or additional variance can affect forecasting coefficients and selection.

A proposed selection criterion adds a factor-estimation penalty:

$
IC=\log\widehat\sigma_p^2+\frac{pC_T}{T}+\frac{r_YC_N}{N}.
$

An estimated predictor then costs more than an observed one. Exact constants and rates depend on the theorem and estimator. This differs from selecting $r_X$ to reconstruct all panel series, and from choosing $r_Y$ to forecast a single target.

## Targeted dimension reduction

Reduced-rank regression, canonical correlation, and partial least squares incorporate information about $Y$ when choosing directions. With observations in rows, CCA maximizes correlation between $Xa$ and $Yb$ subject to variance normalizations. PLS instead maximizes covariance and constructs successive orthogonal score directions. Scaling therefore affects the two methods differently.

For a scalar target, a constructive PLS version starts with centered, scaled $X^{(1)}$ and centered $Y^{(1)}$. At step $m$, take $a_m$ proportional to $X^{(m)T}Y^{(m)}$, form $f_m=X^{(m)}a_m$, and deflate both matrices by the orthogonal projector onto $f_m$. Repeat for the selected number of components and project the target onto the resulting score space. For external prediction, store and apply the training transformations and loadings in the same sequence. Recomputing components with validation outcomes would leak the target into the forecast.

PLS has target-dependent shrinkage factors and can amplify some directions rather than shrink all of them. Adding a component need not produce a monotonic bias–variance improvement. It is therefore not justified to infer that using the target in factor construction always improves prediction. The cited targeting study using 132 macroeconomic predictors finds improvements for inflation forecasting, with different selected compositions at different horizons; the chapter does not reproduce that empirical dataset or its full evaluation protocol.

Multi-step forecast errors can be serially correlated. A one-step criterion's penalty based on short-run variance can mismeasure multi-step final prediction error, for which long-run variance matters. Targeting must consequently account for horizon as well as variable identity. These considerations are directly relevant to return forecasts with overlapping holding periods.

## Monte Carlo design

The chapter compares AIC, BIC, and cross-validated MATLAB LASSO using 2,000 replications and $T\in\{100,200,500\}$, implemented in MATLAB 2012a. The exogenous process is $x_t=0.5x_{t-1}+u_t$, with $u_t\sim N(0,1)$, $e_t\sim N(0,0.5)$, and mutually uncorrelated innovations. The variance convention in the second normal distribution should be declared explicitly in a reconstruction.

Model 1 is $y_t=0.5y_{t-1}+\beta y_{t-2}+e_t$. Its candidate sequence includes an intercept-only model and intercept plus the first one, two, or three lags. The text's actual range ends at $\beta=0.4$, whereas the design table lists 0.5; the latter puts an AR root on the stationarity boundary. Use the range corresponding to the figure when reproducing that figure and record the inconsistency.

Model 2 is $y_t=0.8x_t+\beta x_{t-1}+e_t+0.5e_{t-1}$. Model 3 fixes the lagged-$x$ coefficient at 0.5 and varies the moving-average coefficient: $y_t=0.8x_t+0.5x_{t-1}+e_t+\beta e_{t-1}$. The listed regressors progressively add $y_{t-1}$, $x_t$, $y_{t-2}$, $x_{t-1}$, $y_{t-3}$, and $x_{t-2}$, in addition to the intercept. The Model 2 table repeats $y_{t-2}$ at one step where the corresponding Model 3 sequence adds $y_{t-3}$; exact code is needed to resolve the intended list.

The fourth experiment constructs $N=100$ series with autoregressive dynamics and a common factor, $x_{it}=\rho_ix_{i,t-1}+e_{it}+\lambda_iF_t$, with $\rho_i\sim U[0,0.8]$, unit-variance idiosyncratic shocks, and an AR(1) factor with unit innovation variance. The target is described as $x_{1t}$ and two components are extracted from the lagged panel. However, the table, prose, and figure caption disagree about the target's autoregressive coefficient, the varied parameter, and an extra moving-average term. The figure shows a loading range of −2 to 2, unlike the table's −0.5 to 0.5. The factor's AR coefficient and the remaining loading distribution are not fully reported. This experiment cannot be reconstructed uniquely from the chapter alone.

At each parameter value, the displayed relative-risk definition divides mean squared error in predicting the conditional mean by a minimum reference risk. This excludes the new observation's unpredictable innovation from the numerator's target, unlike realized outcome MSFE. The exact denominator needs clarification: the displayed minimization is indexed by models, the accompanying notation names the three selection methods, and some plotted values lie below one. A minimum over precisely the same three evaluated risks could not produce a ratio below one. An exact replication needs the code or a clearer definition of the benchmark; the plots should not be treated as ratios to a universal oracle.

AIC and BIC search ordered nested models; LASSO can select unordered subsets. Thus equal selected model sizes do not imply equal selected variables. A lower LASSO risk can reflect its richer candidate set as well as shrinkage. The chapter explicitly recognizes this limitation. The Monte Carlo comparison does not isolate a pure penalty effect.

## Results and replication limits

Figure 14.1 shows BIC performing relatively well close to $\beta=0$, but with risk peaks for moderate weak signals where its stronger penalty omits useful predictors. Around absolute coefficients of 0.1–0.25, BIC can be worse than both competitors. At $T=500$ and larger absolute coefficients, AIC's unnecessary additional lag can raise its risk. Risk is not a monotonic function of selected size.

Figure 14.2's moving-average setting is asymmetric in the varied distributed-lag coefficient. BIC often has the largest relative risk, particularly on the positive side; AIC tends to choose larger models than LASSO without obtaining uniformly lower risk. Figure 14.3 again shows relatively stable LASSO curves and more parameter-sensitive BIC risk. The source presents plots rather than full numerical tables, confidence bands, or Monte Carlo standard errors, so exact point estimates should not be invented from their shapes.

In the factor experiment, small or zero loadings make estimated factors irrelevant but still costly. Relative risks can become large near the zero-loading region, while BIC chooses a smaller model. The figure's model inconsistencies limit any precise interpretation beyond this qualitative generated-predictor lesson.

Missing inputs include random seeds, initialization and burn-in, the exact coefficient grid, LASSO fold construction and penalty grid, tie-breaking, treatment of mandatory terms, and several factor-DGP details. Random cross-validation can also be unsuitable for an operational time-series forecast if it permits future observations to influence training. The chapter says it uses MATLAB cross-validation but does not establish a complete causal fold protocol; a blocked or rolling validation design would be a separately declared extension.

For a controlled reconstruction, hold the forecast dates and candidate universe fixed, fit all preprocessing within each training window, record selected supports and effective dimensions, and assess both forecast error and selection stability. Compare methods over a grid of weak and strong signals rather than one convenient coefficient value. Any claimed advantage should survive matching the candidate sets and accounting for target construction. The chapter's durable result is the objective conflict itself: accurate forecasts, support recovery, and valid post-selection inference require separate evaluation.
