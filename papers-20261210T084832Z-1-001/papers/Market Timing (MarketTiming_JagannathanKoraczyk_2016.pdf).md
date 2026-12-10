# Market Timing

Ravi Jagannathan and Robert A. Korajczyk, May 16, 2016 draft, forthcoming in *Portfolio Construction, Measurement, and Efficiency: Essays in Honor of Jack Treynor*, edited by John Guerard, Jr. [Source PDF](<../../Finance/MarketTiming_JagannathanKoraczyk_2016.pdf>). This is a 27-page conceptual review, including references and an event-driven hedge-fund illustration. It synthesizes prior models and evidence rather than introducing a new large-sample empirical test. References below use physical PDF pages; printed text pagination is generally one less after the title page.

## Why this matters

A fund can display positive measured market timing without predicting market returns. Buying options, dynamically reproducing an option-like exposure, holding a benchmark with embedded nonlinearities, or rebalancing more frequently than the observer measures returns can all generate apparent timing. Conversely, an apparently attractive selection alpha can compensate for selling market crash insurance. The correct evaluation question is how much the entire payoff is worth relative to accessible passive alternatives, rather than whether one regression coefficient has a favorable sign.

The review organizes this identification problem around manager behavior, information, and the investor's opportunity set. Its main implication is that selection and timing are useful accounting components but do not always identify separate abilities. Joint valuation can remain informative even when the components are partly or entirely spurious. Publicly predictable risk premiums introduce a second distinction: changing exposure with public information is not the same as forecasting market innovations unavailable to other investors.

For a reproducible performance study, the benchmark assets, investor's valuation model, return-observation interval, manager's rebalance interval, and information set must therefore be specified together. A quadratic regression alone cannot supply those economic assumptions.

## Linear performance measures and their limits

Let $R_{i,t}=r_{i,t}-r_{f,t}$ denote asset excess return, and $R_{m,t}$ market excess return. The single-factor setup begins with

$
R_{i,t}=E[R_{i,t}]+\beta_{i,m}\delta_{m,t}+u_{i,t},
\qquad \delta_{m,t}=R_{m,t}-E[R_{m,t}].
$

Under the CAPM pricing restriction $E[R_i]=\beta_{i,m}E[R_m]$, this becomes $R_{i,t}=\beta_{i,m}R_{m,t}+u_{i,t}$. A manager with private information about idiosyncratic returns can overweight favorable residual forecasts and generate a fund relationship

$
R_{p,t}=\alpha_p+\beta_{p,m}R_{m,t}+\epsilon_{p,t}.
$

The intercept is Jensen's alpha in this representation. It measures abnormal return in the specified linear benchmark model; it does not inherently isolate information quality from aggressiveness. Levering a fund by a factor of 1.5 at the risk-free rate multiplies both its alpha and beta by 1.5 without improving the information used to construct its risky holdings.

The chapter uses the beta-scaled measure $T_p=\alpha_p/\beta_{p,m}$ to illustrate an aggressiveness adjustment. The scaling removes that simple leverage effect when beta is nonzero and exposure scales proportionally. It is not a general measure for zero-beta funds, funds with state-dependent betas, or arbitrary nonlinear payoffs. The review explicitly uses the CAPM to simplify exposition and allows multifactor generalizations, but the economic meaning of abnormal performance still depends on the benchmark.

The Treynor–Black discussion connects positive alpha to active allocation. With uncorrelated fund residuals, the active portfolio's relative weights are proportional to $\alpha_i/\sigma_{\epsilon_i}^2$. Correlated residuals require their covariance matrix, rather than independent inverse-variance weights. The chapter's scalar active-versus-market expression is a simplified exposition, not a complete unconstrained allocation formula for arbitrary active beta, budget constraints, leverage limits, and covariance. Its broader point is that marginal performance valuation is insufficient to determine a large optimal allocation: investing substantially changes the investor's overall risk exposure and marginal utility.

## Quadratic timing: model and identification

A successful timer increases market exposure when future market returns are favorable and decreases it when they are unfavorable. Treynor–Mazuy approximates the resulting convex relation by

$
R_{p,t}=a_p+b_pR_{m,t}+c_pR_{m,t}^2+\epsilon_{p,t}.
$

In an appropriate model, $a_p$ captures selection and $c_p>0$ indicates market timing. The economic model is needed to justify that interpretation. Nonlinearity by itself does not prove skill, and $c_p$ depends on how market returns are scaled. Converting returns from decimals to percentage units changes its numerical value, so cross-study coefficient comparisons require a common convention.

The behavior model on PDF pp. 10–12 assumes a normally distributed market shock $\Delta_t$ and a noisy private signal $s_{t-1}=\Delta_t+\eta_t$, where signal noise is independent and normal. Signal reliability is

$
\lambda=\frac{\sigma_\Delta^2}{\sigma_\Delta^2+\sigma_\eta^2}.
$

Conditional expected shock is $\lambda s_{t-1}$. With quadratic preferences or the stated constant-risk-tolerance framework, market exposure is linear in the signal:

$
\beta_{p,t}=\bar\beta_p+\theta\lambda s_{t-1},
\qquad
\theta=\frac{1}{a\operatorname{Var}(\Delta_t\mid s_{t-1})},
$

where $a$ is risk aversion and $\bar\beta_p=\theta E[R_m]$ in the simplified formulation. The original page image is important here: the scaling is reciprocal risk aversion times conditional variance, rather than their product as damaged text extraction can suggest.

Substituting the signal-driven beta into fund returns produces

$
R_{p,t}=\alpha_p^S+\theta E[R_m](1-\lambda)R_{m,t}
+\theta\lambda R_{m,t}^2+v_{p,t}.
$

The composite error includes a term proportional to $R_{m,t}\eta_t$, so it is conditionally heteroskedastic. The quadratic intercept can be associated with selection and the curvature coefficient with $\theta\lambda$ under these maintained assumptions. The linear coefficient is $(1-\lambda)\bar\beta_p$, so it is not the average beta when timing information is informative.

This is a joint restriction on signal structure, investor preferences, primitive-asset returns, and manager response. A manager with a different objective, nonlinear position limits, derivatives, or a different signal distribution need not generate the same functional form or coefficient interpretation. The chapter's equations are explanatory models rather than a claim that all real funds optimize this way.

## Why a linear alpha can misvalue timing

A linear regression of a convex fund payoff on market returns uses a projection beta, not necessarily the fund's average ex ante exposure. Let $\mu=E[R_m]$, $\sigma_m$ its standard deviation, and $\mathrm{Sk}_m$ its skewness. In the chapter's noisy-signal model,

$
\beta_{\mathrm{OLS}}=\theta(1+\lambda)\mu
+\theta\lambda\sigma_m\mathrm{Sk}_m.
$

The expected linear-regression alpha is

$
E[\hat\alpha_{\mathrm{Jensen}}]
=\alpha_p^S+\theta\lambda(\sigma_m^2-\mu^2)
-\theta\lambda\sigma_m\mu\mathrm{Sk}_m.
$

Thus timing skill can increase or decrease the measured linear intercept relative to selection alpha, depending on market moments. A positive curvature coefficient does not translate into a fixed additive alpha correction independent of the market distribution.

The numerical example uses normally distributed market returns with mean 0.10 and standard deviation 0.20 in the same period units. The timing term becomes $\theta\lambda\times0.03$ because $0.20^2-0.10^2=0.03$. It illustrates the algebra; the chapter does not estimate those parameters for an actual fund or supply an inference interval for this example.

Even if primitive returns are normal, the managed payoff need not be. Multiplying a signal-dependent beta by market return creates product and squared terms. Mean–variance reasoning applied to the fund without recognizing its induced skewness can therefore assign the wrong value to its insurance-like features.

## Piecewise timing and option valuation

The Henriksson–Merton formulation assumes the manager switches between two exposure levels depending on a signal about the sign of the future market excess return. The source's equation (19) uses the negative-return hinge:

$
R_{p,t}=\alpha_p^S+\beta^U R_{m,t}
+\beta^{U-D}\max(0,-R_{m,t})+\epsilon_{p,t}.
$

For positive market returns, the slope is $\beta^U$. For negative returns, the slope is $\beta^U-\beta^{U-D}$, hence $\beta^{U-D}=\beta^U-\beta^D$. Successful timing corresponds to a positive difference: exposure is higher in favorable states and lower in unfavorable states. This sign convention matters. Replacing the hinge with $\max(0,R_m)$ without changing the baseline beta would reverse the interpretation of the coefficient.

The hinge is an option payoff. Under the relevant assumptions, favorable switching generates the economic equivalent of free index options, or protective puts through parity, and its value should be measured using an appropriate option price, net of manager fees. A curvature coefficient alone is a quantity of a particular payoff, not its dollar or present-value contribution.

The option example on PDF pp. 14–15 demonstrates pseudo timing explicitly. Suppose the manager simply buys a one-period European call on a dividend-reinvested total-return index worth $V_t$, with strike $V_t(1+r_f)$ and premium $C_t$. Its excess return is

$
R^{\mathrm{call}}_{t+1}
=\frac{V_t}{C_t}\max(R_{m,t+1},0)-(1+r_f).
$

Since $\max(R,0)=R+\max(-R,0)$, this fits the hinge regression exactly with $\beta^U=\beta^{U-D}=V_t/C_t$ and $\alpha^S=-(1+r_f)$. There is positive measured timing and negative measured selection despite no forecasting ability. The negative present value of the intercept is one unit, and the value attributed to the put-like timing term offsets it under the specified parity relation. The net value added is zero before fees.

The one-for-one offset is special to this strike and normalization; it is not a universal numerical identity for every option portfolio. The general lesson is that timing and selection must be valued jointly. A manager can also hold assets with embedded nonlinear exposures without explicitly buying listed options. The chapter cites equally weighted versus value-weighted equity benchmarks as an example where a passive portfolio can generate misleading measured components.

## Empirical evidence reported in the review

Treynor–Mazuy's historical study examined 57 mutual funds with ten complete years of returns. Only one had a significantly positive quadratic timing coefficient at the stated 5% level, and that fund's selection estimate was negative. The chapter notes survivor conditioning and the possibility of chance discoveries. This is a report of the earlier study, not a new replication, and the chapter does not supply fund identities, complete dates, cost conventions, or original estimation code.

Henriksson's study of 116 open-end funds had a negative average timing coefficient and 62% negative individual coefficients. The chapter discusses related findings for bond and hedge funds, with exceptions. Such negative coefficients can reflect exposure structure, observation frequency, or public-information effects as well as poor forecasts; the review's purpose is precisely to prevent an automatic bad-skill interpretation.

Its own illustrative figure uses monthly Credit Suisse Event Driven Hedge Fund Index and S&P 500 excess returns from January 1994–August 2009. The fitted hinge model has monthly intercept $0.0087$, reported as 10.44% annualized by multiplying by 12, with $t=5.35$; up-market beta $0.08$, $t=1.80$; and up-minus-down beta $-0.26$, $t=-3.54$. Thus the implied down-market beta is about $0.34$, exceeding the up-market value by $0.26$.

This is an insurance-selling shape: small favorable-state exposure and much larger downside exposure, accompanied by a high intercept. It is consistent with earning compensation for bearing adverse market states. It does not establish a manager's causal forecasting skill, a tradable 10.44% compounded net alpha, or the economic value of tail protection. The annualized intercept is a regression scaling, not a compounded strategy return.

The figure caption points to the wrong equation number, and the text extraction loses some minus signs; the page image and negative $t$ statistic support the $-0.26$ coefficient. The chapter does not specify the risk-free series, gross-versus-net index treatment, missing-month filters, exact regression-error estimator, lag choice, or robustness to other factors. The illustration can be reconstructed conceptually, but its reported standard errors cannot be reproduced uniquely from this source.

## Observation frequency and artificial timing

A manager may rebalance daily while an evaluator observes monthly fund returns. The resulting monthly payoff can be nonlinear even when the daily policy has no forecasting edge. The review's two-period chartist sets exposure as a linear function of the previous market shock. Each subperiod gross fund return includes a term of the form

$
1+r_f+(b_1+b_2\Delta_{t-1})(\mu+\Delta_t).
$

Multiplying two successive subperiod gross returns introduces products involving adjacent shocks, including squared terms after aggregation. If $b_2>0$, the measured lower-frequency payoff can load positively on a squared aggregate-market-return regressor despite no genuine forecast of the next innovation. The printed expression is a gross-return product; a net-return implementation must subtract one and an excess-return implementation must also treat cash consistently.

The diagnostic is to use higher-frequency benchmark returns even when fund returns are only available at the lower frequency. In the example, the chartist's aggregated return relates differently to early and late subperiod squared shocks, whereas genuine timing under the comparison model affects both. This does not make every asymmetry a universal test: its validity depends on the hypothesized trading rule and signal structure.

The source contains an unfinished sentence introducing an alternative procedure by Ferson, Henry, and Kisgen. It therefore does not provide a complete specification for that alternative. A summary should not manufacture missing steps. The clear methodological requirement is to model the mismatch between trading and observation intervals before interpreting convexity as timing ability.

## Contingent-claim evaluation of total value

The Glosten–Jagannathan framework approximates the managed payoff using a benchmark return and a set of option-like basis functions:

$
R_{p,t}\approx a+bR_{m,t}+\sum_{j=1}^J g_j\max(R_{m,t}-K_j,0)+e_t.
$

The point is to price the fitted payoff with accessible benchmark and option claims, rather than value its linear projection alone. The maintained economic assumption is that the evaluating investor's marginal utility can be represented by a time-invariant function of a selected set of asset-class returns. The chapter explains the extension and its relation to earlier timing models, but its notation switches between total and excess returns and between coefficients in the displayed value formula.

A consistent reconstruction should fix one convention. If the fitted terminal payoff is decomposed into cash, benchmark, and explicitly specified option payoffs, apply the corresponding present-value price to each component in the same units. Then compare the resulting replicating value with the fund investment and fees. The source does not provide a universal ready-to-use strike grid, regularization, option-price dataset, or approximation-error bound for any desired fund. Choosing too few hinges can miss tail exposures; choosing many without enough observations can overfit. Those are implications of the approximation problem rather than new empirical findings in the chapter.

This framework can reveal total value even when selection and timing are not separately identifiable. For a passive option purchase, the favorable nonlinear component and unfavorable funding component offset. For genuine superior information, the total payoff can be more valuable than the accessible replicating alternatives. Whether it is more valuable to a particular investor also depends on that investor's state-dependent marginal utility and starting portfolio.

## Conditioning on public information

Write a market return's deviation from its unconditional mean as an innovation plus a changing publicly conditional risk premium:

$
R_{m,t}-E[R_m]
=\left(R_{m,t}-E[R_{m,t}\mid Z_{t-1}]\right)
+\left(E[R_{m,t}\mid Z_{t-1}]-E[R_m]\right).
$

Responding to the second component can generate timing-like behavior without superior private information. Ferson–Schadt conditions the benchmark relation on lagged public variables $Z_{t-1}$, assumes conditional residual orthogonality, and approximates beta as linear in centered instruments $z_{t-1}=Z_{t-1}-E[Z]$.

The resulting conditional quadratic model is

$
R_{p,t}=\alpha_p^S+b_pR_{m,t}
+B_p'z_{t-1}R_{m,t}+\gamma_pR_{m,t}^2+\epsilon_{p,t}.
$

The interaction terms capture public-information-driven beta changes; the quadratic term is intended to capture remaining private timing under the maintained behavior assumptions. A conditional hinge variant uses an indicator for market return exceeding its conditional expected return and adds instrument interactions with the relevant hinge term. The chapter gives that equation but not a full conditional-mean estimator or a universally optimal instrument set.

The reviewed Ferson–Schadt sample contains 67 mutual funds with monthly data during 1968–1990. Instruments include dividend yield, short-term interest rate, Treasury yield-curve slope, and corporate-bond yield spread. The chapter reports that average unconditional selection alpha is negative, average conditional selection alpha is approximately zero, and the apparent perverse timing largely disappears after conditioning. These are evidence from the cited study, not an independently reconstructed sample in this chapter.

Fund flows provide a mechanism for residual anomalies: cash arriving before high-return periods can temporarily reduce beta if deployment is delayed. This can make exposure negatively associated with publicly predictable premiums even without deliberately pessimistic market forecasts. The review contrasts pension-fund evidence, where flows and conditional-versus-unconditional effects can differ. Neither mechanism identifies all observed fund behavior without additional holdings and flow data.

## Holdings-based attribution and reconstruction limits

When portfolio weights are observed at date $t$, the review defines next-period timing relative to market weights by

$
\mathrm{Timing}_{j,t}=\sum_i(w_{i,t}^j-w_{i,t}^m)\beta_{i,t}R_{m,t+1}
=(\beta_{p,t}^j-1)R_{m,t+1}.
$

The identity presumes compatible universe coverage and that the benchmark's weighted beta is one. Selection is

$
\mathrm{Selection}_{j,t}=\sum_i(w_{i,t}^j-w_{i,t}^m)
(R_{i,t+1}-\beta_{i,t}R_{m,t+1}).
$

Predetermined weights and betas must be paired with subsequent returns to avoid look-ahead. The discussed empirical design relates these measures to an NBER recession indicator and controls including age, size, expenses, turnover, flows, loads, fees, and style. The reviewed finding is that some of the same managers show better timing in recessions and better selection in expansions. The chapter does not restate the full holdings sample, beta-estimation window, delisting treatment, lag conventions, or inference implementation; exact replication requires the underlying study.

Holdings reduce uncertainty about actual exposure but do not automatically reveal trades occurring between reports. A return-based evaluation should therefore report linear, nonlinear, and public-information-conditioned specifications alongside evidence on derivative use and observation frequency where available. Its objective is coherent total valuation under explicit assumptions. The review's contribution is that framework and the mechanisms that make naive component labels unreliable, not a new universal estimate of how many managers possess timing skill.
