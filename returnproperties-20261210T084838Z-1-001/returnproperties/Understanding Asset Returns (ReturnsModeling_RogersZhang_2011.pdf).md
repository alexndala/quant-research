# Understanding Asset Returns

L. C. G. Rogers and Liang Zhang, September 15, 2011 manuscript, first version July 2008; the title page says the final version appears in *Mathematics and Financial Economics*. [Source PDF](<../../Finance/ReturnsModeling_RogersZhang_2011.pdf>), 24 pages. This note concerns the supplied manuscript, including all nine parameter/allocation tables. Page and equation references use the PDF's numbering.

## Why this matters

A return model can have almost no serial correlation in signed returns while volatility remains strongly predictable. The paper makes this separation explicit with a hidden regime that changes higher moments but leaves conditional mean log return fixed. Replacing Gaussian emissions with hyperbolic distributions then helps fit the unconditional shape, while a separate calibration penalty forces the model to reproduce absolute-return autocovariances.

The innovative component is the combination of equal regime means, non-Gaussian emissions, an autocovariance-fitting penalty and a common hidden state for five international indices. It is a tractable description of selected stylized facts. Its portfolio and option-pricing sections require additional qualifications: the multi-asset dependence assumption is restrictive, the claimed CRRA myopia is not generally valid, and the stated risk-neutral mean shift fails the stock martingale condition.

## Data and scope of the fit

The study uses 5,016 daily observations from January 1, 1990 through December 31, 2009 for S&P 500, FTSE, DAX, Nikkei and CAC40. Non-US indices are converted to US currency using daily exchange rates before comparison and fitting. This means their fitted dynamics include currency effects, not just domestic equity-market returns. The paper does not provide a data vendor, exact index variants, dividend treatment, holiday synchronization, stale-price handling, exchange-rate fixing times or a downloadable aligned panel.

The sample choice is explained through German/Japanese economic history and availability; China is excluded for lack of comparable data. There is no train/test split or reported rolling out-of-sample exercise. Most results are in-sample likelihood, marginal goodness of fit and moment matching. A separate chart shows 200-day averages of realized quadratic variation for 29 S&P 500 stocks over July 2000–July 2010; stock selection and underlying intraday sampling are not fully specified. That chart motivates common volatility, not a separate five-index model validation.

## Hidden-state model and equal-mean result

Let $\xi_n\in\{1,2\}$ be an ergodic Markov chain with row transition matrix

$
P=\begin{pmatrix}p_{11}&1-p_{11}\\1-p_{22}&p_{22}\end{pmatrix},\qquad
\pi P=\pi.
$

Conditional on the state, day-$n$ log return is drawn from distribution $F_i$, independently across dates given the whole state path. Emission sequences are independent of the chain. Set their means equal: $E[r_n\mid\xi_n=i]=\mu$ for both states.

For $k>0$, conditional independence gives $E[r_nr_{n+k}\mid\xi_n,\xi_{n+k}]=\mu^2$. Averaging yields $\operatorname{Cov}(r_n,r_{n+k})=0$, assuming the required moments exist. This is Proposition 1, and it extends to more than two states. It is stronger than finding an insignificant sample autocorrelation, but it does not imply independent returns: both observations can depend on persistent volatility states.

Equal **location parameters** guarantee equal means for symmetric emissions. For asymmetric generalized-hyperbolic emissions the actual mean includes a skewness contribution, so different locations may be needed to enforce the same mean. The article gives that mean in equation (2.12). A reproducing implementation must constrain means, not merely reuse identical symbols for location.

## Absolute-return dependence and its limits

Let $v_i=E_i[|r-\mu|]$ and $a_i(q)=E_i[|r-\mu|^q]$. The paper expresses lagged absolute-return moments through $P^k$. For a two-state stationary chain, a useful explicit reconstruction is

$
\operatorname{Cov}(|r_n-\mu|^q,|r_{n+k}-\mu|^q)
=\pi_1\pi_2[a_1(q)-a_2(q)]^2\lambda^k,
\quad\lambda=p_{11}+p_{22}-1.
$

Its autocorrelation divides by the unconditional variance of $|r-\mu|^q$, requiring the $2q$ moment. The formula separates persistence $\lambda^k$ from amplitude determined by emission moments. A hidden regime can therefore create serial dependence in absolute returns despite zero covariance in signed returns.

All positive powers share the same geometric lag decay in this two-state construction; their amplitudes differ. A finite-state model does not produce genuine asymptotic power-law long memory. The authors acknowledge that slow geometric and polynomial decays can look similar over the fitted horizon. The model's success over 50 lags is not proof that it matches arbitrarily long memory.

The Taylor effect is highest autocorrelation near absolute-return power one rather than power two. The paper computes theoretical correlations for powers 0.2, 0.3, …, 2.0 and lags through 50. The plotted maximum is between 0.8 and 1.2, a numerical near-one result rather than a theorem that exactly one is uniquely optimal for every lag or parameter set.

## Emission distributions and reproducible parameterization

The paper investigates generalized hyperbolic and related families, eventually comparing symmetric variance-gamma, symmetric hyperbolic, symmetric generalized hyperbolic and asymmetric hyperbolic emissions. Gaussian mixtures are considered but do not match the desired features as well in the authors' exploratory process. A preference for a closed-form characteristic function partly reflects intended option-pricing applications.

For the preferred symmetric hyperbolic distribution, equation (2.7) simplifies to

$
f(x;\alpha,\delta,\mu)=\frac{\exp[-\alpha\sqrt{\delta^2+(x-\mu)^2}]}{2\delta K_1(\alpha\delta)},\qquad\alpha>0,\;\delta>0,
$

where $K_1$ is a modified Bessel function of the second kind. This explicit simplification is a reconstruction of the source's generalized formula. Here $\mu$ is both location and mean. The tails are exponential, approximately a constant times $e^{-\alpha|x|}$, not exact Pareto tails. The paper starts from Pareto-like empirical descriptions but does not reproduce a cubic asymptotic return law with these preferred emissions.

A univariate two-state symmetric-hyperbolic fit has seven parameters: two transition probabilities, two $\alpha$s, two $\delta$s and one common $\mu$. The five-index common-chain version has two shared transition parameters and five emission parameters per index, or 27 parameters. Independent chains would use 35. Stable evaluation needs scaled Bessel functions or log densities when parameter products are large; the article gives no numerical-library convention or convergence tolerance.

## Penalized likelihood: what is actually optimized

For one index, define $D(r)=\operatorname{diag}(f_1(r),f_2(r))$. The stationary-start likelihood is

$
\ell=\log\{\pi D(r_1)P D(r_2)\cdots P D(r_T)\mathbf1\}.
$

A scaled forward recursion avoids underflow: update predictive/filter probabilities and sum log normalizing constants instead of multiplying thousands of small densities directly. This is an implementation reconstruction; the source prints the matrix product but does not state the optimizer, starting values, multistart strategy or label-identification convention.

Ordinary likelihood produces a poor absolute-return autocovariance fit in Figure 2. The authors therefore maximize

$
\ell-A\sum_{k=0}^{50}(\hat c_k-c_k(\theta))^2,
$

and for the shared chain sum this penalty across the five indices. The notation alternates ACF/autocovariance language, but the objective and figure scales concern **autocovariances**, not automatically unitless correlations. They use $A=10^{11}$ and 50 lags throughout the reported comparisons. Returns must remain in decimal units: multiplying returns by 100 multiplies autocovariances by $10^4$ and their squared errors by $10^8$, changing the effective penalty unless $A$ is adjusted.

The penalty is a chosen moment-fitting objective, not an out-of-sample scoring rule or AIC. Its scale is not selected through a reported validation scheme, and it is not weighted by a full covariance matrix of empirical autocovariance estimates. In-sample agreement of those same moments is partly designed into the fit. Figure 3 improves the S&P fit substantially; Figure 4 shows similar agreement when the state is shared across indices.

For the common-state model, the daily emission likelihood in state $i$ is the product of five marginal densities. This assumes **conditional independence across indices**, not just a shared regime. Because each index's state means are constant, it implies zero contemporaneous signed cross-covariance between distinct indices as well as zero lagged signed covariance. It can generate co-movement of absolute returns, but cannot reproduce ordinary positive equity-return correlation under that specification. The paper reports marginal KS and volatility-moment fits rather than a full cross-return covariance validation. This is particularly material for its portfolio example.

## Preferred common-chain estimates

Table 4 reports $p_{11}=0.989014$, $p_{22}=0.997316$ and the following parameters, with state 1 the higher-volatility regime:

| Parameter | S&P 500 | FTSE | DAX | Nikkei | CAC40 |
|---|---:|---:|---:|---:|---:|
| $\alpha_1$ | 99.3756 | 91.1722 | 75.0741 | 76.4510 | 73.9903 |
| $\alpha_2$ | 228.9119 | 298.2663 | 207.8281 | 145.5122 | 263.6378 |
| $\delta_1$ | 0.036723 | 0.032127 | 0.043078 | 0.040359 | 0.035098 |
| $\delta_2$ | 0.006044 | 0.014666 | 0.017798 | 0.015606 | 0.024547 |
| Common state mean $\mu_j$ | 0.000471 | 0.000571 | 0.000724 | 0.000025 | 0.000562 |
| Reported KS probability | 0.590283 | 0.785565 | 0.890691 | 0.531141 | 0.436961 |

“Common state mean” means equal across the two states **for each index**, not equal across indices. The reported log likelihood is 74,385.057; this is labeled likelihood in the table but is on the log scale used by the estimation equation, not a probability.

The transition estimates imply mean sojourn lengths about 91 days in state 1 and 373 in state 2, stationary state-1 probability about 19.6%, and $\lambda=0.98633$. These are calculations from rounded table entries, not additional estimates. The absolute-return covariance half-life is about 50 trading days. Regime labels may be swapped without changing likelihood, so an implementation should order states by an emission volatility measure before comparing parameters.

Symmetric variance-gamma with a common chain reports log likelihood 74,375.673 and $p_{11}=0.989361$, $p_{22}=0.997056$. The more flexible symmetric-GH common fit reports 74,390.800, with its shape parameters nearly one, close to the hyperbolic subfamily. The asymmetric hyperbolic fit reports 74,387.887. These raw likelihood differences are not a penalized model-selection test accounting for all parameters, and the ultimate estimators optimize the autocovariance-penalized objective.

The table's KS values are probability/significance levels, not KS distances: a value near 0.89 is not an 89% discrepancy. Their conventional reference calculation ignores fitted-parameter and serial-dependence effects. A bootstrap that repeats fitting under the HMM would be more appropriate for calibrated inference. High in-sample KS probabilities neither prove a model true nor validate the untested multi-asset correlation structure.

## Filtering and the crisis interpretation

The online filter is

$
p_n=\frac{p_{n-1}PD(r_n)}{p_{n-1}PD(r_n)\mathbf1},
$

with the product-density version for simultaneous observations. Portfolio decisions for day $n+1$ use predictive state probabilities $p_nP$; using $p_n$ without the transition changes timing. Filtering uses observations through $n$, whereas smoothing would use future observations and cannot be substituted into an investable rule.

The paper calls low-volatility state 2 “optimistic.” Its filtered probability is near zero during roughly September 2008–June 2009, consistent with a crisis interpretation. However, parameters were estimated on the full 1990–2009 sample, so the displayed historical filter is not an untouched real-time out-of-sample signal. A state indicating high volatility need not imply a different expected **log** return because the model constrains those means equal. Expected simple returns can still differ through nonlinear exponentiation.

## Portfolio experiment and a myopia qualification

The investor has CRRA utility $U(w)=w^{1-R}/(1-R)$ and chooses nonnegative index weights. With daily continuous cash rate $r$ and next-day log-return vector $X$, wealth multiplies by

$
G=e^r+\theta'(e^X-e^r\mathbf1).
$

The one-period objective averages $G^{1-R}/(1-R)$ over the two predictive regimes. The annual rate is set to 5%, but the exact day-count conversion, quadrature bounds, integration scheme and optimizer are not reported. Admissible weights must also keep wealth in the utility domain; the text explicitly rules out shorts but is less explicit about cash borrowing and the budget constraint.

Table 9 gives pure-regime examples. For $R=2$, optimistic weights are 0% S&P, 9.7100% FTSE, 78.1689% DAX, 0% Nikkei and 12.1211% CAC40. Pessimistic weights become 15.7823%, 25.3471%, 34.2397%, 0% and 24.6309%. For $R=5$, S&P weight rises from 1.0009% to 20.3158% between the two regimes. The pessimistic five-index weights sum to about 91.5365%, leaving 8.4635% cash if the remainder is assigned to cash. These are theoretical one-period allocations, not a realized strategy performance result.

The footnote says CRRA makes the one-period decision equal to the multiperiod solution. This is not generally true with persistent, time-varying investment opportunities. For $R\ne1$, the dynamic value function includes future state-dependent opportunity value and can create intertemporal hedging demand. Log utility has a special myopic property under suitable conditions; CRRA homogeneity alone does not establish it. The allocation example should therefore be described as the one-period optimization actually computed. Its conditional-independence assumption also understates ordinary cross-equity correlation and can overstate diversification.

## Option pricing: usable matrix formula, invalid mean-shift shortcut

For cumulative log return over $N$ days, the paper uses

$
\phi_N(u)=p_n\{P\operatorname{diag}(\phi_1(u),\phi_2(u))\}^{N}\mathbf1.
$

This correctly accounts for regime transitions in convolution under its probability law. Fourier inversion can recover a density and integrate a discounted call payoff, subject to transform existence, truncation and numerical accuracy. The paper does not publish FFT grid spacing, damping, integration bounds or a numerical comparison with observed option prices.

Equation (5.7) claims a pricing measure can be obtained by shifting mean log return $\mu$ to cash rate $r$. For nondegenerate returns this does **not** impose $E_Q[e^X\mid\mathcal F_n]=e^r$, the required discounted-stock martingale condition. Jensen's inequality already shows the problem: if $E_Q[X]=r$ and $X$ has variation, then $E_Q[e^X]>e^r$ when the exponential moment is finite. Changing a log mean is not the same as correcting the stock's arithmetic growth.

In a regime-dependent setting, even a single unconditional correction may fail conditionally. A valid pricing construction must specify state/emission risk premia or another equivalent martingale measure and enforce conditional exponential-moment restrictions. Such a repair is additional modeling, not a uniquely implied consequence of the physical fit. Therefore the manuscript's option-price recipe should not be implemented as arbitrage-free without correction, and its claim of successful option pricing is not supported by a displayed option-data error table here.

## Reproduction priorities and practical assessment

The paper supplies a clear HMM likelihood, the penalty scale/horizon, complete preferred parameter tables, a filter and theoretical allocation examples. Exact empirical reproduction still needs the aligned input series, numerical optimization and Bessel conventions, empirical covariance normalization, state labeling and an inference scheme that repeats estimation. Strategy evaluation would need rolling estimation, decision lags, transaction costs and a genuinely held-out comparison with Gaussian HMM/GARCH alternatives; none is reported.

The durable model insight is clean: a persistent latent scale can explain predictable absolute returns without predicting signed log returns, and a joint distributional/moment objective can fit both better than likelihood alone. The limitations are equally concrete: geometric rather than true long-memory decay, exponential rather than Pareto asymptotic tails, restrictive multi-asset dependence, uncertain in-sample goodness-of-fit inference, and unresolved investment/pricing extensions. These should guide what is reproduced and what first needs repair.
