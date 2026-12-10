# Jump tails, extreme dependencies, and the distribution of stock returns

Tim Bollerslev, Viktor Todorov, and Sophia Zhengzi Li, *Journal of Econometrics* 172 (2013), pp. 307–324, DOI 10.1016/j.jeconom.2012.08.014. Source: [ReturnJump_Bollerslev_2013.pdf](<../../Finance/ReturnJump_Bollerslev_2013.pdf>). All 18 supplied PDF pages were read. Page pointers below use printed journal pagination; PDF page 1 is journal page 307. The separate supplementary appendix mentioned on pp. 315, 319, and 323 was not present locally or obtained from the publisher or author-page searches. Its additional stock-level tables have therefore not been checked. This note reconstructs the methods and published main-paper results, with mathematical corrections explicitly identified; it does not reproduce the empirical estimates from raw data.

## Why this matters

Two stocks can exhibit extreme daily moves together because they share an abrupt news shock, because their continuous volatilities rise together, or because both mechanisms operate. Those mechanisms have different implications for diversification and scenario generation. A daily correlation or a single fitted heavy-tailed distribution does not identify which mechanism is responsible. This paper uses five-minute observations to separate jumps from continuous price variation, classify individual-stock jumps by whether the market also jumps, and estimate marginal jump tails and their extreme dependence.

The main empirical distinction is large: the median stock–market extreme-dependence coefficient is approximately 0.55–0.57 for simultaneous jumps, versus 0.12–0.19 for raw five-minute returns. At the daily frequency, removing jumps and then accounting for the full continuous covariance matrix reduces estimated dependence much more than removing jumps alone. The contribution is a distributional diagnostic and estimation framework, rather than a profitable trading rule or an estimate of the price of disaster risk.

## Price process, jump identity, and identifying restrictions

Section 2 represents each log price, indexed by stock $j$ and market $0$, as a semimartingale:

$
dp_t^{(j)}=\alpha_t^{(j)}dt+\sigma_t^{(j)}dW_t^{(j)}+\int_{\mathbb R}x\,\mu^{(j)}(dt,dx).
$

Here $\mu^{(j)}$ records jump times and sizes. The finite-variation jump assumption permits the uncompensated integral written above and restricts small-jump behavior; it does not require finitely many small jumps. Large jumps are locally finite. Drift and volatility satisfy regularity conditions supporting high-frequency separation of discontinuities from diffusion. Brownian drivers may be correlated across assets, and volatilities may vary through time.

Let $\mathcal T_j$ be the jump times of stock $j$. Its systematic jumps occur in $\mathcal T_j\cap\mathcal T_0$, whereas its idiosyncratic jumps occur outside that intersection. These are observed co-occurrences with the chosen market proxy. They are not the residuals from a linear market regression. Nor does the definition establish independence among different stocks' idiosyncratic jumps: two stocks can jump together without the futures index crossing its jump threshold.

The model allows time-varying positive and negative jump intensities multiplied by stable tail-size measures. For a stock–market common-jump component, the common intensity can change while its conditional tail-size relationship stays stable. This factorization is what makes pooling observed jump sizes informative despite clustered arrivals. Strong structural changes in the size distribution would violate the interpretation of a single pooled tail estimate.

Positive jumps are mapped to $\psi^+(x)=(e^x-1)1_{\{x\geq0\}}$ and negative jumps to $\psi^-(x)=(e^{-x}-1)1_{\{x<0\}}$. Both produce positive tail observations. For negative log returns the second mapping is a reciprocal-price change, not the arithmetic loss $1-e^x$; they agree only approximately for small moves. A replication must retain the authors' transformation because nonlinear transformations can alter extreme-tail classification.

## Filtering five-minute jumps

Section 3.1, equations 3.1–3.8, first computes realized and bipower variation for each day $t$, with $n=76$ intraday returns $r_{t,i}$:

$
RV_t=\sum_{i=1}^{n}r_{t,i}^2,\qquad BV_t=\frac{\pi}{2}\sum_{i=2}^{n}|r_{t,i}|\,|r_{t,i-1}|.
$

The smaller of $BV_t$ and $RV_t$ supplies a robust daily variation scale. The procedure also estimates a time-of-day factor $TOD_i$, normalized so that its average over the 76 return positions is one. For each position it pools squared returns across days after truncating unusually large moves, then divides by the correspondingly pooled trimmed variation across all positions. This avoids treating the usual opening or closing volatility as a jump merely because it is high relative to midday volatility.

The final jump cutoff is

$
c_{t,i}=\tau\sqrt{\min(BV_t,RV_t)TOD_i}\,n^{-\varpi},\qquad \tau=2.5,\quad\varpi=0.49.
$

The square root includes $TOD_i$. An observation is retained as a jump when $|r_{t,i}|\geq c_{t,i}$. Continuous variation is $CV_t=\sum_i r_{t,i}^2 1_{\{|r_{t,i}|\leq c_{t,i}\}}$, and jump variation is $JV_t=RV_t-CV_t$. Stock and market jump indicators must be aligned to the same five-minute interval before forming common-jump intersections.

This is an asymptotic filtering construction, not a conventional hypothesis test with a stated finite-sample false-positive rate. As sampling becomes finer, the threshold shrinks slowly enough to separate diffusion from sufficiently large jumps under the assumptions. At five-minute frequency, classification is imperfect: a large diffusive return can cross the cutoff, small jumps can remain below it, and distinct shocks within one interval can be classified as simultaneous. Market microstructure contamination and asynchronous transaction prices also matter. The paper investigates selected versions of these problems in simulation, rather than proving their absence in the actual data.

The pooled $TOD_i$ estimate is appropriate for the paper's retrospective distributional exercise. A live implementation would need to estimate that seasonality from information already available at each date; using the full-sample estimate would introduce look-ahead into a trading evaluation.

## Marginal tail estimation and uncertainty

Sections 2 and 3.2 approximate transformed jump excesses over a high threshold $u_0$ by a generalized Pareto distribution. Write $y=\psi^\pm(r)$ and $v=y-u_0\geq0$. With scale $a>0$ and shape $\xi$, the appropriate CDF is

$
G(v)=1-(1+\xi v/a)^{-1/\xi},\qquad 1+\xi v/a>0.
$

For $\xi=0$, its continuous limit is $G(v)=1-e^{-v/a}$. Equation 3.9 prints $e^{-v/a}$ in this branch, which is the survival function rather than the CDF. The expression above corrects that inconsistency. Positive $\xi$ indicates a heavy, power-law tail, zero an exponential-type tail, and negative $\xi$ a bounded endpoint. The reciprocal power-law decay exponent is $1/\xi$ when $\xi>0$.

Using $a$ for the GPD scale avoids confusion with the paper's second use of $\eta$ for residual tail dependence. The two rescaled score moments in equation 3.10 can be written

$
\phi_1(v)=\frac1a\left[1-\frac{1+\xi}{1+\xi v/a}\right],\qquad
\phi_2(v)=\log(1+\xi v/a)-(1+\xi)\left[1-(1+\xi v/a)^{-1}\right].
$

The estimator sets the sums of these moments over retained exceedances to zero, separately for each sign, asset, and jump class. Feasibility requires positive scale and valid support for every excess. Directly evaluating the rescaled expressions at $\xi=0$ degenerates; numerical implementation needs the proper limiting likelihood or limiting score equations, stable logarithms, and constrained optimization. Initial values and solver tolerances are not supplied.

An observation must exceed both the tail threshold and the transformed local jump cutoff. Thus the effective criterion is $y\geq\max(u_0,\psi^\pm(c_{t,i}))$, applied within the relevant filtered jump class. The authors choose thresholds giving an effective exceedance count $k\simeq0.02T$, where $T$ is the number of trading days. This means roughly five to six extreme jumps annually and only about 67–68 observations per tail in the empirical sample. It does not mean the largest two percent of all five-minute returns.

Equation 3.12 gives $\operatorname{se}(\widehat\xi)\simeq(1+\widehat\xi)/\sqrt{k}$. Under $\xi=0$, approximately 68 exceedances give a standard error of 0.121. An individual estimate near 0.2 is therefore not automatically statistically distinguishable from zero. The threshold trades approximation bias against sampling noise. For idiosyncratic tails the authors also use 200 exceedances: median positive and negative shapes become 0.177 and 0.212, compared with baseline values 0.187 and 0.214. This is reassuring for that comparison, but it does not eliminate uncertainty from filtering or threshold selection.

## Estimating stock–market extreme dependence

Section 3.3 estimates dependence after placing the two margins on comparable tail scales. Let $N$ be the number of detected common-jump intervals and $k$ the retained marginal tail count. Above the marginal threshold, the fitted standard-Pareto transformation is

$
X_{i,j}=\frac Nk\left[1+\frac{\widehat\xi_j}{\widehat a_j}(y_{i,j}-u_{0,j})\right]^{1/\widehat\xi_j}.
$

Below the threshold it uses $N$ divided by the number of observations strictly exceeding that marginal observation. The zero-shape limit of the displayed transformation is exponential. Ties, threshold equality, and a zero strict-rank denominator require explicit numerical conventions; the main paper does not fully specify them. An implementation should record those choices rather than silently changing the ranking scheme.

Set $R_i=X_{i,1}+X_{i,2}$. Among the $k$ largest radial observations, estimate the Pickands dependence function as

$
\widehat A(u)=\frac2k\sum_{i:R_i>R_{(N-k)}}\frac{\max\{(1-u)X_{i,1},uX_{i,2}\}}{R_i},\qquad0\leq u\leq1.
$

The order statistics are ascending. Equation 3.16 corrects endpoint estimation errors:

$
\widetilde A(u)=\max\{u,1-u,\widehat A(u)+1-(1-u)\widehat A(0)-u\widehat A(1)\}.
$

The resulting extreme-dependence estimate is $\widehat\chi=2[1-\widetilde A(1/2)]$. Under the extreme-value representation, $\chi$ is the limiting probability of one margin exceeding an equally rare marginal quantile conditional on the other doing so. Independence has $A(u)=1$ and $\chi=0$; complete dependence has $A(u)=\max(u,1-u)$ and $\chi=1$. Ordinary correlation does not determine this coefficient. In particular, a Gaussian pair with any correlation strictly below one has asymptotically independent tails.

The paper checks an extremogram estimator, counting joint marginal exceedances and dividing by $k$, and a logistic specification

$
A_\theta(u)=\left[u^{1/\theta}+(1-u)^{1/\theta}\right]^\theta,\qquad\chi=2-2^\theta,\quad0<\theta\leq1.
$

The logistic estimate uses censored maximum likelihood and refers to Ledford–Tawn for implementation details; the full censored objective is not supplied. Kendall and Spearman coefficients are also computed on pairs for which both components cross their tail thresholds. These conditional rank statistics measure a different object from limiting co-exceedance probability.

Residual dependence $\eta$ describes the rate at which joint exceedance probabilities vanish. For a Gaussian pair it equals $(1+\rho)/2$, so independent Gaussian margins have $\eta=1/2$. Positive limiting dependence implies $\eta=1$, although $\eta=1$ alone need not imply a positive limiting coefficient without control of the slowly varying term.

The paper forms $T_i=N/\max\{n_{i,1},n_{i,2}\}$ from strict exceedance ranks. With ascending order statistics, the nonnegative Hill expression is

$
\widehat\eta=\frac1k\sum_{j=1}^{k}\log\frac{T_{(N-j+1)}}{T_{(N-k)}}.
$

Equation 3.18 prints the reciprocal ratio, which would give a negative estimate under this ordering, contradicting the positive reported estimates. The formula above states the correction used for reconstruction. Author code was not obtained, so this identifies a printed inconsistency, not an established defect in the authors' computations.

## Monte Carlo design and what it establishes

Section 4 simulates two log prices sharing a square-root variance process, with Brownian return correlation 0.4 and a variance Brownian driver independent of both return drivers:

$
dV_t=0.0128(3-V_t)dt+0.0954\sqrt{V_t}\,dB_t.
$

Each price has continuous shock $\sqrt{V_t}\,dW_t$ and jumps at a common counting process. Conditional cumulative jump intensity is $\lambda\int_0^tV_sds/6+0.5(1-\lambda)t$. The cases $\lambda=0$ and $1$ give constant or stochastic intensity, both averaging one jump every other day when mean variance is three.

Jump sizes have the same truncated-normal marginal and a Gumbel–Hougaard copula with dependence parameter $\theta$. The underlying normal has mean zero and standard deviation 0.91, truncated at 0.2; the paper reports a second jump moment of approximately one. The text does not explicitly spell out the truncation-side convention, variance discretization, initialization, or random seeds. These are reconstruction gaps. One should not infer that the realized truncated variable retains mean zero merely because the underlying normal does.

Each of 1,000 replications contains 2,520 days and 77 prices daily, producing 76 five-minute returns. Three infeasible designs observe jumps directly, with $\chi=0.50,0.25,0.75$. Feasible designs hold true $\chi=0.50$ and vary filtering $\tau$ over 2, 2.5, and 3; use stochastic intensity; or add price noise. The noise is bivariate Gaussian, independent across observation times, with contemporaneous correlation 0.5 and marginal variance $3.5/[4\times76\times0.9]$. This contributes ten percent of five-minute return variation in the design.

Table 1 reports medians and quartiles, not just average bias. With directly observed jumps, median Pickands estimates are 0.518, 0.295, and 0.753 for the respective true coefficients. Thus weak dependence is somewhat upward biased. With filtering at $\tau=2.5$, median $\widehat\chi$ is 0.511 and its interquartile range 0.477–0.545. Changing $\tau$ to 2 or 3 gives medians 0.499 and 0.524. Stochastic intensity gives 0.509 and microstructure noise 0.514.

Residual-dependence estimates behave less well: despite true $\eta=1$, the feasible baseline median is 0.884 and the noisy-design median 0.844. Therefore a finite-sample estimate below one should not by itself be read as evidence against asymptotic dependence. The simulation supports robustness to these particular filtering and noise perturbations. It does not cover arbitrary asynchronous trading, clustered reporting errors, changing jump-size distributions, or all microstructure regimes.

## Empirical sample and main results

The stock data are five-minute transaction prices from Price-data for 50 large-cap S&P 100 constituents with continuous records from mid-1997 through December 2010. Individual series contain 3,330–3,413 days, median 3,410. Tick Data supplies the S&P 500 futures proxy. Prices run from 09:35 to 16:00 EST; overnight returns and the initial 09:30–09:35 interval are outside the measured 76 returns. Continuous-record eligibility can introduce survivorship selection. Exact capitalization selection dates, corporate-action adjustments, futures-roll conventions, stale-price handling, and detailed quote filters are not documented sufficiently for exact replication.

Table 2 gives median stock continuous variation 2.950 and jump variation 0.865 in the table's variance units. Jump variation accounts for 19.6–29.2 percent of total stock variation, median 21.5 percent, versus 16.1 percent for the futures index. Median detected common-jump and idiosyncratic-jump counts are 652 and 4,816; the index has 4,625 detected jumps. Individual-stock common-jump counts range from 383 to 1,002, so a market jump certainly does not mean all 50 stocks jump together.

The prose description of overall jump frequency on p. 315 does not match the scale of the table's total counts. For example, IBM has 768 systematic plus 3,953 idiosyncratic jumps, approximately 1.38 per day using 3,410 days. Detected-event frequencies also depend on sampling and filtering and should not be treated as invariant structural jump intensities.

Figure 1 provides useful classification examples. The October 29, 2002 consumer-confidence release coincides with a market jump without a detected IBM jump. The January 3, 2001 surprise Federal Funds cut produces simultaneous jumps around 13:10. IBM's February 26, 2008 authorization of USD 15 billion in additional repurchases produces a stock-specific jump around 11:00. These illustrations validate the economic plausibility of selected classifications; they are not systematic causal-event tests.

Table 3 reports median systematic tail shapes of 0.232 on the positive side and 0.245 on the negative side; idiosyncratic medians are 0.187 and 0.214. The market estimates are 0.364 and 0.207. IBM has systematic shapes 0.646 and 0.411, and idiosyncratic shapes 0.282 and 0.306. Most point estimates indicate heavy tails, but some are negative and individual standard errors are sizable. Cross-sectional medians are descriptive statistics across dependent stocks, not 50 independent replications of a significance test. A common jump-size loading would also be too restrictive given the observed heterogeneity.

Table 4 isolates the strongest dependence:

| Return observations | Median positive-tail $\widehat\chi$ | Median negative-tail $\widehat\chi$ |
|---|---:|---:|
| All five-minute returns | 0.193 | 0.117 |
| All detected jumps | 0.222 | 0.171 |
| Simultaneous stock–market jumps | 0.574 | 0.547 |

The systematic-jump coefficients range from 0.455 to 0.662 across signs and stocks. IBM gives 0.625 and 0.655. Its corresponding simple jump-size correlations, 0.746 and 0.856, suggest a stronger downside asymmetry than the extreme-dependence estimates support. The central conclusion is strong dependence in both directions, rather than dependence confined to crashes.

Table 5 corroborates the ranking. Systematic-jump median extremogram estimates are 0.603 and 0.574; logistic estimates are 0.539 and 0.517. Residual-dependence medians are 0.829 and 0.833, consistent with the substantial downward finite-sample bias demonstrated in simulation. These estimates do not imply a known stable tail coefficient for every stock outside the sample.

## Daily aggregation and covariance whitening

Section 5.3.2 constructs a jump-adjusted daily stock–market return vector by summing only intervals in which both series are below their own thresholds:

$
z_t=\sum_i v_{t,i}I_{t,i},\qquad C_t=\sum_i v_{t,i}v_{t,i}'I_{t,i},\qquad v_{t,i}=(r_{t,i}^{(j)},r_{t,i}^{(0)})'.
$

Here $I_{t,i}=1_{\{|r_{t,i}^{(j)}|\leq c_{t,i}^{(j)},\ |r_{t,i}^{(0)}|\leq c_{t,i}^{(0)}\}}$. Using a common indicator is essential: summing each component over independently selected intervals changes the covariance construction. The multivariate standardized vector is $\widetilde z_t=C_t^{-1/2}z_t$, using the symmetric inverse square root. Diagonal-only standardization removes each marginal variance but retains common continuous covariance. Equation 5.3 correctly uses power $-1/2$; the displayed limit in equation 5.4 instead prints $-1$. The former is dimensionally and probabilistically appropriate for whitening.

The realized matrix is positive semidefinite by construction, but finite-sample invertibility requires sufficient noncollinear retained returns. A singular-matrix rule is not reported. Nor does stochastic-volatility whitening alone establish exact conditional Gaussianity in every semimartingale: drift, within-day leverage, estimation error, and dependence of volatility on shocks require the paper's approximations and qualifications.

Tables 6 and 7 compare identical stock–market pairs across transformations:

| Daily series | Median positive $\widehat\chi$ | Median negative $\widehat\chi$ |
|---|---:|---:|
| Raw returns | 0.317 | 0.336 |
| Jump adjusted | 0.251 | 0.289 |
| Jump adjusted, marginal variance standardized | 0.157 | 0.172 |
| Jump adjusted, full covariance standardized | 0.068 | 0.059 |

The final transformation gives still smaller logistic medians, 0.001 for each sign, and extremogram medians 0.029 and 0.015. Residual-dependence medians become 0.504 and 0.459, close to the independent-Gaussian benchmark of 0.5. This is evidence consistent with much weaker residual tail dependence; it is not a proof of temporal independence, an exact joint normal law, or zero dependence at every finite loss threshold.

## Implications and reconstruction limits

A practical implementation should preserve separate marginal tail models and common-jump dependence, together with a time-varying continuous covariance model. Fitting a heavy-tailed daily distribution alone would mix mechanisms and could misattribute shared volatility to jump contagion. Conversely, simulating independent stock jumps because much of the jump count is idiosyncratic would miss the very strong conditional dependence among simultaneous market events.

The reported daily transformation comparison is not an additive causal decomposition into percentages attributable to jumps and volatility. Filtering changes the selected return observations, and whitening is a joint nonlinear transformation. Nor does this paper establish how much capital to allocate, which hedge to buy, or the compensation investors receive for a given tail exposure.

For reconstruction, the supplied paper specifies the threshold architecture, transformations, moments, dependence estimators, sample scope, and principal simulation parameters. Full replication additionally requires the historical vendor data and processing conventions, numerical estimation code, finite-rank and singularity rules, and the unlocated supplement. Threshold sweeps and stability checks across subperiods would be useful implementation diagnostics, but are extensions unless expressly reported above. The key reproducible finding to test is whether systematic jump tails remain much more dependent than the full high-frequency return distribution, and whether full continuous covariance adjustment explains the remaining daily dependence better than univariate volatility adjustment alone.
