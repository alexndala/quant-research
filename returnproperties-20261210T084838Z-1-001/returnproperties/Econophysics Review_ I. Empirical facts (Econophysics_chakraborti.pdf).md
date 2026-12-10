# Econophysics Review: I. Empirical facts

Anirban Chakraborti, Ioane Muni Toke, Marco Patriarca, and Frédéric Abergel. Source manuscript dated 3 November 2010; published in *Quantitative Finance* 11(7), 991–1012 (2011), DOI: 10.1080/14697688.2010.539248. [Source PDF](<../../Finance/Econophysics_chakraborti.pdf>). All 23 PDF pages and all 29 figures were read. Page and equation pointers below refer to this manuscript.

## Why this matters

A market model can fit an unconditional return distribution and still miss volatility persistence, trade-arrival clustering, order-book shape, or asynchronous price discovery. This review brings those empirical constraints together. Its distinctive feature is that it reproduces many of the cited findings with its own high-frequency data, while separating widely established return properties from order-book observations whose generality is less certain.

For implementation, the strongest lesson is to specify the measurement process as carefully as the stochastic model. Calendar sampling, transaction sampling, limited book depth, inferred order identities, and overlapping windows can change the apparent fact being modeled. A fitted power law or a compact network is not automatically a stable economic mechanism or a tradable signal.

The companion review on agent-based models is outside this PDF. This article principally reviews and measures empirical properties; it does not calibrate a complete agent-based trading system or report investment returns after execution costs.

## Data and experimental scope

The return examples primarily use BNP Paribas tick data sampled from 09:05 to 17:20, 1 January 2007 through 30 May 2008, described as 356 trading days. Figures 2 and 5 also use 14,956 S&P 500 daily observations from 1 January 1950 through 15 June 2009. Some figures are reproduced from earlier studies rather than reestimated in this sample.

The order-book section uses Reuters records for France Telecom FTE.PA, BNP Paribas BNPP.PA, Société Générale SOGN.PA, and Renault RENA.PA. Records contain timestamps, transaction prices and quantities, and the five best bid and five best ask price levels. Its default window is 1 October 2007 to 30 May 2008, 168 trading days, again excluding the opening and closing minutes by keeping 09:05–17:20.

Exceptions matter. Placement Figures 16–17 use September 2007 through May 2008. Figure 6's caption gives April 2007 through May 2008, while nearby prose calls its sample two months long. Those descriptions conflict. Other captions extend an end date to 31 May rather than 30 May. The source provides no code resolving the discrepancies, so exact replication must establish the actual observation set instead of assuming every graph uses one common sample.

The data describe a price/time-priority double-auction market without an official market maker. Five-level snapshots are not a complete order-by-order audit trail. In particular, unique order identifiers are absent. Modern order-book data with different fields or exchange rules cannot be assumed to produce identical measurements.

## Returns: four empirical constraints

The review begins with simple returns $(p_{t+\tau}-p_t)/p_t$ and their approximation by log-price differences. For small moves these are similar; for large moves, exact log and simple returns differ. Fix the convention before estimating tails or comparing horizons.

First, return distributions have fatter tails than a Gaussian at short horizons. Figures 1–2 compare empirical distributions with Gaussian and Student alternatives. The reviewed U.S. evidence gives survival-tail exponents approximately 2.8–3, above two and thus consistent with finite variance under an ideal power-law asymptote. This does not identify a unique distribution: the review lists Student, hyperbolic, normal-inverse-Gaussian, and truncated-stable candidates without a universal winner.

A survival exponent and density exponent differ by one under the corresponding smooth power-law model. The review later reports order-size density exponents using $1+\mu$. Confusing those with return survival exponents would change the implied existence of moments and any simulation calibration.

Second, short-horizon signed returns have rapidly decaying linear autocorrelation. The BNP examples at one and five minutes show little evidence of persistent signed dependence after the shortest lags. This is a statement about linear correlation at the sampled horizons, not proof of independence, absence of nonlinear predictability, or profitability after microstructure costs.

Third, absolute returns have long-lived dependence. The review reports first-lag correlation above 70% in its five-minute example, correlation still above 10% after several hours, and a rough power-law decay exponent around 0.4. It contrasts this with 0.1–0.3 estimates in other studies. The fit is described approximately; no confidence interval, threshold selection, or formal long-memory comparison is supplied.

Uncorrelated returns can therefore coexist with predictable variation in their magnitude. This does not require that the unconditional process be nonstationary: a stationary process can have time-varying conditional variance. The source's informal contrast with identically distributed observations should not be turned into a proof of structural instability.

Fourth, standardized returns look more Gaussian at longer aggregation horizons. Figure 5 compares daily, weekly, and monthly S&P 500 returns. This is an empirical convergence pattern, not evidence that daily tail risk can always be scaled by square root of time or that a finite monthly sample has a Gaussian extreme tail.

## The clock is part of the estimator

Calendar time advances in seconds or minutes regardless of activity. Event time advances with submissions or recorded order events. Trade time advances only with transactions. Tick time advances when the price changes. These clocks select different observations and weight quiet and busy periods differently.

Event time can smooth intraday intensity variation because each step contains an event by construction. It does not make the underlying point process homogeneous in calendar time. Trade time excludes nonexecuting order submissions, while price-change time excludes transactions that consume depth without moving the measured price.

Trade records alone cannot reconstruct every midpoint change: a new limit order inside the spread can change the midpoint without a trade. The exact price definition—transaction, midpoint, bid, or ask—must therefore accompany any claim about tick-time behavior.

The review reports an average 8,562 transactions per day in its Figure 6 discussion. It compares seventeen trades with approximately one minute and 1,049 trades with approximately one hour. The 1,049-trade distribution is more Gaussian than the seventeen-trade distribution and more Gaussian than the one-hour calendar distribution. These are approximate average-time correspondences, not constant conversion factors at every moment.

Timestamps are recorded to milliseconds, but the authors warn that guaranteed accuracy may be only a second or several hundred milliseconds. More printed digits do not establish finer synchronization accuracy. This matters when interpreting short-lag correlations or ordering cross-asset events.

## Persistent order signs and volatility–activity relations

Classify transactions at the ask as positive and at the bid as negative. For BNP, the reviewed empirical sign autocorrelation starts around 0.3 at short trade-time lags and decays approximately with exponent 0.7. Earlier work reports exponents around 0.5. These estimates are not identical universal constants.

In tick time, short-lag sign dependence is lower, around 0.10, but remains positive at longer lags. The authors interpret the difference as evidence consistent with large parent orders being split into smaller trades that progressively consume a quote. It supports an execution mechanism but does not uniquely distinguish order splitting from all alternatives without identified parent orders.

Figures 8–9 relate the second moment of returns after $N$ trades to $N$, approximately linearly in their sample. Numbers of trades can therefore serve as a proxy for activity-related volatility. Share volume is another object: earlier large-stock evidence finds heavy tails and persistence in volume, with much of that persistence related to transaction counts.

The review's subordination representation assumes centered returns are approximately Gaussian conditional on trade count, with variance $aN$:

$
f(x\mid N)=\frac{1}{\sqrt{2\pi aN}}\exp\left(-\frac{x^2}{2aN}\right),\qquad
p_\tau(x)=\int_0^\infty f(x\mid N)K_\tau(N)\,dN.
$

Here $K_\tau$ describes the random operational clock over a calendar interval. Mixing different activity levels can create non-Gaussian calendar-time returns even if the conditional distribution is Gaussian. Actual counts are discrete; the integral is a continuous-clock representation or approximation. Zero-count intervals also require explicit treatment rather than evaluating a Gaussian density with zero variance.

An exponential clock kernel is discussed as an empirical approximation in cited work. It is not the count distribution implied by independent constant-rate arrivals, which would be Poisson. Thus a convenient Gaussian-mixture interpretation does not justify an independent homogeneous order-arrival model.

## Arrivals and volumes in the order book

BNP interarrival durations are poorly fit by an exponential distribution in Figures 11–12. A Weibull is a plausible candidate in the displayed comparison; other studies use q-exponentials or autoregressive conditional-duration models. The review does not publish a parameter table or formal likelihood comparison establishing a universally best distribution.

Counts of transactions over one-, five-, fifteen-, and thirty-minute windows likewise resist a single simple distributional fit. The text mentions lognormal and gamma candidates but says neither fully describes the empirical shapes. Intraday seasonality is a potential contributor; pooling times of day without adjustment can mix different intensities.

Market-order sizes normalized by their mean exhibit a reported density exponent around 2.7 across the four stocks. Limit-order sizes have a rough exponent around 2.1, but normalization collapses their distributions less well and coefficients differ more across stocks. Orders also cluster at round sizes such as hundreds or thousands of shares in cited work.

The paper uses a Hill estimator for power-law coefficients but omits its threshold, tail sample size, uncertainty, and sensitivity plots. A reproducible tail analysis must specify those inputs. Visual straightness on log axes is not sufficient to establish a power law over the full distribution, and mean normalization does not prove a common economic scale across securities.

## Placement, depth, and reconstruction limitations

For an arriving bid at $b$, define distance from the preceding best bid as $b_0(t^-)-b$; for an ask at $a$, use $a-a_0(t^-)$. Zero means joining the current best quote. Negative distance improves it inside the spread, while positive distance is deeper in the book.

Figures 16–17 show a sharp peak near zero and heavier tails than a Gaussian, with asymmetry because inside-spread placement is constrained. The review compares broad placement estimates from other exchanges, including density exponents around 1.6 for Paris, 2 for New York, and 2.5 for London. These are external-study results; the authors' own five-level data cannot observe the full far-from-market placement distribution.

Average displayed quantity grows away from the best quote across the observed five levels. This is an average-book shape, not the executed liquidity available to an investor of a particular size. Queue priority, cancellation, hidden liquidity, and the book's response to trading are not captured by reading a static average-depth curve.

Reported average adjacent-level gaps are approximately 1.5 ticks for BNP, 2 for Société Générale, and 2.5 for Renault; corresponding spread-to-gap ratios are about 2, 2.2, and 2.4. France Telecom is described as having a gap below one tick with a ratio around 1.5. That sub-tick description is difficult to reconcile with distinct occupied price levels under a fixed minimum tick; the PDF does not explain the tick conversion or possible rule variation. It should be checked against exchange price increments before calibration.

For lifetime statistics, a detected cancellation is matched backward to an earlier submission with the same price and quantity. Unmatched cancellations are discarded. Estimated density exponents are roughly 1.3–1.6 for canceled and executed orders, with plot guides around 1.4 and 1.5. The cutoff above about 20,000 seconds follows partly from excluding orders submitted on previous days.

This matching is not equivalent to observing order identities. Multiple orders can share a price and size; partial fills, modifications, level migration, and day boundaries can create selection or matching errors. The source does not give complete conflict-resolution rules. Its lifetime results are conditional on the reconstruction, and differ from some earlier cancellation exponents.

Five-minute submission counts have the familiar U-shaped intraday pattern, with a quadratic fit displayed and variation by as much as a factor of ten. A simulation calibrated to one average arrival intensity would miss those time-of-day effects even if its unconditional count histogram looked plausible.

## Market impact is linked to, but not determined by, the book statistics

The review relates expected price movement after a trade to order size, displayed depth, and persistent order signs. It cites a rescaled concave impact curve for one thousand NYSE stocks during 1995–1998, with small-volume behavior of order a square-root power and slower growth at larger sizes.

It does not estimate a new universal impact function with complete coefficients. Individual-transaction impact, parent-order execution cost, temporary impact, and permanent information effects are different quantities. The book statistics alone do not identify all of them or justify applying a reported exponent to an institutional execution without matching units and horizon.

## Asynchronous covariance: realized, overlap, and Fourier methods

A synchronous realized covariance sums products of matching return increments. Tick observations are asynchronous, so naive alignment or previous-price interpolation can attenuate measured correlation as sampling intervals shrink. This contributes to the Epps effect; it is not necessarily the whole explanation for every observed high-frequency decline in correlation.

For asset $i$, let increments $\Delta p^i_m$ cover intervals $I^i_m=(t^i_{m-1},t^i_m]$. A consistent Hayashi–Yoshida reconstruction is

$
\widehat C^{HY}_{ij}=\sum_{m,n}\Delta p^i_m\Delta p^j_n\,
\mathbf1\{I^i_m\cap I^j_n\text{ has positive length}\}.
$

It includes every overlapping interval pair rather than forcing observations onto a common grid. Endpoint conventions must avoid counting intervals that merely touch. A time-ordered overlap scan can compute the sum without comparing every pair. This is integrated covariance, not a correlation coefficient until normalized by appropriate variance estimates.

The source states a continuous diffusion-semimartingale setting. The estimator does not automatically solve measurement noise, price discreteness, endogenous timing, or jumps under every sampling scheme. Those require their own assumptions and methods. The paper refers readers to specialist econometrics reviews for those issues.

The Fourier approach estimates covariance through products of Fourier coefficients of irregularly sampled price changes, after rescaling the observation window to $[0,2\pi]$. This avoids a common synchronous grid but requires a truncation choice and numerical treatment.

Equation 10 has an integration-by-parts sign problem under the conventional cosine coefficient it describes. Since $d\cos(kt)=-k\sin(kt)dt$, the identity is $\int\cos(kt)dp=[\cos(kt)p]+k\int p\sin(kt)dt$, with a plus before the integral. The printed expression has a minus. Original Malliavin–Mancino conventions should therefore be checked before coding the displayed formula. The review does not specify a complete truncation-selection or noise-robust implementation.

## Random matrices: null spectrum and a source convention error

Sample correlations are noisy when the number of assets is large relative to the available time observations. This particularly affects small eigenvalues, whose estimated low-risk directions can tempt an optimizer into unstable portfolios. Comparing the spectrum with a null model can help diagnose sampling noise.

For standardized independent observations with $q=N/T$, a consistent asymptotic null density on its continuous support is

$
\rho(\lambda)=\frac{\sqrt{(\lambda_+-\lambda)(\lambda-\lambda_-)}}{2\pi q\lambda},\qquad
\lambda_\pm=(1\pm\sqrt q)^2.
$

When $q>1$, the corresponding sample covariance has additional zero-eigenvalue mass. The review instead prints a formula using $Q$ as though $Q=T/N$, while defining it in prose as $N/T$. Its support $1+1/Q\pm2\sqrt{1/Q}$ and prefactor require the reciprocal convention. This mismatch must be repaired consistently, not half-corrected by changing only the endpoints.

The formula is a null benchmark, not a universal finite-sample confidence band. Serial dependence, heavy tails, missing observations, and population correlations alter the comparison. An eigenvalue outside the simple null bulk is evidence against that null, not proof of a persistent alpha-producing factor. Eigenvalues inside it are not proven devoid of all economically relevant information.

Reviewed Plerou studies include thirty-minute returns for one thousand U.S. stocks in 1994–1995, 881 in 1996–1997, and daily returns for 422 stocks over 1962–1996. They report much of the spectrum within random-matrix bounds, with a dominant market direction and other deviating vectors associated with sectors. These are cited empirical findings, not a new optimized portfolio test by this review.

## Correlation networks and dynamic asset trees

Transform pairwise correlations into distances $d_{ij}=\sqrt{2(1-\rho_{ij})}$, ranging from zero for perfect positive correlation to two for perfect negative correlation. A minimum spanning tree connects all $N$ stocks with $N-1$ edges while minimizing total distance. Kruskal's or Prim's algorithm can implement this extraction; the review defines the criterion rather than selecting a software routine.

The tree is a sparse summary of a much larger correlation matrix. It can reveal economically interpretable groups, but discards many relationships. Constructing a tree does not prove the entire true correlation structure is ultrametric, nor that its edges are causal channels.

The dynamic-tree example uses 477 stocks with 5,056 split-adjusted closing prices from 2 January 1980 to 31 December 1999. Windows contain one thousand daily returns, step approximately twenty-one trading days, and give 195 overlapping windows. Overlap means adjacent tree observations are not independent.

A separate taxonomy illustration has 116 S&P 500 stocks over 1982–2000, 4,787 prices per stock, the same window width, and a tree centered on 1 January 1998. General Electric is its central vertex, with eight layers and twelve Forbes sector labels. Some branches align closely with sectors; others are mixed.

Mean occupation layer is the average graph-step distance from a chosen root: $\ell=N^{-1}\sum_i\operatorname{level}(v_i)$. Graph levels are integer edge counts, not the weighted correlation distances. A highest-degree node is one proposed root; static and dynamic choices can differ. The source says several choices give similar results but does not publish all sensitivity calculations.

Higher market-wide correlation during the 1987 crash compresses distances and changes tree structure. Because a four-year window contains the crash for many successive dates, the apparent disturbance spans roughly 1986–1990. That duration is partly a windowing artifact, not proof of a four-year causal shock. Lead–lag correlations described as a pulling effect likewise need caution: asynchronous trading and common news can generate apparent direction without direct corporate influence.

## Reproduction priorities and limitations

A faithful reconstruction must retain separate datasets for short-horizon returns, four-stock book statistics, reproduced external figures, and long-horizon correlation trees. It needs exact sampling and carry-forward rules, corporate-action treatment, trade-sign classification, handling of auctions and overnight intervals, timestamp precision, tail thresholds, order-reconstruction rules, and dependence-aware uncertainty. Many are not fully specified here.

The review primarily reports visual comparisons and approximate exponents, with limited parameter tables and no common held-out validation exercise. No net trading performance follows from reproducing a stylized fact. Its value is as a collection of empirical constraints and measurement warnings: model activity and conditional risk, account for the chosen clock, respect incomplete order data, and distinguish robust structure from finite-sample patterns before using them in risk or execution decisions.
