# Analyzing and Interpreting the Yield Curve

Moorad Choudhry, 2008. Chapter 46 of Frank J. Fabozzi's *Handbook of Finance*, printed pp. 455–462. [Local PDF](<../../Finance/YieldCurve_2008.pdf>).

## Why this matters

An upward-sloping government curve can coexist with flat or falling expected short rates. An inverted curve can reflect expected easing, maturity-specific demand, risk premium changes, or a combination. Choudhry compares four versions of the expectations hypothesis with liquidity preference, money substitutes and preferred habitat. For a practitioner, the useful discipline is to derive forwards mechanically from a consistent price curve before treating them as forecasts, then identify which extra assumptions turn the curve into an expected-rate or expected-return statement.

## Curve arithmetic and the expectations hypotheses

Let $P(t,T)$ be the price of a zero-coupon bond paying one at $T$. For annual effective compounding, $P(t,t+n)=(1+z_{t,n})^{-n}$. The one-year forward starting at $t+n$ satisfies
$
1+f_t(t+n,t+n+1)=\frac{P(t,t+n)}{P(t,t+n+1)}
=\frac{(1+z_{t,n+1})^{n+1}}{(1+z_{t,n})^n}.
$
This comes from replicating the contracted roll with two zero prices. It holds under consistent funding and discount conventions. It does not require a forecast of the unknown rate at $t+n$. For a year fraction $\delta$, use $1+\delta f=P(t,T)/P(t,T+\delta)$ under simple compounding. For bonds with coupons, strip or jointly fit discount factors before applying either formula. Directly differencing yields to maturity on coupon bonds mixes coupon, duration and curve effects (pp. 456–458).

The chapter's four statements can be implemented separately:

- **Unbiased expectations.** The market's physical expectation of a future one-year short rate is today's corresponding forward, $f_t(T,T+1)=E_t^P[r_T]$. A test regresses future rate changes on the forward-minus-current-short-rate slope, or regresses future-forward errors on instruments known at $t$.
- **Local expectations.** The expected short holding-period gross return on every zero is the contemporaneous short gross return. For one discrete period, $E_t[P(t+1,T)]/P(t,T)=1+r_t$. This is a physical restriction if the expectation is under $P$. No-arbitrage generally instead gives that short-horizon equality under the appropriate pricing measure. The physical restriction excludes conditional excess risk premia; it is stronger than the price identity used for forwards.
- **Return to maturity.** If $G=\prod_{j=0}^{n-1}(1+r_{t+j})$ is the gross future payoff of rolling one-year bonds, the hypothesis is $P(t,t+n)^{-1}=E_t[G]$. This compares a known terminal payoff from holding a zero to a random compound payoff.
- **Yield to maturity.** The annualized gross yield from holding the zero equals $E_t[G^{1/n}]$. Equation (46.6) prints an inconsistent exponent on the right. Annualizing first and taking the expectation first differ when rates are random. Strict concavity of $G^{1/n}$ for positive $G$ and $n>1$ shows why the last two hypotheses generally disagree. Similarly, equality of each forward to its corresponding expected short rate does not make the expected product of future gross rates equal to the product of their expectations (pp. 456–458).

The two-year example uses a current one-year rate of 5.000% and a year-one forward of 5.539%. Their compounded gross payoff is $1.05(1.05539)=1.1081595$, giving a two-year zero rate of 5.2692%. That matches the chapter's final 5.27% and not its preceding 5.7% line. The arithmetic applies to a locked forward. It becomes an expected subsequent spot rate explanation only under the stated hypothesis.

## Interpret common shapes and check the example

The liquidity preference explanation treats investors as requiring extra yield to lend longer, with the premium increasing more slowly at longer maturities in the schematic. The money-substitute explanation puts particular weight on a convenience demand for very short bonds. A maturity segment can also have its own issuer supply and clientele demand. Under pure segmentation, substitutes outside that segment are unavailable. Under preferred habitat, investors can leave their target tenor if compensation is sufficient. Long-liability investors or unusual supply can therefore pull down a specific region of the curve, including the long end. Figures 46.1 and 46.2 illustrate curve shapes and an additive wedge. They are schematic and do not estimate the contribution of these effects from observed prices (pp. 455–460).

In the combined hypothesis write $f_t(T,T+1)=E_t^P[r_T]+\pi_t(T)$. A steepening can arise from either part and a flat curve can arise from offsetting slopes. A forward premium also differs from the term premium quoted on a longer zero yield. Under continuously compounded yields the latter can be related to the average of forward premiums using a consistent instantaneous-rate decomposition. An increase in premia need not imply a particular observed sign if the expected rate path changes separately.

Table 46.1 sets future expected rates to 4.5% and quotes future forwards 5.0%, 5.5%, 6.0%, 6.5%, 7.5%. The implied forward wedges are 50, 100, 150, 200 and 300 bp. The displayed spot rates do not compound from the forwards as printed. Treating the five forwards as consecutive annual periods from time zero gives spots of 5.000%, 5.250%, 5.499%, 5.749%, and 6.097%. Including the separate initial 5.0% spot as its own preceding one-year period instead gives six spots of approximately 5.000%, 5.000%, 5.166%, 5.374%, 5.598%, and 5.913%. Either schedule makes the intended conceptual point that the spot curve can rise with constant expected future short rates. A viable reconstruction must decide how the first period is labeled and recompute the spot curve from its discount factors (pp. 459–460).

## Test the information content

For a historical test, choose one instrument family and tenor convention, then store daily dated price curves and matched short-rate realizations. For the near end record whether lending is unsecured, collateralized, or subject to government-bill convenience effects. Separate survey or model expectations from the derived forward if estimating the premium. Calendar depreciation, policy announcements, maturity supply and funding spreads can enter separately. For an unbiased-rate test on overlapping horizons allow serial correlation in the forecast errors. Preserve dated information when testing slope-based recession prediction. Predefine the curve slope, such as the chapter's ten-year yield less the three-month rate, and compare it to a dated recession label rather than picking cutoffs after viewing outcomes. The November 1988 U.S. episode and subsequent approximately 2 percentage point long-yield decline are a cited illustration, with no chapter-level model, sample reconstruction or statistical inference. Compare near- and far-end information separately and use aligned government and swap curves where appropriate, since they incorporate different contracts and risks (pp. 460–462).
