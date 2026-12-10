# Country and Industry Effects in Stock Returns: Evidence from Developed Countries and BRICs Countries

Xiang Li. MSc thesis, Cranfield School of Management, September 2007. [Source PDF](<../../Finance/CountryIndustryReturns_Li_2007.pdf>).

## Why this matters

Eight national equity indexes can look diversified across countries even if their returns mostly reflect different sector weights. A portfolio of global industries can have the corresponding concentration in the underlying countries. Li compares the two allocation choices with the same country-by-industry index panel, first allowing each grouping to inherit its composition, then fitting relative returns for one dimension while controlling for the other. The distinction materially changes the empirical question. The typical monthly industry effect in the fitted model exceeds the country effect, particularly around the technology bust. That difference narrows over the sample and is sensitive to excluding the largest market. The long-only industry portfolios have the lowest historical minimum variance, while the unconstrained choice of maximum-return single grouping favors Russia. These are historically estimated outcomes from three different statistics with three different interpretations. (PDF pp. 16–27, 32–50.)

## Sample and return construction

The study observes Datastream Global Equity industry indices for the United States, United Kingdom, France, Japan, Brazil, Russia, India, and China. The 15 groups are auto and parts, basic materials, food processing, general industries, health care, media, oil and gas, personals and household goods, retail, software and computer services, technology hardware and equipment, fixed-line telecom, mobile telecom, travel and leisure, and utilities. Finance and banking are excluded. The China series is intended to cover shares accessible to overseas investors at the time. The sample description mentions B and H shares, and the Table I note specifies B-share market capitalization for China excluding Hong Kong. Obtain the actual vendor series identifier before treating this as a national benchmark. Several country-industry combinations are absent. In Table II there is no Brazil auto, software, or hardware cell, no China health care, media, or mobile telecom cell, and no Russia media, software, or hardware cell. Distinguish a genuinely unrepresented sector from an unavailable vendor series. A missing cell contributes neither a return nor weight. (PDF pp. 16–20, Tables I–II.)

For country $k$, industry $i$, and vendor price index $P_{ki,t}$ at the start of month $t$, use the paper's month label and define

$
r_{ki,t}=\log(P_{ki,t}/P_{ki,t-1}).
$

The thesis gives 1 June versus 1 May 2005 as the example labeled June. Use the first eligible index observation consistent with the provider's calendar and record how holidays are carried across markets. Input indices and market values are expressed in USD. Converting local prices to USD changes the correlation and the factor model because a country currency movement affects its industries together. The paper uses price-index terminology while pointing to the provider's accompanying dividend-yield field for evidence of dividends. That field does not establish the series' reinvestment rule. Reproduce the stated log-price specification with the matching series and run a separate total-return specification if studying realizable portfolio wealth. A weighted average of log returns also differs from the log of the return on a self-financing portfolio. The paper's dates vary between the abstract and the data description. Tables III–VI identify February 1999 through June 2007 as the realized return sample, with 101 monthly observations in the regression discussion. Start with that sample when matching reported results. (PDF pp. 2, 16–20, 26, 28–30, 36, 47–50.)

Let $v_{ki,t}$ be the available cell market capitalization and $\mathcal E_t$ the observed pairs. Define $\omega_{ki,t}=v_{ki,t}/\sum_{(h,j)\in\mathcal E_t}v_{hj,t}$ and recompute each country and industry marginal across the observed cells. The source calls the cell input market-cap weighted and uses cap-based grouping weights. It does not provide the index identifier and timestamp ledger for applying those weights to every return. For a tradable recreation use the capitalization at the opening of each return interval, preserve it through the interval, and report the effect of any difference from the convention used in reconstructing the tables. June 2007 weights provide a cross-check. The US, Japan, UK, and France total about 90.93% of sample capitalization, of which the US alone supplies 55.14%. The five technology, media and telecom groups combined account for 21.26% of the total. Equal weighting in Table III gives each available cell inside a grouping equal influence, while the price indices within the cells already use constituent capitalization. (PDF pp. 16–21, 28–30, 42–44.)

## Pairwise correlations and the dispersion proxy

Form monthly country series by combining available sectors within each country, and industry series by combining available countries within each sector. Do this once with equal available-cell weights and once with capitalization weights normalized within each grouping. To match Table III, estimate ordinary Pearson correlations of the corresponding monthly time series. The upper triangle uses the value-weighted series and the lower triangle uses the equally weighted ones. Also compute each series' mean and standard deviation in monthly percentage units. The value-weighted national returns for France–UK, France–US, and UK–US have correlations 0.836, 0.762, and 0.786, for 0.795 on average. The corresponding equally weighted mean is 0.807. China's value-weighted correlations with the US and India are 0.231 and 0.039. Russia's value-weighted average is 1.496% per month, versus 0.149% for the US. The global average and standard deviation are 0.409% and 1.828% under equal weights and 0.238% and 1.754% under cap weights. The latter mean is a useful check on the cross-sectional regression intercept. (PDF pp. 27–31, Table III.)

Li then uses the Solnik–Roulet cross-sectional dispersion proxy with value-weighted inputs. For each date, let $R_{k,t}$ denote a constituent group return, $R_{W,t}$ the cap-weighted full-panel return and $N_t$ the number of groups in its cross section. For the country calculation the groups are countries. For industry repeat with industries. Use

$
s_e(t)=\sqrt{\frac{\sum_k (R_{k,t}-R_{W,t})^2}{N_t-1}},
\qquad s_W=\frac{1}{T}\sum_t s_e(t),
\qquad \widetilde{\rho}(t)=\left[1+\frac{s_e(t)^2}{s_W^2}\right]^{-1/2}.
$

The benchmark inside every difference is the world portfolio and need not equal the arithmetic mean of that set of group returns. Equation 3.8 supplies the full-period mean dispersion as a fixed scale. This differs from computing the standard deviation of the global return history. The unit-loading model behind the transformation is $R_{k,t}=R_{W,t}+e_{k,t}$ with residual orthogonality to the world return. For a general positive loading $b_k$, $\operatorname{Cov}(R_k,R_W)=b_k\operatorname{Var}(R_W)$ and $\operatorname{Var}(R_k)=b_k^2\operatorname{Var}(R_W)+\operatorname{Var}(e_k)$. Dividing by the standard deviations gives a $b_k^2$ in the denominator inside the square root. Equation 3.10 prints one power of $\beta_k$. The unit-loading implementation avoids that discrepancy, and the cross-sectional deviations under heterogeneous beta would need revision as well. (PDF pp. 20–22, 31–34.)

Figures 2–5 show monthly and 24-month smoothed series. In the smoothed results industry dispersion overtakes country dispersion around May 2001 through December 2003 and the relation then generally reverses. Both implied correlations are described as high around 2005. The plotted correlation proxy declines by construction when dispersion rises at a fixed scale, so the opposing movements are one piece of evidence. The proxy identifies dispersion for a date with only one observation per group. Connecting it to conditional correlations requires a model and a choice of world volatility. In a turbulent global market, a fixed common scale and similar spreads across groups can give a different picture from a rolling covariance estimate. Use the source's full-period scale for the historical figure, and estimate any scale used in a live signal from past information. Save both the monthly transform and the smoothed results since smoothing before applying the nonlinear transform also changes the series. (PDF pp. 21–22, 31–34.)

## Recovering industry and country effects

In each month estimate an additive cross-sectional model using the available $k,i$ observations:

$
r_{ki,t}=\alpha_t+\delta_{k,t}+\beta_{i,t}+e_{ki,t},
qquad
\sum_k\omega_{k,t}\delta_{k,t}=0,qquad
\sum_i\omega_{i,t}\beta_{i,t}=0.
$

The objective is $\sum_{(k,i)\in\mathcal E_t}\omega_{ki,t}e_{ki,t}^2$. Country weights $\omega_{k,t}=\sum_i\omega_{ki,t}$ and industry weights $\omega_{i,t}=\sum_k\omega_{ki,t}$ come from that same cross section. An easy implementation fits a weighted regression with the intercept, seven country columns and fourteen industry columns when all groups are present and connected. Give each omitted group coefficient zero. Let $d_{k,t}$ and $b_{i,t}$ be the resulting reference-coded effects and $a_t$ the first intercept. Then

$
\bar d_t=\sum_k\omega_{k,t}d_{k,t},qquad
\bar b_t=\sum_i\omega_{i,t}b_{i,t},
qquad
\delta_{k,t}=d_{k,t}-\bar d_t,quad
\beta_{i,t}=b_{i,t}-\bar b_t,quad
\alpha_t=a_t+\bar d_t+\bar b_t.
$

The transformation leaves fitted values invariant, enforces the weighted constraints, and makes $\alpha_t=\sum_{ki}\omega_{ki,t}r_{ki,t}$ because the WLS residuals average to zero at the same weights. Direct constrained least squares yields the same fitted effects. The printed limits of 12 country effects and 11 country dummy columns in Equations 3.13 and 3.14 conflict with the eight-country sample and the limit of eight in Equation 3.16. Determine the design from the observed panel. Check the bipartite graph of countries and industries for connectedness after every subset change. A disconnected component requires additional identifying restrictions, and an absent country or industry cannot be estimated. A singular-value check and the residual weighted mean are useful diagnostics. (PDF pp. 22–26, Equations 3.11–3.19.)

A positive $\delta_{k,t}$ is the fitted excess return of a country tilt given common sector effects and the chosen cap-weight reference. Holding the global sector profile while concentrating in a small market can be infeasible with only long positions, particularly where that country lacks major industries. Treat these values as fitted returns. To connect the decomposition to a tradable position, construct an explicit hedge with feasible country, industry, and residual exposures and calculate its return separately. Market capitalization is a measure of the target economic weight in the regression. It does not establish an error-variance model or remove dependence across national and industry cells. The additive form leaves country-specific sector shocks, currency regime differences, and related cross-sectional movements in its residuals. (PDF pp. 23–26, 34–37.)

## Magnitudes and changes across subsets

Compute monthly cap-weighted absolute effects

$
M_{I,t}=\sum_i\omega_{i,t}|\beta_{i,t}|,qquad
M_{C,t}=\sum_k\omega_{k,t}|\delta_{k,t}|.
$

Average each monthly series within the table periods and within each trailing 24-, 36-, and 48-month window, following the text's monthly sequence and figure captions. The printed MAD equations also show an outer time summation, so retain the count used in each mean and confirm scaling against Table IV. Do not take the absolute value only after averaging the signed effects, since alternating positive and negative effects are supposed to contribute to the magnitude measure. The monthly averages in PDF Table IV are:

| Return period | Global return | Country MAD | Industry MAD |
| --- | ---: | ---: | ---: |
| Feb 1999–Dec 2001 | -0.030 | 0.770 | 2.100 |
| Jan 2002–Dec 2004 | 0.226 | 0.680 | 1.070 |
| Jan 2005–Jun 2007 | 0.563 | 0.565 | 0.772 |
| Feb 1999–Jun 2007 | 0.238 | 0.677 | 1.338 |

All entries are monthly percentage points. The signed effects add information. Equal averages of the individual country effects in the BRIC group are 0.798, 0.724 and 0.658 across the three periods while the developed-group equivalents are -0.036, 0.064 and 0.017. These are equal averages of fitted coefficients from the full panel and can differ materially from independently refitted subset results. Fixed-line telecom shows -0.680, -0.410 and -0.120 points across the same intervals. The full-sample industry MAD starts above the country MAD and converges toward it. The 24-month industry line is generally higher until August 2006 with a temporary reversal from December 2003 through May 2004. The developed-only panel resembles the combined sample. For BRICs, Figure 8's 48-month industry line crosses above the country line near January 2004. Shorter windows show more crossings. The abstract and conclusion describe the direction in the opposite order from the results text and the long-window plot. Use the figure and window-specific description as the reproducible evidence. (PDF pp. 2, 26, 35–41, 52.)

The deletion tests remove either the US, Japan, or the combination of technology hardware, software, media, and mobile and fixed telecom. For each removal rebuild the sample, refit both sets of effects with fresh cap weights, compute the 48-month averages, and plot $100(M^{\rm reduced}_t/M^{\rm full}_t-1)$ for each factor dimension. Thus the comparison includes a new universe of cells and a new benchmark. Figure 9's US deletion shows sizable negative changes in both series in the early years. Around August 2005 the relative country MAD turns positive and can reach roughly 60% or more on parts of the graph, while industry MAD generally stays closer to the full sample. Japan deletion effects are pronounced earlier and much smaller later. Deleting TMT also lowers the earlier magnitudes and has much less influence toward the end. These estimates are sensitive to the initial weights and the window definition. The sharp transition in the US plot warrants checking window alignment, cell changes, and large underlying months, since heavily overlapping 48-month windows ordinarily smooth single-month changes. (PDF pp. 39, 42–44, Figures 9–11.)

## Long-only frontiers

Use the same realized months to form four return matrices with the group returns from Table III. Each matrix contains either the eight countries or the 15 industries, and each group column is constructed either with equal or cap weights across available cells. Let $\hat\mu$ and $\hat\Sigma$ be the historical means and covariance. A reproduction of the efficient branch solves

$
\min_w w^\top\hat\Sigma w
qquad\text{subject to}qquad
\mathbf1^\top w=1,\quad w\ge 0,\quad w^\top\hat\mu\ge m
$

over target means $m$ from the minimum-variance mean to the largest individual group mean. The terminology “equally-weighted portfolio” describes the series being optimized, so it can still produce unequal portfolio allocations to the group indices. Table V's minimum-variance EW country solution has a reported 1.455% monthly standard deviation at 0.363% expected return, with about 35.79% US, 27.19% China, 18.63% Russia, 17.52% Japan and 0.88% UK. The EW industry frontier starts at 1.227% and 0.216%. The VW country and industry solutions start at 1.596% and 0.282%, and 1.142% and 0.198%, respectively. The latter assigns approximately 34.40% to health care, 22.63% to food, 15.26% to household goods, 11.25% to auto and parts, 10.74% to utilities, 4.56% to mobile telecom, and 1.15% to media. The highest historical VW return is 1.496% per month in Russia and can be attained by the all-Russia portfolio under these constraints. (PDF pp. 44–50, Figures 12–13 and Tables V–VI.)

The frontier uses the same 101 months to choose weights and describe their risk and return. It compares groupings of different sizes and contains no weight restrictions based on capacity, market access, or actual fund holdings. In a prospective test, predefine the investable series, minimum history, currency and risk-free treatment, and permissible concentration. Estimate the covariance and expected return using only data through formation, then evaluate later months. Compare the out-of-sample risk of minimum-variance portfolios and the out-of-sample return for comparable exposures with a cap-weighted benchmark. The original comparison gives sector construction 15 degrees of opportunity versus only eight countries, so using equally sized subsets or comparable risk budgets helps isolate grouping from menu breadth. Include the independently computed dispersion and MAD results as historical description. Each summary statistic answers a different question about co-movement, fitted active tilts, or mean–variance opportunity. (PDF pp. 44–52.)

## Replication and limits

Keep a single panel with month labels, USD cell levels, point-in-time constituent definitions, and capitalizations. Derive four grouping histories from the same observations, export the pairwise means and correlations, and produce the monthly dispersion and WLS effects in separate steps. Re-run the effect model for the developed and emerging groups and for the three deletion samples, retaining the dated cell counts and capitalization totals. Refit any sample-dependent scales. Archive optimizer constraints, state solvers and tolerances, and check weight sums and risk on each plotted frontier point. Useful acceptance checks are the 0.238% full-period weighted mean, the zero-sum effect restrictions, the gap between 2.100 and 0.770 in the first subperiod, and the minimum-variance endpoints in Tables V and VI. (PDF pp. 16–26, 28–36, 39–50.)

The source identifies its vendor and sample but does not furnish index codes, vintage extracts, monthly cap snapshots, underlying portfolio rebalancing files, or exact frontier target grids. The results describe the eight selected countries and exclude a major part of global equity capitalization through the omission of finance. The paper offers FDI, M&A and increasing economic integration as possible explanations of the declining effect magnitudes. Establishing any of those channels would require separate variation in exposures to those activities and a counterfactual. The study estimates how sector and country returns differed in one panel and how the differences evolved. (PDF pp. 16–20, 50–52.)
