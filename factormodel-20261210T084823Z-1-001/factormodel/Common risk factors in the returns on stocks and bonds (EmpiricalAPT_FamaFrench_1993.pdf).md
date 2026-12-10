# Common risk factors in the returns on stocks and bonds

Eugene F. Fama and Kenneth R. French, *Journal of Financial Economics* 33(1), 1993, pp. 3–56. PDF pages in this note run from 1 to 54. [Source PDF](<../../Finance/EmpiricalAPT_FamaFrench_1993.pdf>)

## Why this matters

A factor can account for a large share of day-to-day or month-to-month return variation and contribute little to unconditional expected returns if it earns a small average premium. Fama and French test both roles in the same sample of stock and bond portfolios. The three stock factors, market excess return, small minus big and high minus low book-to-market, substantially improve the fit of stock returns in their sample. The two bond factors, term and default, account for most common bond variation and show up in stocks when the market proxy is orthogonalized. These bond factors earn near-zero sample average premiums. Most of the stock portfolios’ average-return differences are associated with the size and value factors. The market factor then links their return levels to the Treasury bill.

This is also a useful example of the difference between economic and statistical fit. Most stock pricing errors in the three-stock-factor model are small, yet the joint test across assets narrowly rejects. Adding term and default further improves bond volatility fit but makes small positive government bond pricing errors more statistically precise. Those outcomes matter when selecting a factor basis for hedging, reporting manager alpha, or imposing an expected-return model. Higher explanatory power for returns alone gives an incomplete decision rule. [Source PDF, pp. 1–4, 14–29, 33–40](<../../Finance/EmpiricalAPT_FamaFrench_1993.pdf>)

## Sample and the five factor payoffs

Use monthly total returns over July 1963–December 1991, 342 observations, with stock portfolio formation each June from 1963 onward. Key time series are the one-month Treasury bill rate from CRSP observed at the beginning of the return month, the long-term US government-bond return from Ibbotson Associates, and the Ibbotson long-term corporate Composite return. With $R_{LTG}$ and $R_{CB}$ the two bond total returns and $R_f$ the bill rate, the two bond payoff series are

$
TERM_t=R_{LTG,t}-R_{f,t},\qquad DEF_t=R_{CB,t}-R_{LTG,t}.
$

Their sign and use of total returns are essential. The paper uses the term payoff as a proxy for surprises associated with interest rates and the default payoff as a proxy for changing corporate risk conditions. Both proxies can include multiple economic channels, including duration differences and credit-spread variation. In later residual diagnostics the separately defined term and default yield spreads are predictors observed before the next return. Store the payoff and yield series separately. Modern government, credit index and Treasury bill series are approximations to the original data unless their return construction and history match.

The stock universe includes ordinary common equity from CRSP, excluding ADRs, REITs and units of beneficial interest. NYSE firms determine the breakpoints. NYSE, Amex and Nasdaq after 1972 are eligible for allocation based on those breakpoints. June year $y$ market equity $ME$ is price times shares outstanding. For the book-to-market ratio at that formation date, use book common equity $BE$ for the fiscal year ending in calendar year $y-1$ divided by market equity on the last trading day of December $y-1$. The stock needs a CRSP price at both the December and June anchors, relevant Compustat book equity and at least two years of appearance on Compustat. The last condition aims to mitigate database backfill. It is distinct from allowing only two years between a fiscal-year close and portfolio formation.

Compute $BE$ from stockholders’ equity plus balance-sheet deferred taxes and investment tax credit when available, less preferred stock. Value preferred stock using redemption, liquidation and par value in descending priority. Exclude negative book equity from the characteristic breakpoints and test cells. The market portfolio includes negative-book-equity stocks otherwise excluded from the six characteristic portfolios. Use July formation returns so that previous-year fiscal information has had time to become public. For a modern point-in-time replication additionally record publication or vendor ingestion timestamps and match firm financials to tradable share classes.

Independently sort the eligible stocks each June using the NYSE median of $ME$ and the NYSE 30th and 70th percentiles of $BE/ME$. Intersect the two size groups $S,B$ with the three book-to-market groups $L,M,H$. The six portfolios have value-weighted monthly returns from July through the next June with membership carried across the twelve months. Reproduce both the stock weights within each cell and the fixed portfolio weights across cells in the spread definitions:

$
SMB_t=\tfrac13(R_{SL,t}+R_{SM,t}+R_{SH,t}-R_{BL,t}-R_{BM,t}-R_{BH,t}),
$

$
HML_t=\tfrac12(R_{SH,t}+R_{BH,t}-R_{SL,t}-R_{BL,t}).
$

This construction pairs each size leg with equal weights across book-to-market portfolios and each value leg with equal weights across size portfolios. It reduces overlap of the two target exposures without imposing exact neutrality. The sample SMB–HML correlation is −0.08. Form $MKT_t=R_{M,t}-R_{f,t}$ from the value-weighted return on eligible market constituents just described. The market payoff’s capitalization weights differ from the component weights used in SMB or HML. A broader published market series can be used to check approximate results, but compare coverage and input versions before interpreting any differences.

The dependent returns for the equity tests are a distinct $5\times5$ independent sort. Use the same June $ME$ and lagged $BE/ME$ and the same exchange and accounting screens but use NYSE size and value quintiles. Compute value-weighted returns for each of the 25 characteristic intersections and subtract the same $R_f$. NYSE breakpoints make the small-cap cells contain many stocks without giving them much total capitalization. Table 1 reports each small-cap cell as less than 0.70% of the 25-cell aggregate market value. The largest-size group with the lowest book-to-market alone represents about 30% of it. The seven bond targets, all in excess of the one-month bill, are CRSP US government maturity portfolios of 1–5 and 6–10 years and Ibbotson corporate portfolios rated Aaa, Aa, A, Baa and below Baa by Moody’s. Do not treat the long-government or corporate Composite factor legs as interchangeable with those target portfolios. [Source PDF, pp. 4–13](<../../Finance/EmpiricalAPT_FamaFrench_1993.pdf>)

## Regression design and benchmark magnitudes

Fit monthly time-series regressions with an intercept for each target. The largest model has

$
R_{i,t}-R_{f,t}=\alpha_i+b_iMKT_t+s_iSMB_t+h_iHML_t+m_iTERM_t+d_iDEF_t+e_{i,t}.
$

The restricted models in Tables 3–6 use TERM/DEF, MKT only, SMB/HML, and MKT/SMB/HML, respectively. Table 7 uses all five. Use the same 342 common calendar months in each case. Record loadings, t-statistics, adjusted $R^2$, adjusted residual standard errors, mean returns and intercepts. Regress using dollars per dollar or percentages consistently. The monthly decimal alpha is one-hundredth the printed monthly percentage number, while factor slopes are invariant to scaling both sides by 100.

In a full-rank OLS regression with an intercept the sample identity $\hat\alpha_i=\overline{R_i-R_f}-\hat\beta_i^\top\bar F$ holds. Loadings and fit describe systematic variation, while the intercept evaluates the mean implied by the factor premiums. Under exact traded-factor pricing, the benchmark says all alphas should be zero. A near-zero intercept does not validate a particular state-variable interpretation. This is a time-series restriction on traded factors that uses their sample means for the premiums. Freely estimating cross-sectional prices for the factor exposures, as in two-pass regressions with different inputs, tests a different restriction.

Table 2 gives these checks in monthly percent units:

| Series | Mean | Standard deviation | Mean t-statistic |
| --- | ---: | ---: | ---: |
| MKT | 0.43 | 4.54 | 1.76 |
| SMB | 0.27 | 2.89 | 1.73 |
| HML | 0.40 | 2.54 | 2.91 |
| TERM | 0.06 | 3.02 | 0.38 |
| DEF | 0.02 | 1.60 | 0.21 |

Raw excess returns on the 25 stock portfolios span 0.32% to 1.05% per month. The high-minus-low book-to-market difference is positive in every size quintile and ranges from 0.19 to 0.62 percentage point. Average excess returns across the seven bonds span only 0.06% to 0.14% per month. As inputs to pricing tests the bond targets offer little average-return dispersion, but that is itself a constraint. A model generating a wide spread of predicted average bond returns would fit poorly. [Source PDF, pp. 11–19, 29–38](<../../Finance/EmpiricalAPT_FamaFrench_1993.pdf>)

## Common variation in stock and bond portfolios

In Table 3, TERM and DEF alone produce adjusted $R^2$ around 0.97–0.98 for Aaa, Aa and A bonds, 0.90 for Baa and 0.49 for below-Baa bonds. Government maturity groups are near 0.79 and 0.87. TERM loadings of about 0.45 and 0.72 rise with government bond maturity and reach about one for four higher-rated corporate portfolios. For stocks in the same two-factor specification, adjusted $R^2$ ranges roughly 0.06–0.21, even though TERM and DEF slopes are significant across all stock cells. Stock portfolios have TERM betas comparable to long-duration bonds and their DEF betas tend to exceed those of many bonds. This comparison identifies shared movements, not a default premium large enough to explain the stock size effect. DEF’s mean is only 0.02% per month.

For stocks the market-only regression produces adjusted $R^2$ above 0.90 for two cells. The three equity factors exceed 0.90 for 21 cells. The smallest five cells go from about 0.61–0.70 with market alone to 0.94–0.97 with the three factors. Three-factor SMB slopes decline monotonically with increasing size within every book-to-market column and HML slopes increase monotonically with book-to-market within every size row. The smallest low-book-to-market group’s market beta falls from 1.40 to 1.04 when adding SMB and HML, and the largest high-book-to-market group moves from 0.89 to 1.06. The raw market series correlates +0.32 with SMB and −0.38 with HML. Scattered market betas under a single-factor model can reflect omitted return components. For bonds, market alone can track noticeable common variation, particularly below investment grade. Table 4 lists low-grade market beta 0.30 and adjusted $R^2$ 0.29, while the adjacent prose says 19%. The table value aligns with the market and low-grade standard deviations and slope.

When all five raw factors are used together, the bond-specific factors have strong slopes for bonds and most stock-factor slopes lose economic significance in those regressions. In the low-grade portfolio the five-factor coefficients are 0.18 market, 0.08 SMB, 0.12 HML, 0.64 TERM and 0.80 DEF. This case fits the intuition that low-quality credit can share more of the equity return process. In the stock regressions with all five raw factors, the strong earlier stock slopes on TERM and DEF largely vanish. The next basis change shows why that result can coexist with common stock and bond variation. [Source PDF, pp. 14–29](<../../Finance/EmpiricalAPT_FamaFrench_1993.pdf>)

## Orthogonalizing the market while preserving the intercept

First regress the market excess return on the four other factors with an intercept. With $Z_t=(SMB_t,HML_t,TERM_t,DEF_t)^\top$, the estimates in equation 1 are

$
MKT_t=0.50+0.44SMB_t-0.63HML_t+0.81TERM_t+0.79DEF_t+u_t.
$

The constant is a monthly percentage and $R^2$ is 0.38. Define $RMO_t=MKT_t-\hat\gamma^\top Z_t=0.50+u_t$, where $\hat\gamma$ denotes the four slopes. Keep the constant when computing $RMO$ to retain the market payoff’s remaining premium. Replacing MKT by $RMO$ in an intercept regression then changes the four other slopes from $\hat\theta$ to $\hat\theta+\hat b\hat\gamma$, while the market slope, mean pricing error, residuals and fit remain identical. If the zero-mean residual is used in isolation, the fitted return continues to span the same columns with an intercept but the intercept changes. The paper’s retained constant matters for using a regression coefficient as an estimate of priced abnormal return.

In Table 8a, stock portfolios have market slopes around one and load on TERM and DEF around 0.8, near the response of the market portfolio itself. Their modest dispersion in those loadings explains why the raw market return already reflects much of the common term/default exposure. Moves in TERM and DEF can be important to equity risk without helping to explain relative stock portfolio returns. In Table 8b, TERM and DEF continue to account for most of the fitted bond variation. Check that the two models have matching residuals and alphas, and that the sample covariance of $RMO$ with each component of $Z$ is zero. $RMO$’s average monthly payoff is 0.50%, its standard deviation 3.55%, and its mean t-statistic 2.61 in Table 2. A change of factor basis reallocates the descriptions of variation and premiums. Identification of a unique economic shock requires additional evidence. [Source PDF, pp. 24–32, 49–51](<../../Finance/EmpiricalAPT_FamaFrench_1993.pdf>)

## Pricing errors and the joint intercept test

Table 9a shows that the market-only alpha retains both a size and a book-to-market pattern. The largest-minus-smallest comparisons differ across book-to-market groups, and the value-minus-growth intercept difference rises as high as 0.76 percentage point per month. The two spreads SMB and HML flatten the cross-section, but they leave a common positive intercept around 0.5% per month. Their long–short portfolio returns cannot by themselves account for the return level of holding risky stocks over bills. After adding market excess return, 16 of 25 stock intercepts are within 0.10 percentage point of zero and only three have magnitude above 0.20. Exceptionally, for the lowest book-to-market group, smallest stocks have alpha −0.34% per month with t-statistic −3.16, and largest stocks have +0.21% with t-statistic +3.27. SMB loading varies strongly in those growth names, but their actual mean returns vary little with size. From Table 9b, including the bond factors produces small government bond alphas of +0.09% and +0.11%, with t-statistics 2.84 and 2.77. Their residuals are much less volatile in the full model.

For the Gibbons–Ross–Shanken joint intercept statistic, let $T=342$, $N=32$ test portfolios, $K$ the number of regression columns including the intercept, $A$ the $N$-vector of estimated alphas, $V=E^\top E/(T-K)$ the degree-of-freedom-adjusted sample covariance of residuals, and $w_{00}$ the intercept element of $(X^\top X)^{-1}$. $X$ is the common time-series factor design matrix. The formula reported in Table 9c is

$
F=\frac{(A^\top V^{-1}A)(T-K-N+1)}{N(T-K)w_{00}}.
$

Use a matrix solve for $V^{-1}A$ and verify residual covariance rank. The reference distribution under the null and the paper’s classical conditions has $N,T-K-N+1$ degrees of freedom. The bootstrapped version imposes the null by generating $Y^{(0)}=\hat B F+E$ with original slopes and residuals and omitting fitted alphas. Sample 342 paired return and factor rows with replacement from these null data. Resample the same time indices for the dependent vector and factor rows, preserving contemporaneous dependence, and use the same draws across model specifications. Refit and recompute the joint statistic over 10,000 simulations. The paper reports the fraction of simulated $F$ values below empirical $F$, so subtract from one to get an upper-tail p-value. IID rows are the original bootstrap. Dependent-data bootstraps would be extensions to address time dependence.

| Factor set | Joint statistic | Bootstrap upper tail | Analytical upper tail |
| --- | ---: | ---: | ---: |
| TERM, DEF | 2.09 | 0.002 | 0.001 |
| MKT | 1.91 | 0.004 | 0.004 |
| SMB, HML | 1.78 | 0.015 | 0.010 |
| MKT, SMB, HML | 1.56 | 0.049 | 0.039 |
| All five | 1.66 | 0.029 | 0.025 |

Including TERM and DEF lowers residual covariance in bond targets. These more precisely estimated errors help account for the worse joint statistic even though five-factor stock alphas are close to the three-factor versions. For risk forecasting a more precise common representation can still help. Probabilities are joint across these particular portfolios and sample dates. [Source PDF, pp. 33–40](<../../Finance/EmpiricalAPT_FamaFrench_1993.pdf>)

## Diagnostics and alternate characteristic tests

Use the five-factor Table 7 residual for each of the 32 targets as the dependent variable in a new regression. At the end of month $t$ form NYSE market dividends over the year ending $t$ divided by current market value, the market corporate yield less the long-government yield, the long-government yield less the one-month bill rate, and the bill rate itself. Regress next-month residuals on the four available-at-$t$ predictors and an intercept. The paper reports only four adjusted $R^2$ above 0.01 and a maximum of about 0.03. This checks for residual predictability by particular public predictors with constant historical factor slopes. It affords little information on richer state dependence or shorter prespecified time windows.

For January, fit a constant and January indicator separately on factor returns, raw excess target returns and the five-factor residual returns. SMB and HML’s incremental January returns are about 2.72% and 2.29% in Table 10, with respective t-statistics 3.96 and 4.70. Many raw stock and corporate bond returns show seasonality. Much of it is absorbed by the common factors. The smallest-stock residuals still have systematically positive January effects, and a few individual January differences are sizable relative to the smaller residual volatility. Align calendar months before estimating the seasonal coefficient, which compares average January to average non-January return.

To address overlap between the securities in the explained portfolios and the explanatory payoffs, split each of the 25 stock cells into two equal groups. Construct the 25 value-weighted dependent returns in one group and MKT, SMB and HML in the other. Reverse the groups and re-estimate. The authors report similar slope and intercept estimates with somewhat lower $R^2$, mostly above 0.88. Random-assignment details and constituent lists are unavailable in the article. A prespecified split and sensitivity across splits can demonstrate how much selection randomness matters. The half-sample tests still sort the two halves on similar characteristics.

Use earnings/price and dividend/price as separate sorting axes. At June $y$ calculate earnings yield as previous-fiscal-year equity income divided by December $y-1$ market equity. Equity income is income before extraordinary items plus income-statement deferred taxes less preferred dividends. The dividend yield uses dividends paid July $y-1$ to June $y$ divided by June $y-1$ market equity. Positive firms determine NYSE quintile breakpoints for each sort. Form a separate nonpositive earnings bin and a zero-dividend bin. Compute monthly value-weighted returns and compare market-only and three-factor alphas. For positive earnings yield, the raw average return generally rises with yield and the market-only alphas go from −0.20% to +0.46% per month. The positive-yield three-factor alphas range from about −0.02% to +0.08% and the HML betas span −0.50 to +0.67. The lowest and highest positive-dividend groups have HML loadings −0.48 and +0.54 in Table 11. The table lists monthly alpha −0.23% for zero-dividend stocks at t-statistic −2.30 and HML beta −0.48 for the lowest positive dividend group, while the discussion text gives −0.13% and −0.18 respectively. For replication compare to the displayed regression estimates. [Source PDF, pp. 40–49](<../../Finance/EmpiricalAPT_FamaFrench_1993.pdf>)

## Uses and limits of the evidence

The authors propose using factor slopes and historical premiums for return estimates, performance attribution and cost of capital, and using regression residuals in event studies. These applications have different data needs. A contemporaneous risk attribution can use realized exposures, whereas an expected-return forecast must estimate exposures and factor means using past information and account for substantial uncertainty. Using the reduced stock basis on a substantially bond-exposed portfolio discards systematic risk that term/default factors explain well in the original sample. For equity-only targets the stock basis produces close to the same sample fit and means as all five factors. These are the five jointly tested stock and bond factors in the 1993 paper, which the later Fama–French equity-only five-factor terminology can obscure.

The experiment does not identify the fundamental sources of the common factors or establish that risk exposure causes the observed return patterns. Its dependent portfolios are primarily sorted on the same characteristics used to form the mimicking returns. Disjoint securities and alternate sorts reduce insample overlap concerns but do not answer every question about choosing the test assets. The base period features concentrated exposures to January returns and a small number of business cycles. Major remaining replication decisions include matching historical Ibbotson series, rebuilding membership and point-in-time data vintages, treatment of corporate events and delisting, and the date and method of within-cell reweighting. Report differences from historical data inputs before interpreting unexplained alphas. Distinguish the check that the selected factor returns span common variation from the stronger joint test of their unconditional premium restriction. [Source PDF, pp. 49–54](<../../Finance/EmpiricalAPT_FamaFrench_1993.pdf>)
