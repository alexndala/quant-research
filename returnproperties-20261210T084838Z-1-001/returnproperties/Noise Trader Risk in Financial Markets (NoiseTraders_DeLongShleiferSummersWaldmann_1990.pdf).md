# Noise Trader Risk in Financial Markets

J. Bradford De Long, Andrei Shleifer, Lawrence H. Summers and Robert J. Waldmann. *Journal of Political Economy* 98(4), August 1990, pp. 703–738. The paper derives a stationary asset-market equilibrium with mistaken investors, examines their returns and utility, and adds a model of selection by imitation. The page citations below are journal page numbers. [Source PDF](<../../Finance/NoiseTraders_DeLongShleiferSummersWaldmann_1990.pdf>) · [Publisher and DOI](https://www.journals.uchicago.edu/doi/10.1086/261703)

## Why this matters

A trader can know that two assets have equal cash flows and still face a genuine risk on their price spread. The arbitrageur in this model must unwind when the next generation arrives. Its beliefs can move the spread against the arbitrageur before the position is closed. The same resale risk can create a premium for holding the mispriced asset and permit the traders who create the risk to earn higher average returns. Their higher returns can coexist with lower utility than that of rational traders. For research on contrarian strategies, the separate quantities to estimate are the current discount, the horizon on which it tends to close, and the dispersion of the future exit spread. [Source PDF, pp. 704–707 and 710–717](<../../Finance/NoiseTraders_DeLongShleiferSummersWaldmann_1990.pdf>)

## Economic environment and market clearing

Time is discrete. Each generation has two periods of life. Young households have exogenous income and buy assets, while old households sell their holdings and consume the proceeds. There are no bequests from which to derive cumulative relative wealth. The safe asset is elastically supplied at price 1, pays dividend $r>0$ and has gross return $1+r$. A second asset has fixed unit supply and pays the identical dividend. Its price is $p_t$. When its cash flows can be discounted at the safe rate its fundamental value is 1. Trade is frictionless and the two investor types can take positive or negative positions.

A share $\mu$ of the young are noise traders. At date $t$ they overestimate the expected resale price by $\rho_t$, where $\rho_t\sim N(m,s^2)$ independently over time in the basic model. Negative draws describe pessimism. The parameter $m$ is the average bias, while $s^2$ is the uncertainty about the next cohort's beliefs. Rational investors observe the current state and know the process. Both groups agree on conditional variance $v_t=\operatorname{Var}_t(p_{t+1})$, and both have exponential utility $-\exp(-2\gamma W)$ in terminal wealth. Using $2\gamma$ as the absolute risk-aversion coefficient makes the normal certainty equivalent $E[W]-\gamma\operatorname{Var}(W)$.

The excess dollar payoff per unit relative to financing that unit in the safe asset is $x_{t+1}=r+p_{t+1}-(1+r)p_t$. The first order condition for the rational position $q_t^i$ is $E_t[x_{t+1}]-2\gamma q_t^i v_t=0$. The noise trader substitutes $E_t[x_{t+1}]+\rho_t$ for the expected excess payoff. Solve the two demands and use $\mu q_t^n+(1-\mu)q_t^i=1$ to obtain

$
q_t^i=\frac{E_t[x_{t+1}]}{2\gamma v_t},\qquad
q_t^n=q_t^i+\frac{\rho_t}{2\gamma v_t},\qquad
(1+r)p_t=r+E_t[p_{t+1}]+\mu\rho_t-2\gamma v_t.
$

Write $p_t=\bar p+b(\rho_t-m)$ under stationarity. Then $E_t[p_{t+1}]=\bar p$ in the independent-beliefs case, so comparison of coefficients gives $b=\mu/(1+r)$ and $v_t=v=b^2s^2$. Substitution yields equations (11) and (12) in the paper.

$
p_t=1+\frac{\mu(\rho_t-m)}{1+r}+\frac{\mu m}{r}
-\frac{2\gamma\mu^2s^2}{r(1+r)^2}.
$

Fluctuating optimism moves the current price. Average optimism increases the mean price and risk aversion discounts it for next-period price variance. When $m=0$, expected sentiment is neutral and the discount persists. Scaling $\mu$ increases the variance quadratically and determines how much pressure the rational investors can absorb. As $\mu$ approaches zero the price converges to 1, but the demand functions can become singular. Exact absence of the noise traders gives the fundamental benchmark. A risky-asset state in which both types can place unlimited bets and disagree in the absence of resale or dividend variance creates the singular limit in the demand equations.

The maintained equilibrium is stationary with a continuing succession of cohorts. The authors restrict attention to this equilibrium and discuss how other primitives for noise trader demand affect uniqueness. A terminal date at which the claim must collapse to the same value as the safe asset eliminates the resale-variance source at that date and can unravel the basic disagreement equilibrium backward. The paper's fundamental-dividend-risk extension gives a distinct mechanism to sustain finite positions. Across many assets the same pricing argument needs nondiversifiable noise risk. Uncorrelated security-specific noise that can be diversified away does not supply the modeled premium. [Source PDF, pp. 706–713 and 732–734](<../../Finance/NoiseTraders_DeLongShleiferSummersWaldmann_1990.pdf>)

## What makes the less accurate traders earn more?

For equal initial wealth, the one-period difference in realized terminal payoffs is $D_{t+1}=(q_t^n-q_t^i)x_{t+1}$. It is measured in wealth units, before dividing by an initial wealth to report a percentage. From clearing, the expected payoff of the risky asset is $2\gamma v-\mu\rho_t$. Therefore

$
E_t[D_{t+1}]=\rho_t-\frac{\mu\rho_t^2}{2\gamma v},\qquad
E[D_{t+1}]=m-\frac{(1+r)^2(m^2+s^2)}{2\gamma\mu s^2}.
$

The first term rewards average bullishness because it raises the position in an asset compensated for resale risk. The part of the subtraction proportional to $m^2$ arises through the average purchase price. The part proportional to $s^2$ arises because the noisy traders hold more after a positive belief shock has already made the asset expensive. The denominator captures how increased risk makes rational traders less willing to take the opposite side. Holding the other quantities fixed, this makes the price-pressure and market-timing losses smaller when measured per dollar of aggressive tilt. The different effects are the key testable pieces of the model.

Let $A=2\gamma\mu s^2/(1+r)^2$. A positive expected wealth difference requires $Am>m^2+s^2$ and thus $m>0$. With $s$ fixed, the advantage is concave in average optimism and reaches its maximum at $m=A/2$. A nonempty winning interval requires $A>2s$, and its endpoints are the two roots of $m^2-Am+s^2=0$. This derivation also verifies the article's necessary average-discount condition. When the gap is positive, $m<A$, so $\bar p=1+\mu(m-A)/r<1$. The reverse implication requires more. A discount can coexist with a negative relative payoff, such as when $m=0$.

To audit the magnitudes, use an illustrative set $r=0.05$, $\mu=0.5$, $\gamma=125$, $s=0.02$ and $m=0.02$. Then $A\approx0.04535$, $\bar p\approx0.7465$ and $E[D]\approx0.00236$ per cohort member at equal endowments. With the same risk inputs and $m=0$, the mean price is about 0.5465 and the relative payoff is negative. These examples illustrate the algebra in arbitrary wealth units and are independent of the historical evidence discussed in the paper.

The rational investor's position maximizes true conditional utility. Its conditional certainty-equivalent advantage is $\gamma v(q_t^n-q_t^i)^2=\rho_t^2/(4\gamma v)$. Averaging the conditional compensation across belief states gives $(1+r)^2(1+m^2/s^2)/(4\gamma\mu^2)$, as in equation (19). The average of conditional cash equivalents has a specific meaning. It does not convert the difference in unconditional exponential utilities into a unique cash payment on its own. A trader can earn more on average while requiring compensation state by state to prefer the risk of the chosen portfolios. The distribution of relative wealth over many investment periods is also different from this one-cohort expectation.

There is no additional productive output in the fixed-supply baseline. A thought experiment starts from the price of 1 and announces the unexpected permanent arrival of the noisy cohort. In the parameter region with average underpricing, old holders experience a loss when the price drops. The lower acquisition price benefits later buyers. The authors note that endogenous capital supply can overturn the welfare gain for rational traders in this fixed-resource thought experiment. [Source PDF, pp. 712–718](<../../Finance/NoiseTraders_DeLongShleiferSummersWaldmann_1990.pdf>)

## Selection through imitation

Let $R_t^n-R_t^i$ be the realized payoff difference observed at time $t$ on the preceding cohort's portfolio. The imitation rule adjusts the share of the next cohort by the realized gap times a small parameter $\zeta$, clipped to $[0,1]$. In the timing of equation (20), $\mu_{t+1}=\operatorname{clip}(\mu_t+\zeta(R_t^n-R_t^i),0,1)$. For price formation the tractable limiting case fixes $\mu$ over the one-period trade and treats changes in $\mu$ as slow. The resulting return gap in equation (22) increases with $\mu$. A root

$
\mu^\star=\frac{(1+r)^2(m^2+s^2)}{2\gamma m s^2}
$

in $(0,1)$ is a locally unstable boundary for the expected direction of change. Below the root, rational traders more readily offset a small constituency and win converts on average. Above it, price risk limits their willingness to take the opposite side, and the noise traders attract converts. This is a drift comparison and individual realized paths can move against it.

Introduce an independent mean-zero dividend shock with variance $v_\epsilon>0$. In the same slow-imitation limit, substitute $v_\mu=\mu^2s^2/(1+r)^2+v_\epsilon$ for one-period total payoff variance. Then

$
E[D\mid\mu]=m-\frac{\mu(m^2+s^2)}
 {2\gamma\bigl(v_\epsilon+\mu^2s^2/(1+r)^2\bigr)}.
$

This makes the limit of expected relative payoff near zero equal to $m$. Because rational investors can no longer trade very large amounts at vanishing variance, a few optimistic noise traders bear part of the genuine dividend risk. The roots of $E[D\mid\mu]=0$ now come from a quadratic. For $m>0$ and a strict root inside the feasible interval, the drift changes from positive to negative at the smaller root and from negative to positive at the larger root if both are feasible. If the discriminant is negative, the drift is positive throughout. The printed Proposition treats the limiting steady-state expected noise-trader share when there is at least one real root in $[0,1]$, under the stated pricing and imitation law. Its proof is referenced in a separate appendix available from the authors. The source PDF contains the proposition but does not include that appendix.

Under selection on realized exponential utility rather than realized payoffs, the advantage belongs to rational investors on average. The limiting steady-state share approaches zero in the model's utility-imitation version. In either version new generations have exogenous income and reselect their strategy. The different result from the two imitation rules shows that demand growth under past-return chasing depends on what entrants measure. The model does not derive wealth accumulation under dynastic inheritance. It also allows a positive flow of new noisy investors as a separate exogenous mechanism. [Source PDF, pp. 718–724](<../../Finance/NoiseTraders_DeLongShleiferSummersWaldmann_1990.pdf>)

## Persistence, applications and numerical checks

For $\rho_{t+1}-m=\phi(\rho_t-m)+\eta_{t+1}$ with $|\phi|<1$, comparing state coefficients in the pricing recursion gives $b=\mu/(1+r-\phi)$. The conditional resale-price variance is $b^2\operatorname{Var}(\eta)$ and the unconditional price variance is $b^2\operatorname{Var}(\eta)/(1-\phi^2)$. Retain the conditional quantity for investor demand and for the mean-price discount. The expected change in the transitory price component $z_t=b(\rho_t-m)$ is $(\phi-1)z_t$. A larger persistent deviation can resolve slowly while creating enough risk over a shorter holding period to deter a large contrarian bet. Compare simulations at a fixed innovation variance and at a fixed stationary belief variance, since persistence affects those designs differently.

The paper relates the same mechanism to aggregate excess volatility, term-structure predictability, the equity premium and closed-end fund discounts. In the closed-end example, a trader buys the fund and shorts the underlying portfolio. A spread can widen before liquidation even though cash-flow exposure is matched. The relevant additional risk must be common across funds or related to other systematic risk. The model predicts co-moving discounts, issuance during optimistic conditions and narrower discounts when an open-ending or liquidation announcement shortens the exposure horizon. Fees, tax liabilities and other aggregation differences can also affect measured deviations from NAV. The historic episodes and studies cited here illustrate predicted patterns. They are separate from an estimated structural test or a net strategy backtest.

For a direct replication, choose $r,\gamma,\mu,m,s$ and generate the IID or AR(1) state first. Compute $p_t$, payoff, both risky holdings, and realized terminal wealth after assigning the residual budget to the safe asset. Check market clearing row by row and verify that the simulated average price, both price variances and payoff gap match their analytic values. If adding imitation, use lagged realized relative performance, monitor the mass near both boundaries, and run multiple starting shares and progressively smaller $\zeta$. Flag the exact zero-share singularity in the no-dividend-risk specification. Check that long-horizon simulations mix before interpreting stationary shares. Unbounded Gaussian draws can produce negative prices or consumption in the baseline. The printed paper references a working-paper example with positivity, and a bounded alternative requires re-solving the pricing relation if it changes the certainty-equivalent or conditional variance.

An investor with a credible means to hold both sides indefinitely can offset the identical cash flows forever. Finite lifetimes, redemption and risk limits affect the exit date. Testing the mechanism empirically therefore requires dated information about positions, holding conditions and exposure to co-moving demand. Price reversals alone could reflect a change in fundamental discount rates, measurement error or liquidity. Match realized exits to the horizon in the model and evaluate the return distribution conditional on spreads widening as well as narrowing. [Source PDF, pp. 724–736](<../../Finance/NoiseTraders_DeLongShleiferSummersWaldmann_1990.pdf>)
