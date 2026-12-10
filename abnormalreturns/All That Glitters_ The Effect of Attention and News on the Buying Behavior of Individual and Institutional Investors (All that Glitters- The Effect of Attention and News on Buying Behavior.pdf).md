# All That Glitters: The Effect of Attention and News on the Buying Behavior of Individual and Institutional Investors

**Brad M. Barber & Terrance Odean · 2008 · *Review of Financial Studies* 21(2), pp. 785–818 (doi:10.1093/rfs/hhm079) · Source file `Finance/All that Glitters- The Effect of Attention and News on Buying Behavior.pdf` ([PDF](../../Finance/All%20that%20Glitters-%20The%20Effect%20of%20Attention%20and%20News%20on%20Buying%20Behavior.pdf)) · Data: trades from a large discount broker (1991–96), a large retail broker (1997–99), a small discount broker (1996–99), 43 Plexus institutional managers (1993–96); CRSP daily; Dow Jones News Service (1994–99)**

## Claim / contribution

- Buying and selling are not mirror images. To buy, a retail investor searches thousands of stocks; to sell, they pick from the few they hold (mean household: 4.3 stocks worth \$47,334; median 2.61 stocks worth \$16,210), and almost never short (0.29% of positions, 0.78% by value). So **attention shapes the choice set for purchases far more than for sales**: "preferences determine choices after attention has determined the choice set."
- Testable prediction: individuals are **net buyers** (not just heavier traders) of attention-grabbing stocks, whether the attention comes from good or bad news. Institutions, who search with screens, own many names and can short, should show this less or not at all, and (since every trade has a counterparty) should lean toward selling on high-attention days.
- Evidence: three attention proxies (same-day abnormal volume, previous-day extreme return, same-day news), four investor samples, and a Kyle (1985) appendix model in which attention-driven noise buying lowers price impact and raises the insider's profits.
- This is descriptive evidence on order imbalance, not a causal design. The paper is about *who buys*, not about pricing. Return consequences are only claimed via "auxiliary analyses" posted online and not shown.

## Setup

**Investor samples** (common stocks only; mutual funds, ADRs, warrants, options excluded):

| Sample | Period | Accounts | Purchases (mean \$) | Sales (mean \$) |
|---|---|---|---|---|
| Large discount broker | Jan 1991 – Nov 1996 | 66,465 households with stock (of 78,000) | 1,082,107 (\$11,205) | 887,594 (\$13,707) |
| Large retail (full-service) broker | Jan 1997 – Jun 1999 | 665,533 nondiscretionary accounts | 3,974,998 (\$15,209) | 3,219,299 (\$21,169) |
| Small discount broker (stresses execution quality) | Jan 1996 – 15 Jun 1999 | 14,667 individuals (159 professionals dropped; no clear pattern) | 214,273 (\$55,077) | 198,541 (\$55,999) |
| Plexus: 18 momentum / 11 value / 14 diversified managers | Jan 1993 – Mar 1996 | 43 managers | 789,779 / 409,532 / 312,457 (\$886k / \$501k / \$450k) | 617,915 / 350,200 / 202,147 |

The large-discount sample has more buy tickets than sell tickets but roughly equal dollar flows (\$12.1bn vs \$12.2bn). The broker data correlate with TAQ small-trade (< \$5,000) imbalances at 55% (large discount) and 43% (large retail), from Barber, Odean & Zhu (2006), which suggests they are fairly representative of retail flow. The institutional sample is described as "illustrative rather than representative."

**Attention proxies.**
- *Abnormal volume* (contemporaneous): $AV_{it}=V_{it}/\bar V_{it}$, with $\bar V_{it}=\frac{1}{252}\sum_{d=t-252}^{t-1}V_{id}$ and $V$ = CRSP **dollar** volume (NYSE/AMEX/Nasdaq). Sort into deciles daily and split decile 10 into vingtiles 10a/10b. In robustness checks, the Gervais–Kaniel–Mingelgrin measure, a z-score $(V-\bar V)/\sigma$, and a 50-day denominator give very similar results, and so does lagging the sort ($AV_t$ vs imbalance at $t+1$).
- *Previous-day return*: decile sort on $r_{t-1}$, splitting both tails (1a, 1b, 10a, 10b). The lag avoids the problem of today's trades moving today's price. Same-day returns and returns standardised by trailing 252-day volatility give similar results. Zero-return stocks, which can straddle partitions, are assigned the cross-sectional average buys and sells of all zero-return stocks that day.
- *News*: a dummy for at least one Dow Jones story tagging the ticker that day. On an average day 91% of CRSP firms have no news. Some days are missing from the feed, and there is no measure of intensity or salience, so this is the weakest proxy.

**Outcome.** For group $g$, partition $p$, day $t$:
$$BSI_{pt}=\frac{\sum_{i\in p}NB_{it}-\sum_{i\in p}NS_{it}}{\sum_{i\in p}NB_{it}+\sum_{i\in p}NS_{it}},$$
in counts ("number") or in dollars ("value"), reported in percent. Partition-days with fewer than 5 trades are dropped. The statistic is the **time-series mean of daily ratios**, with Newey–West standard errors (lag not reported). Only *executed* trades count, and executed limit orders cannot be told apart from market orders. Across all investors the value-weighted imbalance is identically zero, so a group's positive BSI means someone else is net selling. The authors prefer count imbalances as the measure of decisions; value imbalances overweight wealthy accounts.

## Main results

**Volume (Table 1).** Count BSI, lowest decile → highest vingtile (10b):
- Large discount: $-18.15$ (s.e. 0.98) → $+29.50$ (0.49), rising monotonically; value $-16.28 \to +17.67$. In the top 5% of abnormal volume these investors make nearly twice as many purchases as sales.
- Large retail: $-25.26 \to +19.34$ (peak 22.25 in 10a); value $-21.26 \to +2.02$.
- Small discount: $-20.49 \to +17.31$; value $-22.70 \to +11.78$.
- Institutions have the opposite slope. Value managers go from $34.57 \to 4.83$, momentum from $14.68 \to 6.72$, diversified from $12.52 \to 8.12$. They remain net buyers in levels throughout, so "opposite" refers to the slope.

**Previous-day return (Table 2).** Retail shows a U shape:
- Large discount, count: $29.38$ (worst 5%) → $1.82$ (decile 8) → $23.98$ (best 5%). Value: $29.07 \to -8.62 \to 11.13$.
- Large retail, count: $25.79 \to 9.01$ in the top tail, but value in the top tail is $-7.93$. The winner leg disappears when weighted by dollars.
- Small discount: buys losers ($17.32$) but not winners (count $3.80$, value $-3.59$).
- Institutions follow their style. Momentum: $-21.03$ (losers) vs $+21.50$ (winners), value-weighted $-30.45$ vs $+36.37$. Value: $+17.26$ vs $-17.32$. No institutional group is a net buyer at **both** extremes. The loser leg is the robust part of the retail U; the winner leg depends on broker and weighting.

**News (Table 3, Panel A).** Count BSI, news vs no-news: large discount $9.35$ vs $2.70$; large retail $16.17$ vs $-1.84$; small discount $6.76$ vs $-0.66$. Value imbalances move the same way but are near zero or negative in level (large discount $0.07$ vs $-5.62$; large retail $-2.36$ vs $-14.59$). Within positive-, negative- and zero-return days, retail BSI is always higher on news days, and higher on negative- than positive-return days (large discount, negative-return days: $17.39$ news vs $8.86$ no news). Two candidate explanations: the disposition effect, or resting buy limit orders filling on down days. The data cannot separate them. Value managers buy *less* on news days ($6.36$ vs $10.96$).

**Joint 3×3×2 sort (Fig. 3; volume and return each 30/40/30, crossed with news).** BSI rises with volume within every return bin. The two-tail return pattern survives within volume bins at the large discount broker; elsewhere only the loser side is consistent. The authors rank the proxies volume > return > news.

**Size (Table 4, large discount; NYSE 30/70 breakpoints applied to all stocks; all-stock sort breakpoints kept).** The effect is **not** a small-cap phenomenon:
- Volume: small caps $-16.11 \to 20.77$; large caps $-31.89 \to 28.26$.
- Return, worst/best tail: small $24.88/26.98$, mid $32.71/20.85$, large $38.73/7.76$. For large caps the winner leg nearly vanishes, and at the large retail broker it does vanish (fn. 17).
- News vs no-news: small $19.87/7.53$, mid $13.38/3.12$, large $6.52/-2.91$.

The bias may be the same across sizes even though its price impact differs.

**Announcements (Fig. 4).** Earnings (Compustat) and dividend (CRSP) windows $[t-1,t+2]$ produce patterns qualitatively similar to other days.

## Ruling out short-sale constraints (Sec. 5)

The alternative story: attention raises disagreement, bullish individuals buy, and bearish individuals cannot short. The test restricts each investor to **stocks they already own**, which they can sell freely (Table 5). The levels are strongly negative because owners mostly sell, but the slopes remain:
- Volume, large discount: $-54.22 \to -24.97$; small discount $-24.25 \to -17.32$. Large retail is flatter and non-monotone at the top ($-28.74 \to -12.27$ in 10a, then $-15.01$ in 10b).
- News vs no-news: large discount $-40.91$ vs $-45.05$; large retail $-15.38$ vs $-21.42$; small discount $-22.14$ vs $-32.77$.
- Return: owners buy more after big **losses** (large discount $-9.68$ in 1a vs $-48.12$ in decile 8). After big gains the imbalance does not rise ($-33.95$ in 10b, roughly mid-range). This matches the disposition effect: owners sell winners and average down on losers.

In an unreported check, stocks with and without exchange-traded options show very similar patterns. Taken together, short-sale constraints plus disagreement do not fully explain the retail results. The small-discount holdings test ends in December 1998, not June 1999.

## Appendix model

Kyle-type setup: dates 0–3 with trading at 1 and 2; terminal value $v=y_1+y_2$, $y_t\stackrel{iid}{\sim}N(0,\phi^2)$. A risk-neutral insider sees $y_t$ before trading at $t$, and $y_t$ becomes public at $t+1$. A competitive, risk-neutral market maker sets price by zero expected profit; $P_0=0$, $P_3=v$. Attention at $t=2$ is $y_1^2$. Noise buys and sells are independent Gaussians with
$$E[b_2\mid y_1]=m(A+y_1^2),\qquad E[s_2\mid y_1]=m\big(A+\kappa y_1^2+(1-\kappa)\phi^2\big),\quad 0\le\kappa<1,$$
and variances equal to mean$/\psi^2$. Unconditional expected net noise demand is zero because $E[y_1^2]=\phi^2$. The variance-proportional-to-mean assumption is supported by fn. 21: purchase variance is higher in high-attention partitions in the data. Writing $Q=\sigma_{b2}^2+\sigma_{s2}^2=\frac{m}{\psi^2}\big[2A+(1+\kappa)y_1^2+(1-\kappa)\phi^2\big]$ and $n=E[b_2-s_2\mid y_1]$, Lemma 1 (eqs. 6–9) gives, with $x_2=\alpha+\beta y_2$ and $P_2=\mu+\lambda d_2$,
$$\alpha=0,\quad \beta=\frac{\sqrt{Q}}{\phi},\quad \lambda=\frac{\phi}{2\sqrt{Q}},\quad \mu=y_1-\lambda n .$$
**Proposition 1** (the only one): expected insider profit, which equals expected noise-trader loss,
$$E[x_2(v-P_2)\mid y_1]=\tfrac12\beta\phi^2=\frac{\phi}{2\psi}\sqrt{m\big[2A+(1+\kappa)y_1^2+(1-\kappa)\phi^2\big]}$$
is increasing in $y_1^2$. More attention means noisier order flow, more insider camouflage and larger aggregate noise losses. The printed eq. (16) drops a $\phi^2$ in the intermediate step "$\beta-\lambda\beta^2\phi^2$" (it should read $\beta\phi^2-\lambda\beta^2\phi^2$), but the final expression is correct. The implied testable claim is that stocks heavily bought by attention-driven investors underperform. A simulation (100,000 draws, $\phi=A=m=\psi=2$, $\kappa=0.5$, no negative Gaussian quantities realised) reproduces the rising volume curve and the U-shaped return curve (Fig. 1). Attention-driven buying is **assumed**, not derived.

## Robustness / caveats

- **Proxy endogeneity.** Volume is sorted on the *same day*, and the retail trades are themselves part of that volume. The lagged-volume check is only described as "qualitatively similar." The news dummy has no tone or intensity and has missing days, which must not be coded as "no news."
- **Executed-order bias.** Limit orders filling mechanically on down days could produce part of the loser-side and negative-return-day buying.
- **Samples.** Each covers a different period with no common panel. The institutional sample is small and only illustrative. Count and value imbalances can disagree in sign. Newey–West lag and tie/eligibility rules for short histories are not reported.
- **No return evidence in the paper.** The statements that attention buying does not pay and may move prices refer to unshown auxiliary analyses. Related evidence cited: Seasholes & Wu (2004) find Shanghai price-limit-hit buying by individuals reverses within 10 days. Odean (1999) finds that stocks retail investors buy underperform those they sell.

## Critique

- The core asymmetry result is clean and has been replicated many times since (it is the canonical reference for "retail net buying of salient stocks"). The holdings-restricted test is a strong design choice against the Miller/short-constraint story.
- The "U shape" is overstated in the abstract. It is robust for losers; for winners it holds only at the large discount broker in counts and weakens for large caps, in value weights and at the other brokers. Read it as "losers + volume + news" rather than a symmetric U.
- The model is a consistency device. It reproduces the shapes by construction ($y_1^2$ enters buys with coefficient 1 and sells with $\kappa<1$) and its pricing implication (Proposition 1) is not tested in the paper.
- Institutional "contrarian" behaviour on volume may just reflect patient (value-style) liquidity provision. Decision timestamps are available in the Plexus data but not used.

## Relevance for practice

- **Retail flow forecasting.** High abnormal dollar volume, large overnight losers and news days predict retail *net buying*, not just activity. This is useful for liquidity provision, for predicting which side of the book retail sits on, and for interpreting retail-flow signals (e.g., later Robinhood/TAQ-BJZZ work).
- **Asset-pricing link.** This is the micro-foundation for the high-volume return premium (Gervais–Kaniel–Mingelgrin), for attention-driven short-term overpricing and reversal, and for the "attention" factors that use news, Google searches or extreme returns (MAX). The loser-side buying plus the disposition effect helps explain slow incorporation of bad news.
- **Signal construction.** Imbalances in counts and in dollars can have opposite signs, so pick the one that matches your mechanism. Sort on lagged information if you want a tradable signal, because the paper's volume sort is contemporaneous.
- Do not read this paper as evidence for a profitable "short the glitter" rule. It contains no portfolio returns, costs or out-of-sample tests.
