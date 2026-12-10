# Accruals, Investment, and the Accrual Anomaly

**X. Frank Zhang · 2007 · *The Accounting Review* 82(5) · pp. 1333–1363 (31 pp., scanned) · Source file `Finance/AbnormalReturnsAccruals_Zhang_2007.pdf` ([PDF](../../Finance/AbnormalReturnsAccruals_Zhang_2007.pdf)) · Data: Compustat annual (Industrial, Full Coverage, Research) and CRSP monthly NYSE/AMEX/NASDAQ, 1964–2003, 118,500 firm-years**

*Printed page = PDF page + 1332.*

## Claim / contribution

- Accruals (the change in non-cash working capital minus depreciation) are a form of **investment** as well as a noisy component of earnings. Zhang sets the **investment/growth** explanation of Sloan's (1996) accrual anomaly against the **persistence** explanation (investors overweight the less persistent accrual part of earnings) by asking where in the cross-section each one predicts a stronger anomaly.
- **Investment test.** The anomaly should be stronger in industries where accruals co-move with employee growth. Headcount is not an accounting allocation, so it is free of accrual-quality error. **Persistence test.** The anomaly should be stronger where accruals are less persistent than cash flows.
- **Finding.** The low-minus-high accrual spread is 7.06% a year in the bottom COVAR quartile and 13.68% in the top (difference 6.62%, $t=2.58$). Relative persistence has no explanatory power, and its sign, if anything, goes the wrong way. Long-horizon earnings growth also rises with accruals, more so in high-COVAR industries. Zhang concludes that investment content is first-order and accrual quality second-order.
- **Side points.** (i) Discretionary-accrual residuals from Jones-type models probably still contain growth, because accruals carry growth information beyond current sales. (ii) Mishkin tests cannot identify persistence mispricing if accruals are priced directly (fn. 6). (iii) Employee growth is itself a new return predictor (Table 11).
- The paper is explicitly **silent on why** investment predicts low returns. Extrapolation (Lakonishok–Shleifer–Vishny), overinvestment (Titman–Wei–Xie) and lower distress risk (Fama–French) are all left open.

## Setup

**Variables** (Table 1). All are scaled by average total assets unless stated, and winsorized at 1/99% except analyst LTG (not winsorized) and CAPEXP (top tail only).
$$ACC_t=\frac{(\Delta CA-\Delta Cash)-(\Delta CL-\Delta STD-\Delta TP)-DEP}{\overline{TA}},\qquad CF_t=E_t-ACC_t,$$
where $E$ is income before extraordinary items. ACC is the balance-sheet measure, which includes M&A growth. A cash-flow-statement version (data308) is used only as a robustness check for 1989–2003. The growth variables are:

- $EMPGR=(EMP_t-EMP_{t-1})/EMP_{t-1}$, employee growth;
- $XFIN$ = Δcommon equity + Δpreferred + Δlong-term debt + Δshort-term debt − net income, external financing;
- $CAPEXP$ = capex / net PPE;
- $CSGR$ = growth in cash sales $(S-\Delta AR)$;
- $TAGR$ = total asset growth; $ANAGR$ = consensus analyst long-term growth forecast.

**Timing.** Returns are 12-month buy-and-hold, starting in the 5th month after fiscal year-end. Year $t+1$ financials are not required for the return tests. Regressions use returns winsorized at 1/99%; portfolios use raw returns. All regression t-stats are Fama–MacBeth across 40 annual cross-sections.

**Descriptives.** Mean (median) ACC is −0.023 (−0.030), EMPGR 0.121 (0.038), CSGR 0.211 (0.108), XFIN median 0.014, RET 0.136 (0.035). Median market value is \$55m, so the sample is microcap-heavy. Spearman correlations of ACC with EMPGR, CSGR, XFIN and TAGR are 0.305, 0.207, 0.322 and 0.489. Every growth variable correlates negatively with future returns (Spearman with RET: ACC −0.044, EMPGR −0.074, XFIN −0.171).

**Accruals and growth (Table 2, Fama–MacBeth).** In univariate regressions of ACC, the slope on EMPGR is 0.081 ($t=22.73$, $\bar R^2$ 0.082); XFIN 0.175 (8.72); CAPEXP 0.039 (13.09); CSGR 0.033 (9.37). The lead–lag regressions are $ACC_t=a_0+a_1X_{t-1}+a_2X_t+a_3X_{t+1}$:

| $X$ | $X_{t-1}$ | $X_t$ | $X_{t+1}$ | $\bar R^2$ |
|---|---:|---:|---:|---:|
| EMPGR | 0.028 (9.50) | 0.082 (22.89) | 0.007 (3.06) | 0.095 |
| XFIN | −0.024 (−4.68) | 0.207 (10.19) | −0.013 (−3.10) | 0.132 |
| CAPEXP | 0.008 (4.75) | 0.037 (12.04) | 0.016 (9.67) | 0.046 |
| CSGR | 0.017 (7.87) | 0.029 (9.03) | **0.047 (15.06)** | 0.066 |

Next-year cash-sales growth has the largest coefficient: working-capital build-up runs ahead of sales, so controlling for current sales (as Jones models do) does not remove the growth content. **The text labels $X_{t-1}$ "lead" and $X_{t+1}$ "lag" throughout (pp. 1343–1345), the reverse of the equation; trust the subscripts.** The negative XFIN lead and lag coefficients are attributed to multicollinearity (fn. 11).

**Industry characteristics.** These are re-estimated each year $t$ for every 2-digit SIC industry with at least 10 observations.

- **Investment content.** Fit $ACC_s=a_0+a_1EMPGR_{s-1}+a_2EMPGR_s+a_3EMPGR_{s+1}$ on years $s\in\{t-2,t-1\}$, so the latest input is $EMPGR_t$ and no $t+1$ data is needed. Then $COVAR_{g,t}=\hat a_1+\hat a_2+\hat a_3$. Despite the name, this is a sum of slopes, not a covariance.
- **Relative persistence.** Fit $E_s=b_0+b_1ACC_{s-1}+b_2CF_{s-1}$ on $s\in\{t-1,t\}$. Then $PERS_{g,t}=\hat b_1-\hat b_2$; negative values mean accruals are less persistent than cash flows.
- **Table 3.** COVAR has mean 0.138, median 0.129, sd 0.171 and range [−1.152, 1.194]. PERS has mean −0.086, median −0.079, sd 0.213 and range [−1.554, 1.356]. Mean $\hat b_1=0.620$ and $\hat b_2=0.705$. Corr(COVAR, PERS) = 0.010 ($p=0.674$), so the two horse-race variables are orthogonal.
- **COVAR is stable over time** (fn. 15): the AR coefficient on $COVAR_{t-1}$ is 0.539 ($t=14.21$), and lags 2–4 stay significant (0.215–0.273). Manufacturing averages 0.20 and retail/wholesale 0.14, against 0.09 for services and 0.06 for agriculture/mining. The top industries are tobacco (21), leather (31), apparel (23), home-furniture stores (57) and building-materials retail (52). The bottom ones are repair services (76), amusements (79), social services (83), metal mining (10) and education (82).
- In the return regressions both characteristics are converted to **annual percentile ranks on [0,1]** (100 equal-count bins).

## Main results

**Regression test (Table 4).** The model is $RET_{t+1}=\alpha_0+\alpha_1ACC+\alpha_2Z+\alpha_3\,Z\cdot ACC$, with $Z$ the rank of COVAR and/or PERS. The investment story predicts $\alpha_3<0$ for COVAR; the persistence story predicts $\alpha_3>0$ for PERS.

| | (1) | (2) COVAR | (3) PERS | (4) both |
|---|---:|---:|---:|---:|
| ACC | −0.293 (−6.38) | −0.204 (−3.42) | −0.265 (−3.33) | −0.160 (−1.70) |
| COVAR×ACC | | **−0.204 (−2.49)** | | **−0.207 (−2.88)** |
| PERS×ACC | | | −0.071 (−0.63) | −0.086 (−0.75) |
| $\bar R^2$ | 0.006 | 0.009 | 0.011 | 0.013 |

How to read it: in (2), the accrual slope is −0.204 at the lowest COVAR rank and −0.408 at the highest, so the effect doubles. In (4), the slope at the bottom of the ranks is insignificant ($t=-1.70$). As a consistency check (my arithmetic), −0.293 times the 28.2-point Q1–Q5 accrual spread gives about 8.3%, close to the 9.76% portfolio spread.

**Portfolio test (Table 5).** Sort into 4 COVAR groups, then 5 accrual quintiles within each, equal-weighted. SRET is "size-adjusted", but its benchmark construction is not described.

| Sample | Q1 RET | Q5 RET | Q1–Q5 RET | Q1–Q5 SRET | ACC spread |
|---|---:|---:|---:|---:|---:|
| All firms | 19.79% | 10.03% | 9.76% (6.09) | 8.28% (5.48) | −28.21% |
| COVAR bottom | 16.89 | 9.83 | 7.06 (2.77) | 6.03 (2.69) | −25.54 |
| COVAR 2 | 19.70 | 10.45 | 9.25 (4.10) | 8.01 (3.61) | −28.16 |
| COVAR 3 | 19.81 | 9.34 | 10.47 (3.89) | 8.82 (3.44) | −29.10 |
| COVAR top | 20.51 | 6.84 | 13.68 (7.80) | 11.78 (7.19) | −29.48 |
| Top − bottom | | | 6.62 (2.58) | 5.75 (2.37) | |

The accrual spread is similar across groups, so the result is not driven by wider accrual dispersion. With sales-scaled accruals the bottom-COVAR spread is actually wider (fn. 16).

**Persistence partition (Table 5C).** Industries are classified by whether $\hat b_1$ is significantly below, equal to, or above $\hat b_2$. The groups hold 56,517, 57,293 and 3,088 firm-years. Q1–Q5 RET is 8.95% (3.57), 9.95% (4.98) and 7.45% (1.67); SRET is 8.07%, 8.44% and 5.61%. The first-minus-third differences are 1.50% ($t=0.37$) and 2.46% ($t=0.53$). The pattern is not the predicted one, but it is not "increasing in persistence" either, as the conclusion claims. With four equal-size PERS groups, the least-persistent group has the *smallest* anomaly (fn. 17, untabulated).

**Double sort (Table 6).** COVAR × PERS quartiles, independently sorted. The anomaly is measured with accrual **quartiles** (not quintiles), and each quartile needs at least 10 stocks.

| PERS \ COVAR | Q1 | Q2 | Q3 | Q4 |
|---|---:|---:|---:|---:|
| Q1 (least persistent) | 3.09 (1.17) | 8.78 (4.13) | 5.47 (1.78) | 5.83 (2.32) |
| Q2 | 2.58 (0.73) | 10.42 (2.94) | 10.95 (3.23) | 9.26 (3.16) |
| Q3 | 7.43 (1.95) | 13.44 (3.49) | 14.25 (4.93) | 12.13 (3.20) |
| Q4 (most persistent) | 1.25 (0.49) | 6.05 (1.71) | 2.51 (0.77) | 12.09 (6.33) |

The robust feature is that **bottom-COVAR cells are all insignificant and top-COVAR cells all significant**. The middle is noisy: the COVAR Q4 cell beats Q3 in only one of four PERS rows. The PERS rows rise from Q1 to Q3 and then collapse at Q4.

**Earnings tests (Tables 7–9; sample 1967–2001).** One-year earnings change is $(E_{t+1}-E_t)/TA_t$ with unscaled $E$; 27.1% of firm-years have negative earnings. The ex-post long-run measure is
$$G^{LT}=\frac{\bar E_{t+1..t+3}-\bar E_{t-3..t-1}}{\overline{TA}_{t-3..t-1}},$$
which skips year $t$ to avoid its transitory components.

| Q5−Q1 sort on | 1-yr Δearnings | Analyst LTG | Ex-post $G^{LT}$ |
|---|---:|---:|---:|
| Employee growth | −2.63 (−4.97) | 10.53 (14.64) | 3.74 (6.87) |
| Sales growth | −1.30 (−4.32) | 11.08 (16.15) | 6.66 (17.67) |
| Total accruals | −4.13 (−8.77) | 5.55 (6.90) | 1.21 (3.91) |
| WC accruals | −3.73 (−9.71) | 5.38 (7.55) | 1.74 (6.32) |
| ΔInventory | −2.74 (−9.56) | 6.80 (15.05) | 2.31 (8.54) |

- **One year.** High-accrual firms see earnings fall next year, which looks like the persistence story. Zhang attributes this to mean reversal. In Table 8A, low-growth firms' earnings dip at $t$ and rebound: in the low-accrual quintile, $E$ goes from 32.40 to 26.53 to 40.43 (\$m) over $t-1$, $t$, $t+1$. High-growth firms' earnings spike at $t$. Special items are also more negative for low-accrual firms (−0.013 vs −0.004 of lagged assets; 23.89% vs 12.57% of firms report negative special items).
- **Conditional, one year (Table 9).** Across COVAR quartiles, Q5−Q1 goes from −3.65 to −4.50, −4.51 and −4.63; the difference is 0.98 ($t=1.97$), which supports investment. Across PERS groups it is −4.71 (−8.28), −3.78 and −1.29 (−1.35), which supports persistence. So the one-year evidence is inconclusive. With equal-size PERS quartiles the gap shrinks to −1.02 ($t=1.68$) (fn. 21).
- **Conditional, long run.** The analyst-LTG spread rises across COVAR quartiles: 2.49, 3.79, 5.83, 6.05 (top minus bottom 3.55, $t=3.57$). The ex-post spread goes −0.23 (−0.40), 1.48, 1.71, 1.57 (3.70). Across PERS groups the ex-post spread is 0.87, 1.07 and −0.33, the opposite of the persistence prediction. Results are similar for alternative base periods, except that a $E_{t-1}$ base produces a U shape (fn. 22).

## Robustness / caveats

- **XFIN-based COVAR.** The interaction is −2.00 ($t=-2.36$; untabulated). The scale suggests raw rather than ranked COVAR, but this is not stated.
- **Cash-flow-statement accruals** (Table 10; 41,157 obs, 1989–2003). ACC alone gives −0.208 (−3.90). COVAR(EMPGR)×ACC gives −0.243 (−1.97), or −0.288 (−2.34) with PERS controls. COVAR(XFIN)×ACC gives −0.348 (−2.35) and −0.390 (−2.82). PERS×ACC is negative and insignificant throughout. Once the interaction is included, the main ACC effect becomes insignificant (−0.113 down to +0.031), so in this sample the anomaly sits *entirely* in high-COVAR industries.
- **Untabulated checks.** 30/70 portfolio tails; Fama–French (1997) and 3-digit NAICS industries; 1- or 3-year estimation windows; four alternative persistence definitions. All are "qualitatively similar". Firm-specific COVAR/PERS from 15-year windows (minimum 10 years) is weaker and drops young growth firms (fn. 13).
- **Single growth sorts (Table 11).** D1−D10 annual raw spreads: ACC 12.46% (5.75), EMPGR 10.96% (4.08), XFIN 17.30% (6.00), CAPEXP 12.37% (5.18), CSGR 10.05% (4.60).
- **Not addressed.** No factor-model alphas or risk controls beyond the size adjustment. Equal weights in a microcap-heavy sample. No trading costs. Delisting-return treatment, the size benchmark and the PERS significance threshold are unspecified.
- **Table errata.** In Table 9B, the Q5 one-year value for the least-persistent group should be −1.37 (the printed 1.37 does not give Q5−Q1 = −4.71). The text says the PERS difference is −3.24 ($t=2.82$); the endpoints give −3.42. In Table 8B, the "Q5−Q1" rows for % negative special items are printed positive (e.g. 11.32) although Q5 < Q1. Table 1 shows CAPEXP min = −1.019 even though the text calls capex bounded at zero.

## Critique

- **The horse race is unequal on measurement error.** Both characteristics come from two-year, at-least-10-observation industry regressions. COVAR is shown to be persistent; PERS's stability is never reported. A difference of two noisy slopes estimated on two years of data is likely mostly noise, which attenuates the PERS interaction toward zero. "PERS insignificant" is a weak rejection: it is a failure to reject, not an equivalence test. Only 3,088 observations fall in the "accruals more persistent" group.
- **The test checks persistence, not mispricing of persistence.** Sloan's story concerns investors' fixation on earnings. Cross-industry differences in $b_1-b_2$ need not map into differences in mispricing if investors partly learn industry norms.
- **What COVAR really sorts on.** High-COVAR industries are those where working capital scales with operations (manufacturing, retail). There, an accrual sort is essentially a sort on asset/employee growth. The result is consistent with later asset-growth and q-theory findings and with Fairfield–Whisenant–Yohn (cited). It does not separate risk from mispricing within "investment".
- **The H3 earnings test is close to mechanical.** A firm that grows its asset base will show higher future earnings *levels* (scaled by past assets) even at flat or falling ROA. The persistence literature, by contrast, makes predictions about profitability ratios. "Earnings rise with accruals" is therefore weak evidence that investment is value-creating. The ex-post measure also requires survival to $t+3$.
- **Inference.** The cross-section has $\bar R^2\le0.013$, and the regressions carry no controls for size, B/M or momentum. The headline "monotonic" pattern holds in Table 5B but not cell by cell in Table 6. The significant top–bottom difference ($t\approx2.4$–2.6) is the solid evidence.

## Relevance for practice

- **Accruals are an investment factor.** Expect accrual signals to be largely spanned by asset-growth / investment (CMA-type) factors and by external financing. In Table 11, XFIN gives the largest single spread. When combining these signals, orthogonalize rather than stack them.
- **Condition by industry.** A rolling, industry-level slope of accruals on employee growth (COVAR) predicts where accrual signals work. The signal is weak to absent in services, mining and agriculture, and strongest in manufacturing and retail. COVAR is stable enough (AR(1) 0.54) to precompute.
- **Earnings-quality screens.** High accruals in a high-COVAR industry are more likely growth than manipulation. Discretionary-accrual residuals should control for future and lagged growth, not only current sales.
- **Implementation.** The gross equal-weighted spreads of 7–14% a year come from a microcap-heavy 1964–2003 sample, with no costs or factor adjustment. Post-2003 performance is outside this paper; check decay before relying on it.
- **Related.** Sloan (1996); Richardson–Sloan–Soliman–Tuna (2005) on accrual reliability; Fairfield–Whisenant–Yohn (2003) on NOA growth; Titman–Wei–Xie (2004) on capex; Hirshleifer–Hou–Teoh on risk vs mispricing; Desai–Rajgopal–Venkatachalam (2004) on value–glamour.
