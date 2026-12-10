# Pricing Loans Using Default Probabilities

Stuart M. Turnbull. *Economic Notes* 32(2), 2003, pp. 197–217. [Source PDF](<../../Finance/PricingLoans_Turnbull_2003.pdf>). All twenty-one pages were read, including equations (1)–(20), Tables 1–13, and references. Mathematical expressions and numerical tables were visually checked because text extraction corrupts several minus signs and summations. Page numbers below are the printed journal pages.

## Why this matters

Loan pricing requires more than multiplying default probability by loss given default. A bank receives coupons and fees at different times, funds the drawn balance, allocates capital, and may recover part of principal and accrued interest after default. Each cash flow has its own default dependence. Turnbull connects these components in an arbitrage-based present-value framework and defines the minimum contractual spread that makes the loan’s net present value zero.

The paper offers two calibration routes: infer default intensities from traded credit-class bond spreads and transfer them to loan recovery assumptions, or start with obligor-specific physical default probabilities and specify how they enter risk-neutral valuation. The latter route produces very low spreads in the examples unless a large additional market-spread component is introduced. This is the central empirical and modeling lesson: physical expected loss does not, without assumptions about risk premia and market frictions, identify an observed loan spread.

## Default-time valuation building blocks

Let $\tau$ be default time, $r_t$ the short rate, $\lambda_t^Q$ the conditional default intensity under the pricing measure $Q$, and $\delta_t$ the recovery fraction. Let $L_t=1-\delta_t$ denote loss severity. These symbols keep credit loss separate from the later liquidity-spread notation.

The Duffie–Singleton recovery-of-market-value convention values a promised unit at $T$ as

$
v_{DS}(t,T)=\mathbf1_{\{\tau>t\}}
E_t^Q\left[\exp\left(-\int_t^T[r_s+\lambda_s^QL_s]ds\right)\right].
$

This formula treats recovery as a fraction of the claim’s value immediately before default. It is not the same contractual convention as recovering a fraction of principal and accrued interest. That distinction motivates the paper’s separate default-contingent building block.

A zero-recovery survival claim paying one at $T$ only if the obligor survives has value

$
v(t,T)=\mathbf1_{\{\tau>t\}}
E_t^Q\left[\exp\left(-\int_t^T[r_s+\lambda_s^Q]ds\right)\right].
$

A claim paying $Z_s$ at default before $T$ is valued, under the stated reduced-form conditional structure, by

$
v_D(t)=\mathbf1_{\{\tau>t\}}E_t^Q\left[
\int_t^T Z_s\lambda_s^Q
\exp\left(-\int_t^s[r_u+\lambda_u^Q]du\right)ds\right].
$

These correspond to equations (1)–(3). A loan’s survival coupons/principal and default recovery can be represented separately, with $Z_s$ reflecting recovery of the actual claim. Using a loss-adjusted discount rate for all cash flows regardless of contractual recovery would change the model.

Under physical measure $P$, survival probability is

$
S^P(T)=P(\tau>T)=E^P\left[\exp\left(-\int_0^T\lambda_u^Pdu\right)\right],
\qquad PD^P(T)=1-S^P(T).
$

The tabulated multi-year default probabilities are cumulative probabilities, not one-year conditional hazards. Under a deterministic-intensity approximation, a consistent interval hazard would be $-[\log S(T_j)-\log S(T_{j-1})]/(T_j-T_{j-1})$. That is a useful diagnostic, not the paper’s full stochastic calibration.

## Interest rates, intensities, and measure change

The default-free short rate follows a time-inhomogeneous Gaussian mean-reverting process under the natural measure:

$
dr_t=[a(t)-br_t]dt+\sigma\,dW_t^P.
$

The reported parameters are $b=0.0345$, $\sigma=0.0092$, and price of interest-rate risk −0.1316. The deterministic function $a(t)$ is calibrated to the initial term structure. The source does not supply the full initial rate curve, estimated time-series sample, interpolation rule, or all lattice details, so these three constants alone are insufficient to reproduce prices.

The intensity specification is

$
\lambda(t,r_t)=\frac{1}{1+\exp[a_0(t)+a_1r_t]}.
$

The obligor-specific baseline function $a_0(t)$ is fitted to the chosen initial credit or survival curve; $a_1$ is fitted to credit-spread volatility, using a linear approximation in the empirical estimation. The paper does not report fitted $a_1$ values, baseline knots, or a numerical optimization algorithm. The logistic form imposes positive bounded intensity in the time units used. It does not introduce a separate stochastic firm-specific state: the displayed stochastic state is the interest rate, with obligor-specific calibration functions.

The second pricing route assumes equal conditional default intensities under $P$ and $Q$, citing conditional diversification of default risk. In the source’s notation $h^P=\alpha h^Q$ and it sets $\alpha=1$. This is a substantive assumption that removes a separate conditional default-event risk premium. It does not make all physical and risk-neutral default probabilities identical: the state-variable distribution changes when interest-rate risk is priced.

A reproducible implementation must state the Brownian measure-change sign convention and calibrate the risk-neutral drift consistently with the rate curve. For example, under the convention $dW^Q=dW^P+\eta\,dt$, the $Q$ drift is $a(t)-br_t-\sigma\eta$. This relation clarifies the required convention; the article does not print a complete measure-change implementation. Physical survival data do not by themselves identify risk-neutral loan prices without these restrictions.

## Contract scope and revenue components

The working loan is floating-rate, paying LIBOR plus fixed contractual spread $s$. It has specified payment dates and no unanticipated drawdown or repayment. The numerical examples initially assume it is fully drawn. The source acknowledges that actual revolving facilities include draw and prepayment options, but does not value those options here. A deterministic usage sensitivity is considered separately.

Let $PV_L(s)$ be the after-tax present value of obligor coupon, principal, and default-recovery payments. Accrued interest and principal determine the recovery claim. The article refers to lattice valuation rather than printing a complete coupon-by-coupon recursion or tax treatment of every recovery component. Principal should not simply be taxed as income; reproducing the after-tax ledger needs the underlying convention.

The corporate tax rate is $T_x$. With up-front fee amount $UF$, facility fee rate $FF$, authorized amount $AA$, commitment fee $CF$, and expected undrawn balance $AU(t)$, the fee equations are

$
PV_{UF}=UF(1-T_x),
$

$
PV_{FF}=AA\sum_{j=1}^{n}FF\,\Delta_j(1-T_x)v_{DS}(0,T_j),
$

$
PV_{CF}=\sum_{j=1}^{n}AU(T_{j-1})CF\,\Delta_j(1-T_x)v_{DS}(0,T_j),
\qquad \Delta_j=T_j-T_{j-1}.
$

The commitment expression assumes undrawn balances are independent of the default process. That is an approximation: firms may draw more as credit quality weakens. The $v_{DS}$ factor also embeds the stated recovery convention for fee claims. An alternative fee priority or recovery rule changes the relevant discounting.

Total fee value is the sum of these three components. With immediate full drawdown, $AU=0$ and commitment fees contribute nothing, even when quoted contract rates are nonzero. This explains why apparently generous commitment fees do not automatically lower the source’s initial break-even numbers.

## Funding, overhead, and capital costs

The bank finances the loan with floating-rate debt and is assumed not to default. Let $PV_F$ denote the after-tax funding-payment value. Overheads can be treated in two ways. If they cease at obligor default, discount them using the zero-recovery survival claim:

$
PV_{OH}=\sum_j OH(T_j)(1-T_x)v(0,T_j).
$

If allocated overhead continues after default, use default-free discount factors instead. This choice is operational, not just a different generic discount spread.

Marginal economic capital $EC(T_j)$ is a term structure depending in principle on the bank’s existing portfolio. The specific capital-cost expression printed in equation (14) is

$
PV_{EC}=\sum_{j=0}^{n-1}EC(T_j)
PV\left[r_j\Delta_{j+1}T_x\mathbf1_{\{\tau>T_j\}}\right].
$

It charges the tax-related cost associated with interest earned on capital while the borrower survives to the relevant start date. It is not a generic cost-of-equity hurdle times allocated capital. Substituting, for example, an assumed 15% equity return would implement a different capital-charge model. The article’s broad EVA language should be read together with this precise formula.

The net-present-value equation is

$
NPV(s)=PV_L(s)+PV_{Fees}-PV_F-PV_{OH}-PV_{EC}.
$

The break-even spread solves $NPV(s)=0$. Costs and fees are discounted according to their own cash-flow risks, rather than combining everything into one risk-adjusted discount rate. Higher fees tend to lower the required spread; higher costs tend to raise it, holding all other contract features fixed.

## Route 1: calibrate from observed bond spreads

The example uses seven term loans originated in April 2000, grouped into Moody’s BA1, BA2, and BA3. Market zero-coupon credit spreads dated April 24, 2000 are quoted relative to LIBOR. The complete term structures are:

| Years | BA1 bond spread | BA2 bond spread | BA3 bond spread |
|---|---:|---:|---:|
| 1 | 105 bp | 153 bp | 177 bp |
| 2 | 140 | 186 | 237 |
| 3 | 156 | 204 | 253 |
| 4 | 162 | 210 | 259 |
| 5 | 166 | 214 | 262 |

Bond recovery is assumed 40%. Fit the hazard model to these curves, then retain the inferred default structure while using 60% recovery for loan valuation. The resulting one-to-five-year loan-recovery-adjusted zero spreads are BA1: 69, 94, 104, 108, 111 bp; BA2: 101, 126, 136, 140, 143; BA3: 116, 159, 168, 172, 175.

The rough two-thirds reduction follows the loss-severity ratio $(1-0.60)/(1-0.40)=2/3$, but the table is produced by the model rather than an exact rule scaling every loan spread. Observed bond spreads can already include nondefault compensation; transferring an intensity calibrated to all of that spread requires care in interpreting the inferred default probabilities.

The examples use five-year maturity, tax rate 42%, no overhead allocation, and a capital proxy

$
LE=Drawn+0.5\,Undrawn,\qquad EC=0.0845\,LE.
$

The 8.45% capital factor is held constant across these credit classes. It is a regulatory-style proxy, not estimated portfolio marginal economic capital. Worse-credit borrowers can consequently have a smaller present value of capital costs because survival truncates the capital-charge stream, despite their greater credit risk. That counterintuitive pattern reflects the chosen capital rule.

## Seven-loan break-even results

Table 3 reports these spreads over LIBOR. Obligor names below follow the source’s identifiers rather than silently correcting apparent spelling problems.

| Obligor | Class | Quoted spread | Model break-even spread |
|---|---|---:|---:|
| Calpine | BA1 | 150 bp | 181 bp |
| Leuuar Corporation | BA1 | 250 | 225 |
| AES Corporation | BA2 | 200 | 277 |
| Northwest Airlines | BA2 | 200 | 268 |
| Amkor Technology | BA3 | 325 | 326 |
| Huntman Corporation | BA3 | 200 | 316 |
| Maxim Corporation | BA3 | 175 | 328 |

Fee information is incomplete. Calpine’s 100-bp up-front fee has after-tax present value 0.58 per 100 authorized principal; Northwest’s 35-bp up-front fee gives 0.203. No up-front information is available for several borrowers. Missing fees can make estimated required spreads too high. Relationship lending can also explain a contract below stand-alone break-even, without establishing an arbitrage opportunity.

The table separately reports after-tax funding PV 87.5367. Its displayed “PV of costs” entries, around 1.0305 for BA1, 1.0107 for BA2, and 0.9715 for BA3, exclude that separate funding amount despite broader use of the same cost label in equation (15). A reproducing ledger must not omit funding or double-count it. The main result is five apparent overestimates, one underestimate, and an approximately correct Amkor spread—not a statistically validated pricing model from a large loan sample.

## Usage sensitivity: lower present-value costs can require higher spreads

The drawdown exercise uses Northwest Airlines and ten semiannual payment intervals over five years. Case 1 is fully drawn at 100 throughout. Case 2 progresses through drawn balances 25, 50, 75, and 100, then remains at 100. Case 3 progresses 25, 35, 45, 55, 75, and 100, then stays fully drawn. Undrawn amounts are the difference from 100.

| Case | Funding PV | Other cost PV | Fee PV | Required obligor-payment PV | Break-even spread |
|---|---:|---:|---:|---:|---:|
| Immediate full draw | 87.54 | 1.01 | 0.20 | 88.34 | 268 bp |
| Faster staged draw | 84.70 | 0.93 | 0.35 | 85.27 | 312 bp |
| Slower staged draw | 82.58 | 0.86 | 0.46 | 82.98 | 354 bp |

Staged drawdown reduces funding and capital costs and increases commitment-fee revenue. Yet it also reduces the outstanding balance on which the contractual spread is earned. At the original 268-bp spread, case 2 produces obligor-payment PV 84.43, below the required 85.27. The spread must rise to close that 0.84 gap. Thus comparing total present-value costs without the corresponding spread annuity can give the wrong direction for the required margin.

These are exogenously specified paths, not an estimated borrower-exercise policy. The analysis does not cover adverse drawdown/default dependence or optimal prepayment behavior.

## Route 2: obligor-specific default probabilities

KMV data are available for four borrowers. Cumulative physical PDs for years one through five, in percent, are:

| Borrower | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 |
|---|---:|---:|---:|---:|---:|
| Calpine | 0.39 | 0.82 | 1.25 | 1.71 | 2.13 |
| AES | 0.70 | 1.49 | 2.20 | 2.89 | 3.50 |
| Northwest | 1.95 | 4.23 | 5.79 | 6.97 | 8.03 |
| Amkor | 1.51 | 3.25 | 4.55 | 5.68 | 6.66 |

Calibrate the physical hazard curve to these probabilities, apply the specified measure-change assumptions, and value with 60% recovery. Five-year zero-coupon credit spreads are only 16.9, 28.0, 65.9, and 54.3 bp, respectively. Northwest’s PD exceeds Amkor’s despite its better letter rating, demonstrating why the obligor-specific route can reverse a credit-class ranking.

The corresponding uncorrected break-even loan spreads are 47, 90, 145, and 131 bp. These are much lower than the class-based estimates. Table 8’s column labeled “Actual Spread” mistakenly contains the earlier model break-even values 181, 277, 268, and 326 bp, rather than the actual quoted 150, 200, 200, and 325. Table 13 restores the quoted values. The two columns should not be conflated when evaluating pricing errors.

## The additional spread labeled liquidity

Let $v^L(0,T)$ be the market price of a zero-coupon claim including market imperfections and $v(0,T)$ its model value absent those imperfections. Define the residual spread

$
\ell(T)=-\frac1T\log\frac{v^L(0,T)}{v(0,T)}.
$

The paper estimates a representative BB/BA2 physical-default curve by averaging KMV, S&P, and Moody’s estimates. Its mean cumulative PDs are 1.07%, 3.26%, 5.54%, 7.74%, and 9.70%. For comparison, fitting BA2 market spreads with 40% recovery implies PDs 2.48%, 6.12%, 9.71%, 13.13%, and 16.36%. This illustrates the substantial gap between the two information sources under the maintained model.

The resulting residual term structure is 89, 89, 90, 90, and 92 bp over years one through five. The paper applies the same correction to BA1 and BA3, combines it with each obligor’s calibrated curve, and transfers from bond to loan recovery using the earlier procedure. The source does not disclose every curve and lattice step needed to reconstruct this transfer exactly.

Calling the residual liquidity does not identify its economic cause. It may also contain default-risk compensation excluded by the conditional-intensity assumption, differences among rating/PD sources, taxes, model error, or measurement effects. It is not an independently measured liquidity premium from transaction data. Applying one BA2-derived correction to adjacent ratings is another maintained approximation.

## Final comparison and implementation boundaries

| Borrower | Quoted spread | Class-based model | PD plus residual-spread model |
|---|---:|---:|---:|
| Calpine | 150 bp | 181 bp | 199 bp |
| AES | 200 | 277 | 243 |
| Northwest | 200 | 268 | 299 |
| Amkor | 325 | 326 | 284 |

The correction moves PD-based prices much closer to observed margins but does not yield uniformly accurate predictions. Calpine, AES, and Northwest remain above their quoted spreads; Amkor is below. Seven loans, only four with obligor-specific PDs, incomplete fees, and no holdout sample cannot establish out-of-sample accuracy or a unique liquidity decomposition.

To implement the method, obtain the historical default-free and LIBOR curves, credit-class bond curves, PD vintages, recovery conventions, calibrated intensity parameters, and a contract-level payment/funding/tax ledger. Specify rate-tree spacing and calibration, default-payment timing, coupon reset and accrual rules, deterministic usage paths, capital allocation, and overhead survival policy. Price each cash-flow component under the appropriate measure and solve the one-dimensional NPV root for the contractual spread. Check sensitivity to recovery, hazard-risk premium, usage, capital, and the residual-spread transfer.

The source does not report enough numerical calibration detail for bit-for-bit reconstruction, and it does not price borrower options or the bank’s own default. Its useful framework is the separation of market-consistent cash-flow valuation from bank-specific fee and capital economics. Its main caution is equally important: an obligor’s physical PD curve, a letter rating, and an observed spread are different inputs whose reconciliation requires explicit assumptions, not a single expected-loss shortcut.
