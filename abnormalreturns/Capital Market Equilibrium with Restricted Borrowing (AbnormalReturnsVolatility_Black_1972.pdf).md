# Capital Market Equilibrium with Restricted Borrowing

**Fischer Black · 1972 · *The Journal of Business* 45(3) · pp. 444–455 (12 pp.) · Source file `Finance/AbnormalReturnsVolatility_Black_1972.pdf` ([PDF](../../Finance/AbnormalReturnsVolatility_Black_1972.pdf)) · Data: none (pure theory). The motivating evidence is cited, not re-estimated: Pratt (1926–60), Friend–Blume (1960–68), Miller–Scholes, Black–Jensen–Scholes (1926–66)**

*Scanned JSTOR copy: PDF page 1 is the JSTOR cover, and printed p. 444 is PDF p. 2. There are no tables, figures or appendix. Equation numbers below are Black's.*

## Claim / contribution

- Drop the CAPM assumption of unlimited riskless borrowing and lending. Expected returns stay **linear in market beta**, but the riskless rate is replaced as intercept by $E(R_z)$, the expected return of the **minimum-variance zero-beta portfolio** of risky assets:
$$E(R_i)=E(R_z)+\beta_i\,[E(R_m)-E(R_z)].\qquad(27)$$
- This holds both with **no riskless asset at all** and with **riskless lending but no borrowing**. In the second case $R_f<E(R_z)<E(R_m)$, so the security market line for risky assets is **flatter** than the Sharpe–Lintner line.
- This gives an equilibrium explanation for the Black–Jensen–Scholes (BJS) finding that low-beta portfolios earn more, and high-beta portfolios less, than the CAPM predicts. BJS found the postwar (1946–66) pattern especially strong, with a "second factor" $R_z$ whose mean was significantly positive. Black argues that partial restrictions such as margin requirements should shift the intercept in the same direction, but by less.

## Setup

- **CAPM assumptions** (p. 444): (a) homogeneous beliefs; (b) joint normal (or joint stable) returns; (c) risk-averse expected-utility maximizers over a single period; (d) unlimited long and short positions in every asset, including the riskless one. Black argues that (d) is the binding unrealistic one. He cites Lintner for the claim that relaxing (a) changes little.
- **Case 1:** no riskless asset; unlimited long/short in risky assets.
- **Case 2:** a riskless asset (e.g., a T-bill) exists with weight $w_f\ge0$ (lending only); risky shorting is still unlimited.
- Black concedes that short-sale restrictions are "at least as stringent" as borrowing restrictions and "may simply add to the effects" (p. 446). The model does not analyze them.

## Model

**Frontier and two-fund separation.** Investor $k$ minimizes $x_k'\Sigma x_k$ subject to $x_k'\mu=E(R_k)$ and $\mathbf 1'x_k=1$, with multipliers $2S_k$ and $2T_k$ (9). The first-order condition and solution are
$$\textstyle\sum_j x_{kj}\operatorname{cov}(R_i,R_j)-S_kE(R_i)-T_k=0 \;\;(10)\quad\Rightarrow\quad x_k=S_k\Sigma^{-1}\mu+T_k\Sigma^{-1}\mathbf 1.\;\;(11)$$
Only the scalars are investor-specific, so every efficient portfolio is a combination of two basic portfolios $p\propto\Sigma^{-1}\mu$ and $q\propto\Sigma^{-1}\mathbf 1$ (12–14). Any two portfolios with different betas span the same set (15–17), so Black rotates the basis to $\beta_u=1$ and $\beta_v=0$ (18). Aggregating holdings, the market is a combination of $p$ and $q$ with $\beta=1$, so $u=m$ and $v=z$ (19):
$$R_k=\beta_kR_m+(1-\beta_k)R_z .\qquad(20)$$
The weight $1-\beta_k$ can be negative: high-beta efficient portfolios short $z$ rather than borrow.

**Pricing every asset.** Differencing (10) across assets $i$ and $j$ removes $T_k$: $\operatorname{cov}(R_i,R_k)-\operatorname{cov}(R_j,R_k)=S_k[E(R_i)-E(R_j)]$ (23). Set $k=m$ and $j=z$, and use $\operatorname{cov}(R_z,R_m)=0$. This gives $\operatorname{cov}(R_i,R_m)=S_m[E(R_i)-E(R_z)]$ (24). Applying the same identity to $i=m$ yields $\operatorname{var}(R_m)/S_m=E(R_m)-E(R_z)$ (26), and hence (27) for every asset and portfolio. Every zero-beta portfolio has the same expected return, so $z$ is the one with minimum variance.

**Covariance with $z$.** Using (23) with two efficient portfolios that combine into $z$ gives $\operatorname{cov}(R_i,R_z)\propto(1-\beta_i)$ (30–32). This is the structure behind the BJS empirical model $R_i=a_i+b_iR_m+(1-b_i)R_z+\varepsilon_i$ (3). Note that (27) is still a **one-factor** expected-return restriction: the loading on $R_z$ is tied to $1-\beta_i$, not freely estimated.

**Fama's "portfolio sharing company" (p. 451).** Fama proposed an intermediary paying $R_k=\beta_kR_m$ per dollar. Black shows it cannot sell all its shares in equilibrium. If $E(R_z)>0$, investors wanting $\beta<1$ prefer direct efficient holdings (20); if $E(R_z)<0$, investors wanting $\beta>1$ do. The only payoff that clears is $R_f+\beta_k(R_m-R_f)$ (29), which simply recreates riskless borrowing and lending.

**Lending without borrowing (pp. 452–454; attributed to Vasicek, 1971 memo).**
- For investors holding the riskless asset (asset $N+1$, zero covariance), (10) gives $-S_kR_f-T_k=0$ (34). All of them therefore hold the same risky mix $t$ (the tangency portfolio, which maximizes $E(R_k-R_f)/\sigma(R_k)$, eq. 42) plus cash.
- More aggressive investors hold no cash and sit on the risky frontier, as combinations of $m$ and $z$. All risky holdings stay in the $(m,z)$ span, so (23)–(27) still price **all risky assets** with intercept $E(R_z)$.
- With weights on $(m,z,f)$: $E(R_k)=w_{km}E(R_m)+w_{kz}E(R_z)+w_{kf}R_f$ (35), $\operatorname{var}(R_k)=w_{km}^2\operatorname{var}(R_m)+w_{kz}^2\operatorname{var}(R_z)$ (36), $w_{kf}\ge0$ (38).
- **Inequality (39):** $R_f<E(R_z)<E(R_m)$. If $E(R_z)\le R_f$, shifting weight from $z$ to cash would cut variance without lowering the mean. If $E(R_z)\ge E(R_m)$, the market would not be efficient.
- **Two SMLs.** Risky assets lie on one line with intercept $E(R_z)$. *Efficient portfolios* lie on a **kinked** line: a steeper segment from $R_f$ to $t$ (cash plus $t$), then the flatter $m$–$z$ segment for riskier portfolios (p. 455). Cash and $z$ both have zero beta but different expected returns, because only $z$ can be shorted.

## Key results

| Object | Unrestricted CAPM | No riskless asset | Lending only |
|---|---|---|---|
| SML intercept for risky assets | $R_f$ | $E(R_z)$ | $E(R_z)$, with $E(R_z)>R_f$ |
| SML slope | $E(R_m)-R_f$ | $E(R_m)-E(R_z)$ | $E(R_m)-E(R_z)$, flatter |
| Efficient set | cash + $m$ | $m$ + $z$ | cash + $t$; then $m$ + $z$ |

**Implied CAPM alpha** (subtract the Sharpe–Lintner prediction from (27)):
$$\alpha_i^{CAPM}=(1-\beta_i)\,[E(R_z)-R_f].$$
Low-beta assets have positive measured alpha and high-beta assets negative, with no mispricing. Expected return still rises with beta, so the model does **not** predict a zero or negative beta slope, and it says nothing about idiosyncratic volatility.

**Closed form for $z$** (my derivation, not in the paper). Let $g=\Sigma^{-1}\mathbf 1/A$ with $A=\mathbf 1'\Sigma^{-1}\mathbf 1$ be the global minimum-variance portfolio, with variance $v_g=1/A$, and let $v_m=m'\Sigma m$. Then
$$z=\frac{v_m\,g-v_g\,m}{v_m-v_g},\qquad v_z=\frac{v_gv_m}{v_m-v_g},\qquad \operatorname{cov}(R_i,R_z)=(1-\beta_i)\,v_z .$$
These follow because $\operatorname{cov}(R_i,R_g)=v_g$ for every asset. They make (30)–(32) explicit and show that $z$ blows up as $m$ approaches the global minimum-variance portfolio. For an upper-branch market, $E(R_z)<E(R_g)<E(R_m)$, so $z$ sits on the inefficient lower branch of the frontier.

## Robustness / caveats

- **Strictness of (39).** $E(R_z)>R_f$ needs the borrowing constraint to bind for someone, i.e., some investor holds risky assets with no cash and positive weight in $z$. If nobody wants to lever, then $t=m$ and $E(R_z)=R_f$: the ordinary CAPM is the boundary case. Black's argument implicitly assumes the binding case.
- **Distributional assumptions.** The covariance algebra needs finite variances, so the "joint stable" option on p. 444 does not literally apply to non-Gaussian stable laws. "$R_z$ independent of $R_m$" (p. 450) uses normality; otherwise $R_z$ and $R_m$ are only uncorrelated. Black notes that normality over a finite period allows negative prices.
- **Unlimited risky shorting is essential.** It lets high-beta investors short $z$ instead of borrowing. With short-sale limits, margin on every position, or borrowing at a spread, two-fund separation generally fails, and the paper's results no longer follow.
- **No magnitudes.** Nothing pins down $E(R_z)-R_f$, the share of constrained investors, or how a partial margin limit maps into the intercept; the "partial restriction" claim (p. 452) is asserted, not derived. The empirical motivation is reported qualitatively. For example, Black notes that Friend–Blume claim both that their bias is negligible and that it explains half their effect, and that Miller–Scholes's corrections leave a negative risk–performance relation.

## Critique

- The proof is tight and short. Its value is to show that **a flat empirical SML does not reject mean–variance equilibrium**; it rejects only the riskless-borrowing assumption. The cost is that the zero-beta model is weakly testable. With $E(R_z)$ a free intercept, any linear beta–return relation with positive slope fits, and Roll's critique (an inefficient market proxy) bites just as hard.
- The **kinked efficient-portfolio line versus the single risky-asset line** is the subtle and often-missed point. A cash-plus-$t$ portfolio and a risky asset with the same beta have different expected returns.
- Black's own concession about short-sale restrictions points to the model's weakest assumption. Later evidence of a negative or zero beta slope, and of a negative IVOL premium, needs mechanisms beyond this paper.

## Relevance for practice

- **Benchmarking.** Measured against a Sharpe–Lintner CAPM, low-beta portfolios show positive alpha mechanically, equal to $(1-\beta)[E(R_z)-R_f]$. Before calling low-beta or defensive returns "alpha", estimate the zero-beta rate (the intercept of a cross-sectional beta regression) or test against a factor that captures it.
- **Intellectual root of betting-against-beta.** Leverage-constrained investors bid up high-beta assets. Frazzini–Pedersen's leverage-constraint model generalizes this with heterogeneous constraints and makes the betting-against-beta (BAB) factor a tradable version of $z$. Black's $z$ requires shorting high-beta assets, so a long-only low-volatility basket is a different object with different betas.
- **Signals.** The mechanism is about **beta**. Total-volatility, residual-volatility or minimum-variance strategies need a separate argument linking their signal to beta before they can claim this explanation.
- **Investors who can lever** (e.g., via futures) can harvest the flat SML by levering low-beta assets, which is exactly what constrained investors cannot do.
