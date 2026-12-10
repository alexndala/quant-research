# Chasing noise

Brock Mendel and Andrei Shleifer, *Journal of Financial Economics* 104 (2012), pp. 303–320, DOI 10.1016/j.jfineco.2011.02.018. Source: [NoiseTraders_MendelSchleifer_2012.pdf](<../../Finance/NoiseTraders_MendelSchleifer_2012.pdf>). All 18 PDF pages, including Appendices A–C, were inspected. This note uses the publication's spelling of the authors' names rather than the filename's variant. References below use printed pages and equation numbers.

## Why this matters

A market dominated by sophisticated investors can still amplify a small sentiment shock. The mechanism is rational inference from prices: uninformed investors want to imitate informed investors, but cannot directly distinguish informed demand from sentiment-driven demand. When prices usually contain valuable information, following a price increase can be optimal. On occasions when that increase came from noise, the same rational rule amplifies the error.

The contribution is the interaction of three groups, not simply the existence of noise traders. With only informed and uninformed rational traders, prices reveal information. With only uninformed rational traders and noise traders, the rational group leans against noise. With all three present, the large uninformed group can instead reinforce it. The paper connects this possibility to calm credit markets before the 2007 crisis, but offers a theoretical interpretation rather than an estimated causal explanation of that episode.

## Economy and information

There is one risky asset in supply one and a riskless asset with gross return $r$. Trading occurs in period 1; the risky payoff is realized in period 2:

$
V=\mu+\sigma_1\nu_1+\sigma_2\nu_2.
$

The standard-normal shocks $\nu_1,\nu_2$ are independent. The first is observed by every Insider before trading; the second remains unresolved. Noise traders observe a common sentiment realization $S\sim N(0,\sigma_S^2)$ independent of both fundamentals. Their subjective payoff mean is $\mu+S$ and subjective payoff variance is $\sigma_1^2+\sigma_2^2$. They neither learn from price nor treat their sentiment as a noisy signal requiring Bayesian correction.

The masses of Insiders, Noise traders, and Outsiders are $I,N,O$, with $I+N+O=1$. Outsiders have no private signal but know the model and infer fundamental information from equilibrium price. All groups have CARA utility with coefficient $\gamma>0$ and are competitive price takers. Initial wealth does not affect demand under CARA and unrestricted borrowing. The quantities called masses can also be viewed as risk-bearing-capacity weights after an appropriate transformation; they are not directly estimated wealth shares.

For an agent with information set $\mathcal I$, normal conditional payoffs imply demand

$
D=\frac{E[V\mid\mathcal I]-rp}{\gamma\operatorname{Var}(V\mid\mathcal I)}.
$

The three demands, Equations 3–6, are therefore

$
D_I=\frac{\mu+\sigma_1\nu_1-rp}{\gamma\sigma_2^2},\quad
D_N=\frac{\mu+S-rp}{\gamma(\sigma_1^2+\sigma_2^2)},\quad
D_O=\frac{\mu+E[\sigma_1\nu_1\mid p]-rp}{\gamma\sigma_O^2}.
$

Here $\sigma_O^2=\sigma_2^2+\operatorname{Var}(\sigma_1\nu_1\mid p)$ is determined in equilibrium. Market clearing is $ID_I+ND_N+OD_O=1$. Short sales, leverage limits, transaction costs, strategic order submission, and information-acquisition costs are absent.

## A compact, implementable equilibrium

The following notation rewrites Equations 9–13 and Appendix A without their long nested fractions. It preserves the model and makes numerical replication easier. Set

$
q=\sigma_1^2,\quad v=\sigma_2^2,\quad w=q+v,\quad a=I/v,\quad b=N/w,\quad D=a^2q+b^2\sigma_S^2.
$

For interior parameter values with $D>0$, the price reveals the mixed signal $z=a\sigma_1\nu_1+bS$. The normal projection gives

$
E[\sigma_1\nu_1\mid z]=\frac{aq}{D}z,\qquad
\sigma_O^2=v+\frac{q b^2\sigma_S^2}{D}.
$

Define

$
H=a+b+\frac{O}{\sigma_O^2},\qquad
B=\frac{D}{D+Oaq/\sigma_O^2}.
$

The equilibrium price is

$
p=\frac{\mu-\gamma/H}{r}+\frac{a\sigma_1\nu_1+bS}{rHB}.
$

This is equivalent to the paper's $A=H/\gamma$. The expected price includes a risk premium $\gamma/H$, whereas the response coefficients do not depend on common risk aversion under this normalization. The coefficient on sentiment is $p_S=b/(rHB)$; the coefficient on the standardized informed shock is $p_{\nu_1}=a\sigma_1/(rHB)$.

At boundaries, use limiting cases rather than evaluate $0/0$. If $N=0$ and $I>0$, $\sigma_O^2=v$, $p_S=0$, and $p_{\nu_1}=\sigma_1/r$: price fully reveals the first fundamental shock. If $I=0$ and $N>0$, Outsiders know every price innovation is noise, $\sigma_O^2=w$, and $p_S=N/r$. With $O=0$, set $H=a+b$ and $B=1$ to obtain ordinary risk-capacity-weighted clearing between Insiders and Noise traders. At $I=N=0$ price reveals no fundamental signal; both conditional-variance formulas and information ratios need separate treatment.

The solution is linear-Gaussian. There is no simulation necessary to calculate the tables, price variance, or response surfaces. Random draws are useful only to check the analytic moments or illustrate particular realizations. No empirical calibration or estimation uncertainty is supplied.

## When rational demand slopes upward

An Outsider balances three motives: trade against sentiment, avoid adverse selection from better-informed investors, and follow informed price movements. Holding the equilibrium inference rule fixed, its price-demand slope is positive precisely when

$
\frac{I\sigma_1^2}{\sigma_2^2}>\frac{N\sigma_S^2}{\sigma_1^2+\sigma_2^2}>0.
$

This is Lemma 2, illustrated in Figure 3. A higher price can raise inferred fundamental value by more than the associated increase in acquisition cost. Rationality therefore does not require a downward-sloping demand schedule when the price itself conveys information.

If there are no Insiders, the slope is $-r/[\gamma(q+v)]$; Outsiders know to trade against sentiment. If there are no Noise traders and some Insiders, the slope is zero because inference exactly offsets the price change. With a small positive noise mass, the slope can become positive. More Noise traders eventually make price less trustworthy and restore contrarian behavior.

A useful replication correction concerns the connection between this slope and price sensitivity. Let $m_O=dD_O/dp$. Direct differentiation of clearing gives

$
p_S=\frac{b}{r(a+b)-\gamma O m_O}.
$

Equivalently, $p_S=b/[r(a+b)]+[\gamma Om_O/(r(a+b))]p_S$. The printed Lemma 1 and Appendix C expression omit the additional $p_S$ factor in the second term of this implicit relation. Their qualitative point about feedback survives, but the displayed additive expression should not be implemented literally as an independent formula for the derivative. The explicit equilibrium above avoids that ambiguity.

## Comparative statics and numerical magnitudes

The first experiment replaces an infinitesimal Outsider mass with Noise traders, holding $I$ fixed. Proposition 1 states

$
\left.\frac{\partial^2p}{\partial S\partial N}\right|_{N=0}=\frac{v}{Ir(q+v)}.
$

This derivative is large when $I$ is small. There is no discontinuous jump at zero noise for fixed positive $I$; instead, the initial slope becomes arbitrarily steep as the informed mass approaches zero. Limit order matters. The intuition is that a market accustomed to trusting prices mistakes initial noise for valuable information.

The second experiment replaces Outsiders with Insiders while holding $N$ fixed. At $I=0$, Appendix B gives

$
\left.\frac{\partial p_S}{\partial I}\right|_{I=0}=\frac{q}{Nrv}\left[\frac{O(q+v)}{\sigma_S^2}-N^2\right].
$

For sufficiently small $N,I,\sigma_S$, the derivative is positive. Adding informed participation can initially increase noise sensitivity because it changes how the much larger Outsider group interprets price. This is a local result, not global monotonic destabilization by informed investors. Tables 1–4 and Figure 5 examine interior compositions numerically.

The tables use $\sigma_2=1$, vary $\sigma_1$ and $\sigma_S$ over 0.1 and 1, and show the normalization $r=1$ through their boundary values. Common $\gamma$ and $\mu$ affect price levels but not these sensitivities. With $\sigma_1=1$, $\sigma_S=0.1$, $I=0.01$, Table 2 reports $p_S=0.4963$ at $N=0.01$, 2.2908 at $N=0.05$, 3.7630 at $N=0.10$, and 4.2932 at $N=0.20$. In the explored numerical grid, the text reports a maximum of 4.3641 with 1% Insiders and 17% Noise traders. The remainder, 82%, is rational uninformed participation.

The comparison is striking: an all-Noise market has sensitivity one under $r=1$, and a market with 17% Noise traders but no Insiders has sensitivity 0.17. The large amplification comes from the interaction, not the direct mass of Noise traders. However, 4.3641 is a numerical maximum over considered parameters, not a theorem bounding all possible parameterizations.

With $\sigma_1=\sigma_S=0.1$, $I=N=0.01$, Table 1 gives about 0.4999. With $\sigma_1=0.1$, $\sigma_S=1$, the corresponding Table 3 value is only 0.0198. Quiet sentiment relative to useful information encourages price following; conspicuously noisy markets make Outsiders more skeptical. The paper does not estimate which of these parameter combinations characterized actual credit markets.

## Sensitivity, variance, and informativeness are different

Sentiment sensitivity measures what happens to price in a particular realization if $S$ changes. It should not be confused with unconditional volatility. Since the shocks are independent,

$
\operatorname{Var}(p)=p_S^2\sigma_S^2+p_{\nu_1}^2,\qquad
\operatorname{Var}(p\mid\nu_1)=p_S^2\sigma_S^2.
$

The second is the paper's noise-induced or “bad” variance. The informed component is called “good” variance because information is incorporated earlier. Replacing Outsiders with Insiders can increase both near the region of interest, but welfare cannot be ranked from that fact alone.

For fixed positive masses and other parameters, noise-induced variance tends to zero as $\sigma_S\to0$, even though sensitivity can be high. Appendix C establishes the vanishing product $p_S\sigma_S$. The text's statement about an asymptotically linear convergence should be applied to that product, rather than automatically to its square. A large derivative does not imply that arbitrarily tiny random noise produces nonvanishing variance under a fixed market composition.

Price informativeness about the first signal is

$
\operatorname{Corr}(p,\nu_1)^2=\frac{a^2q}{a^2q+b^2\sigma_S^2}.
$

Equivalently, the denominator of its reciprocal includes $(N/I)^2v^2\sigma_S^2/[(q+v)^2q]$. Printed Equation 28 omits the final $q=\sigma_1^2$ factor in that rearranged expression. The direct derivative/variance ratio shown on its left gives the corrected form above. This matters when comparing the $\sigma_1=0.1$ and $\sigma_1=1$ cases. It is squared correlation with $\nu_1$, not necessarily squared correlation with the full terminal payoff, which also contains independent $\nu_2$.

Increasing Insiders while replacing Outsiders improves this informativeness; increasing Noise traders reduces it. Hence greater information content can coexist with a greater response to sentiment. There is no contradiction: both signal and noise loading can increase, with signal increasing relatively more.

Proposition 3 shows $\operatorname{Cov}(D_I,D_O)\geq0$. A short proof uses conditional expectation: apart from positive scale factors, Outsider excess-payoff demand is the conditional expectation of Insider excess-payoff demand given price. The covariance with that conditional expectation equals its variance and is nonnegative. This is an average covariance statement, not a claim that their positions have the same sign in every state. The appendix gives a longer least-squares argument for the same result.

## Evidence and reproducibility limits

Figure 1 plots a weighted CDS-spread series for banking and financial-services firms over January–December 2007. It motivates the calm-before-crisis interpretation. The paper does not identify sentiment shocks in those data, estimate $I,N,O$, fit payoff variances, or test competing explanations. Weight construction and the full underlying dataset are not provided for a standalone reproduction of that figure. The remaining surfaces and tables are model calculations, with no sampling standard errors or out-of-sample validation.

A faithful numerical reconstruction should loop over feasible $I,N$ with $O=1-I-N$, calculate the compact equilibrium, and verify clearing for arbitrary independent shock draws. Check the no-Noise and no-Insider boundaries, the local derivatives, price variance, and the published sensitivity cells. Use the corrected informativeness expression and the explicit equilibrium for derivatives. Keep the Gaussian CARA model separate from any empirical return or crisis-prediction exercise.

The model is effectively static. It does not explain endogenous arrival of public news, learning across repeated crises, liquidation constraints, survival of noise traders, dynamic order flow, or a trading rule that monetizes the mispricing. Its strongest implication is an informational risk: widespread rational reliance on a usually reliable price signal can produce correlated mistakes when a small component of that signal is noise. Sophistication alone is insufficient to rule out that channel.
