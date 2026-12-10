# 10 Fundamental Theorems for Econometrics

**Thomas S. Robinson (ts-robinson.com; Durham contact address) · 2022 (v0.1.2, 2022-07-24) · self-published lecture notes, CC BY-NC-SA 4.0, 63 pp. · Source file `Finance/10EconometricTheorems.pdf` · Data: none (expository; small R simulations with `set.seed(89)`).**

## Claim / contribution

- Collects intuition, annotated proofs and applied examples for the list of theorems that Jeffrey Wooldridge (circulated on Twitter) said one must "apply repeatedly" in econometrics. The note is not endorsed by Wooldridge.
- Audience: applied social scientists without formal statistics training. Proofs are mostly discrete-variable versions, and measure theory is avoided.
- Main sources: Aronow & Miller (2019), Angrist & Pischke (2008/2009), Wasserman (2004), van der Vaart (1998), Ben Lambert's videos, and lecture notes (David Hunter, Ashesh Rambachan).
- Version notes say v0.1 is a first complete draft; the PD-matrix chapter is to be expanded (quadratic forms, gradients).

## Setup

Wooldridge's list (paraphrased in the preface) maps onto **nine chapters**:

| Wooldridge item | Chapter | Content in the note |
|---|---|---|
| 1–2. LIE, LTV; linearity, variance of a sum | 1 Expectation theorems | discrete proofs |
| 3. Jensen, Chebyshev | 2 Inequalities | proofs + application |
| 4. Linear projection | 3 Linear projection | algebra + geometry of OLS |
| 5. WLLN, CLT | 4 | WLLN via Chebyshev; Lindeberg–Lévy CLT via characteristic functions |
| 6. Slutsky, continuous mapping, asymptotic equivalence | 5 Slutsky | Slutsky via CMT (CMT stated, not proved) |
| 7. $O_p$, $o_p$ | 6 | definitions, algebra, mean vs median |
| 8. Delta method | 7 | univariate proof |
| 9. Frisch–Waugh | 8 FWL | matrix proof, R demo, OVB application |
| 10. $A-B\succeq0 \iff B^{-1}-A^{-1}\succeq0$ | 9 PD matrices | proof, BLUE, optimisation |

The "asymptotic equivalence lemma" in item 6 is listed but never covered.

## Main results

### Ch. 1 – Expectation theorems
- **LIE:** $\mathbb E[X]=\mathbb E[\mathbb E[X\mid Y]]$. Proof expands the sums, uses Bayes' rule to swap the conditioning, then $\sum_y P(Y=y\mid X=x)=1$.
- **LTV:** $\operatorname{Var}(Y)=\mathbb E[\operatorname{Var}(Y\mid X)]+\operatorname{Var}(\mathbb E[Y\mid X])$. Proof applies LIE to $Y$ and $Y^2$.
- **Linearity:** $\mathbb E[aX+bY]=a\mathbb E[X]+b\mathbb E[Y]$, with no independence needed. Proof via marginalising the joint pmf.
- **Variance of a sum:** $\operatorname{Var}(X+Y)=\operatorname{Var}X+\operatorname{Var}Y+2\operatorname{Cov}(X,Y)$. The independent case is a special case. The $n$-variable version $\sum_i\operatorname{Var}X_i+2\sum_{i<j}\operatorname{Cov}(X_i,X_j)$ follows by induction.

### Ch. 2 – Inequalities
- **Jensen:** for convex $g$, $\mathbb E[g(X)]\ge g(\mathbb E X)$; the inequality reverses for concave $g$. Proof uses the tangent line at $\mathbb E X$. $\operatorname{Var}X\ge0$ is Jensen with $g=x^2$.
- *Application (from Aronow–Miller):* the estimated standard error of the mean is biased downward even though the variance estimator is unbiased: $\mathbb E[\hat\sigma]=\mathbb E\big[\sqrt{\hat V(\bar X)}\big]<\sqrt{\mathbb E\hat V(\bar X)}=\sqrt{V(\bar X)}$, by strict concavity of $\sqrt{\cdot}$. It is still consistent.
- **Chebyshev:** $P(|Z|\ge k)\le 1/k^2$ for $Z=(X-\mu)/\sigma$. Proof splits $\mathbb E[(X-\mu)^2]$ on the tail event. It guarantees ≥75% of mass within $2\sigma$ (vs ≈95% for a normal), for any finite-variance distribution.

### Ch. 3 – Linear projection
- Minimising $\sum_i(cv_i-x_i)^2$ gives $c=(v'v)^{-1}v'x$ and $P_v=v(v'v)^{-1}v'$.
- $P$ is square, symmetric ($P=P'$) and idempotent ($P^2=P$), and the residual is orthogonal to the subspace: $v'(Px-x)=0$.
- OLS: $\hat\beta=(X'X)^{-1}X'y$ and $\hat y=X(X'X)^{-1}X'y=P_Xy$. Regression *is* orthogonal projection.
- Geometric view: observations are axes and variables are vectors. With 3 observations and regressors $(X,c)$, $\operatorname{col}(X,c)$ is a plane in $\mathbb R^3$. $\hat y$ is the foot of the perpendicular from $y$, and the OLS coefficients are its coordinates. Any other point on the plane has a larger error.

### Ch. 4 – WLLN and CLT
- **WLLN** (i.i.d., finite variance): first Chebyshev for the sample mean, $P(|\bar X_n-\mathbb E X|\ge k)\le \operatorname{Var}(X)/(k^2n)$, then squeeze to 0.
- **CLT (Lindeberg–Lévy):** standardise $Y_i=(X_i-\mu)/\sigma$, so $\phi_Y(t)=1-t^2/2+o(t^2)$ and $\phi_{Z_n}(t)=[\phi_Y(t/\sqrt n)]^n\to e^{-t^2/2}$. Hence $\sqrt n(\bar X_n-\mu)/\sigma\xrightarrow{d}N(0,1)$. Two facts are taken without proof: that characteristic functions determine the law, and $\phi_{\sum R_i}=\phi_R^n$.
- De Moivre–Laplace, Lyapunov (non-identical) and multivariate CLTs are mentioned. Finite variance is needed (Cauchy excluded).
- "Generalised" CLT $\bar X_n\approx N(\mu,\sigma^2/n)$ is given as a pseudo-proof.

### Ch. 5 – Slutsky's theorem
- If $X_n\xrightarrow{d}X$ and $A_n\xrightarrow{p}a$ (constant), then $X_n+A_n\xrightarrow{d}X+a$ and $A_nX_n\xrightarrow{d}aX$. It fails if $A_n$ converges only to a non-degenerate distribution. (The quotient case is not stated.)
- Proof: $(X_n,A_n)\xrightarrow{d}(X,a)$ jointly, and addition/multiplication are continuous, so the CMT applies. The CMT is stated without proof (it relies on the Portmanteau theorem).
- *Applications:* consistency of $s_n^2$ (WLLN + CMT on $\tfrac{n}{n-1}[\tfrac1n\sum(X_i-\mu)^2-(\bar X_n-\mu)^2]$), and asymptotic normality of the $t$-statistic $\sqrt n(\bar X_n-\mu)/\hat\sigma\xrightarrow{d}N(0,1)$, which needs $\sigma^2>0$. Aronow & Samii (2016) on regression weighting is cited as a research use.
- R demo: $X_n\sim N(0,1)$, $A_n=2+e^{-n}$; densities of $A_nX_n$ and $A_n+X_n$ for $n\in\{10,20,500\}$.

### Ch. 6 – $O_p$ and $o_p$
- $X_n=O_p(a_n)$: $\forall\epsilon\ \exists\delta_\epsilon,N_\epsilon$ with $P(|X_n/a_n|\ge\delta_\epsilon)\le\epsilon$ for $n>N_\epsilon$. $X_n=o_p(a_n)\iff X_n/a_n\xrightarrow{p}0$. So $o_p$ implies $O_p$, but not conversely.
- "=" is an implication, not an identity: $o_p(1/n)$ implies $o_p(1/\sqrt n)$ but not conversely.
- Rules: $o_p(1)+o_p(1)=o_p(1)$; $O_p(1)+o_p(1)=O_p(1)$; $O_p(1)o_p(1)=o_p(1)$; $o_p(R)=R\,o_p(1)$ (more in van der Vaart §2.2).
- Example: $X_n\sim N(0,n)$ gives $X_n=O_p(\sqrt n)$ and $X_n=o_p(n)$.
- Worked example, mean vs median for normal data: $\bar X\sim N(\theta,\sigma^2/N)$ and median $\approx N(\theta,\pi\sigma^2/(2N))$. Errors are $O_p(1/\sqrt N)$ and $O_p(\sqrt{\pi}/\sqrt{2N})$. A Monte Carlo (1,000 reps, $N\in\{5,50,\dots,250\}$) shows the median's sampling distribution is wider.

### Ch. 7 – Delta method
- If $\sqrt n(X_n-\mu)/\sigma\approx N(0,1)$ and $g$ is smooth, then $g(X_n)\approx N\big(g(\mu),\,g'(\mu)^2\sigma^2/n\big)$. Proof: first-order Taylor expansion, higher-order terms dropped.
- The multivariate version (gradient $\nabla g$) is stated without proof.
- *Application:* Bowler, Donovan & Karp (2006) use it for CIs on logit predicted probabilities $\hat p=e^{x'\hat\beta}/(1+e^{x'\hat\beta})$.
- *Alternative:* the bootstrap (King, Tomz & Wittenberg 2000). It needs no derivatives and precision improves with more resamples. The author suggests the delta method may be less needed now that computation is cheap.

### Ch. 8 – Frisch–Waugh–Lovell
- Statement: in $y=X_1\beta_1+X_2\beta_2+\varepsilon$, $\hat\beta_2$ equals the slope from regressing $M_1y$ on $M_1X_2$, with $M_1=I-X_1(X_1'X_1)^{-1}X_1'$. The residuals are identical. It holds for any partition of the regressors; demeaning is the special case $X_1=\mathbf 1$.
- Proof: premultiply by $M_1$; $M_1X_1=0$, and $M_1\hat\varepsilon=\hat\varepsilon$ because $\hat\varepsilon\perp X_1$. Also $P+M=I$.
- R demo ($n=1000$): coefficient on $x_2$ is 0.02023 (SE 0.01270) in both the full and the partial regression. The residual SE is 1.535 (997 df) vs 1.534 (998 df). The partial regression's df ignores the parameters partialled out, so its SEs need a df correction.
- *Application, OVB (Cinelli & Hazlett 2020):* with an unobserved $Z$, $\hat\tau_{\text{obs}}=\operatorname{cov}(D_r,Y_r)/\operatorname{var}(D_r)=\hat\tau+\hat\gamma\hat\delta$, where $\hat\delta=\operatorname{cov}(D_r,Z_r)/\operatorname{var}(D_r)$.
- *MHE variant:* regressing un-residualised $y$ on $M_2X_1$ also returns $\hat\beta_1$, since $\operatorname{cov}(M_2X_1,X_2)=0$ and $\operatorname{cov}(M_2X_1,X_1)=\operatorname{var}(M_2X_1)$.

### Ch. 9 – Positive definite matrices
- Definitions: PD means $x'Mx>0$ for all $x\ne0$; PSD means $\ge0$. A symmetric idempotent matrix is PSD, since $x'Ax=(Ax)'(Ax)$. A symmetric matrix is PSD iff its eigenvalues are ≥0.
- **Theorem:** for PD $A,B$: $A-B\succeq0\iff B^{-1}-A^{-1}\succeq0$. The author notes that Wooldridge uses it to show asymptotic efficiency of estimators.
- **BLUE (Gauss–Markov), after Wooldridge (2013).** Any linear unbiased $\tilde\beta=A'y$ needs $A'X=I$. Then
$$\operatorname{Var}(\tilde\beta\mid X)-\operatorname{Var}(\hat\beta\mid X)=\sigma^2A'MA\succeq0,$$
so $c'\hat\beta$ has minimal variance for every $c$. This uses "symmetric idempotent ⇒ PSD", not the inverse lemma itself (the author acknowledges this).
- Rank examples (GM assumption 2), with R `qr()` checks.
- Optimisation: gradient descent on a PD ("bowl") quadratic converges to the global minimum, illustrated with LASSO's $\lambda$.

## Robustness / extensions

Not applicable (expository). Extensions mentioned only in passing: other CLT variants, multivariate delta method, the bootstrap as an alternative, and further $O_p$ rules (van der Vaart).

## Limitations and critique

**Errors and inconsistencies in the manuscript**
- **CLT statement:** eqs. (4.11) and (4.29) write $(\bar X_n-\mu)/(\sigma\sqrt n)$. The correct quantity is $\sqrt n(\bar X_n-\mu)/\sigma$, as in the proof's own $Z_n$.
- **Proof of the inverse lemma is invalid as written.** It goes from $x'Ax\ge x'Bx$ to "$Ax\ge Bx$, $A\ge B$", then pre- and post-multiplies by $A^{-1}$ and $B^{-1}$. That operation does not preserve the Loewner order. *Own note:* a correct route is $A\succeq B\succ0\Rightarrow B^{-1/2}AB^{-1/2}\succeq I\Rightarrow$ its eigenvalues are ≥1 $\Rightarrow B^{1/2}A^{-1}B^{1/2}\preceq I\Rightarrow A^{-1}\preceq B^{-1}$. The text also announces the wrong direction ("$A^{-1}-B^{-1}$ is PSD").
- **PSD vs indefinite.** Ch. 9 says PSD matrices have saddle points shaped like hyperbolic paraboloids. That describes *indefinite* matrices. A PSD quadratic form is convex; it can have flat directions (a non-unique minimum) but no saddle.
- **Mean vs median "rates".** Both errors are $O_p(N^{-1/2})$. They differ only in the constant $\sqrt{\pi/2}\approx1.25$, i.e. asymptotic relative efficiency $2/\pi\approx0.64$. The text calls this a slower rate of convergence. The $\pi\sigma^2/(2N)$ variance holds for normal data, which the text does not say.
- **Algebra slips.** The convexity definition is written $f(tx_1,(1-t)x_2)$. Jensen's chain uses "≥"/"<" where "=" is meant. The VoS proof ends with $2\operatorname{Cov}(A,B)$. The CLT proof states "$\operatorname{var}(A,B)=\operatorname{var}(A)\operatorname{var}(B)$" and "$\operatorname{var}(X-Y)=\operatorname{var}(A)-\operatorname{var}(B)$" (false in general; harmless only because $\mu$ is a constant). The $s^2$ proof writes $\mathbb E[X_i-\mu]$ for $\mathbb E[(X_i-\mu)^2]$. In BLUE, $\operatorname{Var}(\tilde\beta\mid X)$ is written without the expectation.
- **Cross-references.** "CLT, Chapter 5" and "standard normal in Chapter 5" should be Chapter 4. "Prediction matrix introduced in Chapter 4" should be Chapter 3. A figure reference reads "Figure ??". The full-rank example matrix is labelled $M_2$ instead of $M_3$.
- The Cauchy distribution is called "degenerate". It is heavy-tailed with no mean, not degenerate.
- The asymptotic equivalence lemma (Wooldridge item 6) is listed but not treated. The CMT is not proved. The multivariate delta method is not proved.
- The Ch. 4.2.5 contrast is muddled. It says WLLN concerns a single sample while CLT concerns only repeated sampling. Both are statements about the law of the same statistic as $n$ grows.
- The Ch. 9 optimisation section conflates tuning the LASSO penalty $\lambda$ (usually done by cross-validation over a grid) with gradient descent on model parameters. The GD step rule is stated loosely, with no step size.

**Own critique**
- Everything is i.i.d. There is no treatment of dependence (mixing CLTs, HAC variances), heteroskedasticity-robust (sandwich) inference, or martingale CLTs. These are the cases that matter for return data.
- The FWL proof skips the step that $\hat\varepsilon\perp M_1X_2$, which is needed to conclude that the OLS slope of $M_1y$ on $M_1X_2$ is $\hat\beta_2$. (It holds since $\hat\varepsilon\perp X_1,X_2$.)
- The delta method needs $g'(\mu)\neq0$; otherwise a second-order expansion is required. This is not mentioned.
- The MHE variant (regress $y$ on $M_2X_1$) gives the right coefficient but different residuals and standard errors. The text does not flag this.

## Practical relevance for a quant PM

*Mapping below is the summariser's, not the author's.*
- **LTV** is the ANOVA behind between-group vs within-group risk decompositions (e.g. industry vs specific variance). **Variance of a sum** is the portfolio variance formula. **Linearity** is why expected returns aggregate without a covariance model.
- **Jensen:** volatility estimated as $\sqrt{\hat\sigma^2}$ is biased downward in small samples. Also $\mathbb E\log(1+R)\le\log(1+\mathbb E R)$ (geometric vs arithmetic mean).
- **Chebyshev** gives distribution-free tail bounds ($\le 1/9$ beyond $3\sigma$). It is very loose relative to Gaussian bounds, but valid under fat tails with finite variance.
- **Projection / FWL:** cross-sectional factor-return regressions are projections. The coefficient on a characteristic "controlling for" others equals the slope on the residualised characteristic. That is how to answer "is this signal just size?". When running two-step residual regressions, correct the degrees of freedom.
- **Slutsky / delta method** give standard errors for nonlinear statistics: Sharpe $\hat\mu/\hat\sigma$ with gradient $(1/\sigma,-\mu/\sigma^2)$ for $(\mu,\sigma)$, information ratios, correlations. With serially correlated returns, plug in a HAC covariance. This is beyond the note.
- **Inverse lemma:** a larger covariance (Loewner order) means a smaller precision matrix. This is useful when comparing asymptotic variances of estimators, or shrunk vs sample covariance in $\Sigma^{-1}\mu$ optimisers.
- Use the note as a refresher on proofs. For time-series and panel inference, use a standard text (dependence, HAC, clustering).
