# Sunspots, Iterative Two-Pass Cross-Sectional Regressions, and Asymptotic Principal Components

Gregory Connor, Robert A. Korajczyk, and Robert T. Uhlaner, September 27, 2002 working paper. [Source PDF](<../../Finance/ConnorKorajczykUhlaner_  Sunspots, Iterative 2-Pass Cross-Section Regressions and APCA_2002.pdf>). This note concerns the local 31-page draft, including its proof appendix and twelve figures. Page references are PDF page numbers. The draft has several incomplete or erroneous mathematical statements; corrections and qualifications below are identified explicitly.

## Why this matters

Repeatedly fitting factor portfolios to estimated betas can make an initially economic factor model into a statistical principal-components model. Convergence of the resulting factors therefore does not validate the initial economic story. Even sunspot observations can initialize a procedure that eventually explains the same return space as asymptotic principal components. The paper makes this warning precise by establishing an algebraic equivalence for a balanced return panel, then investigating what changes when the panel contains missing observations.

The useful implementation question is whether the objective is to recover a pervasive return subspace or to measure exposure to specific economic shocks. These are different identification tasks. If the former is intended, a direct eigendecomposition can replace repeated two-pass regressions. If the latter is intended, iterating without maintaining external economic identifying restrictions can destroy the interpretation of the factors. For an unbalanced panel, the paper additionally shows why similar fitted error levels can conceal substantially different estimated factor spaces.

## Contribution and scope

The innovative component is the connection between iterative two-pass cross-sectional regression, abbreviated ITPCSR, and the Connor–Korajczyk asymptotic principal-components estimator, abbreviated APC. Ordinary two-pass analysis begins with prespecified factor observations, estimates security sensitivities in time-series regressions, and estimates factor-mimicking returns in cross-sectional regressions. APC instead extracts factors directly from the cross-product matrix of security returns. The paper adds a fixed-point condition and a residual-variance selection criterion to the former procedure and shows that its selected solution spans the same space as the latter.

This is an equality between estimators in a realized sample. The balanced-panel result does not require normal returns, a correctly specified population factor model, or a large number of securities. Statistical consistency is a separate claim inherited from APC only when the assumptions supporting APC consistency hold. The paper does not derive new general finite-sample distribution theory or establish that economically named risk premiums are identified by this equality.

Its unbalanced-panel extension is less definitive. Alternating regressions over observed entries and an impute-then-APC algorithm target a common least-squares problem under a particular normal-error interpretation. The empirical examples show agreement for a simulated normal panel but discrepancies for actual returns. This is evidence about numerical behavior, not a theorem that nonnormality itself produces local minima.

## Model, dimensions, and identifying choices

Let $n$ be the number of securities, $T$ the number of dates, and $k$ the chosen number of factors. At date $t$, security returns satisfy the model in equation (1), p. 3:

$
r_t-\mathbf 1_n r_{f,t}=B(\mu_t+f_t)+\epsilon_t.
$

Here $r_t$ is an $n$-vector of returns; $r_{f,t}$ is an observed zero-beta return; $B$ is an $n\times k$ loading matrix; $\mu_t$ is a $k$-vector of risk premiums; and $f_t$ is a $k$-vector of mean-zero shocks. The stated orthogonality is $E[\epsilon_t\mid f_t]=0$. The factor observations estimated below combine premiums and shocks rather than separating the two.

Write the $n\times T$ matrix of observed excess returns as $R$, the $k\times T$ factor-return matrix as $F$, and the residual matrix as $\Phi$. Then

$
R=BF+\Phi.
$

The balanced-panel discussion states independent and identically distributed returns over time. That assumption is not needed for the matrix identity linking the estimators, but it belongs to the statistical setup and should not be silently discarded when interpreting estimates of risk premiums.

Three restrictions are especially important. The zero-beta return is observed rather than estimated. Time-series regressions have no intercept. Cross-sectional regressions contain only estimated factor loadings, without size, volatility, or other security characteristics. Relaxing these restrictions changes the estimator and can invalidate the simple equivalence. In particular, this paper is not a general proof that all Fama–MacBeth implementations are equivalent to PCA.

There is also rotational indeterminacy. For any nonsingular $k\times k$ matrix $L$,

$
BF=(BL^{-1})(LF).
$

Consequently, fitted returns and the factor row space can be identified without identifying an individual factor's scale, sign, or economic label. When discussing uniqueness below, the relevant object is the selected subspace, subject to a separation between the $k$th and $(k+1)$th eigenvalues. A particular displayed factor matrix is never unique without a normalization.

## Balanced-panel algorithm

Start with a full-row-rank $k\times T$ factor matrix $F^{(0)}$. At iteration $j$, estimate all time-series loadings by ordinary least squares:

$
B^{(j)}=R(F^{(j-1)})'\left[F^{(j-1)}(F^{(j-1)})'\right]^{-1}.
$

Then estimate each date's factor-mimicking return by a cross-sectional OLS regression:

$
F^{(j)}=\left[(B^{(j)})'B^{(j)}\right]^{-1}(B^{(j)})'R.
$

These are equations (3)–(4), with dimensions and transposes made explicit. The cross-sectional regression weights are $(B'B)^{-1}B'$, a $k\times n$ matrix. Multiplying these weights by each column of $R$ produces $k$ factor portfolio returns. The paper places no long-only, budget, leverage, turnover, or transaction-cost restrictions on these statistical portfolios.

At a fixed point, both regressions reproduce the same $B$ and $F$. The first-order equations alone do not select the leading factor space: invariant subspaces associated with other eigenvalues can also solve them. The authors therefore impose an additional criterion, equation (7): minimize the total residual sum of squares,

$
\min_{B,F:\,\operatorname{rank}(BF)\le k}\|R-BF\|_F^2.
$

This makes the relationship to a rank-$k$ approximation explicit. APC forms the time-by-time cross-product matrix

$
\Omega=\frac{1}{n}R'R
$

and takes eigenvectors associated with its $k$ largest eigenvalues. If those eigenvectors are rows of $H$, an admissible normalization is $HH'=I_k$ and $F=H$. The corresponding loading estimate is $B=RH'$. Other nonsingular rotations generate the same fitted return matrix.

The distinction between a fixed point and the globally preferred fixed point is essential for reproducibility. A program that stops simply because two iterations are nearly unchanged has not thereby established equation (7). A direct singular-value decomposition supplies the balanced-panel global benchmark. Numerical comparisons should use fitted projections or principal angles, rather than individual factor coordinates whose scaling can drift.

## Proof mechanism and qualifications

The appendix, pp. 15–17, connects the simultaneous regression equations to invariant subspaces of $R'R$. Substituting the loading equation into the factor equation shows that a full-rank fixed-point factor row space is invariant under right multiplication by $R'R$. Conversely, taking any suitable collection of eigenvectors and applying a nonsingular rotation yields a fixed-point solution, provided the required matrices remain invertible.

Residual minimization then selects the largest eigenvalues. For an orthonormal $H$, the fitted matrix is $RH'H$, and the residual sum of squares is

$
\|R-RH'H\|_F^2
=\operatorname{tr}(R'R)-\operatorname{tr}(HR'RH').
$

The first term does not depend on the selected subspace. The second is maximized by the leading $k$ eigenvectors, so the selected ITPCSR and APC solutions agree up to rotation. This supplies the central proof logic without relying on the draft's damaged notation.

The abstract's claim that the procedure converges regardless of initial factors needs a numerical qualification. Starting factors must have sufficient rank and overlap with the leading eigenspace. An initial row space exactly equal to a nonleading invariant eigenspace remains there under the regression mapping. Repeated leading eigenvalues also prevent uniqueness of an individual basis. Thus the robust conclusion is equivalence of the globally residual-minimizing solutions; arbitrary-start convergence requires additional nondegeneracy conditions. Generic noisy starting factors can satisfy them, but literal universality over every matrix is too strong.

The proof as printed also calls a matrix symmetric where that property does not follow automatically for the given product. The invariant-subspace and trace arguments above establish the intended result under the stated rank conditions without depending on that claim. These are mathematical qualifications to the local draft, rather than empirical findings reported by its authors.

## Economic identification and errors in variables

The economic interpretation problem is particularly clear for factors initialized with industrial production, the term structure, inflation, or corporate bond premiums. After a single two-pass cycle, a factor portfolio can be interpreted relative to unit exposure to its specified input shock. After unrestricted repeated cycles, the resulting span is chosen to explain returns. Its individual coordinates need not retain the original shock interpretation. The paper notes that an APC factor system can be rotated toward economic variables, but such a rotation is an additional identifying operation.

Similarly, adding characteristics to the cross-sectional regression is not a harmless implementation variation. APC has no direct eigenvector counterpart for a separate size premium. The authors suggest either estimating factors first and risk-adjusting returns before a characteristics regression, or including estimated loadings and characteristics together in the return regression. Neither alternative inherits the bare equivalence automatically.

The discussion on p. 7 states that, in the restricted specification with no estimated zero-beta return and no nonfactor characteristics, estimated betas need not create the familiar errors-in-variables bias in the recovered factor portfolios. This is a narrow assertion about that setup. It should not be generalized into permission to ignore beta estimation uncertainty in risk-premium inference, to add an intercept without consequence, or to abandon the conditions underlying cross-sectional consistency.

## Missing observations: objective and two solution procedures

Let $I_{it}=1$ when security $i$ has an observed return at date $t$, and zero otherwise. Pairwise APC can first construct

$
\Omega_{t\tau}=\frac{\sum_i I_{it}I_{i\tau}R_{it}R_{i\tau}}{\sum_i I_{it}I_{i\tau}}.
$

This uses available overlapping observations for each pair of dates. Unlike a complete-panel Gram matrix, a matrix assembled from different pairwise samples need not be positive semidefinite. The paper uses this construction as an initial estimator before iteration; it should not be confused with solving the eventual observed-data least-squares problem.

With independent homoskedastic normal idiosyncratic errors, the intended maximum-likelihood criterion is proportional to

$
\Lambda(B,F)=\frac{1}{nT}\sum_{i=1}^n\sum_{t=1}^T I_{it}(R_{it}-B_iF_t)^2.
$

The squares are missing in the draft's displayed equations (10), (13), and (14), including the original page image. A sum of unsquared residuals would not produce the stated least-squares first-order conditions. The squared criterion here is an explicit correction consistent with the surrounding text.

Alternating observed-data regression updates each factor column using securities available at that date:

$
F_t=\left(\sum_i I_{it}B_i'B_i\right)^{-1}\sum_i I_{it}B_i'R_{it}.
$

It updates each security's loading row using dates available for that security:

$
B_i=\left(\sum_t I_{it}R_{it}F_t'\right)\left(\sum_t I_{it}F_tF_t'\right)^{-1}.
$

The factor update sums over securities; equation (11) incorrectly prints a time summation. Each local regression requires enough independent observations to identify its $k$ coefficients. The draft does not supply a general missingness pattern condition guaranteeing identification, nor a specified regularization rule for singular local Gram matrices.

The alternative procedure fills missing returns using the previous factor fit, retains actual returns where observed, obtains a rank-$k$ APC fit to this completed matrix, and repeats. Under the normal homoskedastic interpretation, this is the paper's EM-style approach. It targets the same observed-entry criterion, but the missing-entry imputation introduces a different numerical path. Outside the assumed normal distribution, the authors call the estimates quasi-MLE. Gaussianity supports the likelihood interpretation; it does not make the finite-dimensional nonconvex optimization globally well behaved by itself.

## Empirical design

The balanced experiment uses monthly CRSP NYSE, AMEX, and NASDAQ returns from January 1991 through December 2000, a 120-month window. Exactly 2,642 firms have complete return histories and enter this experiment. Excess returns subtract a one-month U.S. Treasury-bill return from Ibbotson Associates. Requiring complete histories makes this panel useful for the algebraic comparison but creates a survivor-conditioned sample.

The number of factors is fixed at three. One starting system is based on monthly average daily sunspot numbers and their first and second monthly lags. Another uses the Fama–French market excess return, HML, and SMB. The draft later refers to sunspots plus two randomly generated variables, which conflicts with its earlier explicit lag construction. A faithful replication should implement the stated lagged-sunspot design and record the discrepancy; no random-number seed or full alternative generator is provided.

After each iteration, every newly estimated factor is regressed on the previous iteration's three factors with an intercept. The algorithm stops when the minimum of the three regression $R^2$ values exceeds $0.99999999$ in the balanced example. Separately, each estimated factor is regressed on the APC factor set, and on the initial factor set. Those diagnostics distinguish convergence to the statistical span from preservation of the original economic span.

For the unbalanced experiment, the source describes 11,641 CRSP firms over the same ten-year interval, with an average of 7,430 firms observed per month. It excludes firms with fewer than 24 months of observations. The draft does not state an unambiguous final count after this filter, so 11,641 should not be presented as a verified post-filter count.

Simulated observations follow a three-factor process patterned on Connor–Korajczyk (1993). The authors double the idiosyncratic standard deviation relative to that design, thus quadrupling idiosyncratic variance. Factors and idiosyncratic observations are normal, and the actual CRSP missing-observation mask is imposed on the simulated panel. The local source does not reproduce the full factor covariance, loading distribution, base residual scale, seed, or number of independently repeated simulation draws. Exact regeneration therefore requires more than this draft.

The unbalanced stopping rule initially uses minimum successive-factor $R^2\ge0.999999$. The authors then tighten it to $0.99999999$ for actual returns. These are convergence thresholds, not statistical significance levels. There is no train/test split, investable backtest, turnover estimate, or performance claim; all comparisons concern factor recovery and objective values within a common sample.

## Findings and their precision

Figures 1–4, pp. 20–23, show balanced-panel convergence to the APC span from both starting systems. The sunspot-initialized factors increasingly explain the APC factors while retaining little relationship with their original inputs. With Fama–French initialization, convergence to APC is faster and the final estimated factors retain substantial but incomplete relationships to the initial factor set. The text reports final $R^2$ values of roughly 47% for the third factor and 70% for the first. These are regressions on all three initial factors, not single-factor correlations or fractions of total security-return variance.

Figures 5–8, pp. 24–27, show the simulated unbalanced-panel estimators converging to the same span up to rotation, whether ITPCSR begins with sunspots or Fama–French observations. The simulated true factors are independent of the empirical initializing series, so their eventual weak association is expected. The source leaves the numerical statement about minimum $R^2$ against the true factors as an unresolved “??”; no exact recovery statistic can be supplied from it.

Figures 9–12, pp. 28–31, tell a different story for actual unbalanced returns. Starting with Fama–French factors, the first two ITPCSR factors nearly align with iterative APC, while the third does not. Starting with sunspots, none achieves the same alignment. Figure 11's heading calls the data simulated even though its detailed caption and Section 3.3 identify the actual CRSP experiment; the latter interpretation is used here.

The reported objective values are $0.02877$ for sunspot-initialized ITPCSR, $0.02867$ for Fama–French-initialized ITPCSR, and $0.02869$ for iterative APC. The Fama–French start gives the lowest objective, with the maximum relative difference approximately 0.36%. These figures are normalized residual criteria in the source's return units, not portfolio volatility or annualized losses.

Tightening the stopping criterion increases iteration counts by what the text describes as 865%–1,050%, while objective values decline by about 0.7%. The source does not give precise new iteration counts or revised objectives. The combination of slow numerical progress, close objective levels, and differing factor spans is compatible with local minima or weakly identified directions. It does not establish a unique cause or prove that one algorithm recovered the economically true factors.

## Reimplementation and limits

For a reconstruction, retain both a direct SVD benchmark and alternating-regression code. Fix return scaling, zero-beta series, $k$, universe, missing mask, and normalization before comparing them. In the balanced panel, check that residual sums of squares equal the SVD optimum and that subspace projection errors vanish. Testing equality of raw factor arrays is inappropriate because rotations and scales are arbitrary.

For the unbalanced case, use observed-entry residual sums of squares as the common objective for every start and algorithm. Preserve missing entries as missing in the evaluation mask even when an imputation routine creates a completed matrix internally. Monitor rank, changes in the objective, and subspace distance as well as the paper's regression-$R^2$ criterion. These additional checks are implementation safeguards inferred from the mathematical structure, not procedures claimed to have been run in the paper.

The main limitation is identification: a good low-rank return fit does not establish the economic meaning or pricing validity of an initial factor. Missing observations add optimization and selection issues that balanced-panel algebra cannot remove. The paper provides an exact estimator relationship in a restricted setting and a useful warning about empirical algorithms; it does not supply a general convergence guarantee, a finished standalone simulation specification, or evidence of profitable trading after costs.
