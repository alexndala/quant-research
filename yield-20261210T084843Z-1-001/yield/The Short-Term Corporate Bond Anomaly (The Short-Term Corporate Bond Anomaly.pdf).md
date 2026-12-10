# The Short-Term Corporate Bond Anomaly

Jeroen Derwall, Joop Huij, and Gerben de Zwart, working-paper version dated January 14, 2009, SSRN abstract 1101070. [Source PDF](<../../Finance/The Short-Term Corporate Bond Anomaly.pdf>). The complete thirty-nine-page source includes seven regression tables and three figures. The main common evaluation sample is January 1993–December 2003. This note describes that version, including qualifications that are stronger than the abstract’s broad investability claims.

## Why this matters

Short-maturity investment-grade corporate bonds can have lower absolute excess returns than longer bonds yet higher Sharpe ratios and positive intercepts against standard bond factors. If a bond fund systematically holds that segment, a conventional factor model may call the resulting return managerial alpha even when it is exposure to a broadly available maturity-related premium.

The paper tests this issue using both individual corporate bonds and corporate-bond mutual funds. Its distinctive design sorts instruments on estimated term and default betas, then asks whether market, term/default, yield-curve, macroeconomic, liquidity, and conditional-beta models explain their post-formation returns. Most specifications leave positive alphas concentrated in low-TERM-beta portfolios. The result is a challenge to the specified benchmarks, not a demonstrated riskless arbitrage or a complete explanation of the premium.

The mutual-fund exercise gives useful evidence that the pattern is not confined to a hypothetical portfolio of potentially stale bond marks. It does not prove an arbitrary scaled version can be traded at the reported Sharpe ratio. Fund management fees are added back, bond-fund classifications are imperfect proxies for holdings, and the liquidity tests lack direct transaction-price measures.

## Data and eligibility

The Lehman Brothers Fixed Income database contains 12,777 distinct bonds from 2,022 issuers over October 1988–December 2003. The universe is the Lehman U.S. Credit Index: publicly issued, U.S.-dollar-denominated, coupon-bearing, nonconvertible investment-grade corporate bonds, with at least one year remaining maturity and investment-grade ratings from at least two of Moody’s, S&P, and Fitch. Inclusion also follows Lehman’s liquidity and index-quality requirements, not a researcher-created full corporate-bond census.

The key extension relative to earlier studies is inclusion of the one-to-three-year remaining-maturity segment. Bonds need thirty-six consecutive monthly returns to estimate preformation factor sensitivities. The common 1993–2003 analysis covers 6,341 bonds from 1,301 firms. The history requirement removes roughly half of available securities; it can also exclude newly issued short-maturity bonds, so the sample should not be treated as every instrument an investor could buy in that maturity range.

The prose reports about 1,359 bonds per month, while Table I’s total row reports 1,372 and gives year-specific averages. This discrepancy is not resolved in the PDF. Average and median monthly bond returns are 0.68% and 0.65%. The extreme −98.56% observation is attributed to Enron bonds in November 2001, not silently removed as an outlier. Median amount outstanding is about \$200 million, remaining maturity 6.62 years, and duration 4.77 years; typical ratings are Moody’s A3 and S&P A−.

The CRSP 2003 survivorship-bias-free mutual-fund database includes dead funds. Corporate funds are selected using classifications recorded at the final quarter of each calendar year: Wiesenberger CBD; ICDI BQ; or Strategic Insight CGN, CHQ, CIM, CMQ, CSM. Government, high-yield, mortgage-backed, money-market, and municipal funds are excluded. The initial corporate-fund sample has 1,765 funds over January 1990–December 2003; requiring thirty-six consecutive observations leaves 1,090.

The authors require at least fifty funds in the cross-section and add back management fees. Table I reports average and median monthly fund returns of 0.50% and 0.51%, with an average 416 observations per month. The −64.24% fund return in 1997 is attributed to Sterling Partners Short Term Fixed Income’s final reported return before it stops reporting. The source retains it.

Exact replication needs the original proprietary bond panel and historical CRSP classifications and expense data. The paper does not explain share-class consolidation, the precise monthly management-fee conversion, index exit handling after downgrades, treatment of all missing returns, callable-bond inclusion details, or historical stale-price flags. Selection based on year-end classifications also needs careful implementation to avoid silently using future classifications at earlier formation dates.

## Formation signals and portfolio timing

For each bond or fund, estimate a trailing thirty-six-month regression of excess return on TERM and DEFAULT:

$
r_{i,t}-r_{f,t}=a_i+b_{T,i}TERM_t+b_{D,i}DEFAULT_t+e_{i,t}.
$

TERM is the Lehman U.S. Treasury Index return minus the Ibbotson one-month Treasury-bill return. DEFAULT is the Lehman U.S. Credit Index return minus the Treasury Index return. These are realized return spreads, not the level or change of the corporate yield spread. The riskless bill return is also described as available from Kenneth French’s historical data.

Each month rank eligible instruments by TERM beta into five groups, then rank instruments within each TERM group into five DEFAULT-beta groups. This is a conditional two-stage sort, despite the text’s use of “independently” when describing the within-group step. It is not the intersection of two unconditional quintile sorts over the entire universe.

Table and figure labels identify P1 as highest TERM beta and P5 as lowest. Within each block, suffix .1 has highest DEFAULT beta and .5 lowest. P5.2 therefore means low term exposure and the second-highest default-beta group within that term quintile. Low TERM beta is interpreted as short-maturity exposure; the strategy is not a direct sort into fixed calendar-maturity buckets.

Re-estimate the betas and rebalance monthly. Fund portfolios are explicitly equal weighted. The paper is less explicit about the weighting convention for individual-bond portfolios; an exact reproduction should verify it rather than assume market-value or equal weighting. Estimated beta uses preformation history and portfolio return is post-formation. The intended no-lookahead implementation uses observations through the preceding month, but exact endpoint conventions and tie rules are not fully provided.

Individual-bond postformation histories can begin in October 1991 after the original thirty-six-month burn-in. The published common comparison uses January 1993–December 2003, matching the fund sample: 132 monthly return observations if complete. The paper gives no separately held-out evaluation after selecting the sort or testing the factor specifications. These are retrospective asset-pricing tests, even though portfolio membership itself is formed ex ante.

## The factor specifications

The single market factor is the Lehman U.S. Government/Credit Index return minus bills. This value-weighted index includes Treasuries, agencies, U.S.-government-guaranteed debt, and the credit index. A bond portfolio’s intercept from $r_{p,t}^e=\alpha_p+\beta_pMARKET_t+\epsilon_{p,t}$ is the market-model pricing error, not an unconditional expected excess return.

The two-factor model uses TERM and DEFAULT, the same factors used in the formation regression. Formation betas discriminate portfolio exposure ex ante; full-period postformation regression betas and alphas evaluate the resulting time series ex post. The two estimation stages must not be conflated by sorting on evaluation-period coefficients.

The three-factor model adds two yield-curve principal-component factors to MARKET. Start with six Treasury-index maturity groups: one-to-three, three-to-five, five-to-seven, seven-to-ten, ten-to-twenty, and above twenty years. Regress each excess-return series on an intercept and MARKET. Perform PCA on residual returns plus the fitted intercept. The first two eigencomponents explain 94.9% of residual variation; normalized component vectors become portfolio weights applied to Treasury-index returns. The resulting factors are described as slope/steepness and curvature effects beyond the aggregate market exposure.

The PDF does not give the component weights, exact covariance-versus-correlation PCA convention, normalization or sign rule, or estimation-date restrictions. Because these are ex post benchmark factors, their estimation need not constitute a tradable forecast, but those choices are still required to reproduce Table IV. Factor labels alone do not uniquely define the numerical returns.

The four-factor model combines TERM, DEFAULT, and lagged unexpected inflation and economic-growth changes, augmented by estimated prices of macroeconomic risk:

$
r_{p,t}^e=\alpha_p+\beta_{T,p}TERM_t+\beta_{D,p}DEFAULT_t+\beta_{I,p}(INF_{t-1}+\lambda_I)+\beta_{G,p}(GDP_{t-1}+\lambda_G)+\epsilon_{p,t}.
$

Inflation and growth forecasts come from monthly Consensus Economics surveys for the current and next calendar years. A twelve-month-forward forecast is a weighted average, with current-year weight equal to the fraction of the year’s months remaining. The exact unexpected-change operator and all timestamp conventions are not fully specified in the source; the general survey description is insufficient to recreate every monthly macro series uniquely.

Prices of risk are fitted by nonlinear least squares over nine passive Lehman indexes during the same 1993–2003 sample, restricting their intercepts to the relevant macro betas times common risk prices. The text’s Eq. (7) uses inconsistent beta subscripts; the intended restriction is $\delta_i=\beta_{I,i}\lambda_I+\beta_{G,i}\lambda_G$. Reported prices are $\hat\lambda_I=-0.51$ and $\hat\lambda_G=-0.08$ in the source’s macro-variable scaling.

The nine calibration indexes are one-to-three-year U.S. government bonds; intermediate and long Treasuries; investment-grade industrial and financial-institution credit; intermediate and long Aaa credit; and intermediate and long Baa credit. Calibrating risk prices on closely related indexes over the evaluation sample is central to the authors’ overfitting caveat, not a minor implementation detail.

## Pricing-error tests and covariance conventions

For each model, regress each of twenty-five portfolio excess returns on the specified factors and a constant. Report annualized alpha, alpha t-statistic, loadings, fit, and a joint Gibbons–Ross–Shanken test of all alphas being zero. The table note calls reported values annualized, but does not fully specify arithmetic versus geometric annualization for every statistic. Regression alpha is naturally converted from a monthly intercept; exact reproduction should verify the conversion.

With $T$ months, $N=25$ portfolios, and $K$ factors, a consistent common form using covariance matrices normalized by $T$ is

$
GRS=\frac{T-N-K}{N}\frac{\hat\alpha'S_e^{-1}\hat\alpha}{1+\bar f'S_f^{-1}\bar f},
$

where $S_e=\hat E'\hat E/T$ and $S_f=T^{-1}\sum_t(f_t-\bar f)(f_t-\bar f)'$. Under the classical normal, independent, homoscedastic residual assumptions, it is compared with $F_{N,T-N-K}$. The source prints this prefactor but describes its covariance estimators as unbiased. These normalization descriptions cannot both be applied without adjusting prefactors. An implementation must choose a consistent convention rather than combine the printed prefactor with arbitrary software covariance defaults.

The macro factors include fitted risk-price constants and estimated PCA factors also introduce first-stage uncertainty. Classical GRS reference assumptions and ordinary t-statistics need corresponding care. The article does not publish a bootstrap accounting for every estimated factor and price of risk, or a multiple-testing correction across all portfolio/model combinations. Rounded table p-values of 0.00 mean small displayed values, not exactly zero probability.

## Return and Sharpe patterns

Figure 1 and Table II show that high-term/high-default portfolios generally have higher absolute excess returns. Across the extreme P1.1 to P5.5 portfolios, annual excess returns differ by 4.36 percentage points for individual bonds, 5.52% versus 1.16%, and 3.16 points for funds, 4.19% versus 1.03%. The prose summarizes a roughly 2.5-point fund difference, which does not match those displayed extreme cells; use the table for a precisely defined comparison.

Short-term portfolios can nevertheless have higher return per unit of volatility. Individual-bond P5.2, P5.3, and P5.4 Sharpe ratios are 1.27, 1.36, and 1.10, versus approximately 0.55–0.63 in the highest-TERM block. Fund counterparts are 1.25, 1.28, and 1.24, versus 0.60–0.68 in P1. P5.5 is an exception, with Sharpe 0.50 for bonds and 0.87 for funds. The claim is a broad low-TERM pattern, not a strict monotonic relation in every default cell.

The low-beta anomaly concerns these risk-adjusted comparisons. It does not mean short bonds earned the highest raw returns. The text’s statement that return decreases with TERM exposure conflicts with the table and its own subsequent statement that long-term returns tend to be higher; the numerical ordering and labels clarify the intended direction.

## Alphas across specifications

The core low-TERM cells illustrate persistence of the pricing error. Annualized alpha and reported t-statistic are:

| Portfolio/model | Individual bonds | Bond funds |
|---|---:|---:|
| P5.2, market | 1.45%, t 4.12 | 1.02%, t 4.81 |
| P5.3, market | 1.30%, t 4.49 | 0.95%, t 4.87 |
| P5.4, market | 1.10%, t 2.95 | 0.83%, t 4.92 |
| P5.2, TERM/DEFAULT | 1.37%, t 4.48 | 1.04%, t 4.81 |
| P5.3, TERM/DEFAULT | 1.29%, t 4.50 | 0.99%, t 4.93 |
| P5.4, TERM/DEFAULT | 1.15%, t 3.09 | 0.88%, t 5.11 |
| P5.2, market plus PCs | 0.99%, t 3.67 | 0.76%, t 4.70 |
| P5.3, market plus PCs | 1.02%, t 3.93 | 0.73%, t 5.19 |
| P5.4, market plus PCs | 0.95%, t 2.58 | 0.66%, t 5.66 |

Adding curve factors reduces these alphas but does not eliminate them. P5.3’s adjusted fit is 0.65 for individual bonds in the market model and 0.72 with PCs, versus 0.89–0.95 for many longer-term cells. Lower fit is consistent with additional unmodeled return variation; it is not by itself proof of mispricing.

Joint GRS statistics for bonds/funds are 2.41/3.13 in the market model, 2.72/3.12 with TERM/DEFAULT, and 2.90/3.16 with market plus PCs. Every displayed p-value rounds to 0.00. The pricing failures are therefore not limited to one chosen significant cell, although classical test assumptions remain material.

The macro-factor model is an important exception to any blanket statement that every model fails for both datasets. Its GRS statistic is 2.12 with displayed p 0.00 for individual bonds, but only 1.03 with p 0.44 for funds. The fund cross-section is not jointly rejected under this specification. Some individual low-term fund alphas remain positive and significant, such as P4.3 at 1.16%, t 2.01, and P5.2 at 1.43%, t 2.63, but that is a different statement from joint rejection.

For individual bonds the macro model sometimes increases alpha sharply: P5.1 is 5.98%, P5.3 2.69%, P5.4 4.44%, and P5.5 7.34%, with t-statistics 2.65, 3.76, 5.00, and 4.96. The prose gives a maximum 7.24%, whereas Table V gives 7.34%; the latter is retained. The introduction’s broad alpha range also does not describe every reported model/cell. Exact table values should take precedence over a universalized headline range.

The authors question the macro model’s economic interpretation. Calibration indexes correlate on average 0.81 with the individual-bond portfolios and 0.87 with fund portfolios. Fitting common risk prices to those indexes during the same period can mechanically absorb intercepts. Macro loadings also vary irregularly across maturity/default groups and differ between direct-bond and fund samples. These issues make the macro model’s nonrejection less conclusive as an economic explanation, but do not justify erasing the nonrejection from the record.

## Liquidity and conditional-risk robustness

Table VI augments the market model with the updated value-weighted Pástor–Stambaugh equity liquidity-risk factor. This is a market-wide state proxy, not a direct bond transaction-cost measure. Joint GRS statistics are 2.25 for bonds and 3.50 for funds, with p-values displayed 0.00. P5.2/P5.3/P5.4 bond alphas are 1.48%, 1.33%, and 1.13%; fund alphas 1.23%, 1.05%, and 0.85%. The selected aggregate liquidity factor does not absorb the low-TERM pattern.

The individual-bond database lacks direct bid–ask, transaction-impact, or sufficient other liquidity data. The authors therefore examine bond age, defined as months since issue at portfolio formation, as an indirect proxy. Figure 3 shows means and medians because a few originally very long bonds affect averages. The source finds no systematic age difference that explains the low-TERM pricing errors. Failure of this proxy does not rule out all liquidity risks, stale-price effects, or funding shocks.

The conditional-beta model is

$
r_{p,t}^e=\alpha_p+\beta_pMARKET_t+B_p'[z_{t-1}MARKET_t]+\epsilon_{p,t}.
$

Lagged instruments are the one-month bill rate, Baa-minus-Aaa yield spread, and a measure described as industrial production and capacity utilization. The text says there are three instruments but does not fully define the last measure’s construction or transformations. The table omits the individual interaction coefficients. These are missing replication inputs.

Table VII still rejects jointly: GRS 2.25 for bonds and 3.21 for funds, both displayed p 0.00. Individual P5.2/P5.3/P5.4 alphas are 1.42%, 1.22%, and 1.05%; fund alphas 1.02%, 0.90%, and 0.80%. Their fund t-statistics are 4.73, 4.63, and 4.70. Allowing this particular instrument-linear time variation does not eliminate the anomaly. It does not exhaust every nonlinear, state-dependent, or stochastic-volatility return model.

A footnote reports that adding equity size and value factors also fails, but detailed results are not published. Similarly, the source says the TERM/DEFAULT model works when remaining maturities are restricted to three years and above, with results available on request. Treat these as unreported robustness claims rather than reproduce numerical estimates the PDF does not contain.

## Investability, omitted inputs, and practical takeaways

Mutual funds are real vehicles with realized trading costs in their NAV histories, so similar low-term alphas in that sample weaken a purely hypothetical-mark explanation. However, the returns used here have management fees restored, investor sales loads and fund-selection implementation are not fully modeled, and equal-weight rebalancing among funds may introduce costs beyond the underlying NAV returns. Multiple share classes or common managers can also create dependence. The study does not estimate capacity, turnover, financing costs for leveraging short bonds, haircuts, or a tradeable self-financing spread with matched duration and credit risk.

The 1993–2003 period includes credit losses and the Enron episode but predates the 2007–2009 crisis. The 2009 manuscript date does not mean the reported returns include that crisis. Tail credit and funding risk remain possible omissions. High historical Sharpe ratios do not guarantee safe leverage when liquidity and defaults are nonlinear or returns are smoothed.

To reproduce the study, first rebuild monthly eligibility using only available thirty-six-month histories and the stated investment-grade/index requirements. Preserve the ex ante nested sorts and clarify individual-bond weighting. Reproduce factor returns and PCA weights, then estimate every postformation model on the common sample with consistent return and covariance scaling. Publish the macro-surprise definition, fee reconstruction, instrument transformations, portfolio counts, and GRS normalization. The source does not provide enough information to recover these choices uniquely without original data and companion methods.

The most defensible application is benchmark scrutiny. A manager’s positive bond alpha can reflect systematic low-TERM exposure omitted or mispriced by a standard factor model. The paper supplies substantial historical evidence of that issue and useful direct-bond/fund cross-checks. It proposes relative demand for long- versus short-term bonds as a possible explanation, drawing an analogy with low-beta stocks, but does not test that mechanism or prove the residual is a persistent behavioral premium.
