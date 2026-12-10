# Tools for Volatility Engineering, Volatility Swaps, and Volatility Trading

Robert Kosowski and Salih N. Neftci, *Principles of Financial Engineering*, third edition, chapter 15, pp. 507–543, 2015. [Source PDF](<../../Finance/FinancialEngineering2/Chapter-15---Tools-for-Volatility-Engineering--Vol_2015_Principles-of-Financ.pdf>). [Publisher's third-edition record](https://www.sciencedirect.com/book/monograph/9780123869685/principles-of-financial-engineering). Page references use printed pagination.

## Why this matters

A delta-hedged call can be nearly insensitive to a volatility change when the underlying has moved far from its strike. A variance swap exchanges a specified measurement of realized variance against a contractual strike. The chapter shows how an option strip can approximate the hedge, why the strike weights are proportional to inverse squared strikes, and why a variance swap and a volatility swap give different cash flows even if their exposures are matched at inception.

The implementation hinges on three quantities that can all be called “volatility” at a trading desk. An option quote gives a Black–Scholes implied volatility for a specific strike and maturity. A variance swap strike reflects a risk-neutral price across the option surface. Settlement uses realized returns under the contract's observation calendar. The differences matter for cost, sizing, attribution, and any comparison of an implied variance series with subsequent realized variance.

## Why a delta-hedged option remains state dependent

Let $S$ denote spot, $K$ strike, $\tau$ time remaining, $\sigma_I$ the Black–Scholes implied volatility, and $C$ the call price. For zero interest and no dividends the Black–Scholes variance vega per option is

$
\frac{\partial C}{\partial(\sigma_I^2)}
=\frac{S\phi(d_1)\sqrt{\tau}}{2\sigma_I}
=\frac12 S^2\tau\,\Gamma,
\qquad
d_1=\frac{\log(S/K)+\tfrac12\sigma_I^2\tau}{\sigma_I\sqrt\tau}.
$

The chapter sets $S=K=100$, $\tau=0.1$ years, $r=0$ and $\sigma_I=20\%$. Per call the price is 2.523 and delta is 0.5126. One hundred calls therefore cost about \$252 and require an initial short hedge of about 51.26 shares. Aggregate gamma is 6.305 per squared spot unit, and aggregate variance vega is 3152.34 per unit of annual variance in decimal units. The local value effect of increasing $\sigma_I$ to 30% is $3152.34(0.09-0.04)$, around \$157.62. At spot 80 the initial per-call variance vega falls from 31.5234 to 0.05586, and the same local calculation gives about \$0.28 for 100 calls. These are local sensitivities. Holding spot and remaining time fixed at the respective values and revaluing at both 20% and 30% gives changes of about \$126.06 at spot 100 and \$2.63 at spot 80. Both calculations demonstrate the dependence on moneyness, while the local estimate is visibly imprecise over a ten-point volatility change (pp. 512–515).

A static straddle adds a put at the same strike. Under put-call parity it doubles the call's variance vega, assuming matching cash flows and model inputs. The chapter's plotted and tabulated sensitivity remains sharply peaked near 100. At expiry the straddle pays $|S_T-K|$, which can be large despite negligible vega immediately before expiry when it is deep in the money. The terminal payoff depends on the final price and cannot distinguish an uneventful trend from a highly oscillatory path with the same endpoint. During the life of the position, a series of rebalanced deltas partially removes sensitivity to price direction, but incurs exposure to where and when variance is realized (pp. 516–518).

A useful diagnostic under continuous trading, deterministic interest, no dividends and constant mark volatility is the financed delta-hedged P&L. For a continuous underlying with local realized variance rate $\sigma_R^2(t)$, Black–Scholes theta cancels the mark's variance term and one obtains a local contribution proportional to

$
\frac12\,\Gamma_t S_t^2\bigl[\sigma_R^2(t)-\sigma_I^2\bigr]\,dt.
$

Use the appropriate discount factor for aggregation through time. A vanilla option assigns different weights to the same variance increment depending on its gamma state. Quotes that move also contribute vega and higher-order terms, and jumps and finite rebalancing create separate hedge errors. This clarifies why selling a short-dated option and buying a longer-dated option expresses several state risks at once. The chapter's cap-floor versus swaption example illustrates an additional mismatch across underlyings and option definitions. Its 15% versus 10% headline quotes need two contract mappings and a risk model before their spread can be interpreted as a relative volatility position (pp. 509–515).

## Settlement, sizing and measurement

A long forward-start variance swap has cash flow at settlement proportional to the difference between annualized realized variance $R_{1,2}$ over the observation period and the fixed strike $K_{\mathrm{var}}$. In the chapter's duration-weighted algebra it is $N(T_2-T_1)(R_{1,2}-K_{\mathrm{var}})$. A cash-per-annualized-variance-point contract quotes its multiplier directly, as in the SPX example. Keep the multiplier convention aligned with the choice of variance units. Write $K_{\mathrm{vol}}=\sqrt{K_{\mathrm{var}}}$ when the strike is displayed in volatility units. This quote is the square root of a variance strike, even when the actual product paying linearly in volatility would have a different fair strike (pp. 523–528).

The indicative SPX contract uses squared close-to-close log returns, 252 as the annualization factor, and the expected count of scheduled trading days as denominator. If the annualized volatility is quoted in points, its square is

$
V_{\mathrm{pts}}=
100^2\frac{252}{N_{\mathrm{expected}}}
\sum_{i=1}^{N_{\mathrm{observed}}}
\left[\log\left(P_i/P_{i-1}\right)\right]^2.
$

The opening observation is an official close and the final observation may use an official settlement price under the term sheet. Cash is paid three days after the observation end in the example. Confirm from the actual agreement the observation disruption treatment, count convention, dividend adjustment, corporate actions and any cap. Finite-sample centering by a sample mean changes the payoff. The uncentered sum of squared returns is exactly additive across adjacent periods provided the fixing is shared and the squared return at the boundary is counted once. Annualized variance is a weighted average, with weights given by the applicable expected observation counts or year fractions. The text's printed one-month endpoint in the six-month-plus-six-month sentence is inconsistent with this arithmetic (pp. 524–528).

The example uses a volatility strike of 16 and a vega notional of \$100,000 per volatility point. Set the variance notional to $100000/(2\times16)=3125$ currency units per squared point. At realization 20, the receipt is \$450,000 from $3125(20^2-16^2)$. At 12, the long pays \$350,000 from the absolute value of $3125(12^2-16^2)$. The slope $2\times3125\times\sigma$ matches \$100,000 per point at 16 and changes beyond that point. At realized volatility 17, the payment is \$103,125. A one-point move is only locally worth the vega notional. Normalize inputs and multipliers in the same unit system before implementing any of these comparisons (pp. 524–526).

Under deterministic discounting, the fair annualized strike is the risk-neutral expectation $K_{\mathrm{var}}=E_t^Q[R_{1,2}]$. More generally it is $E_t^Q[D_{t,p}R_{1,2}]/E_t^Q[D_{t,p}]$ for discount factor $D_{t,p}$ to the payment date, given the pricing convention for the instrument. In a same-measure variance curve with deterministic rates and matching conventions, write $K^2(t,u)$ for the squared quoted volatility of spot-start variance to $u$. The forward variance from $T_1$ to $T_2$ is then

$
K^{\rm fwd}_{\mathrm{var}}=
\frac{(T_2-t)K^2(t,T_2)-(T_1-t)K^2(t,T_1)}{T_2-T_1}.
$

A difference of volatilities in point units cannot replace this integrated-variance arithmetic. During an observation period the mark combines accrued integrated variance and the expected remaining piece, with the original strike applied to the full period. An earlier unwind can move with implied variance even though the terminal contract payoff depends on realized variance only. Seasonality, close conventions and funding affect comparisons across tenors (pp. 523–531).

## Continuous replication and the option strip

For positive continuous spot satisfying $dS_t/S_t=\mu_t\,dt+\sigma_t\,dW_t$, Itô's formula yields

$
\int_{T_1}^{T_2}\sigma_u^2\,du=
2\int_{T_1}^{T_2}\frac{dS_u}{S_u}
-2\log(S_{T_2}/S_{T_1}).
$

This pathwise identity is independent of the spot drift. Under the chapter's simplifying zero-rate, zero-dividend case the first term is the cumulative trading gain from holding $2/S_u$ units of the underlying, adjusted as spot changes. The second term is a short log payoff referenced to the fixing $S_{T_1}$. With interest and dividends, the interpretation as a financed replicating portfolio must account for cash and carry. An equivalent pricing derivation uses a maturity-matched forward martingale under deterministic rates and carry. In the forward-start case the random start fixing also requires its own maturity representation or an integrated-variance spread over the two windows. The identity still holds with adapted stochastic volatility and continuous paths. The difficulty in valuing other volatility derivatives arises when their payoff depends on a nonlinear function of the resulting integrated variance (pp. 528–531).

The chapter first motivates the inverse-square weights using overlapping Black–Scholes vega curves. Figures 15.6 and 15.7 show vega concentrated around strikes of 100, 110 and 120 for individual calls, and a much flatter aggregate over part of the range. Its five-strike illustration adds calls at 80 and 90. The exact continuous replication uses a different argument. For $g(s)=-2\log(s/F)$, anchored at a current maturity forward $F$, Taylor's formula with integral remainder gives a cash term, a linear position and option payoffs with weight $g''(K)=2/K^2$. In particular,
$
g(S_T)=g(F)+g'(F)(S_T-F)+
\int_0^F\frac{2(K-S_T)_+}{K^2}\,dK+
\int_F^\infty\frac{2(S_T-K)_+}{K^2}\,dK.
$
The linear term has zero forward value at inception. Using cash option prices $P_0(K),C_0(K)$ and the maturity discount factor $D(0,T)$, the idealized spot-start strike in decimal annualized variance is
$
K_{\mathrm{var}}=
\frac{2}{T D(0,T)}
\left(\int_0^F\frac{P_0(K)}{K^2}\,dK+
\int_F^\infty\frac{C_0(K)}{K^2}\,dK\right).
$
The vega examples illustrate approximate invariance for a finite range. The payoff identity supplies the strike weights and explains use of out-of-the-money options. It uses the traded smile directly through each premium. For irregularly spaced strikes a numerical strip needs grid widths, e.g. local trapezoidal weights $\Delta K_i/K_i^2$, as well as a coherent forward split. The finite strip's missing wings and quote quality can matter more than numerical integration precision, especially on the put side with its large inverse-square weights (pp. 518–522, 529–532).

A useful reconciliation in discrete time starts from an exact algebraic identity. Writing $x=\log(S_i/S_{i-1})$, the discrete analogue of the dynamic-plus-log hedge contributes $2(e^x-1-x)$, while the standard daily payoff uses $x^2$. They differ at cubic order for small $x$. For example, a jump log return of $-0.30$ produces 0.09 in the contractual sum and about 0.08164 in the hedge identity. This directional gap at large moves is distinct from ordinary quote truncation and rebalancing costs. Record separately the synthetic option value, omitted wing estimate, dynamic underlying gains, financing and realized contract variance. A path with large discrete jumps tests whether the code or the replication assumptions are responsible for a difference.

## Convexity, market evidence and implementation tests

With consistent units and common $K>0$, the volatility swap payoff per unit notional is $\sigma_R-K$, and the variance payoff matched in slope at $K$ is $(\sigma_R^2-K^2)/(2K)$. The difference is exactly

$
\frac{\sigma_R^2-K^2}{2K}-(\sigma_R-K)
=\frac{(\sigma_R-K)^2}{2K}\ge0.
$

This is the gap drawn in Figure 15.10. The printed expression in Eq. (15.60) is missing the subtraction of the linear payoff. The fair volatility swap strike under deterministic settlement discounting is $E^Q[\sqrt R]\le\sqrt{E^Q[R]}$. The difference is strict for a nondegenerate distribution. A second-order approximation is $\sqrt m-E^Q[\sqrt R]\simeq\operatorname{Var}^Q(R)/(8m^{3/2})$ for $m=E^Q[R]>0$ and modest dispersion. This is a pricing convexity adjustment, distinct from comparing two contracts that deliberately share a strike. Option strips can determine a variance expectation under continuous-path assumptions without pinning down the full distribution of integrated variance needed for a volatility swap. Dynamic variance-delta hedging also needs a model for the remaining variance distribution and tradable hedging instruments (pp. 532–535).

Figure 15.9 compares synthetic 30-day SPX implied and realized variance, built from an OptionMetrics volatility surface and index data. The chapter says the plots use 12-month moving averages of monthly series. The prose reports September 29, 2008 realized and implied variance of 0.70 and 0.13, while the smoothed figure shows both rising sharply and has different plotted levels. Its visible date labels extend into 2012 even though the prose calls the study 1996–2014. The data, wing interpolation, exact fixes and alignment are absent. A clean replication would align the ex-ante strike to the subsequently realized observation window, compute unsmoothed returns, then smooth only the visualization and preserve overlapping-window dependence in statistical inference. The reported pre- and post-crisis shape is consistent with recurring positive implied-minus-realized variance and occasional large short-variance drawdowns. The figure alone does not estimate an investable net premium after financing, margin and trading costs (pp. 525–527).

The chapter's crisis accounts emphasize why hedge quality is endogenous to a stressed market. Selling the contract leaves losses growing quadratically as realized volatility rises in point units. Lower-strike options can be scarce precisely when spot falls and downside insurance demand rises. Single-name and index liquidity behaved differently in the historical accounts. An index-versus-components variance position gives correlation exposure because, to first order at fixed weights, $R_I=\sum_iw_i^2R_i+2\sum_{i<j}w_iw_jC_{ij}$. An index short with a matched component variance long is exposed to increases in the weighted covariance term. Weight drift, component vs index smile, jumps, and imperfect maturity matching affect realized P&L. The historical listed variance-futures example uses realized SPX variance through contract expiry and a stated multiplier of \$1 per variance unit. A VIX futures position has exposure to a future implied-volatility fixing. Their hedge tests require different settlement series (pp. 531–539).

For the p. 543 pricing exercise under geometric Brownian motion, calculate the exact expected squared log return over spacing $\Delta$ as $\sigma^2\Delta+(\mu-\sigma^2/2)^2\Delta^2$ under the measure whose spot drift is $\mu$. Annualizing by $\Delta$ gives a finite-grid drift contribution that vanishes with grid size. With $r=8\%$, $\sigma=30\%$, no dividends and 252 equal observations, the pricing drift is 8%, so the fair annualized squared-log-return strike is approximately $0.09000486$. A physical drift input of 10% changes the physical expectation to approximately $0.09001200$. This exercise separates a pricing change from a change of physical forecast. With the source's simple-return convention, use exact lognormal simple-return moments and any specified centering instead (pp. 527–529, 543).

The hedge exercise specifies spot 100, strike 105, one year, interest 8%, model volatility 30% and realized volatility 50%. Use common simulated GBM paths across hedge frequencies 10, 20, 50, 100 and 500, and initialize and finance the option and stock positions as a self-financing book. Record the time series of cash, stock trades, option payoff and accumulated discounted dollar gamma. Increasing the hedge frequency reduces discretization error under continuous paths. It does not remove the cross-path variation caused by state-dependent dollar gamma. Use the book's 20 paths to reproduce the illustration, and larger samples if estimating a sampling distribution. For an extra internal check, set realized volatility equal to 30% and verify convergence of the hedge error toward zero as the grid refines. Similar tests of a well-resolved log strip can isolate the difference between finite-wing replication and the underlying option's path-dependent sensitivity (pp. 540–543).
