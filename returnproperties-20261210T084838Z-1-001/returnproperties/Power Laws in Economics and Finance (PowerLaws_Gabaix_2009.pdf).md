# Power Laws in Economics and Finance

Xavier Gabaix (2009), *Annual Review of Economics* 1, 255–293. DOI: 10.1146/annurev.economics.050708.142940. First published online June 4, 2009. This note follows all 39 PDF pages; printed page equals PDF page plus 254. This is a methodological and economic review, not one new backtest. Its empirical estimates come from distinct cited studies, whose data and cleaning protocols are only partially reproduced here.

[Source PDF](<../../Finance/PowerLaws_Gabaix_2009.pdf>)

## Why this matters

Power laws connect economically different objects through a small set of scaling restrictions. Large firms, unusually large returns, and large trades can share mechanisms even though their exponents differ. The useful question is not merely whether a log-log graph looks straight: a theory should explain which quantity follows a tail law, why its exponent has a particular value, and how that value changes when growth, entry, liquidity, or matching changes.

For quantitative finance, the review supplies three especially useful tools. First, random-growth models explain how light-tailed innovations can produce a heavy-tailed stationary distribution. Second, a trading-cost constraint links the size distribution of institutions to trade sizes and return tails. Third, tail estimators require different uncertainty calculations from ordinary regression output. An apparently precise exponent can be statistically unreliable if thresholds, cross-sectional dependence, and volatility clustering are ignored.

The review's distinctive contribution is a unified, mathematically explicit account of these mechanisms and their empirical restrictions. It attributes underlying models to earlier work rather than claiming every mechanism as new. Its strongest prescriptions concern model construction and estimation; it does not establish that any historical exponent is universal at every horizon, market, or threshold.

## Definitions and transformations

Use the survival-tail convention

$
P(S>x)\sim kx^{-\zeta},\qquad \zeta>0.
$

The density, when differentiable, is asymptotically $k\zeta x^{-\zeta-1}$. A density slope of -2.5 therefore means survival exponent 1.5, not 2.5. Zipf's law is the special case $\zeta\approx1$. Lower exponents mean heavier tails. For an untruncated exact Pareto tail, moments of order $p\ge\zeta$ diverge, including the boundary logarithmic divergence. In finite systems or truncated distributions, those literal infinite-moment conclusions no longer apply.

Scaling units does not change the exponent: $\zeta_{aS}=\zeta_S$ for positive constant $a$. A power transformation does: $\zeta_{S^a}=\zeta_S/a$. Under independence and appropriate nonnegative-tail and regular-variation conditions, a finite sum, product, or maximum inherits the smallest exponent, while the minimum's exponent is the sum of the exponents. These are tail-index statements. Equal-exponent products may acquire logarithmic slowly varying factors; signed sums can exhibit cancellations, and dependent minima need not obey the independent rule. The review's compact inheritance formulas should not be used without these qualifications.

Rank-size plots approximate the same survival law: descending order gives rank proportional to size raised to $-\zeta$. This is an order-statistic approximation, not an exact identity for each observed rank. Curvature, truncation, mixtures, and changing definitions can all create departures.

## Random growth: the core tail mechanism

Normalize each unit's size by an aggregate scale or mean so that stationary cross-sectional questions make sense. With large-unit dynamics $S_{t+1}=g_{t+1}S_t$, and growth independent of size in the relevant tail, a stationary survival function must satisfy

$
G(x)=E[G(x/g)].
$

Substituting $G(x)=kx^{-\zeta}$ yields the central exponent equation

$
E[g^\zeta]=1.
$

This is the Champernowne equation. It determines a candidate tail exponent from multiplicative growth; it does not by itself establish existence of a stationary distribution. Pure multiplicative growth lets log-size dispersion grow without bound. Some small-size mechanism, such as additive replenishment, reflection, entry and exit, is needed to stabilize the distribution.

An explicit formulation is the Kesten recursion

$
S_{t+1}=A_{t+1}S_t+B_{t+1}.
$

For positive multipliers, stationarity requires contraction in logarithms, typically $E\log A<0$, with appropriate integrability of additive shocks. A heavy tail can nevertheless arise when $P(A>1)>0$ and a positive root satisfies $E[A^\zeta]=1$. The review states additional moment, nonlattice, and nondegeneracy restrictions: finite $E[A^\zeta\log^+A]$, finite positive $E|B|^\zeta$, nonlattice log multiplier, and a nonconstant affine fixed point. These exclude arithmetic artifacts and trivial deterministic stationary sizes.

Occasional expansions create large units; contraction and replenishment prevent unrestricted dispersion or collapse. The additive shock affects scale and small-size behavior without necessarily changing the tail exponent. If it has a heavier tail than the multiplicative mechanism permits, it cannot be treated as innocuous replenishment. The review conjectures extensions to lower-order nonlinear replenishment but does not prove a general theorem for every such function.

The theorem paragraph's language about convergence in probability should be read carefully. A newly shocked forward recursion generally approaches a stationary **law**, not a time-constant random variable along every sample path. Contracting trajectories driven by the same shocks can coalesce, and a stationary random-series construction exists under the relevant conditions; these are different statements from pathwise disappearance of ongoing randomness.

A practical illustration is ARCH. If $h_{t+1}=b+a\epsilon_t^2h_t$ with standardized innovations, then the variance tail exponent solves $E[(a\epsilon_t^2)^\zeta]=1$. Volatility $\sqrt h$ has exponent $2\zeta$. Returns inherit that exponent when innovation tails are sufficiently thin and the independence/moment conditions hold. Thus Gaussian primitive shocks can coexist with non-Gaussian unconditional return tails. This explains a tail-generating mechanism, not why an empirical return exponent must equal three.

## Continuous-time models and reproducible stationary solutions

For $dS=gS\,dt+vS\,dW$, reflected at $S_{\min}>0$, the stationary forward equation away from the barrier is

$
0=-\partial_x(gxf)+\frac12\partial_{xx}(v^2x^2f).
$

Insert $f(x)=Cx^{-\zeta-1}$. The nonzero integrable exponent satisfies

$
\zeta=1-\frac{2g}{v^2},\qquad
f(x)=\zeta S_{\min}^{\zeta}x^{-\zeta-1},\quad x\ge S_{\min}.
$

A finite mean requires $\zeta>1$, hence negative normalized interior drift. Reflection supplies positive growth to the smallest units, balancing that interior drift. The mean is $\overline S=\zeta S_{\min}/(\zeta-1)$, giving

$
\zeta=\frac{1}{1-S_{\min}/\overline S}.
$

When the friction scale is small relative to the average unit, the exponent approaches one from above. Exact Zipf with an unbounded upper tail has no finite mean, so one cannot simultaneously impose exact exponent one, an unbounded distribution, and ordinary finite-mean normalization. The review's “small frictions” argument is a limiting approximation, not a claim that every normalized random-growth economy has exact Zipf behavior.

For a death rate $d$, immediate reinjection at $S_*$, and proportional diffusion between deaths, tail powers solve

$
\frac12v^2\zeta(\zeta-1)+g\zeta-d=0.
$

There is a positive root $\zeta_+$ governing large sizes and negative root $\zeta_-$ governing small sizes. The density is double Pareto:

$
f(x)=\begin{cases}
C(x/S_*)^{-\zeta_- -1},&x<S_*,\\
C(x/S_*)^{-\zeta_+ -1},&x>S_*,
\end{cases}\qquad
C=\frac{-\zeta_+\zeta_-}{(\zeta_+-\zeta_-)S_*}.
$

When the upper mean exists,

$
\overline S=S_*\frac{-\zeta_+\zeta_-}{(\zeta_+-1)(1-\zeta_-)}.
$

This model makes entry/exit economically explicit. The review obtains an approximately Zipf upper tail as the reinjection scale becomes very small relative to mean size or the death rate becomes small, under its normalized-system balance. Arbitrarily changing death while holding inconsistent aggregate-growth conditions fixed is not that experiment.

Add positive multiplicative jumps $G$ arriving at rate $p$. Outside the birth region, the tail condition becomes

$
0=-d+g\zeta+\frac12v^2\zeta(\zeta-1)+pE[G^\zeta-1].
$

The corresponding forward operator includes $pE[f(x/G)/G-f(x)]$. This yields a directly reconstructible model: specify diffusion, death/rebirth, and jump distributions; solve the positive-root equation; compare that prediction with an estimated tail exponent. Jump moments must exist at the root. The SDE's jump coefficient should be written $G-1$ when $G$ denotes the gross multiplier; the source switches jump notation, so using $G$ as both gross multiplier and additive percentage jump would change the equation.

With size-dependent normalized drift $g(S)$ and proportional variance $v^2(S)$, the local density-slope exponent is

$
\zeta(S)=-\frac{d\log f(S)}{d\log S}-1
=1-\frac{2g(S)}{v^2(S)}+\frac{d\log v^2(S)}{d\log S}.
$

This diagnostic concerns the local **density** slope; with curvature it need not equal the local survival-function elasticity. It links deviations from Gibrat's size-independent growth to departures from a constant power law.

Finite systems create another qualification. With fixed unit count and lower/upper bounds, the mean constraint changes the exponent equation; the large-number and vanishing-friction limits need not commute. Ignoring maximum feasible size can be especially misleading near exponent one.

## Reconstructing a model experiment without inventing a calibration

The review supplies analytical mechanisms rather than a registered simulation experiment. A useful reconstruction can therefore test the mechanism's internal restrictions, but its parameters must be labeled researcher choices. In the positive Kesten case, repeatedly substituting the recursion gives the stationary candidate

$
S_t=B_t+A_tB_{t-1}+A_tA_{t-1}B_{t-2}+\cdots.
$

Negative expected log multiplier makes distant products decay under suitable integrability conditions. This explains why initial size eventually has little effect on the limiting law even though new shocks keep the realized size moving. A simulation should check burn-in sensitivity and multiple initial sizes rather than infer stationarity from a visually stable short run.

For an illustrative lognormal multiplier, write $\log A\sim N(m,s^2)$. Directly evaluating the moment equation gives $E[A^z]=\exp(zm+z^2s^2/2)$, so its nonzero root is $z=-2m/s^2$ when $m<0$. This closed form is an algebraic illustration of the review's exponent equation, not a reported empirical calibration. Increasing multiplier dispersion at fixed negative log drift makes the tail heavier. Changing arithmetic drift while keeping log drift fixed is a different experiment, so drift conventions must be explicit.

For the reflected diffusion, log size above the barrier follows $d\log S=(g-v^2/2)dt+v\,dW$. Its zero-flux stationary log-density is exponential, producing the Pareto size-density after the Jacobian transformation. Numerically, discrete reflection via a maximum operation approximates continuous reflection only as the time step shrinks. Compare simulated tail exponents with $1-2g/v^2$, check probability mass near the boundary, and refine the time step. The review gives no time step, burn-in, sample count, random seed, or preferred discretization because it does not report this particular simulation.

The birth/death version offers a different check: generate independent exponential lifetimes, reset size to the injection level at death, and evolve proportional diffusion between deaths. Estimate upper and lower tails separately and compare with the two roots of the quadratic. Pooling the two sides into one rank regression would suppress the model's central double-Pareto distinction. An imposed upper cap changes both mean and tail behavior and must be reported.

These experiments validate an implementation of a mechanism. They do not validate that cities, funds, or returns satisfy its assumptions. For that, estimate growth's dependence on size, examine entry and exit, and test whether the predicted size-trade or matching relations hold independently of the tail fit. The review's critique of Simon's variance prediction illustrates why auxiliary dynamic restrictions can be more discriminating than one good exponent estimate.

## Alternative mechanisms: entry, matching, and optimization

Steindl's model with entry growing at rate $n$ and incumbent size at rate $g$ produces $\zeta=n/g$. It generates a power law without explaining exponent one unless those rates coincide. Simon's preferential-attachment model gives $\zeta=1/(1-p)$ when new arrivals start a unit with probability $p$ and otherwise join proportionally to existing size. Small $p$ approaches Zipf, but the model predicts growth-rate variance proportional to inverse size and strong growth in unit counts. Those additional implications, not the fitted exponent alone, distinguish it from proportional shocks to whole units.

The superstar matching model pairs firms with managers. Let firm rank $n$ have size $S(n)=An^{-\alpha}$, manager talent decline with rank with $T'(n)=-Bn^{\beta-1}$, and talent create firm value $CS^\gamma T$. A firm maximizes that contribution less the manager's wage. Positive assortative matching yields

$
w'(n)=CS(n)^\gamma T'(n).
$

With reservation wage zero at rank $N$ and $\alpha\gamma>\beta$,

$
w(n)=\frac{A^\gamma BC}{\alpha\gamma-\beta}
\left[n^{-(\alpha\gamma-\beta)}-N^{-(\alpha\gamma-\beta)}\right].
$

For the highest ranks, the first term dominates. With a fixed-rank reference firm $S_*$,

$
w(n)\propto S_*^{\beta/\alpha}S(n)^{\gamma-\beta/\alpha}.
$

Cross-sectional wage elasticity is $\gamma-\beta/\alpha$; proportional growth of all large firms instead scales wages with elasticity $\gamma$. These are distinct predictions. Bounded differences in top talent can generate very large wage differences when paired with sufficiently large firms. Extreme-value theory motivates approximately power-law talent spacings, including slowly varying corrections; talent itself need not have an unbounded Pareto distribution.

The empirical CEO size-pay elasticity is typically 0.2–0.4, roughly one third. The model accommodates it but the review explicitly leaves a deeper explanation of that particular number open. Calibrating talent curvature to match one third is not an independent prediction of one third.

Optimization also propagates scaling. In the cash-inventory example, minimize $Mi/2+cE/M$, with annual expenditure $E$, interest rate $i$, and fixed withdrawal cost $c$. The optimum $M=\sqrt{2cE/i}$ has expenditure elasticity one half and interest elasticity minus one half. This shows how competing homogeneous cost functions generate exponents, rather than explaining a distributional tail from scratch. Similar scaling restrictions constrain utility and incentives; balanced-growth arguments favor CRRA forms under the maintained constant-interest requirement.

## Financial exponents and the institutional-trading mechanism

The review distinguishes older, well-supported size regularities from more recently proposed financial laws. Its quantitative evidence includes:

| Object and study design described in the review | Reported exponent or slope |
|---|---|
| 135 US metropolitan areas, 1991 statistical abstract | Rank-size slope -1.005, $R^2=0.986$; rank-half correction gives exponent about 1.05 |
| US census firms by employees, 1997 | Density slope -2.059, corresponding to survival exponent 1.059 |
| 1,000 large US stocks, TAQ 1994–1995, 15-minute returns, about 12 million observations | Absolute-return survival exponent $3.1\pm0.1$ over roughly 2–80 standardized-return units |
| CRSP daily returns, 1962–1998, capitalization groups normalized by volatility | Negative-tail exponent $2.70\pm0.10$, positive-tail $2.96\pm0.09$ |
| Trading volume evidence surveyed | Survival exponent $1.53\pm0.07$; cross-market trade-size estimate approximately $1.5\pm0.1$ |

These are reported estimates with the source studies' stated uncertainty, not new estimates made for this note. The review does not supply raw panels, every trade filter, return-adjustment convention, or threshold-selection protocol needed to regenerate all of them. Quoted tiny standard errors may omit dependence.

For returns, normalize stock by stock using sample mean and standard deviation before pooling. For volume, the reviewed work uses a first-moment absolute-deviation scale because a genuine exponent near 1.5 implies infinite variance in the ideal asymptotic distribution. Mean-volume normalization and standard-deviation normalization are not interchangeable. The trade-size examples include NYSE 1994–1995, 30 Paris stocks in 1995–1999 with roughly 35 million records, and 250 London stocks in 2001. Transaction-size tails and total-volume-per-time-interval tails should remain separate empirical objects even when estimated exponents are similar.

A return survival exponent near three is compatible with finite variance but problematic third and higher absolute moments under an exact unbounded law. It is outside the non-Gaussian stable-law range of exponents below two. That observation does not make returns Gaussian or guarantee stable risk estimates. The central part of aggregated finite-variance returns can become more Gaussian while extreme tails retain their power-law character over fixed aggregation horizons.

The institutional mechanism starts with fund sizes having survival exponent $\zeta_S$. A trade of size $q$ produces relative impact $kq^\eta$. Its dollar impact cost is $kq^{1+\eta}$. A fund trades as much as its fixed-fraction-of-assets cost constraint permits:

$
kq^{1+\eta}\propto S,\qquad
q\propto S^{1/(1+\eta)},\qquad
|\Delta p|\propto S^{\eta/(1+\eta)}.
$

Transforming tails gives

$
\zeta_q=(1+\eta)\zeta_S,\qquad
\zeta_r=(1+1/\eta)\zeta_S.
$

With Zipf fund sizes and square-root impact, $\zeta_S=1$ and $\eta=1/2$, the predictions are $\zeta_q=3/2$ and $\zeta_r=3$. This simultaneously links three observables instead of fitting return tails alone. The review notes that direct microdata tests of the fund-size/trade-size implications remain to be done. The theory is a possible impulse mechanism, not a complete model of crisis propagation, feedback, endogenous liquidity, or every observed price movement.

A separate spread relation is relative spread proportional to daily volatility divided by the square root of daily trade count. It follows heuristically from accumulating independent signed trade-price increments. Correlated order flow or changing impact can alter that argument, so it is a scaling benchmark rather than a universal execution-cost formula.

## Tail estimation, tests, and reconstruction choices

Sort positive tail magnitudes $S_{(1)}\ge\cdots\ge S_{(n)}$, where the last observation sets the threshold. Equation (45) estimates the survival exponent directly:

$
\widehat\zeta_H=\frac{n-2}{\sum_{i=1}^{n-1}\log(S_{(i)}/S_{(n)})},\qquad
\widehat{SE}\approx\frac{\widehat\zeta_H}{\sqrt{n-3}}.
$

This is the review's finite-sample adjustment under ideal Pareto sampling. It differs from the frequently reported Hill estimator of the reciprocal tail index. Under the exact independent model, log ratios lead to a gamma-distributed sum, explaining the $n-2$ bias correction. Threshold count and estimator convention must be stated together.

The alternative regression is

$
\log(i-1/2)=a-\widehat\zeta_{OLS}\log S_{(i)}+\epsilon_i,
\qquad SE\approx\widehat\zeta_{OLS}\sqrt{2/n}.
$

Ranking makes residuals dependent, so ordinary regression software's standard error is inappropriate. In the 135-city example, the naive quoted slope uncertainty is about 0.01, whereas the appropriate approximation is $1.005\sqrt{2/135}\approx0.12$. A high log-log $R^2$ does not supply corresponding precision about the tail exponent.

The curvature test centers a quadratic term so it is sample-orthogonal to log size. With $x=\log S$ and $s_*=\operatorname{Cov}(x^2,x)/(2\operatorname{Var}(x))$, estimate

$
\log(i-1/2)=a-\widehat\zeta x_i+\widehat q(x_i-s_*)^2+\epsilon_i.
$

The stated rejection condition is $|\widehat q/\widehat\zeta^2|>1.95/\sqrt{2n}$. Centering preserves the fitted linear slope when adding curvature. This test's reference distribution inherits ideal sampling assumptions; it is not automatically dependence-robust for clustered financial extremes.

A reproducible application should specify the economic unit, survival-versus-density convention, positive/negative-tail treatment, sampling interval, scale normalization, threshold and upper truncation, and sample dates. Compare estimates across plausible thresholds and both estimators. Report how clustering and common shocks affect uncertainty; the review acknowledges that nominal independent-sample errors can be much too small and does not provide one universally accepted correction. A dependence-aware resampling scheme would be an additional implementation choice, not a method already executed in this source.

The threshold problem is left open: the review describes visual choices and top-percentile rules but does not designate an optimal universal cutoff. It also recognizes lognormal competitors and finite-support effects. A nearly straight tail segment supports a useful approximation, not a proof of an exact law over the entire distribution.

## Limitations and research implications

The scope is broad: city definitions can change conclusions, listed-firm samples need not represent all businesses, and income/wealth exponents differ from firm-size exponents. Administrative-city data may fit lognormal distributions even where other agglomeration definitions fit Zipf. Reported wealth tails around 1.5 and income tails around 1.5–3 are historical survey summaries, with cross-country comparability limitations.

The review intentionally favors mechanisms that explain robust exponents without delicate parameter tuning. However, random growth alone gives an exponent equation, not a fixed numerical exponent; normalization, boundary economics, and entry matter. Matching yields pay-size relations without fully explaining their coefficient. Institutional trading links exponents but relies on fund-size and impact assumptions and leaves propagation unresolved. These are productive restrictions for future tests, not completed causal explanations.

For a quantitative researcher, the main payoff is a disciplined chain: define the tail object, derive the exponent from a mechanism, measure auxiliary predictions independently, and quantify threshold and dependence sensitivity. Power-law reasoning can expose hidden concentration and extreme-event exposure, but an exponent alone does not determine portfolio loss probabilities, capacity, expected returns, or a complete risk-management policy.
