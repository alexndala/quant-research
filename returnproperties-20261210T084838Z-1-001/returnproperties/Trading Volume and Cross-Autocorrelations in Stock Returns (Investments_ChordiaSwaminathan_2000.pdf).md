# Trading Volume and Cross-Autocorrelations in Stock Returns

Tarun Chordia and Bhaskaran Swaminathan, *The Journal of Finance* 55(2), April 2000, 913–935. Source: [Investments_ChordiaSwaminathan_2000.pdf](../../Finance/Investments_ChordiaSwaminathan_2000.pdf), 23 pages. Printed pages are PDF page plus 912. The paper analyzes historical lead–lag relationships, rather than reporting a costed trading strategy.

## Why this matters

A lagged market signal can predict a portfolio because securities incorporate shared information at different speeds, because closing prices are stale, or because the portfolio's own returns are persistent. These mechanisms have different implications for signal design and backtesting. This paper uses turnover-sorted portfolios, vector autoregressions, and lead/lag market betas to distinguish some of them.

The central finding is that higher-turnover portfolios lead lower-turnover portfolios even within size groups and at weekly frequency. The novelty is the connection between turnover and relative information-adjustment speed beyond the familiar large-stock/small-stock relationship. The evidence is historical and conditional; Granger predictability does not establish that increasing a firm's turnover would causally accelerate price discovery.

## Universe, formation, and return measurement

The portfolio sample uses CRSP NYSE/AMEX ordinary common shares from January 1963 through December 1996. It excludes closed-end funds, REITs, ADRs, and Americus trust components. Nasdaq is not in the main stock universe. At each year's beginning, rank firms by prior-December market equity into four equal size groups. Within each group, rank by the previous year's average daily turnover into four equal groups. At least 90 daily volume observations in the prior year are required. Composition is held fixed for that calendar year.

Turnover is daily shares traded divided by shares outstanding at that day's end, then averaged over the formation year. It is not dollar volume, a total shares-traded rank, or a contemporaneous volume surprise. The motivation is reduced mechanical correlation with size: sample size/raw-volume correlation is 0.78, while size/turnover correlation is 0.15. Turnover still correlates 0.60 with raw volume. Its residual relationship to size is addressed with conditional sorts and additional comparisons.

Let $P_{ij}$ denote size quartile $i$ and turnover quartile $j$, each ordered low to high. Daily and weekly returns are equal-weighted averages of available stock returns. For the daily series, exclude a stock's return on date $t$ if it did not trade on either $t$ or $t-1$. This removes stale-close observations but changes the cross section dynamically. It is not equivalent to assigning zero return or carrying a fixed fully invested portfolio through every nontrading day. The source notes that this raises small-stock daily means and can suppress low-turnover autocorrelation.

Weekly returns are nonoverlapping Wednesday-close to Wednesday-close stock returns, averaged across available firms. Tuesday- and Friday-ending alternatives are robustness checks. These are not averages of five daily portfolio returns with an identical constituent screen. There are 8,560 daily and 1,774 weekly portfolio observations before lag trimming. Missing-return handling is stated; exact CRSP trading/nontrading flags, delisting-return treatment, corporate-action filters, tie breaks, and calendar rules for holiday Wednesdays are not fully specified. They should be documented for replication.

Descriptive results generally average annual cross-sectional size/turnover statistics through time. In the largest size quartile, mean capitalization actually falls from about USD 3.516 billion for the lowest-turnover group to 1.595 billion for the highest. This reversed size ordering is useful: a high-turnover lead there cannot simply be attributed to high-turnover stocks being larger.

## Autocorrelation is an incomplete speed measure

Low-turnover portfolios tend to have more persistent returns. For the largest size quartile, first-order daily autocorrelation is 0.25 for $P_{41}$ and 0.19 for $P_{44}$; Wednesday weekly values are 0.13 and 0.10. In the smallest size quartile the daily first-order relation reverses, partly because the nontrading screen removes informative observations. Sums over ten daily or four weekly autocorrelations give more consistent ordering.

A delayed response need not produce positive autocorrelation. If one security responds only to yesterday's independent common shock, its returns can be serially uncorrelated despite being delayed. Another security responding partly today and partly tomorrow can have positive autocorrelation while responding earlier. This motivates cross-security tests instead of interpreting every larger own autocorrelation as mechanically slower adjustment.

The simple AR(1)-with-correlated-innovations explanation imposes a useful bound. If $L_t=\phi_LL_{t-1}+\epsilon_t$ and the other portfolio's past carries no additional predictive information, then $\operatorname{Corr}(L_t,H_{t-1})=\phi_L\operatorname{Corr}(L_{t-1},H_{t-1})\le\phi_L$ for positive $\phi_L$. Observed low-turnover cross-correlations with lagged high-turnover returns exceed their own autocorrelations in all size groups. This rejects that particular representation; it does not rule out every time-varying expected-return model.

## Bivariate predictive regressions

Within each size group take $L_t=r_{i1,t}$ and $H_t=r_{i4,t}$. Estimate

$
L_t=a_0+\sum_{k=1}^K a_kL_{t-k}+\sum_{k=1}^K b_kH_{t-k}+u_t,
$

$
H_t=c_0+\sum_{k=1}^K c_kL_{t-k}+\sum_{k=1}^K d_kH_{t-k}+v_t.
$

Use $K=5$ for daily observations and $K=1$ for weekly observations. Ten daily lags reportedly give similar results; further weekly lags add noise. Because both equations have identical regressors, separate OLS gives the system coefficient estimates. Inference uses White heteroskedasticity corrections, not a stated general HAC correction for arbitrary residual serial dependence.

The first test asks whether $\sum b_k>0$ after controlling for the low-turnover portfolio's own lags. This is the authors' signed-sum modification of a Granger test. It is not the standard joint restriction that every $b_k=0$: mixed positive/negative coefficients can sum to zero despite predictive content. The second, cross-equation test compares $\sum b_k-\sum c_k$ with zero. Its standard error needs cross-equation covariance, not the sum of two coefficient variances computed as if independent.

Single restrictions use one-sided asymptotic $Z$ tests. Across the four pairs the authors also estimate under inequality-constrained alternatives and report Wald statistics. The null reference for inequality restrictions is a chi-square mixture, including a mass at zero, rather than a single ordinary chi-square law. They use ordinary chi-square critical values as a conservative practical benchmark and do not compute all mixture weights. The paper motivates this partly through power arguments; its reported significance should be described as its chosen asymptotic procedure, without claiming exact finite-sample size control. Table symbols are unusual: one star denotes 1%, two 5%, and three 10%.

## Magnitudes and directional evidence

In the largest size group, daily $\operatorname{Corr}(H_{t-1},L_t)=0.30$, compared with $\operatorname{Corr}(L_{t-1},H_t)=0.12$. Weekly values are 0.15 versus 0.06. The pattern appears in every size quartile. Those are correlations, not regression slopes or tradable expected returns.

Table III's daily high-to-low lag-sum coefficients are 0.4511, 0.2507, 0.2129, and 0.1993 from smallest to largest group. Reverse-direction lag sums are 0.1565, −0.0912, −0.3154, and −0.3758. Cross-equation $Z$ values are 5.05, 3.05, 3.18, and 3.97, each significant at 1% in the reported upper-tail test. The four-restriction joint Wald statistic is 75.15. Adjusted $R^2$ for low-turnover equations ranges from 0.09 to 0.22; it is only 0.05–0.11 for their high-turnover counterparts.

The largest-group one-day high-to-low slope is 0.1706. Holding the other regressors fixed, an additional one percentage point in today's high-turnover return predicts 0.1706 percentage points in tomorrow's low-turnover return. It is not a 17.06% portfolio return. The high-turnover daily standard deviation is 1.10%, so a one-percentage-point change is plausible in sample. Reverse one-day slope is −0.2160, showing that conditional negative reverse coefficients can coexist with the primary high-to-low lead. Shared information plus different adjustment speeds can produce this pattern without a standalone contrarian mechanism.

Weekly high-to-low slopes are 0.2423, 0.1506, 0.1374, and 0.0836. The largest-group low-to-high slope is −0.1413. Weekly cross-equation $Z$ values are 1.92, 1.18, 1.37, and 1.66; the second group is not individually significant at conventional one-sided levels, while the joint statistic 24.21 is significant at 1%. Thus the weekly directional result is supported jointly, not equally strongly in every individual pair.

The VAR is fitted and tested over the historical sample. No rolling fit, untouched holdout set, forecast transaction timing, or net-return portfolio is evaluated. In-sample significance across long samples is evidence about dependence, not an out-of-sample Sharpe estimate.

## Market-relative adjustment through Dimson regressions

For $O_t=H_t-L_t$, estimate

$
O_t=\alpha_O+\sum_{k=-K}^K\beta_{O,k}r_{m,t-k}+e_t.
$

The market proxy is the equal-weighted NYSE/AMEX portfolio. Use five leads and five lags for daily data, two each for weekly data, with White-corrected standard errors. Negative $k$ are future market returns. They diagnose relative timing and must never be used as available trading signals at date $t$.

The proposed faster-adjustment signature is $\beta_{O,0}>0$ and $\sum_{k>0}\beta_{O,k}<0$: high-turnover stocks respond more now, low-turnover stocks more later. These inequalities are an empirical signature relative to the benchmark. Without restrictions on exposures, shock loadings, and response shapes, they are not a universal necessary-and-sufficient identification theorem for information speed.

Table IV daily contemporaneous coefficients are 0.4832, 0.7941, 0.8584, and 0.5600; lag sums are −0.2688, −0.3652, −0.4239, and −0.2752. All are significant at 1%. Weekly contemporaneous coefficients are 0.5114, 0.6848, 0.6871, and 0.4872; lag sums are −0.1929, −0.1858, −0.1971, and −0.1311. Joint lag-sum Wald statistics are 493.31 daily and 101.94 weekly.

The daily largest-group lead sum is +0.1286: today's high-minus-low return also relates to future equal-weighted market returns, consistent with the fast group leading part of that benchmark. A market index assembled from stocks with different adjustment speeds is not a frictionless instantaneously observed news innovation. The comparison therefore establishes relative timing rather than identifying an external economic announcement.

## Checks against size and stale trading

The daily nontrading exclusion, weekly sampling, and large-stock results all weaken a pure stale-close explanation. Repeating VARs with post-1980 data reportedly gives similar results, though the numerical outputs are not shown. The authors cite independent evidence of low nontrading incidence in large NYSE/AMEX stocks; that contextual evidence is not a security-by-security stale-price correction estimated here.

They also pair high-turnover stocks from a smaller size quartile with low-turnover stocks from the next larger quartile: $(P_{21},P_{14})$, $(P_{31},P_{24})$, and $(P_{41},P_{34})$. Despite being smaller, the high-turnover group still leads. For example $P_{21}$ is roughly four times the size of $P_{14}$ but has around one-fifth its turnover. Cross-correlations and unreported VARs support the turnover direction. This is stronger than merely noting low unconditional size/turnover correlation, although it cannot remove every correlated omitted characteristic.

Changing the weekly endpoint to Tuesday or Friday and using value-weighted market proxies gives similar qualitative results. The paper acknowledges weekly autocorrelation seasonality: Wednesday results are not simply assumed representative without these checks. No detailed modern quote-midpoint or intraday synchronization test is included.

## Individual-stock delay measure and ex ante characteristics

The individual-stock exercise uses the CRSP NYSE/AMEX intersection with annual IBES coverage, 24,704 firm-years described over 1976–1996. The text says annual delay regressions run from 1977–1996; this start-year difference should be resolved when matching exact counts. Roughly 1,200 firms per year and about 77 per extreme portfolio are reported.

Each year's daily return regression includes five market leads, contemporaneous market return, and five lags. Define

$
x_i=\frac{\sum_{k=1}^5\beta_{i,k}}{\beta_{i,0}},\qquad
DELAY_i=\frac1{1+e^{-x_i}}.
$

The function is a logistic **sigmoid**, although the paper calls it a logit transformation. Higher values indicate more delayed loading relative to the contemporaneous loading. The transform bounds extreme ratios but does not solve a near-zero or negative contemporaneous-beta denominator. The claimed equivalence between separate contemporary/lagged inequalities and a ratio ordering needs sign and exposure assumptions; it is not generally true for arbitrary estimated betas. No explicit denominator floor or stock-exclusion rule for unstable betas is supplied.

Sort by prior-December size and then by **that year's realized DELAY**. Compare extreme DELAY quartiles using prior-year characteristics: average raw volume and turnover, December size and price, return standard deviation, and analyst count as of prior September. Relative spreads use beginning/end-year averages from a separate NYSE-only 1980–1989 dataset. These are descriptive links from prior characteristics to subsequently measured adjustment, not portfolios that could have been formed in real time using future DELAY.

Annual portfolio medians are averaged over time. In the smallest group, low-delay/high-delay raw volume is 11,777 versus 6,422 shares/day, and turnover 0.193% versus 0.132%/day. DELAY itself is 0.35 versus 0.70. In the next two size groups, raw volume is 27,342 versus 15,663 and 61,394 versus 46,238; turnover is 0.217% versus 0.146% and 0.206% versus 0.169%. These correspond to roughly 25–45% lower raw volume and 18–33% lower turnover for slower groups.

The largest group is an exception for turnover: 0.187% for low DELAY versus 0.194% for high DELAY. Raw volume is still lower for high DELAY, 128,966 versus 209,481 shares/day, but capitalization also differs materially, USD 2,214.57 million versus 3,662.73 million. This exception prevents interpreting the stock-level analysis as uniformly confirming a turnover effect independent of every size difference. Slower groups generally have fewer analysts and lower volatility. Spread differences are not economically large and come from a narrower sample.

Even the smallest high-delay group has median 6,422 shares/day; its fifth-percentile volume is 1,103 shares/day. This argues against the entire result arising from almost-never-traded firms. It does not quantify implementation costs or guarantee fills at the sampled closing prices. Individual Dimson betas are noisy, as the authors acknowledge.

## Interpretation and replication boundaries

The combined evidence supports differential response to common information as a meaningful source of historical cross-autocorrelation. Own-return controls address a simple persistence explanation; weekly and large-stock tests address some stale-trading mechanisms; market lead/lag loadings and individual characteristics provide complementary evidence. None is a randomized experiment establishing turnover as the unique causal driver. Analyst coverage, investor attention, institutional ownership, and other liquidity characteristics can covary.

An exact replication should preserve annual formation, lagged turnover measurement, the daily nontrading screen, direct weekly construction, equation-specific lag counts, system covariance for asymmetry tests, and the unusual significance-symbol convention. Data cleaning, delisting handling, unstable-delay ratios, and endpoint counts need explicit choices where the source is silent. The paper offers no fitted impact model, commissions, bid–ask execution assumptions, borrowing charges, turnover limits, or live trading validation. The authors explicitly suggest that costs may overwhelm exploitable gains. Its most reliable application is as a model of historical information diffusion and a warning that a predictable closing-price series is not automatically an implementable return stream.
