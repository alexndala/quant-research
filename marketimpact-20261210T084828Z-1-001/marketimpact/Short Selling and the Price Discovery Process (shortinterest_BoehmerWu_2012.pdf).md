# Short Selling and the Price Discovery Process

Ekkehart Boehmer and Juan (Julie) Wu. *Review of Financial Studies* 26(2), 287–322 (2013); advance publication September 3, 2012. DOI 10.1093/rfs/hhs097. [Source PDF](<../../Finance/shortinterest_BoehmerWu_2012.pdf>). The filename's year corresponds to advance publication, not the final volume year. Printed pages below equal PDF pages plus 286. The source includes the pricing-error estimation appendix.

## Why this matters

Knowing that short sellers predict negative returns is different from knowing whether their trading makes prices more informative. An informed trader can delay revealing information, while a predatory trader can temporarily push prices away from value. This paper studies the price-discovery process itself, using daily short-sale flow and four complementary outcomes: transaction-price errors, intraday midpoint autocorrelation, delayed reaction to market news, and event-time return adjustment.

Its central empirical finding is a consistent association between greater short-sale activity and more efficient pricing. The evidence is strongest as a broad pattern across measures and specifications. It is not a randomized treatment of shorting flow, does not observe individual traders' private information, and does not establish that every short seller stabilizes every market. Lagged-flow regressions, first differences, reverse-prediction tests, and a Regulation SHO pilot interaction strengthen the interpretation but do not eliminate all causal ambiguity.

The practical contribution is a design for connecting daily trading behavior to information incorporation at several horizons. The earnings-announcement evidence is particularly concrete: after very negative surprises, stocks with large increases in shorting exhibit almost no subsequent drift, while otherwise similar low-change groups continue falling. Because the shorting-change classification uses the post-announcement window, these are explanatory event-study groups rather than portfolios selected with information available before that window.

## Data, sample, and flow definition

The main sample is NYSE-listed domestic common stocks from January 2005 through December 2007, averaging 1,361 stocks per day. The short-sale records come from the NYSE's public Regulation SHO flow files through June 2007 and identical proprietary NYSE data for the remaining six months. Each trade identifies the number of shares sold short. Aggregate regular-session shorted shares to stock-day observations.

Match CRSP for daily return, consolidated volume, closing price, and shares outstanding; retain share codes 10 and 11 and exclude Berkshire Hathaway's two high-priced share classes. TAQ provides transactions and quotes for liquidity and efficiency measures. I/B/E/S supplies analyst counts and earnings forecasts; quarterly institutional ownership comes from 13F holdings in CDA Spectrum. These data requirements distinguish the paper from a study using monthly short interest: the key variable measures trading flow, not the outstanding stock of short positions.

Define $S_{it}=\text{shares shorted}_{it}/\text{shares traded}_{it}$. Its sample mean is 19.7%, median 18.4%, and cross-sectional standard deviation about 9.9 percentage points. NYSE-executed shorting and consolidated trading totals need to be aligned exactly as in the source; do not substitute all-venue short-sale reports without recognizing a changed coverage definition. Market structure during 2005–2007 also differs materially from later fragmented markets.

The average pricing-error ratio is 0.095, with median 0.062 and standard deviation 0.104. Absolute thirty-minute midpoint-return autocorrelation averages 0.248. Average institutional ownership is 69.9%; the average stock has ten analysts and market capitalization about \$8.8 billion. The three efficiency measures are only weakly positively correlated, suggesting partly distinct information: the monthly-delay correlations with pricing errors and midpoint autocorrelation are 0.23 and 0.07. Their correlations with shorting are −0.16, −0.06, and −0.14 respectively.

## Transaction filtering and a reproducible pricing-error estimator

The Appendix, pp. 318–319, is essential because the main dependent variable is an estimated latent-price decomposition. Write log transaction price as $p_\tau=m_\tau+s_\tau$, where efficient price $m_\tau$ is a random walk and pricing error $s_\tau$ is zero-mean covariance stationary. The permanent component reflects available public information and information inferable from trading. The stationary part captures temporary execution, inventory, and discreteness effects under the identifying model.

Using transaction time $\tau$, form $r_\tau=\Delta p_\tau$ and trade variables $x_\tau$ consisting of trade sign, signed share volume, and signed square-root volume. Fit a VAR with five lags to $z_\tau=(r_\tau,x_\tau^\top)^\top$. The square-root variable allows a nonlinear price/volume response. Invert the estimated VAR into $z_\tau=\sum_{j\ge0}\Psi_jv_{\tau-j}$, with $\Psi_0=I$ and innovation covariance $\Omega$.

Let $e_r$ select the return component. Under the Beveridge–Nelson identification, the pricing-error coefficient on innovation $v_{\tau-j}$ is

$
h_j=-\sum_{k=j+1}^{\infty}e_r^\top\Psi_k,\qquad \sigma_s^2=\sum_{j=0}^{\infty}h_j\Omega h_j^\top.
$

This compact matrix notation reconstructs the appendix's separate return/trade coefficients. The reported ratio is $E_{it}=\sigma_s/\sigma_p$, where $\sigma_p$ is the standard deviation of intraday log transaction prices. Require $\sigma_s<\sigma_p$ to reduce outlier influence. A lower ratio means a smaller estimated temporary component relative to intraday price variability. It is not a direct observation of fundamental value.

Use regular-market-hours trades with TAQ CORR equal to zero and COND blank or one of *, B, E, J, or K. Remove nonpositive prices/sizes and prices above 150% or below 50% of the preceding trade. Quotes require positive depth, MODE in 1, 2, 3, 6, 10, or 12, positive bid and ask, no crossed market, and ask no more than 150% of bid. Combine same-second trades at the same price and retain the last quote each second. Exclude overnight returns. Trade direction uses Lee–Ready classification without a time adjustment.

The source does not give a numerical truncation tolerance for the infinite VMA sums, a full minimum-trades rule for daily VAR estimation, or complete instability handling. Replication must document those choices. Slow temporary deviations can be misclassified as permanent changes and understate error, a limitation acknowledged in the appendix. Cross-stock comparability depends on that error not systematically varying with shorting in a confounding way.

## Other efficiency outcomes

The second intraday measure is $|AR30|$, absolute autocorrelation of thirty-minute quote-midpoint returns. Regressions use its logarithm. Five- and ten-minute alternatives reportedly give similar conclusions. Midpoints reduce bid–ask bounce, but autocorrelation can still reflect gradual revelation of genuine information: splitting an informed order can create serial dependence without an information-unrelated pricing error. This is why the authors favor the pricing-error measure for interpretation.

The lower-frequency measure is Hou–Moskowitz price delay. For each year, regress Wednesday-to-Wednesday stock returns on current and four lagged weekly value-weighted market returns. Compare the unrestricted $R_U^2$ with $R_R^2$ from a contemporaneous-market-only model:

$
D=1-R_R^2/R_U^2.
$

Require at least twenty weekly returns. A large delay means lagged market information explains more variation. The main reported version uses daily returns within each month, five market-return lags, and at least fifteen daily observations. It is more powerful over a three-year sample but estimates many coefficients from relatively few observations, making noise a concern.

For negative news, the paper modifies market returns to retain negative observations, $R^-_{mt}$, and applies an analogous restricted/unrestricted comparison. Section 2.2 and Table 3's caption describe aspects of this modification differently, so preserve a precise definition of zeroed versus omitted positive observations and which model is restricted. It is a news-adjustment proxy, not a direct measurement of investors receiving the same information at the same moment.

## Baseline regression and inference

At each day, estimate cross-sectional regressions

$
E_{it}=\alpha_t+\beta_tS_{i,t-1}+\gamma_t^\top X_{i,t-1}+\epsilon_{it},
$

then average the daily coefficients using Fama–MacBeth inference with Newey–West standard errors at five lags. The alternative outcome is $\log|AR30|$. Include lagged efficiency to control persistence. All daily controls are lagged one day, analyst counts one month, and institutional ownership one quarter.

Controls are log VWAP, log market capitalization, log volume orthogonalized to log size, relative effective spread, absolute order imbalance, and, in expanded models, institutional ownership and analyst coverage. Relative effective spread is twice absolute execution-price distance from the prevailing midpoint divided by that midpoint, aggregated with trade-volume weights. Imbalance is buyer-initiated minus seller-initiated share volume divided by total volume. Using absolute imbalance controls one-sided trading pressure independently of its sign. Volume residualization avoids its 0.75 correlation with log capitalization dominating the specification.

Table 2 reports shorting coefficients −0.066 in the baseline pricing-error model and −0.049 after adding ownership and analysts; both have reported $p$ values rounded to 0.00. Log absolute-autocorrelation coefficients are −0.072 and −0.093. Pricing-error model adjusted $R^2$ is about 0.505/0.474, versus only 0.003/0.004 for the autocorrelation specifications. Statistical significance across many stock-days should therefore not be mistaken for explaining most autocorrelation variation.

A one-standard-deviation flow change, 0.099, times −0.066 implies a ratio reduction of 0.00653. This is approximately 6.9% of the mean ratio 0.095, rather than the text's rough 10%. Moving from zero to median flow 0.184 implies 0.0121, or 19.6% of the median ratio 0.062. The latter calculation is internally consistent, but extrapolating a fitted cross-sectional slope to a marketwide shorting ban is not an identified policy treatment effect.

With expanded controls, a flow standard deviation implies a 0.0049 reduction, close to the ownership effect 0.0047 and above the analyst effect 0.0014 using the reported covariate dispersions. These are conditional linear comparisons, not causal decompositions of price discovery into trader types.

The half-life experiment estimates a stock-level error-correction regression for daily pricing errors, including a deterministic trend and two lagged changes, then uses approximately $-\log2/\rho$ as half-life. Regressing log half-life on scaled shorting deciles gives a coefficient near −0.2, $t=5.37$. This implies multiplication of half-life by $e^{-0.2}\approx0.819$, not a reduction by 0.8 days. Starting from 1.6 days implies about 1.31 days, not a doubling of adjustment speed. The published prose overstates this particular magnitude; the sign remains consistent with faster adjustment.

## Market-information delay results

Table 3 uses monthly Fama–MacBeth estimates and a firm/month fixed-effects panel. Controls mirror the daily models, but flow and daily liquidity variables are averaged or aggregated at monthly frequency and lagged one month; ownership remains lagged quarterly. The overall-delay shorting coefficient is −0.365 in the cross-sectional procedure and −0.160 with fixed effects. Negative-news versions are −0.528 and −0.189, about 45% and 18% larger in absolute value respectively. These reported differences support an economically intuitive asymmetry toward faster incorporation of adverse information.

The text multiplies the monthly flow standard deviation 0.068 by 0.365 and reports 0.092. The correct product is 0.02482. Relative to its reported median delay 0.437, that is 5.7%, and relative to standard deviation 0.272, about 0.091 standard deviations—not the stated 21% and 0.34. This arithmetic qualification is material to the economic-size interpretation, although it does not change the regression coefficients or their reported significance.

Annual delay tests and month-clustered pooled regressions reportedly agree qualitatively but are not tabulated. A stronger response to negative information is consistent with informed short sellers, but lagging flow and controlling firm effects cannot fully distinguish shorting causing faster incorporation from common changes in information availability, lending supply, or attention.

## Earnings announcements: construction and findings

There are 15,536 announcement events. Earnings surprise is actual earnings minus the most recent monthly I/B/E/S consensus forecast, divided by share price two days before announcement. Sort events into surprise quartiles each quarter. Abnormal daily return is raw stock return minus the CRSP value-weighted market return; CAR is its cumulative event-window value. These are market-adjusted returns, not a multifactor alpha or net arbitrage profit.

Table 4's most negative quartile has a three-day announcement CAR over $[-1,1]$ of −3.26%, then −0.75% over days 2–6 and −0.79% over days 2–11. The most positive quartile has 3.40%, 0.42%, and 0.44%. Shorting in the negative quartile rises from 20.15% averaged over days −6 to −2 to 21.43% over days 2–6, a 1.28-percentage-point increase significant at 1%. The positive quartile instead declines 0.54 points over the corresponding windows. Without observing short sellers' purchases, reduced shorting after favorable news has an ambiguous interpretation.

Within each surprise quartile, split events by the median change in shorting between pre- and post-announcement weeks. In the most negative quartile, Table 5 reports:

| Post-announcement window | Below-median flow change | Above-median flow change | Difference test |
|---|---:|---:|---:|
| Days 2–6 | −1.54% | −0.11% | $t=-8.10$ |
| Days 2–11 | −1.77% | 0.00% | $t=-7.15$ |

High-flow-change drift is statistically indistinguishable from zero. The source prose once calls its one-week −11 bp result positive 11 bp; the table supplies the negative sign. The low-change groups continue drifting. This evidence is compatible with short sellers accelerating adjustment, but sorting on days 2–6 flow partly overlaps the outcome measurement. It cannot be implemented as a foreknown earnings strategy without a separate causal timing design, and it does not observe the counterfactual return of high-change events without shorting.

The regression extension uses scaled surprise deciles and interactions with flow-change, ownership, turnover, and size deciles. Table 6 reports surprise coefficients roughly 0.0295–0.0323 and flow interactions −0.0291 to −0.0304. There is an unresolved coding/sign issue: the prose and caption define flow-change ranks descending, with zero for the largest increase, while the interpretation of the negative interaction corresponds to the opposite direction. Do not silently repair the rank convention and claim exact reproduction. The double-sort result is clear independently; exact regression replication needs clarification of the actual coding. The table also does not fully enumerate its dependence-robust inference implementation.

## Extreme moves and reversals

Define an extreme return as exceeding two trailing twenty-day standard deviations in magnitude. For a negative day-0 event, classify next-day behavior as continuation, reversal under 20% of the initial move, reversal between 20% and full recovery, or overshooting beyond the pre-event closing price. Reported counts are 17,113 continuations, 3,822 small reversals, 7,815 large reversals, and 2,519 overshoots. The graphs and regressions use market-adjusted returns; raw-return versions reportedly agree.

Figure 2 shows shorting falling sharply on large down days rather than surging, then increasing more on day 1 when the price recovery is larger. The authors interpret this as contrarian liquidity provision and recognition of transient movements. However, defining an event as information-free from its subsequent reversal is a maintained interpretation: new offsetting information can also cause a reversal. These ex-post categories are diagnostic groups rather than a real-time classifier of fundamental shocks.

Regress day-0 return and relative reversal magnitude $|R_1|/|R_0|$ on abnormal flow and controls. Abnormal variables subtract a trailing twenty-day mean; changes compare day 1 and day 0. Controls include turnover, high-low range divided by VWAP, effective spread, imbalance, size, price, institutional ownership, and analysts. Table 7's day-0 flow coefficient is 0.003, $p=0.18$, so it does not indicate shorting intensifying the decline. The reversal-size coefficient is 0.311, reported $p=0.00$. Contemporaneous co-movement does not determine whether flow causes the reversal or responds to it.

Results reportedly survive alternative 10%/30% reversal cutoffs, trailing windows from 10 to 90 days, removal of earnings events, raw versus adjusted returns, and separate pilot/control samples. These checks reduce dependence on one subjective event definition but are not a comprehensive study of rare manipulative short trades or crisis conditions outside the sample.

## Robustness, reverse prediction, and policy interpretation

Other checks replace flow with daily decile ranks, measure abnormal flow relative to the preceding week, add firm fixed effects, control two-week momentum, and replace residualized log volume with turnover. The sign of the flow–efficiency relation persists. First-difference stock-level time-series tests require at least forty-five active days. Table 8 reports lagged flow-change coefficients −0.011/−0.009 for pricing-error changes and −0.062/−0.075 for log absolute-autocorrelation changes. Reverse regressions do not find prior efficiency changes predicting flow changes at the 5% level. This temporal asymmetry is useful evidence against a simple reverse-persistence story, but Granger prediction alone is not structural causality.

The Regulation SHO comparison uses pilot stocks exempt from the uptick test and volume-matched controls, through July 5, 2007, before the rule was removed for all stocks. The pilot came from a volume-stratified selection of every third eligible stock, not manager-chosen participation. Augmenting the efficiency model with pilot, post, and pilot-by-post-by-shorting terms gives an interaction −0.005 versus main flow slope −0.029, implying a 17% stronger fitted slope after the restriction is removed. The result is untabulated; the manuscript does not provide a full modern event-study specification, parallel-trends evidence, or all lower-order interaction and standard-error details. It is corroboration rather than a complete treatment-effect design supplied for replication.

No lending fees, locate failures, margin constraints, investor-specific inventory, or long-side covering transactions are observed. The last six months of shorting data are proprietary, and some TAQ estimator choices are left unspecified. Short-sale-flow patterns cannot be equated to a specific fund's completed positions or P&L. Likewise, the data do not establish what a contemporary regulatory intervention would do in a different market regime.

The paper's strongest conclusion is that daily shorting is associated with faster and more complete information incorporation across several measures, and the average trading pattern studied is inconsistent with the simple story of shorts mechanically worsening temporary declines. A replication should preserve that conclusion's conditional nature, reproduce each outcome separately, correct the stated arithmetic when discussing magnitudes, and distinguish the event-study evidence from an executable or causally identified investment strategy.
