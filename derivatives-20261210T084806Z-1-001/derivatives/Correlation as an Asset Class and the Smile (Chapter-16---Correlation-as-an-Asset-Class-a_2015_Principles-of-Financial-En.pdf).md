# Correlation as an Asset Class and the Smile

Robert L. Kosowski and Salih N. Neftci, 2015. Chapter 16 of *Principles of Financial Engineering*, third edition, printed pp. 545–590. The earlier edition's *Volatility as an Asset Class and the Smile* is a related earlier treatment. [Local PDF](<../../Finance/FinancialEngineering2/Chapter-16---Correlation-as-an-Asset-Class-a_2015_Principles-of-Financial-En.pdf>) · [Publisher](https://doi.org/10.1016/B978-0-12-386968-5.00016-9).

## Why this matters

Index options combine name volatility with dependence. A dispersion book can remove the diagonal part of index variance, leaving a weighted covariance exposure. A correlation swap instead pays a contractually defined average correlation. Their P&L can differ substantially when single-stock volatilities rise with correlations. Along a single underlying's option surface, the smile carries a different kind of information: strike differences identify terminal pricing probabilities, while a barrier hedge needs the joint evolution of spot and smile before expiry. The chapter connects both issues to implementable price differences and exposes where smooth-market hedges stop being dependable. Several published signs, scales and quote examples require correction for numerical replication.

## Index variance, dispersion and direct correlation

For a locally fixed-weight index, let $w_i$ be weights and $\sigma_i$ volatilities estimated on a common horizon and basis. If returns aggregate linearly, then
$
\sigma_I^2=\sum_i w_i^2\sigma_i^2+
2\sum_{i<j}w_iw_j\sigma_i\sigma_j\rho_{ij}.
$
The variance-consistent average correlation implied by this identity is
$
\rho^{\mathrm{var}}=
\frac{\sigma_I^2-\sum_iw_i^2\sigma_i^2}
{2\sum_{i<j}w_iw_j\sigma_i\sigma_j}.
$
It weights pairs by $w_iw_j\sigma_i\sigma_j$. A swap on simple average pairwise correlation uses $\rho_A=2\sum_{i<j}\rho_{ij}/[n(n-1)]$. The two agree in an equal-weight, equal-volatility setting. In that setting $\sigma_I^2/\sigma_{\mathrm{name}}^2=1/n+(1-1/n)\rho_A$, so the chapter's simple squared ratio is a large-$n$, homogeneous approximation. Concentrated weights, smile-dependent inputs and different variance tenors make that approximation less reliable. A coherent calculation uses a defined constituent roster and matched fixing, annualization, implied variance convention, dividend treatment and observation frequency. If daily index weights drift, simulate the return aggregation consistently with the contract. Fixed shares and log-return aggregation introduce further approximation error in the variance identity.

In swap units, a long correlation swap pays $N(\rho_A-K)$, possibly times an agreed accrual factor. Confirm whether notional is per correlation point or per unit of decimal correlation. The Euro Stoxx 50 example sells correlation at a strike of 40, realizes 30 and uses €10,000 per point. With no extra accrual multiplier in the stated example, the seller receives €100,000. The text line containing 55 and 42 is inconsistent with the preceding data and with its final arithmetic. The caption of Figure 16.1 is a swap cash-flow diagram, and the implied/realized history is Figure 16.2. That latter exhibit spans roughly 1996–2012 and shows plenty of variation, with implied correlation often above realized. The chapter does not supply underlying panel quotes, the exact realized matching calendar, or cost-adjusted backtest returns (pp. 546–551).

For variance swaps measured on a common basis, short one unit of index variance and buy $w_i^2$ units of each name's variance. The variable payout is
$
\sum_i w_i^2 RV_i-RV_I=-2\sum_{i<j}w_iw_j\,RCov_{ij}.
$
The strike terms subtract an analogous initial implied covariance amount. With positive weights and fixed realized marginal volatilities, the position loses if realized correlations rise. A sentence on p. 547 associates this orientation with higher correlation; the later discussion and cash-flow algebra imply the opposite. Scaling by a forecast of the variance denominator can turn it into an approximate correlation exposure. Realized covariance is still $\rho_{ij}\sqrt{RV_i RV_j}$, so changes in the volatility denominator, skew, discrete measurement and weights survive. Option-based dispersion also brings gamma, cross-gamma, vega, rehedging, dividends and corporate actions. For a like-for-like comparison with the swap, record residual dispersion P&L after accounting for the estimated correlation sensitivity. Long correlation is a potential hedge against a common downside shock in the chapter's equity context, and short correlation is an insurance-like carry exposure.

The funding analogy is related. Selling options provides cash today and generally creates negative gamma after delta hedging, potentially financing another asset. The future margin and hedging cash flows depend on realized paths. The price of the option and its associated contingent liabilities should therefore be budgeted together, including jumps, bid–ask and funding costs. The cash inflow is an option premium with risk-bearing obligations (pp. 547–552).

## Local time, butterflies and the priced distribution

For the zero-rate continuous-martingale example write $dS_t=a(t,S_t)dW_t$ under $Q$. If $\sigma(t,S)$ denotes percentage volatility, $a(t,S)=S\sigma(t,S)$. Tanaka's formula for a call gives
$
(S_T-K)^+=(S_0-K)^+
+\int_0^T\mathbf 1_{\{S_t>K\}}\,dS_t+\tfrac12 L_T^K(S),
$
where $L_T^K$ is semimartingale local time. At zero rates the expected stochastic integral is zero when integrable. In the continuous density case the occupation formula then gives
$
C_0(K)-(S_0-K)^+
=\tfrac12\int_0^T a(t,K)^2 f_t(K)\,dt.
$
This depends on the variance rate at the strike and the probability density there at each time. The $1/2$ is essential under this local-time convention. Equations (16.10)–(16.15) switch conventions for absolute versus percentage volatility and the final display drops the half. The initial payoff term is intrinsic value. A stop-loss strategy holding $\mathbf 1_{\{S_t>K\}}$ captures the stochastic-integral term. The remaining local time does not disappear with faster adjustment. For the chapter's exercise with $S_0=K=100$, one year, an 8% rate and 50% realized model volatility, simulate the marked stock, cash account and trading sequence on nested grids. Keep the 30% quoted option volatility distinct from the volatility used to generate paths. Compare payoffs and transaction costs against continuously hedged model benchmarks after accounting for rates. The exercises give suggested trading frequencies of 10, 20, 50, 100 and 500, with 30 paths as an illustrative visualization rather than a precise error estimate (pp. 552–557, 589–590).

The same option price can be represented with spot gamma evaluated at a **fixed** spot along the remaining-maturity dimension, in a zero-rate diffusion. The backward equation gives $C_t=-\frac12 a(t,S)^2 C_{SS}$, where $t$ is calendar time and expiry is fixed. Integrating at $S=S_0$ gives the intrinsic value plus $\frac12\int_0^T a(t,S_0)^2 C_{SS}(t,S_0)\,dt$. This uses the sign of backward theta that yields positive time value for a convex payoff. The priced density relation uses the **strike** derivative $C_{KK}$, and cannot generally substitute for $C_{SS}$ as suggested in (16.46). Calibrated shape conditions or a particular model symmetry would be needed for a further equality. For a standard continuous delta hedge using a reference option formula, a separate Itô calculation gives excess long-option hedged accrual approximately $\tfrac12 S_t^2\Gamma_t(\sigma_{\mathrm{real},t}^2-\sigma_{\mathrm{mark}}^2)dt$ for a fixed-vol mark under consistent cash and financing. Here gamma is evaluated at the evolving spot. Changes in the volatility mark add their own P&L terms (pp. 561–563).

For European calls at fixed $T$ and discount factor $D$, the strike derivatives of $C(K)=D E^T[(S_T-K)^+]$ are $C_K=-D P^T(S_T>K)$ at continuous points and $C_{KK}=D f_T(K)$. The second derivative in distributions also recovers atoms. $P^T$ is the pricing measure associated with the payment horizon when discounting is stochastic. With equal strike gap $h$, the centered butterfly price
$
B(K,h)=C(K-h)-2C(K)+C(K+h)
$
equals $D$ times the expected triangular payoff $(h-|S_T-K|)^+$. Divide by $D h^2$ to approximate a density and by $D h$ to extract a state probability in the book's artificial grid with terminal support precisely at the strikes. Section 16.6 briefly multiplies by $h$ where the latter scaling divides by $h$. For real data fit monotone convex call prices prior to differentiating, verify $-D\le C_K\le0$ and $C_{KK}\ge0$, and check that the inferred distribution and forward are coherent once tails are included. With a narrow strike interval and noisy bid–ask, the butterfly estimator can be fragile. A digital call is the limit of the vertical spread $[C(K)-C(K+h)]/h$. If $C$ is computed from Black–Scholes with a varying smile, its derivative contains both the Black–Scholes strike derivative and $\mathrm{Vega}\,\partial_K\sigma_{\mathrm{imp}}$. Using only the first term prices the digital under a locally flat smile (pp. 558–562, 587).

## Quote extraction and worked diagnostics

Within expiry, choose synchronized quotes, a forward $F$ and a discount factor. Solve $V_{\mathrm{BS}}(F,K,D,\tau,\sigma)=V_{\mathrm{quote}}$ by a bracketed root over implied volatility. Use market no-arbitrage price bounds and quotes from the appropriate option style. For a synthetic European chain combine puts and calls through parity before fitting. Use log-forward moneyness $\log(K/F)$ or the chapter's $K/S$. Record delta conventions when plotting versus delta and solve strikes consistently with whether the quote is spot, forward or premium-adjusted delta. Compare consistent strikes across valuation times and expiries before concluding the smile moved.

Table 16.1 gives OEX January 18, 2002 expiry quotes, $S=589.14$, $r=1.98\%$ and printed time $8/365$. A no-dividend European inversion of the displayed 590 call bid 6.10 gives 18.38%, close to the reported near-ATM 18.5%. The 550 put bid 0.45 yields 27.82% and the 585 put bid 5.00 yields 20.13%. Figure 16.11's discussion references a 400 put that the displayed January table does not include. OEX is American style, and this computation deliberately follows the illustrative no-dividend European convention. The absence of exercise, dividends and forwards from the calculation affects the comparison.

Table 16.2 gives June 21 expiry, with the quote timestamp January 10. The prose uses $152/365$, whereas those calendar dates are 162 days apart. Using the stated $S=589.15$, $r=1.90\%$, $152/365$ and the quoted **asks**, European put inversions on strikes 440, 520, 580 and 600 are roughly 34.8%, 28.9%, 25.2% and 24.4%. The printed put column instead rounds to 26%, 25%, 22% and 21% for the corresponding strikes. The inputs reproduce the direction of skew but do not reproduce its printed levels. Figure 16.15's visible moneyness range and curve also track the call-wing values more closely than the low-strike put grid. The chapter provides no reconciliation for the input or curve discrepancies. The February exercise on pp. 588–589 is a distinct quote panel. Invert put bid and ask separately there and report uncertainty, since small vanilla vega can turn a tight-looking premium spread into a wide volatility interval (pp. 567–580).

The FX quote decomposition uses $\mathrm{RR}=\sigma_{25p}-\sigma_{25c}$ and $\mathrm{BF}_{\Sigma}=\sigma_{25p}+\sigma_{25c}-2\sigma_{\mathrm{ATM}}$. Hence
$
\sigma_{25p}=\sigma_{\mathrm{ATM}}+\tfrac12(\mathrm{BF}_{\Sigma}+\mathrm{RR}),\qquad
\sigma_{25c}=\sigma_{\mathrm{ATM}}+\tfrac12(\mathrm{BF}_{\Sigma}-\mathrm{RR}).
$
Equation (16.63) labels the second output as a put, but its sign identifies the call. Figure 16.14 depicts a half-sum vertical distance, so its graph convention is $\mathrm{BF}_{\Sigma}/2$. Many conventions reverse the RR sign or quote a market strangle with its own premium constraint. Document both. Flat or symmetric quoted volatility does not generally imply zero cash price for unequal-strike equal-absolute-delta options. A premium-neutral risk reversal requires appropriate notionals and strikes (pp. 570–574, 587–588).

## Models, path dependence and replication tests

A CEV diffusion $dS=rSdt+\sigma S^\alpha dW$ with $\alpha<1$ has percentage volatility $\sigma S^{\alpha-1}$ rising toward low spot. A compensated jump model adds $S[(e^J-1)dN-\lambda E^Q(e^J-1)dt]$, so the risk-neutral discounted stock retains the intended drift under integrability. Use log jump parameters, pricing rather than physical intensities, and compute option prices using the Poisson mixture when jump sizes are normal and model coefficients are constant. Compare model-implied European prices then invert them under the same quote convention. The exercise uses $S=K=100$, $\tau=0.5$, $r=8\%$, diffusion volatility 30%, jump intensity 0.3, and log jump mean −2% and SD 5% (confirm the log convention in the model). A stochastic-volatility model has a second shock, with correlation and vol-of-vol affecting the surface. These mechanisms can produce skew alongside liquidity, hedging demand and capital considerations. A cross-section of implied volatilities cannot distinguish causes alone. For maturity experiments hold the strike-coordinate convention fixed. A terminal smile is also distinct from how the implied-volatility surface moves after a spot shock (pp. 574–583, 590).

For a continuously monitored down-and-out call with $H<K$, zero rebate, zero carry and continuous constant-vol dynamics, the semi-static construction uses the vanilla call and a short reflected put at $K^*=H^2/K$. At $S=H$, put–call symmetry gives $P(H,K^*)/C(H,K)=H/K$. The required put notional is $x=K/H=\sqrt{K/K^*}$, given the ratio in (16.91). Equation (16.92) instead writes $K/K^*$. On paths that never hit the barrier, the put expires worthless. On the first hit, liquidate the package. If the call and put skews reprice differently at the hit or the underlying gaps across the barrier, the value on liquidation need not be zero. Test both components under alternative smile dynamics calibrated to the same vanilla slice and include monitoring, dividends, right exercise style, liquidity, and bid–ask. The boundary and cash-flow conditions clarify why a vanilla price fit alone cannot pin down a barrier price. The chapter's numerical option tables and historical quotes demonstrate the sensitivity of these calculations. They provide neither a model validation on held-out exotics nor hedge slippage or returns net of costs (pp. 583–590).
