# Asset Prices under Habit Formation and Catching up with the Joneses

**Andrew B. Abel · 1990 · *American Economic Review* 80(2), Papers & Proceedings, pp. 38–42 (JSTOR 2006539) · Source file `Finance/Asset Prices under Habit Formation.pdf` (6 pp.: JSTOR cover + article) · Data: none estimated — calibration to Mehra–Prescott (1985) US 1889–1978 moments**

Source: [Asset Prices under Habit Formation.pdf](../../Finance/Asset Prices under Habit Formation.pdf).

## Claim / contribution

One utility function nests (i) time-separable CRRA, (ii) "catching up with the Joneses" (utility relative to *lagged aggregate* consumption — an externality), and (iii) internal habit formation (utility relative to *own* lagged consumption). Embedded in a Lucas (1978) endowment economy with iid consumption growth, it yields closed-form prices for stocks, one-period bills and consols. The calibration shows that relative consumption can raise the unconditional equity premium to the historical order of magnitude while lowering the riskless rate, but at the cost of implausibly volatile conditional expected returns; internal habit produces expected returns that are extremely sensitive to the curvature parameter.

The key conceptual point: in a representative-agent equilibrium $c_t=C_t$, so habit and catching-up paths look identical, yet prices differ because the individual internalizes the effect of today's consumption on tomorrow's *own* habit but not on the aggregate benchmark.

## Setup

Lifetime utility and benchmark (eqs. 1–2, 4):
$$
U_t=\sum_{j\ge0}\beta^j u(c_{t+j},v_{t+j}),\qquad
v_t=\big[c_{t-1}^{D}C_{t-1}^{1-D}\big]^{\gamma},\quad \gamma\ge0,\ D\ge0,
\qquad u(c,v)=\frac{(c/v)^{1-a}}{1-a},\ a>0 .
$$
- $\gamma=0$: time-separable CRRA, $a$ = relative risk aversion.
- $\gamma>0,\ D=0$: catching up with the Joneses (lagged aggregate; footnote 1 explains "catching up" vs "keeping up").
- $\gamma>0,\ D=1$: internal habit formation. Intermediate $D\in(0,1)$ mixes both (flagged as future work).

Marginal utility, holding $C$ fixed (eq. 3):
$$
\frac{\partial U_t}{\partial c_t}=u_c(c_t,v_t)+\beta\,u_v(c_{t+1},v_{t+1})\,\frac{\gamma D\,v_{t+1}}{c_t}.
$$
The second term (the internalized habit cost) vanishes when $\gamma D=0$.

**Equilibrium.** Perishable output $y_t$, identical agents, $c_t=C_t=y_t$, growth $x_{t+1}=y_{t+1}/y_t$, so $v_{t+1}/v_t=x_t^{\gamma}$. With $\theta\equiv\gamma(a-1)$ (eq. 6):
$$
\frac{\partial U_t}{\partial c_t}=H_{t+1}\,v_t^{a-1}\,y_t^{-a},\qquad H_{t+1}=1-\beta\gamma D\,x_{t+1}^{1-a}x_t^{\theta},
$$
with $H\equiv1$ for time-separable and relative-consumption preferences. Because $\partial U_t/\partial c_t$ involves $x_{t+1}$, it is not known at $t$; the Euler equation (8) is $E_t\{\beta R_{t+1}(\partial U_{t+1}/\partial c_{t+1})/E_t[\partial U_t/\partial c_t]\}=1$, giving the kernel (eq. 9)
$$
m_{t+1}=\beta\,\frac{H_{t+2}}{E_t[H_{t+1}]}\,x_t^{\theta}\,x_{t+1}^{-a}.
$$
For date-$t{+}1$ payoffs one may replace $H_{t+2}$ by $J_{t+1}=E_{t+1}[H_{t+2}]$ (law of iterated expectations).

**Admissibility (footnote 3).** For $\gamma=D=1$, a sufficient condition for $\partial U_t/\partial c_t>0$ with bounded growth support is
$$
1+\frac{\ln\beta}{\ln(\max x/\min x)}<a<1+\frac{\ln\beta}{\ln(\min x/\max x)},
$$
i.e. $0.858<a<1.142$ for $\beta=0.99$ and the two-point distribution of Table 1. Internal-habit results are only reported inside this band.

## Closed-form iid prices (eqs. 14–19)

With iid $x$, $M(k)\equiv E[x^k]$, $k\equiv(1-a)(1-\gamma)$, $J_t\equiv E_t[H_{t+1}]=1-\beta\gamma D\,M(1-a)\,x_t^{\theta}$:
$$
w_t=\frac{p^s_t}{y_t}=A\,\frac{x_t^{\theta}}{J_t},\qquad
A=\frac{\beta M(1-a)\,[1-\beta\gamma D\,M(k)]}{1-\beta M(k)},
$$
$$
s_t=\beta q\,\frac{x_t^{\theta}}{J_t},\quad q=M(-a)-\beta\gamma D\,M(1-a)M(\theta-a);\qquad
p^c_t=Q\,\frac{x_t^{\theta}}{J_t},\quad Q=\frac{\beta q}{1-\beta M(\theta-a)} .
$$
(The JSTOR text layer is garbled in eqs. 14–16; this placement of $\beta$ is the one consistent with eq. 18, $E\{R^B\}=E\{x^{-\theta}\}/(\beta q)$, and with the table — see the numerical check below.)

Returns: $R^s_{t+1}=(1+w_{t+1})x_{t+1}/w_t$, $R^B_{t+1}=1/s_t$, $R^c_{t+1}=(1+p^c_{t+1})/p^c_t$. For $\gamma D=0$ ($J\equiv1$), unconditional expected returns are closed form:
$$
E[R^s]=M(-\theta)\,\frac{M(1)+A\,M(1+\theta)}{A},\qquad
E[R^B]=\frac{M(-\theta)}{\beta q},\qquad
E[R^c]=M(-\theta)\,\frac{1+Q\,M(\theta)}{Q}.
$$
Under habit formation they are computed numerically from the price functions. The state dependence $x_t^{\theta}/J_t$ is common to all three assets — the source of the excessive conditional variation discussed below. Existence also requires $\beta M(k)<1$ and $\beta M(\theta-a)<1$.

## Calibration

$\beta=0.99$, iid $x$ with $E[x]=1.018$, $\mathrm{Var}(x)=0.036^2$, two-point distribution (lognormal with the same moments in brackets for panels A–B). Target: Mehra–Prescott (1985), US 1889–1978, real bills 0.80%, stocks 6.98%, premium 618 bp. Mehra–Prescott used a 2-state Markov chain with autocorrelation $-0.14$ and could not generate more than a 35 bp premium with a riskless rate $\le 4\%$; Abel's table uses iid growth, so it changes both preferences and the growth process.

A symmetric two-point law at $\{0.982,\,1.054\}$ (prob. ½ each) matches the moments, and plugging it into the formulas above (averaging over the 2×2 current/next states) reproduces the two-point entries of Table 1 to the second decimal (own check, e.g. rows $a=6,10$ of panel B and $a=0.86,1.06,1.14$ of panel C). For instance, for relative consumption at $a=6$ the bill return is $x_t^{-5}/(\beta M(-6))$, giving $\approx19.95\%$ and $-15.82\%$ in the two states — mean 2.07% and standard deviation ≈17.9%, consistent with the table and the 17.87% quoted in the text (own check, not in the paper).

## Main results (Table 1, annual % unconditional expected returns; lognormal in brackets)

| Preferences | $a$ | Stocks | Bills | Consols |
|---|---:|---:|---:|---:|
| A. Time-separable ($\gamma=0$) | 0.5 | 1.93 [1.93] | 1.87 [1.87] | 1.87 [1.87] |
| | 1.0 | 2.83 [2.83] | 2.70 [2.70] | 2.70 [2.70] |
| | 6.0 | 10.34 [10.33] | 9.52 [9.51] | 9.52 [9.51] |
| | 10.0 | 14.22 [14.13] | 12.85 [12.72] | 12.85 [12.72] |
| B. Relative consumption ($\gamma=1,D=0$) | 0.5 | 2.80 [2.80] | 2.76 [2.76] | 2.73 [2.73] |
| | 1.0 | 2.83 [2.83] | 2.70 [2.70] | 2.70 [2.70] |
| | 6.0 | 6.70 [6.72] | 2.07 [2.06] | 5.84 [5.86] |
| | 10.0 | 14.73 [14.95] | 1.59 [1.55] | 13.16 [13.32] |
| C. Habit formation ($\gamma=D=1$) | 0.86 | 33.56 | 4.53 | 35.25 |
| | 0.94 | 6.83 | 3.48 | 7.44 |
| | 1.00 | 2.83 | 2.70 | 2.70 |
| | 1.06 | 8.43 | 1.93 | 7.40 |
| | 1.14 | 38.28 | 0.93 | 35.16 |

1. **Time-separable:** raising $a$ lifts stocks *and* bills; premium at $a=6$ is only 82 bp with a 9.52% bill rate — the equity-premium and risk-free-rate puzzles together. Bills and consols have identical unconditional expected returns.
2. **Relative consumption:** at $a=6$, premium 463 bp with riskless rate 2.07%; at $a=10$, ≈1,314 bp with 1.59%. Mechanism: the lagged-growth factor $x_t^{\theta}$ ($\theta=\gamma(a-1)=5$ at $a=6$) in the kernel makes every price proportional to $x_t^{\theta}$, so the mean bill return falls while the stock premium rises — at the cost of strong state dependence (item 3). Lognormal vs two-point makes no material difference.
3. **But conditional expected returns are far too volatile:** for the two-point law at $a=6$, the standard deviation of the conditional expected (bill) return $E_t\{R_{t+1}\}$ is **17.87%** per year — flagged by Abel as an unrealistic implication and a challenge for future research.
4. **Habit formation:** at log utility ($a=1$) all three models coincide. Away from $a=1$ long-lived asset returns explode: $a=1.14$ gives stocks 38.28% and consols 35.16%, $a=0.86$ gives 33.56% / 35.25%. These points sit at the edge of the admissibility band, where $J_t$ approaches zero in some state.

## Robustness / caveats

- Only two growth distributions (two-point, lognormal) and only for panels A–B; no lognormal habit panel (the sufficient admissibility condition requires bounded support).
- iid growth; consumption = dividends; no leverage; no heterogeneity; single shock. The paper itself lists intermediate $D$ and non-iid growth as future work.
- Results are unconditional means; conditional moments (beyond the single 17.87% figure), price–dividend volatility and return predictability are not reported.
- The 17.87% figure is printed as the s.d. of "$E_t\{R_{t+1}\}$" with a garbled superscript; the two-point check above (≈17.9%) identifies it as the bill (riskless-rate) series.

## Critique

- Panel B "solves" the average premium only by choosing $a$ in 6–10; the resulting riskless rate is very volatile, so the model trades one puzzle (low premium) for another (excess interest-rate volatility). The paper is candid about this.
- Panel C shows internal habit is knife-edge in this specification: tiny changes in $a$ move expected stock returns by tens of percentage points. That is evidence of fragility, not a calibration success. Later habit models (e.g. Campbell–Cochrane's external, slow-moving surplus ratio) were designed partly to avoid this.
- The one-period lag ($v_t$ depends on $t-1$ consumption only) makes the habit very short-lived; persistence of the benchmark is what later literature shows matters.
- $a$ is not total effective risk aversion once $\gamma>0$; comparing $a$ across panels is not comparing equal risk attitudes.

## Relevance for practice

- **Conceptual:** internal vs external benchmarks matter for the SDF even when consumption paths coincide — relevant whenever one builds consumption- or benchmark-relative preferences (e.g. relative-performance or peer-benchmark utility for asset managers).
- **Replication:** fully reproducible with moment calculations over a 2×2 state grid — a good unit test for SDF code.
- **For quant investing:** no tradable signal. The lasting lesson is diagnostic: a model calibrated to the average premium must also be checked on conditional moments (riskless-rate volatility, predictability), and a mechanism that produces a large premium through a common state factor $x_t^\theta$ will typically produce enormous time-variation in expected returns.
