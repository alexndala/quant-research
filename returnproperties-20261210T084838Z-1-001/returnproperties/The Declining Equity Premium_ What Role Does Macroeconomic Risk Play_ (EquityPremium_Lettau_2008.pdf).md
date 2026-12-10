# The Declining Equity Premium: What Role Does Macroeconomic Risk Play?

Martin Lettau, Sydney C. Ludvigson, and Jessica A. Wachter. *Review of Financial Studies* 21(4), 2008, pp. 1653–1687; online April 12, 2007. DOI: 10.1093/rfs/hhm020. [Local source PDF](<../../Finance/EquityPremium_Lettau_2008.pdf>). The complete 35-page article and its data appendix were inspected. An [author-hosted numerical appendix dated February 22, 2006](https://static1.squarespace.com/static/54397369e4b0446f66937a73/t/565b3e30e4b0a63eb2cee326/1448820272198/NumAppendix.pdf) was also read in full. That appendix predates publication; its learning-model equations match the article, while its cointegration extension is not the article's baseline. References below identify printed article pages or appendix equations.

## Why this matters

A fall in fundamental risk can raise valuations even when investors remain rational and expected future returns decline. This paper asks whether the exceptionally high U.S. equity valuation ratios of the late 1990s can partly reflect the Great Moderation: a persistent reduction in consumption-growth volatility. Its distinctive mechanism combines a latent volatility regime with Bayesian learning. Investors do not instantly observe that macroeconomic risk has fallen; confidence accumulates from consumption observations, producing a multiyear repricing rather than a single discontinuous valuation jump.

The mechanism also separates economic risk from equity-return volatility. Lower consumption volatility need not lower stock-return volatility while investors are uncertain about the regime. Valuations are particularly sensitive to small changes in confidence near the low-risk state. A calm economy can consequently coexist with a volatile equity market.

The quantitative conclusion is conditional. With the estimated volatility-state transition probabilities, the model explains only about 12–20% of the reported valuation increase, depending on dividend leverage. Near-permanent volatility changes explain much more. Weak statistical identification of persistence therefore becomes a large valuation uncertainty. The paper is not an out-of-sample test that the equity premium permanently declined, nor a recommendation to extrapolate the 1990s into a contemporary investment forecast.

## Data and the empirical question

The principal quarterly sample is 1952:Q1–2002:Q4. Consumption is total personal consumption expenditures, seasonally adjusted at annual rates, in chain-weighted 1996 dollars, from the Bureau of Economic Analysis. It includes more than nondurables and services. The authors choose this broad series partly because its volatility decline occurs by the early 1990s, when most macroeconomic series had also moderated. It is an imperfect observable proxy for endowment consumption in the theoretical economy.

Consumption is converted to per capita terms. The population measure is constructed by dividing real total disposable income by real per capita disposable income. Real returns use the corresponding implicit chain-type consumption price deflator, with 1996 equal to 100. The aggregate valuation series is the CRSP value-weighted market price-dividend ratio, constructed as in Campbell (2003). An earnings-price comparison uses Robert Shiller's data. The source does not provide a frozen data vintage, a machine-readable replication package, or all the underlying CRSP construction code in the PDF. Current revised BEA series should not be assumed to reproduce its estimates exactly.

Figures 1–2 summarize low-frequency co-movement. Nonoverlapping five-year consumption-growth standard deviations are plotted against average log dividend-price and earnings-price ratios. The plotted series are demeaned and standardized for comparison. The reported correlation between consumption volatility and the five-year average log dividend-price ratio is 0.72. These are a small number of low-frequency observations, not 204 independent quarterly correlation observations. Replacing the within-window average valuation ratio with its midpoint or endpoint reportedly gives a similar pattern.

The extended historical illustration uses quarterly GDP from 1877:Q1–2002:Q3, based on Balke–Gordon and updated through Ray Fair's site. Figure 3 plots nonoverlapping decade-level GDP-growth volatility and average dividend yields from 1880 to 2000. The authors caution that prewar macroeconomic measurement exaggerates volatility and is inconsistent across periods. This illustration supports qualitative co-movement; it is not the sample used to calibrate the main model. International evidence for ten countries is discussed but delegated to the working-paper version rather than presented as an estimated international pricing model here.

No stock selection, portfolio turnover, trading lag, transaction-cost schedule, or security-level exclusion rule is part of this research design. The empirical exercise estimates an aggregate macro process, then maps its inferred states through an equilibrium pricing model. Adding a trading backtest would be a separate study.

## Structural breaks: reported evidence and uncertainty

Table 1, printed p. 1663, reports two different break tests. The consumption-variance test is a Quandt likelihood-ratio test implemented following Stock–Watson, allowing a change in conditional-mean autoregressive parameters. The QLR statistic is 14.34, with $p=0.0034$. The estimated variance break is 1992:Q1. The table's 67% interval is 1991:Q3–1994:Q3; nearby prose ends it at 1994:Q4. This is an internal source inconsistency, so the table is retained as the numerical reference. These are 67%, not 95%, intervals: the source explains that the break estimator's heavy-tailed distribution makes conventional 95% intervals uninformatively wide.

The valuation test is Bai–Perron's single-break test in the mean of the log price-dividend ratio, with inference robust to heteroskedasticity and serial correlation. Its supF statistic is 33.85, $p<0.01$. The estimated break date is 1995:Q1 and its 90% interval is 1994:Q1–1999:Q3. The text reports price-dividend means of 28.22 before and 66.69 after the break. The later valuation break is consistent with delayed learning after a macro volatility change, but the temporal ordering alone does not identify that causal mechanism.

Both break dates are ex post whole-sample estimates. They cannot be used as if investors knew the break date in real time. The model therefore replaces a deterministic dated break with latent regimes and filtered probabilities. A further qualification remains: its parameters are themselves estimated using the complete historical sample, even when a probability at date $t$ conditions only on observations through $t$.

## The four-state consumption process

Let $g_t=\log(C_t/C_{t-1})$. Equations (1) and (4) specify

$
g_t=\mu(S_t)+\sigma(V_t)z_t,\qquad z_t\sim N(0,1).
$

There are two mean states, $\mu_h$ and $\mu_l$, and two volatility states, $\sigma_h$ and $\sigma_l$. The latent mean and volatility chains transition independently. This gives four joint states, for example $(h,h),(h,l),(l,h),(l,l)$. Independent primitive chains do not imply independent posterior probabilities after observing the same consumption realization. Nor does this specification imply that unconditional consumption volatility is independent of the mean regime: uncertain switches between high and low means contribute additional variance.

A clear implementation convention is to define a column-stochastic matrix $T$ by $T_{ij}=\Pr(s_{t+1}=i\mid s_t=j)$. Form it as the Kronecker product of the mean and volatility transition matrices, using the same state ordering everywhere. The source uses an equivalent block construction. Off-diagonal subscripts in its surrounding prose are easy to transpose, so a replicator should verify that each column sums to one and that the stated diagonal persistence probabilities are preserved.

Table 2 reports the following maximum-likelihood estimates. Means are quarterly percentage growth rates; variances are squared percentage-point units.

| Parameter | Estimate | Standard error |
|---|---:|---:|
| High mean $\mu_h$ | 0.623 | 0.064 |
| Low mean $\mu_l$ | -0.323 | 0.335 |
| High residual variance $\sigma_h^2$ | 0.556 | 0.091 |
| Low residual variance $\sigma_l^2$ | 0.163 | 0.050 |
| High-mean persistence | 0.966 | 0.022 |
| Low-mean persistence | 0.794 | 0.109 |
| High-volatility persistence | 0.994 | 0.008 |
| Low-volatility persistence | 0.991 | 0.012 |

Convert the means to decimal log growth by dividing by 100 and standard deviations by taking square roots of the reported variances and dividing by 100. The residual standard deviations are approximately 0.746% and 0.404% per quarter. The latter is about 46% lower. Treating 0.556 and 0.163 as standard deviations would materially miscalibrate risk.

The expected duration of a Markov state with diagonal probability $p$ is $1/(1-p)$ quarters. Using the rounded table gives about 29.4 quarters for the high mean, 4.85 for the low mean, 166.7 for high volatility, and 111.1 for low volatility. The article's prose variously refers to roughly 33 quarters for the expansion, 125 quarters for low volatility, and over 40 years elsewhere. Those values do not all follow from the rounded entries. Duration arithmetic should be recomputed from the exact fitted probabilities, if available; the robust conclusion is much greater persistence in volatility than in cyclical means.

## Filtering and estimation

Let $q_t$ denote the predicted four-state probability vector for $s_t$ conditional on observations through $t-1$. For the realized consumption growth, calculate each Gaussian density

$
\ell_{t,j}=\frac{1}{\sigma_j}\phi\left(\frac{g_t-\mu_j}{\sigma_j}\right).
$

The likelihood contribution is $a_t=\sum_jq_{t,j}\ell_{t,j}$; filtered probabilities are $\tilde q_{t,j}=q_{t,j}\ell_{t,j}/a_t$, and the next prediction is $q_{t+1}=T\tilde q_t$. Maximize $\sum_t\log a_t$ over means, positive variances, and valid transition probabilities. Label constraints distinguish high from low states. The PDF does not specify optimization starts, exact stopping tolerances, or filter initialization. Those choices must be disclosed in a fresh implementation, and multiple starts are prudent because mixture likelihoods need not be globally concave.

The economic model uses next-period predicted joint probabilities, the article's $\hat\xi_{t+1\mid t}$. Marginal probability of low volatility is the sum over its two associated mean states; high-mean probability similarly sums over volatility states. Figure 4 shows low-volatility confidence rising from near zero at the beginning of the 1990s to near one over approximately six years. The mean-state probability continues to fluctuate much more frequently.

Filtering is distinct from smoothing. A smoothed probability using later observations would introduce additional hindsight. Even the correctly filtered historical path here uses full-sample estimated parameters, so it is a conditional historical reconstruction rather than a rolling real-time forecasting experiment. The distinction matters if the model is later repurposed for allocation.

## Preferences, dividends, and the pricing kernel

The representative consumer has Epstein–Zin–Weil recursive preferences:

$
U_t=\left\{(1-\delta)C_t^{(1-\gamma)/\alpha}+\delta\left(E_tU_{t+1}^{1-\gamma}\right)^{1/\alpha}\right\}^{\alpha/(1-\gamma)},\qquad \alpha=\frac{1-\gamma}{1-1/\psi}.
$

Here $\gamma$ is relative risk aversion and $\psi$ the intertemporal elasticity of substitution. Separating these parameters is essential. A power-utility illustration motivates the question, but is not the quantitative model that generates the main valuation results.

Equity dividends are $D_t=C_t^\lambda$, so $\Delta\log D_t=\lambda g_t$. With $\lambda>1$, equity is a levered consumption claim. Consequently $\sigma(\Delta\log D)=\lambda\sigma(g)$, not the reversed proportionality printed once on p. 1668. This is an exact consequence of the model specification. It deliberately abstracts from idiosyncratic dividend innovations and changing payout policy.

For a consumption-wealth return $R_{w,t+1}$, the stochastic discount factor is

$
M_{t+1}=\delta^\alpha\exp\left(-\frac{\alpha}{\psi}g_{t+1}\right)R_{w,t+1}^{\alpha-1}.
$

Every asset satisfies $E_t[M_{t+1}R_{t+1}]=1$, and the one-quarter real risk-free gross return is $R^f_{t+1}=1/E_tM_{t+1}$. With ex-dividend wealth-consumption ratio $F_C(q)$,

$
R_{w,t+1}=e^{g_{t+1}}\frac{F_C(q')+1}{F_C(q)}.
$

The equity gross return is $R_{D,t+1}=e^{\lambda g_{t+1}}[F_D(q')+1]/F_D(q)$, where $F_D$ is the price-dividend ratio. Posterior updating maps the current predictive belief $q$ and next consumption realization into $q'$. Both price-ratio functions depend on the full joint probability vector, not just one marginal volatility probability.

## Solving the equilibrium and measuring long-horizon returns

The pricing equation is $F_D(q)=E_q[M(q,g)(F_D(q')+1)e^{\lambda g}]$. Set $\lambda=1$ for the consumption claim. Given the kernel above, the consumption equation can be written

$
F_C(q)^\alpha=\delta^\alpha E_q\left[e^{\alpha(1-1/\psi)g}(F_C(q')+1)^\alpha\right].
$

A reconstruction first solves this nonlinear fixed point over a grid on the four-state probability simplex. Conditional expectations mix four state-conditional Gaussian integrals with weights $q_j$. At each integration node, update beliefs using the same likelihood filter and interpolate the next ratio. Once $F_C$ is known, the dividend equation is a linear pricing equation in future $F_D$. Enforce positive ratios and examine Euler-equation residuals and grid convergence. These equations follow directly from the article's Euler condition and kernel; the retrieved appendix confirms this order of solution. Neither source reports a grid density, interpolation rule, quadrature order, or convergence tolerance sufficient to reproduce the original numerical implementation byte for byte.

One useful check is the absorbing-state limit. With known, fixed Gaussian consumption parameters, define $K=\delta\exp[(1-1/\psi)\mu+\alpha(1-1/\psi)^2\sigma^2/2]$. The constant consumption ratio is $K/(1-K)$ when $K<1$. This expression follows by substituting a constant ratio into the previous equation. The article reports checking its numerical solution against the analytical no-switching limit by making regime persistence arbitrarily close to one. Failure of this check suggests a probability-orientation, growth-unit, or exponent error before it suggests an economic anomaly.

Return moments require integrating the logarithm of the gross equity return, not taking the log of its expectation. Quarterly conditional standard deviation is annualized by multiplying by two. Long-horizon expected log returns and rolled-bill log returns are propagated with the belief-state transition operator. For $H$ quarters, annualized expected log premium is $4/H$ times the sum of the expected quarterly log-return differences. The main article uses 100 years, hence $H=400$. This is not a one-year arithmetic expected excess return and not the excess of expected terminal wealth levels. Calling it “unconditional” is informal: it remains conditional on today's belief, but averages far into the future.

## Calibration and mechanisms

The mean and variance parameters and mean-regime persistence come from Table 2. Risk aversion is set to 30 and IES to 1.5. The main dividend leverage is 4.5, with 3.0 as a sensitivity. Historical annual dividend-growth volatility of 12.2% versus consumption-growth volatility of 1.52% would suggest leverage around eight; the lower chosen value acknowledges dividend variation outside the one-shock model.

There are material printed calibration inconsistencies. Section 2.2 first gives $\delta=0.9925$, whereas Table 3 and Figures 5–8 use $\delta=0.996$. The figure specification is the relevant one for reproducing those graphs. The text calls $p^\sigma_{hh}=p^\sigma_{ll}=0.9999$ the baseline, but later refers to the 0.99999 table row as its benchmark. Numerical claims should therefore be tied to a specific table row rather than a generic “baseline.” In Table 3's caption, a fixed value of 30 refers to $\gamma$, not the row-varying leverage parameter.

Why must IES exceed one? Lower consumption risk reduces the required equity premium, raising price. But it also lowers precautionary saving and raises the equilibrium risk-free rate, lowering price. Because log consumption growth is modeled, lower variance additionally lowers mean dividend growth in levels through Jensen's inequality. For $\gamma>1$, $\psi>1$ lets the first channel dominate. The sign of the valuation effect is consequently a preference-dependent result, not an unconditional discount-rate identity.

Learning creates convexity. Moving from zero toward some probability of low volatility reduces anticipated risk but increases uncertainty about which regime prevails. Near certainty of low volatility, a small adverse belief revision both raises expected risk and adds regime uncertainty, strongly lowering valuation. Figure 5's visually verified endpoints for log price-dividend ratios are approximately 3.34–3.90 in the low-mean case and 3.54–4.11 in the high-mean case as low-volatility confidence rises. Nearby prose gives different numerical endpoints; the plotted labels should not be silently mixed with that prose.

## Quantitative results and what they establish

Table 3 supplies the most useful transparent sensitivity analysis. All returns below are annualized percentages, and the long-horizon premium is the paper's 100-year log-return measure.

| Leverage | Volatility persistence | $P/D$ 1990:Q1 | $P/D$ 2002:Q4 | Reported boom explained | Premium, initial → final |
|---:|---|---:|---:|---:|---:|
| 4.5 | Structural break | 32.33 | 65.07 | 118% | 10.05 → 8.50 |
| 4.5 | 0.99999 | 32.72 | 51.48 | 89% | 10.05 → 8.82 |
| 4.5 | 0.99990 | 32.76 | 49.08 | 77% | 10.08 → 8.98 |
| 4.5 | 0.99900 | 33.20 | 43.40 | 48% | 10.11 → 9.41 |
| 4.5 | Estimated transitions | 35.12 | 39.71 | 20% | 10.04 → 9.84 |
| 3.0 | Structural break | 39.61 | 64.06 | 104% | 6.93 → 5.48 |
| 3.0 | 0.99999 | 40.03 | 54.11 | 54% | 6.60 → 5.72 |
| 3.0 | 0.99990 | 40.04 | 52.29 | 51% | 6.62 → 5.83 |
| 3.0 | 0.99900 | 40.39 | 48.00 | 29% | 6.64 → 6.14 |
| 3.0 | Estimated transitions | 42.07 | 45.42 | 12% | 6.59 → 6.45 |

The “boom explained” percentages are reproduced as reported. Several are not obtained by dividing the displayed change in price-dividend levels by the prose's stated data increase from approximately 30 to 58.44. Some align more closely with changes in log ratios. The source does not resolve the discrepancy consistently. A replication should calculate both level-change and log-change shares from the exact empirical series and state the chosen denominator; it should not present all these printed percentages as independently verified arithmetic.

The economically decisive comparison survives that ambiguity: estimated transition probabilities produce much smaller repricing than nearly absorbing volatility regimes. A quarterly persistence of 0.9999 implies expected duration of 2,500 years under the geometric-duration formula; 0.99999 implies 25,000 years. These numbers are arithmetic consequences of the specification, illustrating how close these scenarios are to permanence. A confidence interval containing one is not evidence that such durations are precisely estimated. Figure 9 shows why the issue is difficult: the likelihood is quite flat near the high-persistence region.

Figure 6 captures much of the persistent rise in valuations but not the full late-1990s overshoot or earlier high-frequency valuation cycles. Figure 7 shows a long-run premium decline of a little under two percentage points peak to trough in its chosen specification. Figure 8 has no corresponding secular collapse in conditional equity volatility; learning sustains substantial return uncertainty during the shift. That result explains why flat or higher observed stock volatility need not refute declining consumption risk within this model.

Additional reported implications are a real risk-free mean of 1.44% annually and standard deviation of 0.35%; much less change in the unlevered wealth-consumption ratio than in equity's price-dividend ratio; and a small negative real-bond term premium, approximately -1.0% before versus -1.25% after the shift. These are model outputs conditional on the chosen calibration. The source notes that ex post bill-return volatility includes inflation surprises and therefore is not directly the same object as volatility of the ex ante real short rate.

## Replication limits and research interpretation

The narrow contribution is an equilibrium account of slow repricing after a persistent reduction in macro risk. The estimated consumption process supplies evidence independent of stock-price fitting for a volatility decline. However, risk aversion and leverage are calibrated with aggregate financial moments in mind, and persistence is varied within a statistically broad range to assess valuation consequences. “No asset data enter the filtered probability path” should not be stretched into “no financial data informed any model choice.”

The article abstracts from heterogeneous participation, habits, changing taxes, intangible capital, and other candidate explanations for the 1990s. Its dividend power law imposes perfect conditional dependence on consumption shocks and does not independently reproduce the short-run cash-flow process. Working-paper cointegration robustness is referenced, but it should not be substituted for this model without changing state dynamics and redoing the solution.

Reimplementation is feasible at the level of equations, data definitions, and numerical operators described above. Exact numerical reproduction remains limited by missing original data vintages and solver settings, and by the explicit calibration and reporting discrepancies. None should be filled with invented settings. An independent researcher should retain the paper's central sensitivity result: a long-lived risk reduction can strongly raise multiples while lowering future expected returns, but the magnitude depends far more on beliefs about permanence than a simple observation of a few calm years establishes.
