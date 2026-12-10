# CreditGrades Technical Document

RiskMetrics Group, May 2002. Editor: Christopher C. Finger. Contributors: Vladimir Finkelstein, Jean-Pierre Lardy, George Pan, Thomas Ta, and John Tierney, representing Goldman Sachs, JPMorgan, RiskMetrics, and Deutsche Bank. Source: [original PDF](<../../Finance/CreditGrades_techdoc.pdf>). This note covers all 58 PDF pages, including the CDS-pricing derivation, accounting algorithm, numerical grid, and case studies. References use printed pages; main-text page 1 is PDF page 7.

## Why this matters

CreditGrades provides a compact bridge between a public company's equity price, equity volatility, balance-sheet leverage, and a model CDS spread. It is useful when credit quotes are sparse, when equity and credit markets disagree, and when a researcher wants interpretable credit–equity sensitivities. Its contribution is practical standardization: explicit approximations replace an implicit structural-model inversion, a random default barrier raises short-maturity spreads, and an implementable debt-per-share convention connects the model to accounting fields.

The model is trained primarily to resemble market CDS spreads, rather than to forecast realized default frequencies. Its survival probabilities therefore cannot be treated as calibrated physical default probabilities. The authors also distinguish a credit-risk indicator from an exact transaction-price model. Liquidity, credit–equity basis, counterparty terms, and instrument-specific market demand are not explained simply by fitting the structural formula.

An implementation must preserve three distinctions: global barrier recovery versus recovery on the particular debt instrument; reference equity volatility versus the current equity price; and model spread versus observed executable spread. Most material mistakes in recreating this model arise from collapsing those quantities or silently removing its time-zero default probability.

## Structural model and the random barrier

The latent process $V_t$ is an asset-value proxy per share. Under the model's zero-relative-drift convention,

$
\frac{dV_t}{V_t}=\sigma\,dW_t,\qquad
V_t=V_0\exp(\sigma W_t-\tfrac12\sigma^2t).
$

Default is the first crossing of a barrier $LD$, where $D$ is debt per equivalent share and $L$ is a random global recovery fraction. The paper takes

$
L=\bar L\exp(\lambda Z-\tfrac12\lambda^2),\qquad
Z\sim N(0,1),\qquad Z\perp W.
$

Thus $E[L]=\bar L$ and $\operatorname{Var}(\log L)=\lambda^2$. Despite the description of $\lambda$ as a percentage standard deviation, it is the log standard deviation. The ordinary coefficient of variation is $\sqrt{e^{\lambda^2}-1}$, about 30.7% when $\lambda=0.3$. The lognormal specification does not strictly bound recovery at one. It is a tractable uncertain-barrier approximation rather than a complete accounting distribution of recoveries in every legal default outcome.

The barrier is uncertain to the observer, not specified as another continuously evolving diffusion. The innovation addresses the unrealistically small short-term default probabilities of a diffusion beginning a known distance above a fixed barrier. Uncertainty about that distance allows default to appear unexpectedly. This does not amount to estimating an explicit jump process for the equity price.

The zero drift is relative to the default boundary. Section 2.2 argues that debt issuance, payouts, and leverage management make it reasonable to give assets and the boundary the same average drift. It does not claim that firms' actual total asset values have zero physical expected return. Nor are the resulting $V_0$ and $\sigma$ literal, independently observed enterprise value and enterprise-value volatility.

## Closed-form survival probability and its approximation

The random-barrier inequality is recast using

$
X_t=\sigma W_t-\lambda Z-\tfrac12\sigma^2t-\tfrac12\lambda^2.
$

Its mean and variance match those of a Brownian motion with drift $-\sigma^2/2$, volatility $\sigma$, started at time $-\xi$, where $\xi=\lambda^2/\sigma^2$. CreditGrades replaces the random initial displacement by that extended-time diffusion and applies a first-passage formula. Matching these moments is not a proof that the original and approximating first-passage laws are identical: the latter can also cross the barrier during its artificial prehistory.

Define

$
d=\frac{V_0}{\bar LD}e^{\lambda^2},\qquad
A_t=\sqrt{\sigma^2t+\lambda^2}.
$

For normal cumulative distribution $\Phi$, the operational survival formula, Eqs. (2.11) and (2.28), is

$
P(t)=\Phi\left(-\frac{A_t}{2}+\frac{\log d}{A_t}\right)
-d\,\Phi\left(-\frac{A_t}{2}-\frac{\log d}{A_t}\right).
$

The source also provides a bivariate-normal formula obtained by integrating over the original barrier distribution, Eq. (2.14), and describes practical differences as small. Its default production formula and numerical grid use the simpler approximation above. A replication should not substitute the alternative formula and assume all published numbers must remain unchanged.

For positive $\lambda$, generally $P(0)<1$. The source explicitly acknowledges this as an artifact and a contributor to reasonable spreads over approximately six-month to two-year horizons. Default probability through $t$ is $1-P(t)$, including a mass $1-P(0)$ at zero. Normalizing survival to $P(t)/P(0)$ or dropping the initial mass changes the model, particularly its short end.

The paper defines $p(t)=-\log P(t)/t$ and calls it an annualized default probability. More precisely it is a cumulative-hazard-equivalent annual rate, not a one-year probability and not the instantaneous hazard $-P'(t)/P(t)$. If $P(0)<1$, it diverges as $t$ approaches zero. That limit should not be interpreted as evidence that the model has identified a finite, economically meaningful instantaneous default intensity for a surviving firm.

## Mapping equity inputs to the latent asset proxy

Let $S_0$ be current equity price. The boundary approximations lead to

$
V_0=S_0+\bar LD,
\qquad
\sigma=\sigma_S\frac{S}{S+\bar LD}.
$

The motivation uses the option elasticity relation $\sigma_S=\sigma(V/S)(\partial S/\partial V)$. Close to default, equity tends to zero and the asset proxy approaches the barrier; far from default, equity tracks the asset proxy. The simple linear value relation interpolates those boundary cases without solving a full debt-and-equity option system.

To avoid forcing current equity volatility to move mechanically with every stock-price change, the document permits reference price $S^*$ and reference equity volatility $\sigma_S^*$:

$
\sigma=\sigma_S^*\frac{S^*}{S^*+\bar LD},
\qquad
d=\frac{S_0+\bar LD}{\bar LD}e^{\lambda^2}.
$

The reference pair determines the asset-volatility input, while current $S_0$ changes distance to default. Whether the reference pair is refreshed or frozen determines the sensitivity being calculated. An equity-price derivative at fixed asset volatility differs from one that recomputes asset volatility from a fixed equity-volatility number at each perturbed price.

The standard parameters are $\bar L=0.50$ and $\lambda=0.30$, estimated from recovery observations for approximately 300 nonfinancial U.S. companies defaulting during 1987–1997. That dataset includes bonds and bank loans. The document suggests financial firms may require different barrier uncertainty and stresses that the industrial-company implementation is not calibrated for banks and finance companies.

## Debt per share: reproduce the appendix, not a loose leverage label

Appendix B gives a concrete Bloomberg-field algorithm. Financial debt is

$
F=\mathrm{STBorrow}+\mathrm{LTBorrow}
+0.5(\mathrm{OtherSTLiabilities}+\mathrm{OtherLTLiabilities}).
$

Accounts payable receive zero weight. The 50% weight on other liabilities is a coarse compromise: that category contains financing-like liabilities such as pensions and leases as well as nonfinancial items. This is more specific than the main text's conceptual exclusion of deferred taxes and reserves. An exact reproduction must use the appendix's weighted aggregates rather than claim every included liability is an interest-bearing loan.

Minority interests are used to approximate subsidiary debt consolidated beyond the parent's economic ownership. Set $k=1$ and deduct minority debt $M=k\,\mathrm{MinorityInterest}$, capped at half of financial debt. Debt entering the model is $F-M$. The source does not fully specify treatment of negative, missing, or inconsistent minority-interest values; those cases require a documented data policy rather than unreported clipping.

Common shares are current market capitalization divided by current stock price, so all common-equity classes included in the vendor capitalization are represented. Preferred equity is converted to equivalent common shares by dividing preferred book value by a reference common price, preferably the price at the accounting date. Preferred equivalent shares are capped at half of common shares. Thus

$
D=\frac{F-M}{n_{\mathrm{common}}+n_{\mathrm{preferred,equiv}}}.
$

The listed fields are BS_ST_BORROW, BS_LT_BORROW, BS_OTHER_ST_LIAB, BS_OTHER_LT_LIAB, BS_MINORITY_INT, CUR_MKT_CAP, BS_PFD_EQY, and PX_LAST. Matching debt and equity currencies, accounting units, split adjustments, reporting dates, and share definitions is essential. A thousand-versus-million scaling error changes distance to default dramatically.

Quarterly or annual consolidated filings can lag market-known capital changes. The authors allow overrides for recent events and for industrial parents with large finance subsidiaries. Those overrides are substantive inputs, not automatically available from the eight-field formula. Hidden operating leases and other disclosed off-balance-sheet obligations can also motivate a different economic-debt assessment.

## CDS valuation with two recovery concepts

The particular credit contract has loss-given-default $1-R$. This $R$ is distinct from $\bar L$, the global recovery determining the firm's barrier. Secured and unsecured claims may have different $R$ while sharing the same firm survival process. Changing $R$ alone scales expected contract loss; changing $\bar L$ also changes survival and therefore both legs' timing.

For constant annual discount rate $r$, continuous premium rate $c$, maturity $T$, and density $f(t)=-P'(t)$ for positive $t$, Appendix A prices protection bought as

$
\mathrm{PV}_{\mathrm{protection}}
=(1-R)\left[1-P(0)+\int_0^T e^{-rt}f(t)\,dt\right],
$

$
\mathrm{PV}_{\mathrm{premium}}
=c\int_0^T e^{-rt}P(t)\,dt.
$

The contract value is protection minus premium. The initial probability mass appears only in the protection leg; a firm in that mass pays no later premium. The par spread is the ratio of the protection-leg value to the risky annuity.

For the closed form, set

$
\xi=\frac{\lambda^2}{\sigma^2},\qquad
z=\sqrt{\frac14+\frac{2r}{\sigma^2}},
$

$
G(u)=d^{z+1/2}\Phi\left(-\frac{\log d}{\sigma\sqrt u}-z\sigma\sqrt u\right)
+d^{-z+1/2}\Phi\left(-\frac{\log d}{\sigma\sqrt u}+z\sigma\sqrt u\right),
$

$
H(T)=e^{r\xi}[G(T+\xi)-G(\xi)].
$

Then $H(T)=\int_0^T e^{-rt}f(t)dt$ and the paper's par-spread formula is

$
c^*=r(1-R)\frac{1-P(0)+H(T)}{P(0)-P(T)e^{-rT}-H(T)}.
$

This is a continuous-payment approximation, not a full modern CDS contract engine. The source reports little numerical difference from quarterly payments in its examples and adjusts the quoted spread for Act/360. A practical implementation must state its model-year and quote-day-count convention. With calendar years interpreted as 365 days, a continuously annualized rate converts to the Act/360 quoted rate by multiplying by $360/365$.

At $r=0$, the closed-form ratio has a removable zero-over-zero limit; evaluate the leg integrals or a stable limiting form rather than plugging in zero blindly. Very low spreads also create cancellation in the normal-tail difference and annuity denominator. Numerical checks should enforce valid survival, nonnegative density, and agreement between closed-form and integrated legs over representative inputs.

## Numerical reconstruction check

Appendix C provides a useful independent check with $\bar L=0.5$, $\lambda=0.3$, $R=0.5$, and $r=5\%$. Interpreting its grid at the document's benchmark five-year tenor, direct evaluation of the preceding formulas reproduces its rounded spreads after the $360/365$ quotation adjustment:

| $S_0/D$ | Equity volatility | Reconstructed continuous spread, bp | Act/360 spread, bp | Published rounded grid, bp |
|---|---:|---:|---:|---:|
| 0.5 | 20% | 56.071 | 55.303 | 55 |
| 1.0 | 40% | 131.937 | 130.130 | 130 |
| 2.0 | 60% | 286.596 | 282.670 | 283 |
| 6.0 | 80% | 366.769 | 361.745 | 362 |

These are calculations made for this note using the source's formulas, not new market observations. In the second row, $\sigma=0.266667$, $P(0)\approx0.99986672$, and $P(5)\approx0.86945732$. In the first row, $P(0)\approx0.98674765$, so the initial default mass is economically material to the reported score. Silently conditioning it away would fail to reproduce the grid.

## Calibration and empirical design

The empirical dataset contains 6,194 mid-market five-year CDS quotes for 122 U.S. firms from May 2000 through August 2001. Contract-specific recoveries come from JPMorgan, equity histories and closing five-year LIBOR from DataMetrics, and debt per share from the accounting algorithm. The document fixes $\bar L=0.5$ and $\lambda=0.3$ throughout these tests.

Ratings cover one AAA firm, nine AA, thirty-eight A, fifty-three BBB, seventeen BB, three B, and one CCC. Sectors are broad but the sample is weighted toward investment grade. The presence of one financial firm in the descriptive table does not establish that the industrial implementation is generally validated for financial institutions.

First, each observed CDS quote is inverted to obtain model-implied asset volatility. This is the volatility making the structural formula match that quote under the remaining assumptions. It is a model-dependent fitted quantity, not an observed true asset volatility.

The authors compare historical equity-volatility estimators using 252, 500, 750, 1,000, and 1,250 daily observations, plus EWMA with decay 0.94. Each equity estimate is converted through the current gearing ratio $S_t/(S_t+\bar LD)$. Short-window and EWMA estimates fit the five-year implied-volatility target poorly; 750–1,000 days perform better, and the chosen standard is a 1,000-day historical estimator.

The source says 88% of estimates are within “10 percent” of implied volatility. The plotted diagonal bands are approximately plus/minus 0.10 in absolute volatility units, so this wording should not be read uncritically as a 10% relative error bound. Nor does a volatility error band translate to the same percentage spread error. Eleven listed outlier firms have at least twenty observations beyond the stated threshold, totaling 503 quotes; four firms account for 148 observations beyond the larger 15% threshold.

The comparisons before and after January 1, 2001 are descriptive stability checks. One November 15, 2001 cross-section lies outside the principal calibration interval. That is a useful external date, but not a long, independently registered out-of-sample evaluation. The source does not supply full vendor observations, issuer identifiers, quote-cleaning rules, exact daily-return definition, annualization divisor, or uncertainty estimates clustered by issuer. The repeated quotes are not 6,194 independent companies.

## Ranking tests: market agreement rather than default prediction

For 107 companies on January 30 and November 15, 2001, the report compares four rankings: historical-volatility CreditGrades, CreditGrades using the longest available at-the-money option-implied volatility, Moody's RiskCalc, and probabilities inferred from market CDS. The market ranking is treated as the reference ranking. This evaluates resemblance to market credit assessments, not discrimination of future realized defaults.

The document's cumulative accuracy profile is an overlap statistic. At fraction $x$, select the riskiest $xN$ companies under both market and model and calculate the proportion of the model-selected group also selected by the market. Perfect agreement gives one; random ranking gives expected overlap $x$. This differs from the usual default-classification CAP, which counts realized defaulters captured as the ranking threshold expands.

A second test assigns market and model deciles and examines their difference. Most companies fall within one decile, but substantial outliers remain. For example, November's historical model places Coca-Cola Enterprises in risk decile seven versus market decile two. Disagreement can indicate missing information, different calibration targets, or market technicals; it is not automatically a tradable mispricing.

The report also calculates Pearson correlation and Kendall rank association. Ignoring ties, the probability of agreeing on the ordering of a random pair is $(1+\tau)/2$. Table 3.5 gives:

| Date | Model | Kendall $\tau$ | Pair-order agreement | Pearson correlation |
|---|---|---:|---:|---:|
| Jan. 30, 2001 | Historical CreditGrades | 0.522 | 0.761 | 0.602 |
| Jan. 30, 2001 | Implied-volatility CreditGrades | 0.567 | 0.784 | 0.748 |
| Jan. 30, 2001 | RiskCalc | 0.358 | 0.679 | 0.576 |
| Nov. 15, 2001 | Historical CreditGrades | 0.667 | 0.834 | 0.816 |
| Nov. 15, 2001 | Implied-volatility CreditGrades | 0.653 | 0.827 | 0.846 |
| Nov. 15, 2001 | RiskCalc | 0.502 | 0.751 | 0.629 |

RiskCalc is trained to actual defaults, so this comparison does not establish its inferiority for that different task. The source's population formula counts tied pairs differently from its sample sign formula; a reproduction with ties should choose and disclose a consistent Kendall convention.

## Sensitivities and the WorldCom hedge calculation

Figures 2.3–2.5 examine the protection leg only, with no premium leg, for a five-year \$1,000-notional claim, $D=30$, $R=0.3$, $\bar L=0.5$, and $\lambda=0.3$. They show negative equity delta, positive gamma, and substantial volatility exposure. These are not necessarily the sensitivities of a full par CDS held at a fixed running coupon. Hedge calculations should differentiate the held contract's net value, including its premium leg and discounting conventions.

The WorldCom example starts with equity near \$13, asset volatility 40%, and debt per share \$9, producing a 249-basis-point score. At \$14, holding the other inputs fixed, the score is 224 basis points. With approximate four-year spread duration, the protection buyer loses roughly 1% of notional for that one-dollar stock increase. A \$10 million CDS position therefore needs about 100,000 shares, or \$1.3 million of equity at the starting price, to offset that local move. This yields the reported approximate CDS-notional-to-equity-value ratio of 7.7:1.

The example instead examines 10:1 and 5:1 static hedges. For 10:1, \$10 million protection is accompanied by \$1 million equity. Its March 31, 2002 gain is \$794,813 after the table's cumulative CDS fees and equity losses. Calling that 79% on the initial equity cash outlay ignores additional funding, margin, financing, transaction, and opportunity costs; it is not a conventional fully funded strategy return.

Table 4.2 has transcription or arithmetic problems. Its caption and chronology begin September 2001, but the opening row prints September 2002. For December 2001, the 5:1 displayed equity value, CDS value, and fees imply approximately positive \$93,987, whereas the table prints a negative amount. Its final 5:1 gain is positive \$313,274, although that hedge experiences intermediate losses. These inconsistencies should be flagged rather than copied into a reproduction.

## Case studies and limitations of the evidence

Tyco demonstrates volatility-regime sensitivity. As equity fell from roughly \$60 to \$30 during the described 2001–2002 episode, bond spreads rose from around 110 to more than 500 basis points. The historical-volatility model gave only about 230 basis points. Increasing asset volatility from around 34% to 60%, consistent with an equity-implied-volatility rise toward 75%, raised the score to approximately 580 basis points. This is a diagnostic recalibration after observing stress, not evidence that a fixed historical-volatility rule predicted the full spread move.

WorldCom also illustrates leverage interpretation. Adding disclosed off-balance-sheet obligations raises its debt-to-market-cap ratio from 46% to 90%, approximately 1.9 times the narrow measure. Whether the credit market had already priced that information remains a judgment, not a model output. By April 2002, changing the equity-volatility input from approximately 45% historical to 90% implied changes the score from about 550 to 1,200 basis points, bracketing an observed quote near 850.

The Enron, Kmart, Rite Aid, and Lucent histories show equity-based indicators moving before some rating changes. Enron's five-year model default measure rises from roughly 1.47% during 2000 to about 9% by August 2001, then sharply into distress. Kmart rises from around 17% to 24% after its August 2001 results, before a later downgrade. Rite Aid's measure jumps from 1.25% to 9.63% after a March 1999 earnings surprise. Lucent's measure rises from around 0.2% to above 12% by December 2000 as its equity deteriorates.

These selected narratives illustrate monitoring applications but do not establish a false-alarm rate, optimal alarm threshold, lead-time distribution, or calibrated probability forecast. Rating-based historical default rates and market-spread-calibrated probabilities have different targets. Their difference cannot by itself prove that one is a more accurate physical probability.

## Reimplementation sequence and boundaries

Start by reproducing debt per share from dated fields, then obtain current price, a documented volatility estimate and reference price, global barrier parameters, contract recovery, maturity, and discount rate. Compute the survival curve, including $P(0)$; value both CDS legs; and compare the result with the numerical grid. Separate the continuous model from quote-day-count and actual contractual-payment conventions. Validate sensitivities for the held contract and explicitly decide what stays fixed when spot or volatility is perturbed.

Next reproduce the issuer-level implied-volatility inversions and the 1,000-day estimator comparison. Evaluate ranking against market quotes separately from any realized-default task. Preserve original sample dates, repeated-issuer dependence, instrument recovery assumptions, and input overrides. A later forecasting experiment would need its own point-in-time data construction, held-out dates, costs, and evaluation targets, none of which should be attributed to this technical report.

The practical strength of CreditGrades is an interpretable, numerically reconstructable link between equity and credit. Its limitations are equally concrete: slowly adapting historical volatility, approximate leverage, uncertain barrier and recovery assumptions, a nonstandard short-time artifact, and omitted market-basis and liquidity effects. A score disagreement is a reason to inspect those inputs and the underlying securities, rather than a self-validating instruction to trade.
