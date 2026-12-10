# Downside Risk and Asset Pricing

Thierry Post and Pim van Vliet (2004), ERIM Report ERS-2004-018-F&A, Erasmus University Rotterdam. This note concerns the supplied working-paper version, not other papers titled “Downside Risk.” [Source PDF](<../../Finance/Downside Risk and Asset Pricing.pdf>). References use PDF pages because the file includes duplicate title material, report metadata, and endnotes: methodological text begins on PDF page 6, Table II is page 27, and the proof is page 23.

## Why this matters

A portfolio that improves the market's mean-variance trade-off can expose investors to disproportionately bad outcomes in market crashes. If marginal utility rises sharply in those states, an apparent CAPM anomaly may cease to be attractive. Post and van Vliet investigate that possibility without selecting a polynomial utility function or a parametric return distribution.

Their contribution has two parts. First, they modify stochastic-dominance efficiency tests to normalize marginal utility appropriately and calibrate inference under the null of efficiency rather than equal asset means. Second, they compare stochastic-dominance and mean-variance tests while holding portfolio restrictions and the pricing-error objective largely fixed. For size, value, momentum, and combined sorts, mean-variance efficiency is rejected but second-order stochastic-dominance efficiency generally is not. The fitted utility functions place particularly high marginal value on avoiding large market losses.

The empirical result is **failure to reject** efficiency under a more general preference class. It is not proof that every investor should hold the index, that market prices are fully rational, or that downside risk uniquely explains the anomalies. The broader test is conservative and has lower finite-sample power.

## Economic model and efficiency definition

The setting is one period, expected utility, a riskless asset plus risky assets, and long-only fully invested portfolios. Let $x\in\mathbb R^N$ be returns, $\lambda\ge0$ the weight vector, and $\mathbf1'\lambda=1$. Let $\tau$ be the evaluated portfolio and $m=x'\tau$ its return. Preferences belong to a class $U_{SSD}$ of increasing, concave utilities, allowing weak monotonicity; differentiability is used for the exposition. The endnotes explain that subgradient methods extend the characterization to kinked utilities.

For a fixed utility $u$, the concavity-based first-order condition is necessary and sufficient:

$
E[u'(m)(x_i-m)]\le0,\qquad i=1,\ldots,N.
$

Equality must hold for assets with positive evaluated-portfolio weights. A positive weighted excess payoff identifies a direction in which the investor can improve the portfolio. A negative value for an excluded asset is not a violation because selling it short is prohibited. This explains why the test minimizes the maximum **one-sided** pricing error, rather than a norm of absolute errors.

The evaluated portfolio is SSD efficient if **some** increasing concave utility makes it optimal. Inefficiency means no utility in that class rationalizes it. This is an existential supporting-utility condition; efficiency does not mean optimality for every risk-averse investor. The corresponding mean-variance class restricts utility to quadratic form with increasing utility over the relevant support, so marginal utility is nonnegative and linearly decreasing. The paper distinguishes that definition from traditional mean-variance analysis that can allow satiation.

Market efficiency does not follow automatically from the maintained assumptions. The SSD-efficient set need not be convex, so aggregating individually efficient holdings does not by itself prove efficiency of the aggregate market portfolio. The authors instead ask whether revealed preferences for passive indexes can be rationalized by an admissible utility.

## Reconstructing the linear programs

Suppose $T$ observations are available. Sort dates so the evaluated portfolio return satisfies $m_1\le\cdots\le m_T$; retain every asset return in the same date ordering. Sorting each asset separately would destroy the joint state information and is incorrect. Let $\beta_t=u'(m_t)$ denote marginal utilities at observed states. The SSD statistic solves

$
\hat\theta_{SSD}=\min_{\theta,\beta}\theta
$

subject to

$
\frac1T\sum_{t=1}^T\beta_t(m_t-x_{it})+\theta\ge0\quad\text{for every }i,
$

$
\beta_1\ge\beta_2\ge\cdots\ge\beta_T\ge0,
\qquad \frac1T\sum_t\beta_t=1.
$

The ordering imposes risk aversion; nonnegativity imposes nonsatiation; normalization removes arbitrary utility scale. Since the evaluated portfolio belongs to the feasible opportunity set, the maximum directional pricing error cannot be negative. A zero optimum gives a sample supporting utility; a positive optimum measures the best attainable maximal pricing error. Returns expressed in percent produce a statistic in percentage points per month, which matters when reproducing Table II.

The normalization is an important correction. Earlier work fixed the smallest marginal-utility value at one, allowing the average level to grow as risk aversion increased. Comparing that inflated statistic against a risk-neutral reference distribution could cause erroneous rejection. Here average marginal utility is one and some state weights may be zero.

For the directly comparable MV test, add

$
\beta_t=a+b m_t,\qquad b\le0,
$

retaining nonnegativity and average normalization. This leaves only two utility parameters plus the pricing-error bound. Traditional MV, abbreviated TMV, drops the nonnegativity restriction. The Gibbons–Ross–Shanken comparison additionally permits short selling and uses a different aggregate-error criterion. Consequently SSD versus the paper's MV test is the cleaner comparison for attributing changes to preference flexibility.

After solving, interpolate optimal marginal utilities linearly between adjacent market returns and keep them constant outside the observed range. Integrating from zero gives a utility normalized to $u(0)=0$. The resulting utility is data-dependent and need not be unique. Handle tied market returns consistently; the source does not specify a separate numerical tie-breaking rule or LP tolerance. These are implementation choices to document, not reported calibration inputs.

An endnote provides a computational reduction: represent decreasing $\beta_t$ as sums of nonnegative increments. The monotonicity constraints are then satisfied by construction, reducing the explicit constraint count for large $T$. This changes computational representation, not the efficiency criterion.

## Inference under the efficiency null

The data and asymptotic argument assume serially IID observations. Let $u$ be a utility that supports the evaluated portfolio in the population, normalized consistently with the LP. For the least favorable case, weighted directional payoffs have mean zero. Define

$
y_t=u'(m_t)(x_t-\mathbf1m_t),\qquad
\Sigma=E[y_ty_t'].
$

The covariance is singular because returns relative to the evaluated portfolio satisfy a linear adding-up relation. The central limit theorem gives the normal limit for the vector of sample weighted payoff means, with covariance $\Sigma/T$. Theorem 1 uses the upper-tail probability of its largest component:

$
\Gamma(c,\Sigma/T)=\Pr\{\max_i Z_i>c\},\qquad
Z\sim N(0,\Sigma/T).
$

This bounds the asymptotic rejection probability for the minimized statistic. The proof, on PDF page 23, first notes that minimizing over utility cannot produce a larger statistic than evaluating at a particular population-supporting utility. It then applies the multivariate CLT to that utility's payoff vector. Nonpositive population directional means make the all-zero mean case least favorable. This is a bound, not an exact finite-sample pivotal distribution.

The feasible covariance uses fitted marginal utilities:

$
\hat\Sigma_{ij}=\frac1T\sum_t\hat\beta_t^2(x_{it}-m_t)(x_{jt}-m_t).
$

The square on $\hat\beta_t$ is essential. The source presents this as the consistent counterpart under the null; replacing it with an unweighted return covariance recreates the risk-neutral calibration the paper criticizes.

For each test, generate 10,000 independent normal draws with the appropriate singular covariance. The implementation described uses GAUSS RNDN and a Cholesky factor for the nonsingular risky-asset block, inserts the riskless row, and applies the relative-return transformation $I-\mathbf1\tau'$. Estimate the p-value bound by the fraction for which at least one component exceeds $\hat\theta$. Scale simulated means by $1/\sqrt T$ when using the one-observation covariance. The PDF occasionally suppresses this division in prose notation, but Theorem 1's covariance is explicitly $\Sigma/T$.

If multiple supporting utilities exist, the optimal tight bound is generally unknown. The chosen feasible utility produces a conservative asymptotic test. Neither this treatment nor overlapping rolling windows provide protection against serial dependence; a block-bootstrap or HAC extension would require additional methodological work not supplied here.

## Simulation design and power

The simulation calibrates a ten-dimensional multivariate normal distribution to monthly excess returns on ten Fama–French book-to-market portfolios from July 1963 through October 2001. A zero-return riskless asset is appended. The evaluated inefficient portfolio is equal weighted. The efficient comparator is the population tangency portfolio, with weights 18.22%, 2.04%, and 79.74% in the fifth, sixth, and eighth book-to-market portfolios. These weights refer to the simulated population calibration, not a live optimal portfolio estimated for every empirical window.

For each sample size from 10 to 4,000, draw 10,000 samples and apply the SSD and MV procedures at nominal levels 2.5%, 5%, and 10%. Size is rejection frequency for the efficient tangency portfolio; power is rejection frequency for the inefficient equal-weighted portfolio. The normal calibration makes the relevant MV and SSD efficient classifications coincide, allowing a clean comparison of testing behavior.

Figure 1 shows substantial conservatism: with 100 observations, size is already below about 1% even at a 10% nominal level. At 10% significance, MV power reaches roughly 50% near 300 observations, whereas SSD needs approximately 700. These are graph/prose approximations, not exact tabulated thresholds. Power tends toward one with longer samples. The authors use this to motivate their long empirical panels, but ten-asset normal simulations do not establish equal power for 25- or 27-portfolio nonnormal panels, much less 120-month rolling samples. Seeds and the complete numerical population covariance matrix are not provided in the article.

## Empirical inputs and version dependence

The market proxy is the value-weighted CRSP all-share index covering common stocks on NYSE, AMEX, and Nasdaq as available. Monthly excess returns subtract Ibbotson's US 30-day Treasury bill return. Benchmark sets are:

| Set | Construction and source | Dates | Months |
|---|---|---|---:|
| Size | Ten capitalization deciles, NYSE breakpoints, Kenneth French data | Jan 1933–Dec 2002 | 840 |
| Value | Ten book-to-market portfolios, French data | Jan 1933–Dec 2002 | 840 |
| Momentum | Ten price-momentum portfolios supplied by Jegadeesh/Titman | Jan 1965–Dec 1998 | 408 |
| FF25 | 25 size-by-book-to-market portfolios, French data | Jan 1933–Dec 2002 | 840 |
| C27 | 27 value-by-size-by-momentum portfolios supplied by Carhart | Jul 1963–Dec 1994 | 378 |

Detailed underlying stock-level portfolio filters and formation mechanics are delegated to the referenced data constructions, not reproduced as executable instructions in this paper. In particular, do not silently assume a contemporary momentum lag convention is identical to the supplied historical series. Exact replication requires the vintage portfolio files or a documented reconstruction of those definitions.

The authors warn that momentum and C27 use older CRSP vintages affected by delisting-data limitations. Historical CRSP corrections around 1999 altered long-run portfolio returns. Thus replacing the source data with current downloads is a new replication exercise and may change outcomes.

Table I shows pronounced nonnormality. For the 840-month market sample, mean excess return is 0.714% monthly, standard deviation 4.937%, skewness 0.156, kurtosis 9.18, minimum −23.67%, and maximum 38.17%. In the momentum sample, loser and winner means are −0.105% and 1.123% monthly, while market mean is 0.513%. Descriptive superiority in mean-variance space is not yet statistical or preference-robust dominance.

## Full-sample results, with source discrepancies resolved explicitly

Use **Table II on PDF page 27** for the numerical results:

| Set | SSD statistic | SSD p-value bound | MV statistic | MV p-value |
|---|---:|---:|---:|---:|
| Size | 0.056 | 0.647 | 0.341 | 0.049 |
| Value | 0.170 | 0.431 | 0.317 | 0.032 |
| Momentum | 0.206 | 0.355 | 0.349 | 0.051 |
| FF25 | 0.230 | 0.446 | 0.579 | 0.014 |
| C27 | 0.444 | 0.311 | 0.795 | 0.000 |

Statistics are percent per month. A displayed zero p-value is rounded or below Monte Carlo resolution, not a mathematical probability of zero. All five MV tests reject at 10%; momentum does not quite reject at 5%. None of the SSD tests rejects at 10%. Value's maximal MV error of 0.317% monthly corresponds to approximately 3.8% annually by multiplication by 12, not compounding; C27's 0.795% corresponds to approximately 9.5%.

The prose differs from the table in places: it gives C27's SSD p-value as 0.331, while Table II prints 0.311. The prose also attributes an FF25 transition to values that do not match Table II's final FF25 row; that row reports SSD 0.446 and original-Post 0.140. This note preserves the tabulated final values rather than blending inconsistent passages. Those discrepancies do not change rejection decisions at 10%.

TMV gives size statistic 0.222 and p=0.144: dropping nonsatiation removes the size rejection. Value remains significant, p=0.041. Momentum and C27 match MV because nonsatiation is nonbinding in those samples. GRS rejects for value, momentum, FF25, and C27, but not size (p=0.391). Thus conclusions depend on both preference restrictions and the benchmark anomaly being tested.

The original Post calibration gives C27 p=0.048 versus the revised SSD bound 0.311. Equal asset means imply efficiency for a risk-neutral investor, but efficiency does not require equal means. Rejecting that restrictive sufficient condition is not logically enough to reject the broader null. This is the reason for changing the inference procedure, not a claim that every prior rejection must be false.

## Downside mechanism and rolling evidence

The fitted SSD utilities in Figure 3 place high marginal utility on severe losses. For size, momentum, FF25, and C27, curvature changes markedly around market losses worse than roughly 12%; for value, the corresponding threshold is nearer 20%. These are descriptive features of fitted functions, not prespecified trading triggers or estimates of a unique representative investor's risk aversion.

For illustration, the paper defines a second lower partial moment at target $a$,

$
LPM_2(a)=E[(a-m)_+^2],
$

and a directional lower-partial-moment beta for portfolio return $x_i$,

$
\beta_i^{LPM}(a)=\frac{E[(a-m)_+x_i]}{E[(a-m)_+m]}.
$

The empirical version replaces expectations by averages. This is the formula in equations (10)–(11); it is not a conditional covariance beta, nor a ratio of lower-partial-moment variances. The denominator can be negative for negative market-tail returns, and threshold-dependent comparisons must retain the published sign convention. In Figure 4, the portfolio with the maximal MV pricing error becomes relatively riskier as the threshold is lowered from zero toward −25%. The increase in beta is about 0.08–0.32 across the examples. Combining it with reported market premiums of 0.387%–0.714% monthly gives an economically relevant additional premium in the authors' illustration, not an independently estimated causal price of crash exposure.

The rolling analysis uses 120-month windows stepped monthly. The 840-month panels provide 721 windows; shorter momentum and C27 histories necessarily provide fewer, so the source's generic 721 count must not be applied to every set. Figure dates are window midpoints, not signal dates. For example, the value observation labeled 1980 covers January 1975–December 1984, with MV p=0.004 and SSD p=0.377.

The largest divergence occurs in the 1970s and early 1980s: MV rejects strongly while SSD generally does not. Figure 6 compares conventional beta with LPM beta using the within-window 2.5th percentile as the loss threshold. Downside beta rises particularly in windows with MV rejection. This is descriptive conditioning on historical returns; windows overlap heavily and the paper does not supply a multiple-testing adjustment. With only 120 observations, weak SSD rejection is also less informative than in the full 840-month panels.

## What the evidence supports and what remains open

The paper establishes a tractable way to ask whether **any** admissible concave utility can rationalize an index relative to selected long-only benchmark opportunities. Its empirical evidence is consistent with crash-sensitive preferences explaining mean-variance anomalies. It does not identify a unique stochastic discount factor, discriminate definitively between downside risk and liquidity, or rule out subjective overweighting of crash probabilities. The authors explicitly acknowledge such observationally similar explanations.

Replication should therefore report the fitted state weights and their concentration, the LP optimum, the precise covariance simulation, Monte Carlo uncertainty, and both MV and SSD decisions. Document return units, historical data vintages, formation rules delegated to external datasets, tie handling, solver tolerance, and normalization. Independent verification should also compare conservative p-value bounds with finite-sample simulation under empirically relevant heavy tails and dependence. Those extensions are needed to judge robustness; the supplied paper does not report them as completed experiments.
