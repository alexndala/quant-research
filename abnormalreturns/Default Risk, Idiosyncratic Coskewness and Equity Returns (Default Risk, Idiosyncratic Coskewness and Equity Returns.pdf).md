# Default Risk, Idiosyncratic Coskewness and Equity Returns

**Authors:** Fousseni Chabi-Yo and Jun Yang. **Version:** March 16, 2010 working paper, Ohio State University and Bank of Canada; 50 PDF pages. **Source:** [original PDF](<../../Finance/Default Risk, Idiosyncratic Coskewness and Equity Returns.pdf>). Page references below use PDF pages; printed page numbers are two lower. All returns reported below are monthly percentage points unless stated otherwise.

## Why this matters

Distressed equities have often delivered low realized returns despite high volatility and default exposure. This paper asks whether investors' preferences for asymmetric stock payoffs can help explain that pattern. Its distinctive empirical object is the covariance of a stock's squared centered return with the market return. The authors split stocks according to the sign of this moment and construct a separate factor within each group. The resulting factors substantially reduce the intercepts of distress and maximum-daily-return portfolios.

For a researcher, the useful hypothesis is that a single linear coskewness sort can conceal a nonlinear relationship: returns are relatively high near zero coskewness and low toward either extreme. The useful empirical exercise is to test whether two signed moment factors span familiar lottery-like equity anomalies. The evidence is an in-sample portfolio comparison, however, and the theoretical derivation and several implementation details contain consequential inconsistencies. A faithful implementation requires preserving those qualifications, not silently treating the printed formulas as correct.

## Contribution and scope of the evidence

The paper combines three components. First, it extends a heterogeneous-preference model by allowing covariance between individual squared returns and aggregate returns. Second, it forms positive- and negative-coskewness stock portfolios using rolling daily data. Third, it asks whether their long–short returns absorb the low returns of highly distressed stocks and stocks with unusually large recent daily gains, the MAX effect.

This is different from simply adding unconditional individual skewness to a cross-sectional regression. The authors report that monthly cross-sectional regressions of their coskewness measure on individual skewness have an average explanatory power of only about 1.8% (Figure 3, PDF 46). That establishes weak linear association in their sample, not statistical independence or incremental out-of-sample forecasting ability. The paper also does not estimate investor preference parameters from observed holdings or test a fully specified structural equilibrium against competing explanations.

## Precisely defining the moments

Let $R_i$ be a stock return, $R_M$ the market return, $u_i=R_i-E[R_i]$, and $m=R_M-E[R_M]$. The model's relevant exposures include ordinary market beta and two differently ordered third moments:

$
\beta_{i,M}=\frac{\operatorname{Cov}(R_M,R_i)}{\operatorname{Var}(R_M)},\qquad
\beta_{i,CSK}=\frac{\operatorname{Cov}(m^2,R_i)}{\operatorname{Var}(R_M)},\qquad
\beta_{i,ICSK}=\frac{\operatorname{Cov}(R_M,u_i^2)}{\operatorname{Var}(R_M)}.
$

The final object measures whether unusually large absolute deviations in the individual stock coincide with positive or negative market returns. A positive value means the squared deviation tends to be large in good market states; a negative value means it tends to be large in bad market states. Reversing which return is squared changes the exposure. Ordinary coskewness $\beta_{i,CSK}$ and the paper's $\beta_{i,ICSK}$ are not interchangeable.

The word “idiosyncratic” needs care. The displayed definition squares the centered **total stock return**, not an explicitly estimated market-model residual. A procedure that first regresses stock returns on the market and squares the residual would construct a different signal. The paper's prose occasionally invokes residual variance, but the displayed formula is the reproducible starting point unless the authors' code establishes otherwise. Similarly, the displayed standardized skewness term is $E[u_i^3]/\sigma_i^3$; it should not automatically be relabeled residual skewness.

The coskewness ratios are not dimensionless. Multiplying all returns by 100 multiplies these ratios by 100. Sorting signs and ranks is invariant to a consistent positive rescaling, but numerical coefficients and preference parameters are not. Use one convention for daily moments, factor returns, and regressions, and record the sample covariance convention.

## Investor model and first-order conditions

Section 2.1 and Appendix A consider $n$ risky assets and a risk-free asset. Two investor types have the same quadratic risk penalty; only the second values a third moment. With terminal wealth $W_T,W_L$, the stated criteria have the form

$
U_T=E[W_T]-\frac{\operatorname{Var}(W_T)}{2\tau},\qquad
U_L=E[W_L]-\frac{\operatorname{Var}(W_L)}{2\tau}+\frac{\operatorname{Skew}(W_L)}{3\phi}.
$

The first-order conditions actually differentiate an **unstandardized third central moment**. Interpreting the last term as normalized statistical skewness would introduce derivatives of the variance denominator and would not yield the printed conditions. Thus the operational interpretation must be $\operatorname{Skew}(W)=E[(W-EW)^3]$, despite the ambiguous label. Positive $\tau$ is a risk-tolerance scale because it appears in the denominator of the variance penalty; the text sometimes calls it risk aversion.

Let $\omega_k$ denote the risky holdings, $\Sigma$ the return covariance matrix, $u=R-E[R]$, and $\mu_e=E[R]-R_f\mathbf1$. For unconstrained positions, the reported conditions are

$
\mu_e-\frac{\Sigma\omega_T}{\tau}=0,
$

$
\mu_e-\frac{\Sigma\omega_L}{\tau}+\frac{1}{\phi}E[(\omega_L'u)^2u]=0.
$

Market clearing gives $\omega_M=\omega_T+\omega_L$. Adding the two conditions yields Appendix equation A1:

$
\mu_e=\frac{\Sigma\omega_M}{2\tau}-\frac{1}{2\phi}E[(\omega_L'u)^2u].
$

The mechanism is transparent at this stage: a stock's expected return depends on how it contributes to the skewness-valuing investor's portfolio third moment. The additional decomposition is where the source needs repair.

### An algebraic problem in the appendix

Write $w=\omega_T'u$ and $m=\omega_M'u$, so $\omega_L'u=m-w$. Direct expansion of A1 gives

$
\mu_{e,i}=\frac{\operatorname{Cov}(m,R_i)}{2\tau}
-\frac{\operatorname{Cov}(m^2,R_i)}{2\phi}
-\frac{\operatorname{Cov}(w^2,R_i)}{2\phi}
+\frac{\operatorname{Cov}(mw,R_i)}{\phi}.
$

**The cross term is positive.** The printed A2 on PDF 29 gives it a negative sign. This correction follows from expanding $-(m-w)^2$; it is an independent algebra check, not an alternative empirical finding reported by the authors.

The appendix further writes $u_i=a_iw+\epsilon_i$ and imposes zero restrictions including $\operatorname{Cov}(\epsilon_i^2,u_i)=0$ and $\operatorname{Cov}(\epsilon_i,u_i u_j)=0$. Under those restrictions, the final terms can be represented using individual third moments and $\operatorname{Cov}(m,u_i^2)$. The source reports coefficients $-\sigma_i^3/(2\phi a_i^2)$ on standardized individual skewness and $-\operatorname{Var}(R_M)/(\phi a_i)$ on its idiosyncratic-coskewness beta. The latter sign inherits the A2 problem: the corrected expansion gives the opposite cross-term coefficient, conditional on the stated reduction.

There are two further limits. These coefficients depend on the asset-specific $a_i$ and, for skewness, $\sigma_i$. They are not immediately common prices of risk in an unrestricted cross-sectional factor model. Nor does the sign of $\beta_{i,ICSK}$ alone determine the sign of $a_i$ or prove the claimed conditional expected-return slope. Figures 1–2 illustrate selected two-asset parameter choices and varying holdings; they do not supply the missing general restriction. Finally, a cubic objective with unrestricted positions need not have a finite global maximum. Position constraints, local-approximation conditions, or an existence argument are needed before treating the first-order solution as a globally valid equilibrium. The paper does not supply a complete resolution.

## Data, timing, and portfolio construction

The main sample is January 1971 through December 2006, 432 months. It combines CRSP equity returns and market values with Compustat accounting data. The stated admissible SIC ranges are 1–3999 and 5000–5999. Preserve those ranges literally: a shorthand exclusion of only financials and utilities would admit additional industries that these ranges omit. The authors report 10,078 distinct firms and more than 3.5 million firm-month observations; these are source-reported counts, not independently reproduced here.

Stocks priced below \$1 are excluded at formation. Higher moments are computed from the previous 12 months of daily returns, and portfolios formed at the beginning of a month are held over that month. Distress estimation requires at least 120 prior daily equity observations. The moment discussion instead describes a bound of 120 on no-transaction days. These are not identical eligibility rules and need author-code clarification rather than being merged into a single asserted filter.

Portfolio returns are value-weighted using formation market capitalization. The implementation should freeze membership and weights before observing the holding-period return. Accounting inputs to the distress measure are lagged three months. That lag reduces immediate reporting look-ahead but does not establish that the Compustat data are historical point-in-time vintages.

The paper drops firms with missing delisting returns, describing an assumed sale before delisting and acknowledging upward bias. Replication must make the timing explicit. Selecting exclusions after learning that a future delisting return is missing can itself introduce look-ahead; a tradeable implementation cannot presume foreknowledge of the event. The source does not price borrow fees, short-sale availability, market impact, or funding. These omissions matter particularly for small, distressed short positions.

Reported individual regression t-statistics use Newey–West inference, but the lag choice and several finite-sample conventions are not supplied. The source supplies no complete code, identifier crosswalk, optimizer configuration, or independent validation sample.

## Constructing the two signed factors

For each formation month, estimate $\beta_{i,ICSK}$ from trailing daily returns. Split eligible stocks into positive- and negative-beta groups. Within **each** sign group, sort beta from lowest to highest into ten portfolios, form next-month value-weighted returns, and subtract the highest-beta portfolio from the lowest-beta portfolio. Define unambiguous names

$
F^+_t=R^{+,low}_t-R^{+,high}_t,\qquad
F^-_t=R^{-,low}_t-R^{-,high}_t.
$

In the negative group, “lowest” means most negative, not closest to zero. Thus $F^-$ is expected to have a negative average if the observed hump-shaped pattern holds. Do not flip its orientation merely to make both factor means positive.

The source's ICSK1/ICSK2 names conflict. The introduction assigns ICSK1 to positive betas and ICSK2 to negative betas; Section 2.4 reverses that verbal assignment. The tables and the reported means used in the later analysis are consistent with $F^+$ averaging 0.81% and $F^-$ averaging −0.63%. Earlier introductory means, 0.61% and −0.76%, also differ from the main tables. This note uses the sign-explicit definitions and the main table numbers. Exact replication of the labeled Table 10 regressions requires confirmation of the original factor files.

Figures 4–5 have rank-axis labels that resemble the unequal distress bins. Tables 2–3 describe deciles within the sign groups; implement those deciles rather than treating the figure labels as an alternative breakpoint grid.

| Low-minus-high signed factor | Mean | Mean t-statistic magnitude | CAPM alpha | FF3 alpha | Carhart alpha |
|---|---:|---:|---:|---:|---:|
| $F^+$, positive beta group | 0.81 | 1.87 | 1.21 | 1.12 | 0.98 |
| $F^-$, negative beta group | −0.63 | 2.00 | −0.88 | −0.85 | −0.61 |

Tables 2–3, PDF 35–36, give Carhart alpha t-statistic magnitudes of 4.02 and 2.48. The positive-group endpoint portfolio means are 0.66% and −0.15%; the negative-group endpoints are −0.09% and 0.54%. These are relatively extreme-tail effects, not strong evidence that all adjacent portfolios are ordered monotonically.

A pooled decile sort largely hides the relation: Table 1 reports a 0.31% low-minus-high mean with t-statistic 1.06 and a 0.41% four-factor alpha with t-statistic 1.62. Splitting the sign is therefore central to the research design. It also creates specification-selection risk unless fixed before an independent test.

The signed factors contain substantial conventional exposures. The positive factor's four-factor market, SMB, HML, and momentum loadings are approximately −0.37, −1.57, 0.40, and 0.14. The negative factor's are 0.17, 1.16, −0.26, and −0.23. These are not isolated moment trades with other risks neutralized.

## Measuring distress: corrected Merton reconstruction

Section 3 treats equity as a call on firm assets under geometric Brownian asset dynamics. Let $V$ be asset value, $X$ the debt threshold, $\sigma_A$ asset volatility, $r$ the risk-free rate, and $T$ the horizon. A coherent Merton equity equation is

$
E=V\Phi(d_1)-Xe^{-rT}\Phi(d_2),\qquad
d_1=\frac{\log(V/X)+(r+\sigma_A^2/2)T}{\sigma_A\sqrt T},\qquad d_2=d_1-\sigma_A\sqrt T.
$

The printed equation 9 has a **plus** before the debt term. It cannot be used literally as the equity call equation. For physical asset drift $\mu_A$, distance to default and default probability are

$
DD=\frac{\log(V/X)+(\mu_A-\sigma_A^2/2)T}{\sigma_A\sqrt T},\qquad P_{def}=\Phi(-DD).
$

Printed equation 11 uses the positive argument, which gives the complementary survival probability under this model. These are source-level sign errors confirmed in the PDF. The tables' intended risk ordering is not compatible with blindly using both printed signs. Without code, this note cannot establish which equations the authors actually implemented.

The debt proxy is debt due within one year plus half of long-term debt, using accounting information lagged three months. The interest-rate input is a one-year Treasury rate from Fama–Bliss. Daily CRSP equity market capitalization over the preceding 12 months supports estimation. The paper invokes Duan's maximum-likelihood method to estimate asset volatility, recover daily asset values and asset drift, and construct monthly default measures.

For reconstruction, one would invert the corrected call equation to recover asset values for each trial volatility and evaluate the transformed asset-process likelihood. The source does not provide all numerical details of that likelihood, starting values, constraints, optimizer, convergence tolerances, drift estimator, day-count convention, or debt updates inside the window. The one-year interest-rate input does not by itself prove the precise horizon convention; setting $T=1$ should be recorded as an assumption until confirmed. This is terminal-horizon Merton default, not automatically first-passage default whenever assets touch debt during the year.

## Distress portfolios and economic magnitudes

Each month stocks are ranked by estimated default probability into percentile bins 0–5, 5–10, 10–20, 20–40, 40–60, 60–80, 80–90, 90–95, 95–99, and 99–100. These are **unequal** bins. The distress spread buys the safest 5% and shorts the riskiest 1%; it is not a balanced decile-versus-decile comparison.

Table 6 validates ranking with subsequent delisting categories. Of 60 bankruptcy-related delistings, 46 occur in the top two risk bins; of 443 performance-related delistings, 213 occur there. Thus the highest-risk 5% contains about 76.7% and 48.1% of those respective events. The underlying codes are 400, 572, and 574 for the bankruptcy group and 400 plus 550–585 for the performance group. These are concentrations of event counts, not calibrated default probabilities or within-bin event rates. Unequal group sizes prevent reading the table as equal-sized decile frequencies.

Table 7 reports total-return means of 0.92% in the safest portfolio and −0.51% in the riskiest. Their monthly return standard deviations are 4.48% and 14.96%. The table's size labels and magnitudes are insufficiently clear to convert its market-value entries confidently into a particular currency unit.

Table 8 uses excess returns: 0.43% and −0.99%, yielding a 1.42% spread, t-statistic 2.19. The spread's monthly volatility is roughly 14%, and its reported Sharpe ratio about 0.10 is monthly, not annual. Multiplication by the square root of 12 gives approximately 0.35 under the usual independent-return scaling assumption.

| Model for safest-minus-riskiest spread | Monthly intercept | t-statistic |
|---|---:|---:|
| CAPM | 1.94 | 3.16 |
| Fama–French three factors | 2.76 | 4.90 |
| Carhart four factors | 1.38 | 2.27 |
| Two signed coskewness factors | 0.64 | 1.01 |
| Four conventional plus two signed factors | 0.73 | 1.11 |

Tables 8–10, PDF 41–43, show why the authors regard the factors as useful: they absorb much of the intercept that conventional models leave. The result is not a statement that economic risk or the remaining return disappears. For example, an approximate normal 95% interval calculated from the six-factor estimate and t-statistic is −0.56% to 2.02% per month. That wide interval includes economically large values.

Under the two-factor regression the spread loads about 0.68 on $F^+$ and −0.38 on $F^-$. Their average contribution is approximately $0.68(0.81)+(-0.38)(-0.63)=0.79$ percentage points, leaving about 0.63 from the 1.42% mean, consistent with the rounded 0.64 intercept. Both products are positive for the safest-minus-riskiest spread. This arithmetic clarifies confusing directional statements in the prose: the economic contribution depends on **loading times factor mean**, not loading alone.

The spread also has strong conventional exposures: in the four-factor regression its market, SMB, HML, and momentum coefficients are approximately −0.79, −1.83, −0.77, and 1.34. A factor-intercept comparison does not establish feasibility of shorting the worst 1% of distressed firms.

## MAX portfolios: a second spanning exercise

MAX is the maximum single daily stock return during the preceding month. Each month the authors form value-weighted MAX deciles and buy the lowest-MAX decile against the highest. Table 5, PDF 38, reports endpoint excess returns 0.51% and −0.42%, a 0.93% spread with t-statistic 2.51. CAPM, three-factor, and four-factor alphas are 1.36%, 1.15%, and 0.97%, respectively.

The two signed factors reduce the intercept to 0.26%, t-statistic 1.34. Adding them to CAPM, FF3, or Carhart gives intercepts 0.43%, 0.40%, and 0.34%, with t-statistics 1.92, 1.78, and 1.51. These fail conventional two-sided 5% tests; some remain suggestive at 10%. “Explained” here means reduced in-sample intercept significance, not a demonstrated causal mechanism or a confidently negligible economic remainder.

Both the test portfolios and new factors use the same equity universe, and extreme moment estimates can select overlapping stocks. A common-stock tail component can create spanning without identifying preferences. Independent samples, characteristic-matched tests, and turnover/borrow diagnostics would help distinguish explanations, but are extensions rather than results supplied by this paper.

## Joint pricing tests and a table inconsistency

Table 4, PDF 37, applies Gibbons–Ross–Shanken joint intercept tests to industry portfolios, size, book-to-market, momentum, and signed-coskewness portfolios. Adding the two factors often lowers the F-statistic. It does not universally deliver acceptable pricing. For example, the 30-industry FF3 statistic falls from 15.45 to 11.80, still rejecting strongly; the 48-industry comparison falls from 20.86 to 13.19. For book-to-market portfolios the augmented four-factor statistic is 1.31 with reported p-value 0.22, so that particular rejection is alleviated.

The momentum rows contain a material numerical problem. With 432 observations, ten test portfolios and five or six explanatory factors, the reported augmented F-statistics 7.88 and 5.52 correspond to F distributions with degrees of freedom $(10,417)$ and $(10,416)$. Independently evaluating those distributions gives p-values about $1.24\times10^{-11}$ and $9.94\times10^{-8}$. The printed 0.04 and 0.22 reproduce the book-to-market p-values and are incompatible with these momentum statistics. Consequently, the table cannot support the claim that the augmented models pass momentum pricing tests.

GRS relies on its joint-test distributional assumptions. Newey–West t-statistics in separate portfolio regressions do not automatically make a classical GRS test robust to arbitrary serial dependence or heteroskedasticity. The paper does not provide enough implementation information to resolve every inference convention.

## Replication priorities and final assessment

A serious reproduction should first freeze the eligible universe, return units, lagged accounting convention, delisting treatment, and exact higher-moment estimator. It should implement the printed centered-return coskewness formula and, as a separately labeled sensitivity analysis, a residual-based alternative. It should preserve the signed factor orientation and verify the endpoint means before running anomaly regressions.

The distress reconstruction requires corrected call/default equations and explicit likelihood and horizon choices. Those choices should be documented as reconstructions until matched to original code. Reproduce the unequal distress bins and distinguish total from excess returns. Then rerun factor regressions with disclosed standard-error settings, calculate GRS probabilities directly, and report economically meaningful uncertainty alongside significance.

The empirical takeaway is a potentially informative nonlinear moment exposure that substantially spans two lottery-like return patterns in 1971–2006. The theoretical takeaway is more limited: heterogeneous third-moment preferences can generate relevant stock–market co-moments, but this version's cross-term algebra, asset-specific coefficients, and optimum-existence gaps prevent treating its stated signed-return prediction as an established general theorem. Its factor-label conflicts and Merton sign errors also prevent a fully exact reconstruction from prose alone. The note therefore preserves the reported numbers while identifying the specific repairs and missing inputs needed before using them as a validated investment model.
