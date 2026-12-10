# Systemic risk and the refinancing ratchet effect

Amir E. Khandani, Andrew W. Lo, and Robert C. Merton, *Journal of Financial Economics* 108 (2013), 29–45. DOI: 10.1016/j.jfineco.2012.10.007. Source: [Crisis_LoMerton_2013.pdf](../../Finance/Crisis_LoMerton_2013.pdf), 17 pages. Printed pages equal PDF page plus 28. The separate online supplement referenced by the article is not embedded in this file and was not retrievable in this review; details deferred there remain explicitly unresolved below.

## Why this matters

A diversified mortgage pool can lose its apparent diversification without every borrower making an obviously reckless decision. Rising collateral values and lower rates induce many households to refinance and extract equity. Their debt balances are reset closer to current property values. When prices fall, households cannot cheaply sell a small fraction of their homes or issue new equity to restore their previous leverage. The result is a one-way ratchet that synchronizes exposure to the same downturn.

The paper's contribution is a transparent bottom-up simulation showing that this mechanism can generate economically large aggregate guarantee exposure even with conventional amortizing loans and a stationary origination-LTV distribution. It is not a general-equilibrium explanation of the entire financial crisis, a causal estimate of the historical effect of refinancing, or a measurement of actual default losses household by household.

## Mechanism: a common factor can erase vintage diversification

Without cash-out, older mortgages amortize while accumulated appreciation builds equity. Different origination dates therefore produce heterogeneous loan-to-value ratios. A common refinancing incentive can repeatedly reset that accumulated buffer. The extreme illustration keeps households near an 80% LTV as prices rise, making an old mortgage pool behave more like a pool freshly originated near the peak.

For illustration, a home worth USD 100 with debt 80 that rises to 150 can be refinanced to debt 120 at the same 80% LTV. A subsequent fall back to 100 leaves the refinanced borrower at 120%, while a nonrefinancing borrower still has debt at most 80 before further amortization. This arithmetic reconstructs the mechanism; those are illustrative units, not fitted observations in the paper.

Indivisibility and sole homeowner equity ownership constrain deleveraging. The mechanism does not imply a literal inability to repay principal from savings; it means a household cannot easily scale down the housing position or issue small increments of outside equity as a traded-asset investor can. The authors assume no general access to outside equity that removes this asymmetry. Moral hazard and costs make such sharing difficult in their account.

Borrowers' random refinancing draws are independent **conditional on the stated rule**. Decisions are nevertheless correlated unconditionally through common rates and regional prices. No contagion or peer-pressure parameter is needed for this source of dependence. The paper's intuition concerns correlated losses/default vulnerability; it does not estimate a changing empirical default-correlation matrix.

## Cohorts, house prices, and mortgage accounting

The simulation starts in January 1919 and follows monthly home-entry cohorts through 2008. Each cohort has 1,000 simulated home paths, giving approximately 1.1 million paths over a complete run. Paths track home value, loan rate, debt, and option risk measures, then are weighted to represent historical housing activity. The main paper specifies data sources and broad construction but delegates important weights/backfilling details to the unavailable supplement.

Origination LTV is uniform from 75% to 95%, unchanged over time and geography. Maturity is 30 years for 80% of mortgages and 15 years for 20%, based on the 2007 American Housing Survey. Loans are conventional, fully amortizing, fixed-rate, and assumed nonrecourse. This deliberately excludes changes in exotic contract types and underwriting standards. It does not mean every simulated borrower has exactly 80% LTV.

Home-price dynamics are

$
\log P_{it}-\log P_{i,t-1}=b_{rt}+\epsilon_{it},
$

where $b_{rt}$ follows the historical regional appreciation path and $\epsilon_{it}$ is serially uncorrelated normal idiosyncratic noise. Base annualized idiosyncratic volatility is 8%, with 6% and 10% sensitivity cases. For monthly simulation the corresponding innovation standard deviation is $0.08/\sqrt{12}$ under the stated annualization. Because the equation is in log increments, adding a negative half-variance drift adjustment would change whether the calibrated historical series represents a mean log return or mean price path; the source does not fully spell out that implementation convention.

Before 1987, homes share a national appreciation series using Shiller data and FHFA data; after 1987 the ten Case–Shiller Composite-10 constituent series supply geographical variation. The main table lists a splice using pre-1975Q1 and 1975Q4–1986Q4 sources, leaving precise interpolation/splicing to the supplement. Geographic weights follow Composite-10 weights after 1987. Historical realized index paths are conditioning inputs, not simulated equilibrium prices responding to refinancing.

New entries and average purchase prices use Census data from 1963, with adjustments for owner-/contractor-built homes and statistical backfilling before 1963. Average prices are backfilled with the appreciation index to 1919. The 2007 housing survey supplies fifteen relative purchase-price levels. Exact level probabilities, backfill equations, series vintages, and seasonal treatment are not in the main PDF.

Mortgage accounting can be reconstructed with monthly coupon $j$, balance $B_0$, and $n$ remaining payments. The level payment is $A=B_0j/[1-(1+j)^{-n}]$, with zero-rate limit $B_0/n$; after a payment $B_{k+1}=B_k(1+j)-A$. These are standard amortization identities used to make the described loan process explicit, not equations newly estimated by the authors. Cash-out replaces debt with a higher balance supported by current value, whereas rate refinancing preserves the balance.

## Historical rate inputs

The long-term risk-free series uses the constant-maturity 30-year Treasury after February 1977 and interpolated Shiller annual long-term rates earlier. Thirty-year mortgage rates use Freddie Mac after April 1971; earlier rates equal the long-term risk-free series plus 150 basis points. Fifteen-year mortgage rates use Freddie Mac from September 1991; earlier values are the 30-year series minus 46 basis points. Both spreads are motivated by later sample averages.

These backfilled spreads and historical rates fix the credit-price environment. The model assumes households can obtain all requested refinancing at those rates. It does not solve for credit supply, lender balance-sheet constraints, risk-based rate spreads, or funding-market shutdowns. This is an isolating assumption rather than evidence those effects were absent.

## Cash-out and rate refinancing rules

Cash-out probability is

$
REFI_{it}=\mathbf1_{LTV_{it}<0.75}
\left[b_0+\mathbf1_{MR_t<MR_{i,0}}I(t)\right].
$

The base monthly probability $b_0$ is 0.1%; the selected main-case intensity $I(t)$ is a constant 4.00%. Thus an eligible household with a favorable mortgage-rate comparison has a probability of **4.1% per month**, not 4% of all homeowners automatically refinancing. Eligibility requires more than 25% current equity. If current rates are not lower, eligible borrowers retain the 0.1% base probability.

A successful cash-out refinance returns the loan to the specified origination-LTV/maturity rule and current mortgage rate. The main text refers to the initial parameters; whether every implementation preserves a household's original draw or redraws from the same fixed distribution should be verified against code/supplement. The rule does not directly depend on income, house age, price level, time since last refinancing, or a measured individual transaction cost. Those factors are represented only indirectly by the reduced-form probabilities.

Rate-only refinancing occurs when market mortgage rates fall by more than two percentage points below the existing loan rate. Principal remains the outstanding balance, and the source says maturity remains that of the existing mortgage. Exact handling of remaining versus reset original term should be recorded in a replication. A borrower receives a smaller payment rather than extracted cash. This is distinct from the weaker rate condition that activates the additional cash-out probability.

A separate prepayment probability is one basis point per month. A fully paid home never re-enters the simulated mortgage system. Taxes and transaction costs are not modeled explicitly; the authors say behavior rules can implicitly reflect them. This is not equivalent to proving refinancing is frictionless in reality. The event ordering among amortization, price changes, cash-out, rate refinancing, prepayment, and option valuation is not completely given in the main article and affects exact balance paths.

## Calibration targets and fit

Two aggregate series discipline the refinancing intensity: Federal Reserve Flow of Funds residential mortgage liabilities, quarterly from 1951Q4–2008Q4 with earlier annual observations, and Greenspan–Kennedy equity extractions, quarterly 1968Q1–2008Q4. Cumulative equity extraction, rather than only a particular month's flow, is a calibration target.

The goodness-of-fit measure is mean absolute percentage deviation,

$
MAD=\frac1T\sum_t\frac{|Sim_t-Actual_t|}{Actual_t}.
$

This avoids relying solely on high correlations between trending levels. It does not eliminate the need to test dynamics or identify parameters. The selected intensity is chosen with knowledge of the historical target period, including the crisis; it is not a prospective holdout forecast.

Table 2 compares constant intensities 2.00%–4.50% at 0.25-point increments with base probability fixed. For 4.00%, mortgage-liability MAD is 15.12% over 1980–2008, 10.72% over 1990–2008, and 5.51% over 2000–2008. Cumulative-extraction MADs are 19.89%, 14.76%, and 7.22%. Fit is weaker in the mid-1980s through late 1990s.

The prose calls 4.00% best across the two recent targets, but it is not the separate minimizer of each: mortgage MAD reaches 5.25% at 4.25%, while extraction MAD is 7.13% at 3.75%. Four percent is a compromise; the main text does not give a unique formal objective weighting both losses. A replication should preserve that distinction rather than claim exact optimization of an unstated objective.

Alternative calibrated schedules are a linear intensity case labeled 4.50% and a step case with 3.75% before 1988 and 4.25% afterward. The exact linear function and extended calibration tables are deferred to the supplement. Similar aggregate fit does not establish that household refinancing probabilities are separately identified or that all alternative behavioral specifications would give the same risk.

## Pricing the embedded guarantee

Each nonrecourse mortgage gives the borrower an option to transfer the property to the lender against the remaining loan. The authors price this as a Bermudan put, exercisable monthly just before a payment, with strike equal to outstanding principal and declining over the amortization schedule. They assume a dynamically complete market and a recombining geometric binomial house-price tree.

A standard reconstruction uses one-month step $\Delta$, up/down factors $u=e^{\sigma\sqrt\Delta}$ and $d=1/u$, risk-neutral probability $p=[e^{(r-q)\Delta}-d]/(u-d)$, and backward recursion

$
V_k(P)=\max\left[(B_k-P)^+,\ e^{-r\Delta}\{pV_{k+1}(Pu)+(1-p)V_{k+1}(Pd)\}\right]
$

at allowed exercise dates, with terminal payoff and pre-/post-payment balance conventions aligned. This states the CRR/Bermudan method described in the paper; the exact Matlab toolbox tree/term-structure and payment-order choices are not all reproduced in its prose. The implementation names Matlab 7.2 Financial Derivatives Toolbox 4.0 functions including `crrtimespec`, `crrsens`, `crrtree`, `instoptstock`, `intenvset`, and `stockspec`.

Rental-service yield $q$ is 4% annually in the base case; 3% and 5% are sensitivity cases. More service yield lowers the risk-neutral growth of the ex-service asset and can raise put value. This valuation input is not a measured rent payment deducted from a modeled household cash-flow budget.

Complete tradability/replication of individual houses and their idiosyncratic risk is a strong counterfactual assumption. It permits a unique option value in the model; actual unspanned housing risk, default frictions, moving costs, reputation, and recourse can change exercise and valuation. Negative equity is not sufficient to guarantee immediate real-world default. The paper acknowledges that its guarantee exercise model is a simplification.

Summing home-level option values yields the modeled aggregate cost of guarantees. The simulation bypasses securitization chains because claims redistribute who holds that aggregate exposure. It does not identify which bank bears it, net contractual insurance positions, funding liquidity, or the network cascade of failures.

## Headline values: levels are not cumulative realized losses

Table 3 gives the following aggregate guarantee values in USD billions:

| Date | No cash-out | Cash-out |
|---|---:|---:|
| March 2005 | 64.90 | 566.60 |
| June 2006 | 87.10 | 611.70 |
| December 2007 | 178.90 | 951.00 |
| December 2008 | 330.20 | 1,727.20 |

The final levels produce the headline approximately USD 1.7 trillion versus 330 billion, a ratio about 5.23. The end-2008 level difference is USD 1,397 billion. These are modeled option values, not a tally of foreclosures or discounted observed charge-offs.

The abstract/conclusion describe losses “from” the post-June-2006 decline, but the cash-out guarantee was already worth USD 611.70 billion in June 2006. Its increase through December 2008 is USD 1,115.50 billion; the no-cash-out increase is USD 243.10 billion. The difference in increases is USD 872.40 billion. These derived contrasts answer different questions from the end-level difference. None should silently replace the published headline while retaining its original label.

The no-cash-out scenario retains a different leverage history under the same imposed prices and rates. It is not a general-equilibrium counterfactual in which removing equity extraction leaves home prices, consumption, credit supply, and all policy behavior unchanged by economic necessity. The model fixes them by construction.

## Nonlinear risk and Greek conventions

The source reports sensitivity to a **decline** in house prices as positive “delta.” Conventional put derivative with respect to increasing underlying price is negative. A replication must not confuse these signs. Positive convexity means exposure can accelerate as the system approaches default regions.

In March 2005, cash-out aggregate price-decline sensitivity is USD 18.17 billion for a 1% home-price drop, versus 2.24 billion without cash-out. By December 2008 it is 38.13 versus 7.42 billion. Reported gamma rises from 573.79 to 801.13 million in the cash-out case, versus 79.32 to 164.96 million without cash-out, in the table's percentage-price-shock convention. These are rescaled system sensitivities; raw derivatives in dollars per dollar of one house price are not interchangeable with them.

Cash-out vega is USD 74.64 billion per one-percentage-point increase in annualized home volatility in March 2005, peaking around 85.57 billion in December 2007 before falling to 73.75 billion in December 2008. The no-cash-out end-2008 figure is 15.62 billion. A move from 8% to 9% volatility is one percentage point, not a 1% proportional change to 8.08%.

Vega can decline as more guarantees become deeply in the money, even while guarantee value and price-decline sensitivity rise. The source does not supply enough derivative bump/aggregation detail to equate reported gamma with a particular second-order finite-shock dollar loss without verifying normalization. Large shocks should reprice the options rather than extrapolate one local Greek.

## Sensitivity results and what robustness means

At December 2008, guarantee values are 1,727.20 billion under uniform refinancing, 1,733.70 under linear intensity, and 1,742.90 under the step rule. The main-case delta is approximately 38.14 in Table 4 versus 38.13 in Table 3, reflecting minor reporting precision differences. Close calibrated outcomes support the mechanism's stability across these specific schedules, not across arbitrary credit-supply models.

The parameter grid is more consequential. End-2008 values range from 1,241.20 billion at 6% volatility/3% service yield to 2,256.00 billion at 10%/5%. At 8% volatility, changing service yield from 3% to 5% moves value from 1,381.60 to 2,122.60 billion. At 4% yield, changing volatility from 6% to 10% moves it from 1,599.20 to 1,880.00 billion. All remain large, but the range is economically material and should not be hidden behind “robust.”

The authors suggest constant historical volatility may understate downturn risk. Conversely, assuming every mortgage nonrecourse can overstate lender exposure where other assets/income are recoverable. These biases need not cancel. No confidence interval from parameter uncertainty or Monte Carlo replication errors is reported; the grid is scenario sensitivity, not a statistical confidence set.

## Scope, missing supplement, and risk-management use

The main article refers to supplementary tables for historical-data backfilling, purchase-price weights, additional refinancing calibration, and further Greek sensitivities. They are not in the local PDF. I checked for a local companion, the publisher DOI route, and an institutional repository download; no readable companion was obtained. The [MIT publication record](https://dspace.mit.edu/entities/publication/418ef204-44d4-418f-adb1-bd6e96fd1941) confirms the published work's identity but does not fill those methodological gaps. Earlier working-paper versions have different headline values and should not be silently substituted for the published calibration.

A reconstruction can implement the main monthly cohort logic and option model, but cannot claim an exact published replication without those missing weights, backfill rules, event order, random seeds, and option-tree conventions. The paper does not estimate causal effects of a different Federal Reserve policy, optimize homeowner utility, model household income/default triggers comprehensively, or solve for lender behavior.

Finally, a large aggregate loss is not itself a system failure. The authors distinguish market risk from systemic risk: failure depends on where losses fall, whether institutions can absorb them, confidence, and cascading reactions. Their simulation demonstrates a plausible source of synchronized nonlinear exposure; it does not simulate that entire cascade. The practical insight is to monitor replenishment of household leverage during good times and the shrinking cross-vintage equity buffer, while treating the headline trillion-dollar results as conditional structural valuations rather than precise historical attribution or a cost-free policy prescription.
