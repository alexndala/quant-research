# Idiosyncratic Risk and Security Returns

Burton G. Malkiel and Yexiao Xu. Working paper, revision May 2004. Source: [original PDF](<../../Finance/AbnormalReturnsLowVol_MalkielXu_2004.pdf>). This note covers all 57 PDF pages, including the model, eleven tables, and Figure 1. Printed main-text pages start at PDF p. 3; page references below use PDF numbering.

## Why this matters

The proposition that diversifiable risk cannot command a premium depends on investors being able and willing to hold the relevant diversified portfolio. Malkiel and Xu formalize what happens when some investors cannot hold certain securities. Market clearing then forces the remaining investors to absorb a different effective supply of assets. Their risk-bearing portfolio differs from the observable value-weighted market, so a residual relative to that observable market can contain priced risk.

For a quantitative researcher, the useful distinction is between genuinely asset-specific noise and risk that is residual only relative to an incomplete benchmark. The model prices covariance with an aggregate undiversified residual portfolio. It does not generally price every stock's standalone residual variance positively. The empirical work supports positive residual-volatility associations in several historical specifications, especially when assigning portfolio-level volatility to individual stocks. These are not interchangeable with a trading signal based on the previous month's daily stock residuals.

The paper is best used as a model and measurement study. It does not report a fully costed investment strategy, a live forecasting experiment, or direct identification of constrained investors' holdings. Its strongest results therefore motivate hypotheses about risk-bearing capacity and factor measurement rather than establish a ready-to-trade high-volatility anomaly.

## Novelty and assumptions

The contribution is to place heterogeneous investment opportunity sets inside a simple mean–variance market-clearing model. Unlike an argument that requires independent residuals from the outset, the general result permits correlated residual returns. It then derives a more restrictive individual-variance implication under additional assumptions. The empirical design revisits Fama–MacBeth portfolio regressions, Fama–French-style individual-stock regressions with assigned portfolio estimates, Japanese equities, and an illustrative residual-risk factor.

There are $n$ investors, risky-return vector $R$, expected returns $\mu$, covariance matrix $V$, risk-free rate $r$, and dollar supply vector $S$. Investors have common risk tolerance $\tau$ and objective

$
\max_{X_j}\ E[W_j]-\frac{1}{2\tau}\operatorname{Var}(W_j),\qquad
W_j=W_{0,j}(1+r)+X_j'(R-r\mathbf 1).
$

Borrowing and lending at the same risk-free rate are unrestricted. The covariance matrix and supply are exogenous, beliefs are common, and the objective is quadratic in portfolio dollar positions. Exponential utility with normally distributed wealth provides one interpretation, but the mean–variance formulation itself is the operative assumption. There is no endogenous information acquisition, trading-cost optimization, or strategic interaction among institutions.

For an unconstrained investor, the first-order condition is

$
X_j=\tau V^{-1}(\mu-r\mathbf 1).
$

With all investors unconstrained, summing demands and imposing market clearing gives Eq. (4):

$
\mu-r\mathbf 1=\frac{1}{n\tau}VS.
$

Let $M=\mathbf 1'S$ and $\alpha=S/M$. The market has variance $\sigma_m^2=\alpha'V\alpha$ and beta vector $\beta=V\alpha/\sigma_m^2$. Premultiplying the equilibrium equation by $\alpha'$ yields the ordinary CAPM relation $\mu-r\mathbf 1=\beta(\mu_m-r)$. The argument depends on market clearing and identical feasible opportunity sets; it is not merely a statistical regression identity.

## Constrained equilibrium: a reconstructable formulation

The illustrative economy has three risky securities, $a,b,c$. Group 1 cannot own $a$, group 3 cannot own $c$, and group 2 is unrestricted. A restriction sets a position to zero rather than imposing a generic short-sale constraint on all securities. Let $P_g$ select the securities available to group $g$. Its demand embedded back into the full asset space is

$
X^{(g)}=\tau Q_g(\mu^c-r\mathbf 1),\qquad
Q_g=P_g'(P_gVP_g')^{-1}P_g.
$

For the unrestricted group $Q_2=V^{-1}$. This selection-matrix expression is an equivalent implementation of the block matrices in pp. 11–12. It avoids copying a typographic inconsistency in the displayed three-by-three covariance matrix: any covariance matrix used computationally must be symmetric with the correct $ab$, $ac$, and $bc$ entries.

Write $\eta_g=n_g/n$ and $\eta=\eta_1+\eta_3$. Define $Q_c=(\eta_1Q_1+\eta_3Q_3)/\eta$ when $\eta>0$. The source denotes $Q_c$ by $(V^*)^{-1}$. Aggregate risk-bearing demand is governed by

$
H=\eta Q_c+(1-\eta)V^{-1},\qquad
\mu^c-r\mathbf 1=\frac{1}{n\tau}H^{-1}S.
$

This is Eq. (9), with notation streamlined. It requires the aggregate matrix to be invertible. For example, a positive unrestricted population and positive-definite $V$ ensure positive definiteness. A market with an unavailable asset for every investor and positive supply would require separate treatment; existence is not automatic for arbitrary restrictions.

Define effective supply

$
S^*=V^{-1}H^{-1}S
=\big[\eta Q_cV+(1-\eta)I\big]^{-1}S.
$

Then Eq. (10) becomes $\mu^c-r\mathbf 1=(n\tau)^{-1}VS^*$. The unconstrained investors behave as if the market portfolio were based on $S^*$ rather than $S$. Normalizing $S^*$ gives a tangency direction when its total is nonzero; its weights need not match observable capitalization weights or be nonnegative in every parameterization.

This supplies a simple numerical reconstruction recipe: choose a symmetric positive-definite $V$, dollar supplies $S$, group shares, and risk tolerance; build the selection matrices; solve the linear system for expected excess returns; compute observed-market betas; and compare the CAPM-implied returns with the constrained equilibrium. The paper does not calibrate these primitives to the empirical sample, so any numerical example beyond its equations would be an independent illustration rather than an estimated model result.

## What risk is actually priced

The authors express effective supply as the actual supply plus an adjustment, $S^*=S+\eta\omega$. Let $\omega_*=\omega/M$ and define the covariance matrix of residuals relative to the actual market as

$
V_\epsilon=V-\sigma_m^2\beta\beta'.
$

Eliminating aggregate risk aversion using the observed market premium yields Eq. (13):

$
\mu^c-r\mathbf 1=\beta(\mu_m^c-r)+k\delta V_\epsilon\omega_*,\qquad
k=\frac{\eta}{1+\eta\omega_*'\beta},\qquad
\delta=\frac{\mu_m^c-r}{\sigma_m^2}.
$

The source calls $\delta$ a market Sharpe ratio, but its denominator is variance. It is a premium-to-variance ratio, not the conventional premium-to-standard-deviation Sharpe ratio. That distinction is necessary to preserve the units of the equation.

For $\epsilon_m^I=\omega_*'\epsilon$, the extra term for stock $i$ is proportional to $\operatorname{Cov}(R_i,\epsilon_m^I)$. Eq. (14) rewrites it as a two-beta relation with

$
\beta_{I,i}=\frac{\operatorname{Cov}(R_i,\epsilon_m^I)}{\operatorname{Var}(\epsilon_m^I)},\qquad
\mu_I=k\delta\operatorname{Var}(\epsilon_m^I).
$

The covariance representation requires nonzero factor variance. A stock can have large residual variance yet little covariance with this particular aggregate risk. It can also hedge that risk. Thus the general result is not a universal positive relation between expected return and standalone stock volatility.

If off-diagonal residual covariances are approximately zero, the extra term is approximately $k\delta\omega_{*,i}\sigma_{I,i}^2$. To obtain a simple common variance slope, the authors additionally assume cross-sectional independence between supply adjustments and residual variance, replacing the adjustment by its cross-sectional mean. A positive common slope also needs the relevant mean adjustment and scalar multiplier to have the appropriate signs. These restrictions are stronger than the existence of constrained investors alone.

The source describes the resulting regression error as independent of variance. More precisely, the proposed independence assumption can imply a zero conditional mean for the adjustment error, but the product with variance generally produces heteroskedasticity and need not be statistically independent of variance. This qualification does not overturn the conditional-mean argument; it matters for inference and for interpreting the approximation as an exact theorem.

## Data and three distinct volatility constructions

U.S. returns come from CRSP, with accounting book values from Compustat. The principal historical windows are January 1935–June 1968 and July 1963–June 2000. Some portfolio-table captions instead describe January 1963–December 2000, so exact boundary dates should be resolved when reproducing each table. The individual-stock extended sample averages approximately 2,537 stocks per month and includes NYSE, AMEX, and NASDAQ where applicable. NASDAQ enters the CRSP sample in 1973. The risk-free series is a three-month Treasury-bill series from Ibbotson; reproduce its monthly return conversion explicitly.

Three quantities must remain distinct. First, individual residual standard deviation is estimated from monthly stock returns. Second, several early portfolio tests use an equally weighted average of constituent residual standard deviations. This average does not equal the residual volatility of the portfolio. Third, the individual-stock tests assign stocks a portfolio's actual residual root-mean-square error, intended to capture undiversified group risk. Diversification changes the third measure even if constituent residual standard deviations remain unchanged.

The source motivates portfolio estimates both by measurement-error reduction and correlated residuals, reporting an average absolute residual correlation around 0.33. Absolute correlation is not the signed covariance structure required by the pricing equation, so that statistic alone does not validate the proxy. Residual risk also depends on the benchmark model. Both a single-market model and the Fama–French three-factor model are used; a residual from either can contain omitted systematic risks.

## Fama–MacBeth portfolio experiment

The replication separates formation, estimation, and test periods. Stocks are ranked by market-model beta using a seven-year formation window, parameters are estimated over the following five years, and returns are tested in subsequent four-year blocks. The first formation window is shorter, 1926–1929; the authors require at least three years of formation data there to obtain a comparable universe. A stock entering a test period generally needs the preceding five-year estimation history. This eligibility requirement excludes newer listings and should not be mistaken for an unrestricted all-stock strategy.

The baseline has twenty beta portfolios. Variants use fifty beta portfolios, or five size groups followed by ten beta groups. For size-beta tests, size is measured before the testing interval; tables specify December capitalization in the last estimation year. Market-model estimates use either an equal-weighted or a value-weighted index. Portfolio regressors aggregate constituent beta, beta squared, and residual standard deviation; the mean of squared betas should not silently be replaced by the square of the mean beta.

Each test month regresses portfolio returns on some subset of beta, squared beta, residual standard deviation, and log size. Monthly coefficients are then averaged. Table 4 aims to reproduce the original Fama–MacBeth analysis and uses the conventional time-series standard error of the coefficient mean. From Table 5 onward, the authors describe a Shanken adjustment involving $1+\widehat\mu_m^2/\widehat\sigma_m^2$ and a Newey–West covariance calculation with the monthly lag parameter set to six. Their printed covariance formula is not a complete modern implementation specification: reproduce centering, finite-sample normalization, and the precise lag-weight convention explicitly rather than infer them from damaged notation.

From Table 5 onward, residual volatility is also orthogonalized to beta to address their correlation. The paper's language occasionally alternates between variance and standard deviation, but the tables label residual standard deviation. Exact orthogonalization timing and cross-sectional weighting require clarification. The return-risk equation is therefore an approximation to the theory, which is written in variance units.

Table 4 reproduces the old beta-only result reasonably closely: over 1935–June 1968, beta's coefficient is 0.0087 with $t=2.69$, versus the original study's 0.0085 with $t=2.57$. In the beta-plus-residual-standard-deviation specification, the residual coefficient is 0.0037 with $t=0.085$, insignificant. The paper acknowledges that updated CRSP coverage prevents an exact historical replication.

Increasing portfolio count and changing the index alters the results. In Table 5's fifty-portfolio, early-sample joint specification, residual volatility has coefficient 0.0507, $t=2.36$, with the equal-weighted index, and 0.0475, $t=2.17$, with the value-weighted index. In the later sample, the corresponding values are 0.0187, $t=0.92$, and 0.0529, $t=2.59$. Consequently, a broad claim of uniformly strong significance is not supported across index choices.

Table 6 adds size sorting. In its early-sample full specification, residual volatility is 0.053, $t=2.16$, under CAPM residuals and 0.051, $t=2.09$, under FF3 residuals; size is insignificant. In the later sample, the full-specification values are 0.041, $t=1.86$, and 0.040, $t=1.76$. Those are moderate results. The later-sample size-plus-volatility specification has volatility $t=1.36$, weaker than some surrounding narrative suggests. Numerical tables should therefore govern the strength of the conclusion.

## Individual-stock experiment and results

The second framework follows Fama and French's grouped-estimate approach. At each June, NYSE size breakpoints define ten groups applied to the full sample; within size groups, NYSE beta breakpoints define another ten groups. Presort betas use 24–60 preceding monthly observations. The text and captions differ slightly on whether the lagged-market-beta sum enters the presort estimate itself; this is an implementation ambiguity to test and document.

For the hundred resulting portfolios, the paper estimates post-ranking betas over the available full sample, including a lagged-market term to address nonsynchronous trading. Each stock receives its current portfolio's beta. These full-sample post-ranking estimates are an asset-pricing test device, not information available to an investor at the formation date. A genuine predictive backtest must reestimate using past data only and will not be identical to this test.

Residual volatility is estimated for 200 portfolios, formed as twenty size groups by ten beta groups, and assigned to their members. Accounting controls use the previous fiscal year's book equity, with June size and log book-to-market variables. The manuscript does not fully specify the residual-estimation window and annual updating convention for every assigned portfolio measure, or all negative-book-equity, missing-data, and delisting rules. Those omissions limit exact replication despite the substantial description of sorting.

Table 7's core estimates are as follows. Coefficients use monthly decimal returns and residual standard deviation in decimal units, not annual volatility percentages.

| Specification | CAPM-residual volatility coefficient | $t$ | FF3-residual volatility coefficient | $t$ |
|---|---:|---:|---:|---:|
| Volatility alone | 0.315 | 4.75 | 0.318 | 3.59 |
| Size and volatility | 0.234 | 3.62 | 0.265 | 3.00 |
| Beta, book-to-market, volatility | 0.280 | 4.05 | 0.405 | 4.51 |
| Beta, book-to-market, size, volatility | 0.360 | 4.87 | 0.446 | 5.43 |

For scale, a one-percentage-point difference in the volatility regressor, $\Delta s=0.01$, corresponds to 0.0036 monthly return, or 0.36 percentage points, at slope 0.360 holding controls fixed. This is a regression association, not a realized factor return or a marginal premium directly calibrated from constrained holdings.

Log size alone has slope −0.0019, $t=-3.50$, while book-to-market alone is 0.0042, $t=5.43$. With all variables included, size becomes weak. Market beta is positive in the CAPM-residual full model, 0.0081 with $t=2.44$, but negative in the FF3-residual full model, −0.0070 with $t=-2.62$. That sign change cautions against interpreting the empirical covariance structure as a clean structural decomposition.

Removing NASDAQ weakens some estimates but preserves a positive volatility association. Table 8's full specifications give 0.195, $t=3.85$, using CAPM residuals and 0.342, $t=4.83$, using FF3 residuals. This is useful exchange robustness, but NYSE/AMEX is not equivalent to a strict large-cap screen.

The liquidity control is last month's share volume divided by shares outstanding. Table 9's full specification leaves volatility at 0.360, $t=4.86$, in the full universe and 0.195, $t=3.87$, without NASDAQ. Turnover itself is insignificant there. This rules out that particular linear turnover control as the complete explanation; it does not rule out bid–ask costs, market impact, or systematic liquidity risk generally.

## Japanese evidence

The PACAP Japan sample covers stocks on the First and Second Sections of the Tokyo Stock Exchange, with accounting information where available. The source initially describes data through 2000 but the actual reported tests use January 1980–December 1999, after an initial five-year presort period. Average stock counts are approximately 1,321 in the 1980s and 1,564 in the 1990s.

The design uses December size rather than June size. Table 10 specifies one hundred size-beta portfolios and FF3 residual volatility, which differs from the U.S. 200-portfolio volatility assignment. It does not fully explain construction of the Japanese factor series or accounting availability lags. These are important missing reproducibility inputs; importing U.S. factors would change the experiment.

Over the complete Japanese test sample, volatility alone has slope 1.358, $t=1.867$. With beta, book-to-market, size, and volatility, it is 1.686, $t=3.354$. The corresponding full-model volatility slopes are 1.625, $t=2.435$, in 1980–1989 and 1.747, $t=2.322$, in 1990–1999. By contrast, volatility alone in the 1990s has $t=0.801$. Thus the cross-market support depends on conditioning; it is not an equally strong univariate result in every decade. The different scale of assigned portfolio volatilities also means Japanese and U.S. coefficients should not be directly compared as common structural prices of risk.

## Time-series factor construction and its limitations

Section 4 constructs six portfolios: two size groups, each split into three residual-volatility groups using NYSE breakpoints. Individual volatility uses market-model residuals from the preceding 24–60 monthly returns. The described factor is low volatility minus high volatility, averaging equally across the two size groups:

$
R_{I,t}=\frac{R_{B/L,t}+R_{S/L,t}}{2}-\frac{R_{B/H,t}+R_{S/H,t}}{2}.
$

That sign is the source's definition. It should not be silently reversed to match a high-volatility-return story. Factor orientation changes loading and mean signs but leaves their product unchanged when consistently applied. More fundamentally, sorting on residual variance does not ensure that the resulting long–short portfolio is independent of the market or spans the theoretical supply-adjustment portfolio. Orthogonality of a population residual is not proof of independence of a constructed factor.

The time-series tests use one hundred equally weighted size-beta portfolios. Adding the residual-risk factor to the market raises average reported fit from 69.94% to 77.09% in the early sample and 67.10% to 73.25% in the later sample. Its mean loading is 0.574 and 0.314, respectively, significant at 5% for 82% and 80% of test portfolios. Nevertheless, intercept rejection rates rise from 26% to 39% and from 14% to 16%. Better explanatory fit therefore does not establish successful asset pricing.

With all FF3 factors and the residual-risk factor, average fit is 80.20% and 82.19%; residual-factor loadings are individually significant in 54% and 77% of portfolios. The later-sample average residual-factor loading is printed as 0.000 despite substantial individual significance, illustrating why loading heterogeneity matters. There is no complete joint pricing test or independently validated trading performance reported here. Figure 1's upward average-return relation across volatility groups is descriptive evidence, not a substitute for those tests.

## Reimplementation boundaries and practical conclusions

Reproduce each experiment separately: the historical portfolio tests, the assigned-estimate individual-stock tests, Japanese tests, and the residual-factor time-series exercise use different grouping and timing conventions. Preserve standard deviation versus variance units, average constituent volatility versus volatility of portfolio returns, and ex ante versus full-sample estimates in separate data columns. Verify table coefficients and standard errors before attempting a predictive strategy.

The main missing implementation details are exact historical data vintages, share-code and corporate-action filters, negative-book-equity and missing-observation exclusions, all portfolio reconstitution conventions, the full residual-estimation calendar, and the precise covariance correction. No turnover, borrowing, impact, leverage limit, or optimal sizing rule is specified. A tradable extension requires choices and tests beyond the paper.

The defensible model conclusion is that benchmark-relative residual risk may be priced when constraints change the portfolio borne by marginal investors. The empirical conclusion is narrower than a universal high-volatility premium: historical assigned portfolio residual volatility has a strong positive association with average returns in several specifications, with meaningful sensitivity to grouping, benchmark, period, and conditioning. Whether the mechanism is constrained supply, omitted common factors, measurement error, or a combination remains unresolved by these tests.
