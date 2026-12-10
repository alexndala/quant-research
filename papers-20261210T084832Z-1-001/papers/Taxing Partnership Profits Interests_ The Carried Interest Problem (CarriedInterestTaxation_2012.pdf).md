# Taxing Partnership Profits Interests: The Carried Interest Problem

**Source** · Unsigned Note, *Harvard Law Review* 124 (2011), pp. 1773–1796. [Finance/CarriedInterestTaxation_2012.pdf](../../Finance/CarriedInterestTaxation_2012.pdf). The dates and rates below describe the historical debate and the paper’s examples. The publication header dates the Note to 2011.

## Why this matters

Private equity agreements put the return on patient capital, the value of fund management and the downside of unpaid work into one contingent claim. The Note asks how to isolate the compensation embedded in that claim and when to levy tax on it. In its example, classifying a larger share as ordinary income changes the manager’s return. The result for combined revenue also turns on the limited partners’ corresponding deduction and on the timing of tax payments. These distinctions make the article a useful set of specifications for comparing post-tax waterfalls. A higher tax on the manager’s side of the ledger can be exactly offset by a lower one on the investor’s side.

The Note’s contribution is a **cumulative cost-of-capital charge**. It borrows the implied financing interpretation from Victor Fleischer’s *Two and Twenty*. The charge accumulates while the partnership operates, becomes payable for tax purposes at partnership realization and is capped by the profit allocated to carried interest. The proposal preserves a distinction between service and investment income while making actual taxes conditional on available profits. A fixed percentage of carry, a fixed charge on financed capital and a charge capped by realized carry imply different effective rates as the fund’s return varies.

## Contract and economic claim

Sections I and II (pp. 1776–1782) separate partnership roles and forms of consideration. Limited partners supply investable capital. A general partner supplies management and may also commit capital. Employees can have performance bonuses while founders take residual equity claims. The Note argues that contingent compensation paid as a profits interest shares characteristics of both. Capital contributed by a GP belongs in a separate ledger from profits interests received in exchange for services.

An account can have a positive conditional economic value at grant and zero immediate liquidation value. Take assets worth $K_0$ at formation and a carry fraction $s$. Ignore a hurdle, fees and midstream activity. If the fund returns initial capital first and then shares gains, the GP’s terminal carry is $C_T=s(A_T-K_0)^+$ for fund assets $A_T$. If the fund were liquidated immediately at its formation value, this quantity would be zero. The same claim can be worth an appreciable amount to a risk-taking manager because the upside payoff is convex. Initial fair market value would depend on how future fund states are priced, and valuation requires information about returns, liquidity, vesting and the exact waterfall. Historical US rules described in the Note distinguish profits interests with zero liquidation rights from capital interests. The safe harbor discussed on pp. 1778–1779 has qualifications. The simple option-like model makes the difference between the two interests precise without relying on an estimate of today's value.

A management fee is a separate payment and historically was treated as ordinary income in the examples. Carry paid from realized gains inherits the character of the underlying income under the Note’s historical pure pass-through benchmark. That logic applies at partnership-level realization, which can precede actual cash distribution. The deferral and preferential-character benefits therefore depend on different inputs. With realized ordinary income, the character advantage of capital gains pass-through disappears. With early realizations, the deferral benefit shrinks even if the overall investment eventually earns a long-term gain.

## Reconstructing the experiment

Part III and Table 1 (p. 1783) compare seven regimes using one self-liquidating fund. The model funds 100 million dollars from LPs at $t=0$. The manager contributes zero financial capital and receives 20% of positive aggregate profits. Management fees, hurdles, other cash flows, interim realization and interim distributions are all absent. Assets compound at 10% per year for seven years. The only regular payoff occurs at the end of year seven, when the fund liquidates. Use constant tax rates $\tau_o=0.35$ and $\tau_g=0.15$ for ordinary income and capital gains. Discount all tax and partner profit cash flows at $d=8\%$ after tax.

$
\begin{aligned}
A_t&=100(1.10)^t,\\
G&=A_7-100=94.87171,\\
C&=0.20G=18.974342,\\
L&=(1-0.20)G=75.897368,\\
D_t&=(1.08)^{-t}.
\end{aligned}
$

The unit is millions of dollars. Define $L$ as taxable LP gains before any specific expense deduction. The LP Table 1 figure is the discounted after-tax **gain**, excluding both the contribution and its returned principal. It is consequently different from a full discounted fund profit-and-loss calculation. The present value of consistent cash flows is computed by multiplying each signed cash flow by $D_t$ and summing. The table below transcribes the Note’s rounded numbers.

| Tax treatment | LP | GP | IRS |
|---|---:|---:|---:|
| Valuation at receipt | 40.4 | 6.5 | 8.3 |
| Historical pass-through | 37.5 | 9.4 | 8.3 |
| Full ordinary-income recharacterization | 39.7 | 7.2 | 8.3 |
| Proposed § 710, 75% ordinary and 25% pass-through | 37.5 | 7.7 | 9.9 |
| Bifurcate via annual capital-account marks | 35.3 | 9.5 | 6.7 |
| Annual cost-of-capital charge | 37.5 | 8.4 | 9.2 |
| Cumulative cost-of-capital charge | 37.5 | 8.7 | 8.9 |

Two rows provide useful calibration checks. Under pass-through, the GP and LP receive values $D_7(1-\tau_g)C=9.41$ and $D_7(1-\tau_g)L=37.64$, and the IRS receives $D_7\tau_g G=8.30$, using unrounded fund arithmetic. The Note reports 37.5 for the LP row. The small difference is consistent with rounded or slightly different internal inputs. Under 75% recharacterization, the GP pays $D_7[0.75\tau_o+0.25\tau_g]C$ of tax, so the change from pass-through is $D_7 C\,0.75(\tau_o-\tau_g)$, about 1.66 million. The proposed deduction denial transfers the same discounted increment to the IRS in this model. Its estimated effect assumes the same contract and return under each regime. It says nothing about bargaining responses.

### Grant valuation and full recharacterization

For valuation at receipt, the paper uses perfect foresight of this payoff and a present grant value near 11 million. A reconstruction takes $V=D_7 C$ and taxes $V$ immediately as labor compensation. At realization, the difference $C-V$ receives capital-gains treatment. The GP PV is $D_7[C-\tau_g(C-V)]-\tau_o V$, approximately 6.5 million. With positive gain the IRS receives an immediate tax and a second one at realization. Its total revenue must also account for any LP deduction and for how the compensated capital interest changes the capital ledger. The Note supplies the rounded benchmark numbers but gives less cash-flow detail for the LP in this row than for the GP. The perfect-foresight warrant for $V$ disappears in an actual illiquid fund with state-contingent cash flows.

Full recharacterization applies $\tau_o$ to $C$ at liquidation. The GP gets $D_7(1-\tau_o)C$ or about 7.2 million. In the Note’s modeled comparison the partnership can deduct the entire compensation at the ordinary rate, and the LPs can use that deduction. The accounting for total terminal government revenue is then $\tau_g G+\tau_o C-\tau_o C=\tau_g G$. This has the same tax as the pass-through benchmark, under the assumed offsets. Algebraically, LP tax falls by $(\tau_o-\tau_g)C$ relative to LP tax under pass-through when the entire fund gain is assigned to them and the offset is fully valuable. This results in a PV gain for LPs of about 2.2 million and an equal GP loss. The verbal discussion on p. 1787 compares the gross new GP tax to the gross LP deduction. The net comparison to the historical baseline also removes the GP’s previous capital-gains tax and reallocates the gross gain before applying the deduction. An LP unable to use deductions would not get the full modeled gain. In the 75/25 variant the Note treats denied deductions as a lasting wedge, so the ranking depends on provisions beyond the headline ordinary-income percentage.

### Bifurcation with annual marks

Bifurcation allocates new service income as capital accounts are marked and separately tracks returns on amounts already attributed to the GP. In the smooth path example the GP begins with no capital account. Take a service accrual of $s$ times each period’s asset gain, $S_t=s(A_t-A_{t-1})$. Reinvest the annual allocations at the same fund rate $g=10\%$, giving the following reconstruction of the discussion around footnotes 71 and 111.

$
K^{\mathrm{GP}}_0=0,\qquad
K^{\mathrm{GP}}_t=(1+g)K^{\mathrm{GP}}_{t-1}+S_t,\qquad
K^{\mathrm{GP}}_7=0.2(100)\,7g(1+g)^6\approx24.8.
$

The amount $\sum_t S_t$ is about 19.0 million. The extra 5.8 million in this simple gross convention comes from compounding annual awards. The Note describes a roughly 24 million payoff and reports 23.5 million in the table footnote. It also reports a 74/26 service/investment split for a smooth path and 94/6 for one 80% year with six 1% years. The order of these growth rates matters when previously awarded capital compounds. An implementation must fix the path, which account bears taxes when due, and whether current service allocations are computed on total gains or only on gains associated with the other capital accounts. The reconstruction above illustrates the compounding mechanism and does not reproduce the table’s internal conventions exactly. This row changes the GP’s gross distribution under the contract, which is a central reason the article rejects this administrative implementation. Calibrating an annual service share after observing $A_7$ could recover the contractual lifetime carry in the smooth path but would be retrospective and would need new rules for cash flows before liquidation.

### Imputed loan and cumulative realization

Sections III.F and III.G (pp. 1792–1796) explain the suggested mechanism via a nonrecourse loan. If the LP finances a capital position of $sK_0$ for the manager at zero interest and looks solely to the position for recovery, the GP payoff after principal repayment is $s(A_T-K_0)^+$. This synthetic equity position has the simplified cash-flow shape of carry. The loan’s subsidy can be imputed using a reference interest rate $r$. In the example take $r=4\%$, so the loan is 20 million and the annual amount $I=r sK_0$ is 0.8 million. The rate is a stylized historical reference, and the article recognizes that a fair rate for nonrecourse money is hard to establish. A safe loan rate can substantially understate risk compensation on such financing.

Under annual cost-of-capital treatment the GP pays $\tau_o I$ each year, 0.28 million in the example. At liquidation the carry basis accumulated from taxed amounts is $TI=5.6$. The positive capital gain is approximately 13.4 million. With $C>TI$, the GP PV from carry is

$
D_T[C-\tau_g(C-TI)]-\tau_o I\sum_{t=1}^T D_t.
$

For the cumulative version define $U=\min(C,TI)$ and $V=C-U$ in the positive singular liquidation example. Then the corresponding GP PV is $D_T[C-\tau_o U-\tau_g V]$. The treatment is equivalent to taxing a terminal ordinary tranche of carry up to the un-compounded cumulative charges and allowing the remainder to retain its character. The two versions recognize the same nominal ordinary income when the carry is large enough. Valuing the annual taxes and the one terminal tax separately shows a GP benefit of about 0.26 million from deferral with seven years and an 8% discount rate. The same timing difference lowers the IRS’s present value. The article reports 8.4 vs. 8.7 million for the GP and 9.2 vs. 8.9 million for the government. Under the cumulative version the GP’s incremental tax at high realized carry is $\tau_g$ in this example. Below the cap it is $\tau_o$. When there is no carry the cumulative proposal has no imputed service tax, while the annual charge can produce a cash obligation during an unprofitable fund.

## What an implementation still needs

The example holds rates, committed capital, marked growth and the allocation formula fixed. Real partnership accounting would require a defined loan base for contributions, returns of capital and partial disposals. The article defers tax until realization in general terms but provides no full repeated-realization algorithm for charge carryforwards, losses, change of carry share, withdrawals, allocations before distributions and later clawbacks. A simulator can show these as separate assumptions. For example, choosing to apply unused imputed charges to later realized gains would be an added rule. Applying the loan rate to original capital throughout the fund’s life is exactly specified here because only the terminal flow follows the contribution.

The imputed interest formula has a useful stress test. With $K_0$ fixed, a higher $r$ or longer $T$ expands the ordinary tranche. A profitable but low-return fund may have essentially all carry taxed as service income. Very large gains mainly expand the residual investment tranche. A fixed fraction rule instead keeps the GP’s blended statutory rate constant across positive realized gains of the same character. Those implications follow from the formulas. The Note supplies no evidence that the implied interest rate measures the manager’s marginal product or that the higher of labor effort and risk exposure can be inferred from one favorable payoff. It presents a feasible classification proxy in a policy proposal.

Risk and market structure matter to valuation as well. A nonrecourse interest subsidy with a risky collateral payoff has an embedded default option. A zero-risk reference rate need not price it correctly. Hurdles, GP commitment, catch-ups, fees and partial realizations change the payoff. A reduced-form implementation should account for each first as a cash-flow rule before imposing tax labels. The point of the example is to isolate how those labels, inclusion dates and deduction offsets interact. Quantitative claims about revenue across the industry would require the actual distribution of fund returns, rates applicable across investor types and resulting contract changes. The Note estimates none of those.
