# Estimating Risk free Rates

Aswath Damodaran, Stern School of Business, undated manuscript in the supplied file. Source: [RiskFreeRates_Damodaran.pdf](<../../Finance/RiskFreeRates_Damodaran.pdf>), 11 pages, all inspected. Page 10's forward-rate equation and numerical example were also checked visually. This is a conceptual valuation-method note, with numerical illustrations rather than an estimated return model or a historical investment experiment. Its market conventions and example rates are historical source inputs, not current quotations.

## Why this matters

A discount rate can be internally inconsistent before any estimate of an equity premium or beta is introduced. Using a short bill yield for a long nominal liability, mixing a dollar discount rate with local-currency cash flows, or discounting real cash flows at nominal rates can all distort valuation. The paper organizes the risk-free input around three matching requirements: default-free payment, investment horizon, and the currency and purchasing-power units of the cash flows.

The strongest principle is that risklessness is relative to the promised payoff and holding horizon. A security with a safe contractual payment can still have uncertain proceeds if sold early, uncertain coupon reinvestment, or uncertain purchasing power. The practical objective is not to locate one universal risk-free number, but to select a discounting benchmark consistent with the object being valued.

## Default risk and reinvestment risk

The paper defines a risk-free holding-period investment as one whose realized return equals its expected return with probability one. Its one-year illustration is a default-free bill paying a known 5% over an exactly matched one-year holding period. The distribution of the nominal return is then a point mass at 5%.

Two conditions are necessary in the source's setting. Contractual cash flows must not default, and proceeds must not depend on uncertain reinvestment. Rolling a six-month bill over a five-year horizon fails the second condition even if each bill is default-free. A five-year coupon bond also creates uncertain terminal accumulated wealth when coupons must be reinvested. A five-year zero-coupon payment held to maturity avoids that particular uncertainty.

The restriction refers to the relevant terminal return. A default-free coupon bond's separate promised cash flows are known, and can still be valued using a full discount curve; it is their reinvested terminal wealth that is uncertain. Likewise, a zero-coupon bond is not riskless in mark-to-market value before maturity merely because its final payment is known. Those distinctions clarify the scope of the article's terminology.

Government issuance is treated as the main candidate for nominal default-free payments because monetary authorities may control the currency of issuance. The manuscript itself qualifies this: regime repudiation and borrowing in another currency can defeat that argument, and some governments may default even in local currency. Its discussion is not a proof that every sovereign local-currency bond is default-free, nor a justification for ignoring contractual and institutional restrictions.

## Cash-flow maturity and the yield curve

For a deterministic nominal cash flow $C_T$ and default-free zero rate $z_T$, the maturity-specific present value is $C_T/(1+z_T)^T$. For several cash flows the consistent construction is

$
PV=\sum_{t=1}^T\frac{C_t}{(1+z_t)^t}.
$

This equation makes explicit the term-specific discounting principle in the text. There is no single coupon-bond yield that reproduces every arbitrary payment schedule. When a risky cash flow is being valued, a justified risk adjustment must also be introduced consistently; the displayed deterministic equation does not imply discounting risky expectations at risk-free rates alone.

Damodaran recommends a practical duration-matched government rate when the curve is well behaved, reserving separate annual rates for unusually steep or inverted structures. His footnote describes ordinary upward slopes as long rates at most roughly two to three percentage points above short rates. It suggests project durations of about three to ten years and longer durations for equity valuations with continuing cash flows. These are rules of thumb, not numerical error bounds.

Duration matching is locally useful for parallel rate shifts; it does not make a single-rate approximation exact for every curve shape or eliminate convexity and nonparallel curve risk. The paper does not specify a tolerance for acceptable valuation error. A reproducible valuation should show both the curve-based calculation and the chosen approximation rather than infer that duration matching is an identity.

## Consistent premiums and currency units

The manuscript recommends measuring historical equity premiums over the same government-security category chosen as the risk-free input. Its long-term example uses stock returns over government bonds rather than simply adding a stock-over-bill historical premium to a bond yield. This avoids silently mixing premium definitions, although historical bond holding-period returns themselves contain duration risk and are not equivalent to a maturity-matched zero yield. No historical premium is estimated in this paper.

The cash-flow currency determines the nominal rate, not the company's headquarters. A Swiss company may be valued in francs or pounds if both cash-flow projections and discounting are consistently translated. Damodaran uses purchasing-power parity to explain how lower nominal interest rates can be offset by lower nominal cash-flow growth. His discussion should be read as a conditional model of currency consistency, not a general license to obtain different economic values by selecting a cheaper discounting currency.

For known future cash flows that can be converted with traded forwards, no-arbitrage discount factors and forward exchange rates provide a direct consistency check without assuming that expected spot depreciation exactly equals inflation differentials. Expected uncertain foreign cash flows require corresponding exchange-rate risk treatment. Applying one currency's rate to another currency's unadjusted cash flows does not create an arbitrage-free valuation.

## Real cash flows and inflation

Nominal default freedom does not guarantee real purchasing power. The paper proposes an inflation-indexed default-free security as a benchmark for real discounting. It illustrates a 3% real rate with inflation of 4% or 2%, giving nominal returns approximately 7% or 5%. The exact multiplicative calculations are $(1.03)(1.04)-1=7.12\%$ and $(1.03)(1.02)-1=5.06\%$. Subtracting expected inflation from a nominal yield is an approximation, not an observed guaranteed real return.

When local indexed securities are unavailable, the author offers two economic arguments. With freely mobile capital, real risk-free rates might be treated as common across countries. With substantial capital-flow frictions, he suggests relating the local long-run real rate to local long-run growth. Neither is estimated or validated here.

In particular, a real risk-free rate equaling real growth is not a general implication of equilibrium without preferences and other assumptions. For illustration, a deterministic CRRA consumption-savings model gives a relation of the form $r\simeq\rho+\gamma g$, involving time preference and curvature as well as growth. This is a qualification of the source's heuristic, not a model estimated in the paper. Applying its growth proxy requires an explicit economic justification and sensitivity analysis.

## When no local default-free issuer is available

The first fallback is the local borrowing rate of a large safe company, adjusted downward for its default spread. A footnote suggests subtracting 0.50 percentage points, described as roughly a U.S. AA spread. This is a historical illustrative convention. The article does not provide a spread-estimation procedure, matching of credit and liquidity components, a confidence interval, or evidence that half a point works across countries and maturities. It should not be treated as a universal current credit adjustment.

The second fallback infers a local-currency rate from a dollar rate and an exchange forward. With spot $S$ and maturity-$T$ forward $F_T$ quoted in local-currency units per dollar, the source's covered-parity relationship is

$
F_T=S\frac{(1+r_{LC})^T}{(1+r_{USD})^T},\qquad r_{LC}=(1+r_{USD})(F_T/S)^{1/T}-1.
$

The quote convention matters: reversing the exchange-rate quote reverses the ratio. The source assumes comparable annual compounding and maturity. In practical reconstruction the instruments, collateral/funding basis, and counterparty assumptions must also be stated; the equation cannot by itself guarantee that a risky borrowing rate has become default-free.

Its ten-year example uses $S=38.10$ Thai baht per dollar, $F_{10}=61.36$, and a dollar rate of 5%. Substitution gives 10.12485%, consistent with the reported 10.12%. A footnote uses a one-year forward of 39.95 and a 4% bill rate, giving about 9.05% in baht; the text rounds this to 9.04%. It then transfers the roughly 5.04-point short-rate differential to a 5% ten-year dollar yield to obtain about 10.04%.

That final transfer assumes an approximately constant cross-currency rate differential across maturities. It is a workaround for missing long-dated forwards, not an implication of the one-year parity equation. It can fail when curve slopes differ. The paper acknowledges that long-maturity forward observations are especially scarce in the markets where the fallback would be useful.

## Implementation and boundaries

A usable reconstruction starts with cash-flow currency, price-level basis, dates, and payoff uncertainty. Establish the default-free benchmark assumption, obtain a maturity-matched zero curve if available, and document any duration approximation. Estimate risk premiums on a consistent benchmark definition. If a local rate is inferred from currency forwards or corporate spreads, preserve the quote and compounding conventions and show the sensitivity to missing maturities or spreads.

There is no security-selection rule, optimization, trading-cost experiment, holdout sample, or empirical hypothesis test to reproduce. The paper's contribution is an internally consistent decision framework and a few illustrative estimates. Its value is highest when the distinctions between exact matching, no-arbitrage identities, approximations, and economic proxies remain explicit.
