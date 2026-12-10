# Day trading for a living?

**Fernando Chague, Rodrigo De-Losso, Bruno Giovannetti · 2020 (working paper, June 13, 2020; SSRN 3423101) · unpublished short note · 9 pp. · Source file `Finance/retailinvesting_2020a.pdf` ([PDF](../../Finance/retailinvesting_2020a.pdf)) · Data: CVM (Brazilian SEC) account-level day-trade profits in mini-Ibovespa futures, 2012–2017; 19,646 individuals who started day trading in 2013–2015**

## Claim / contribution

- Retail day trading is "virtually impossible" as a livelihood. Of the 1,551 entrants who kept day trading for more than 300 days, **97% lost money after fees**. Only **17 (1.1%)** earned more than the Brazilian minimum wage (US\$16/day) and **8 (0.5%)** more than a bank teller's starting salary (US\$54/day). The best trader averaged **US\$310/day with a daily standard deviation of US\$2,560**.
- The share of profitable traders **falls monotonically with the number of days traded**. Self-selection (good traders stay) or learning by doing would predict the opposite. The pattern looks like repeated gambling: the more rounds, the lower the chance of being ahead.
- **No learning.** Among persistent traders, daily profit does not rise with experience (fixed-effects panel, Table 1). The authors say this is the first test of learning among frequent day traders. It speaks directly to the pitch of day-trading course providers.
- **Relation to Barber, Lee, Liu & Odean (2014) and Barber et al. (2019).** These also found under 3% of frequent day traders consistently profitable, but the 2014 paper (sample 1992–2006) reports top traders with large, consistent profits. The best traders here are far less impressive. The authors attribute the gap to competition from institutional HFT, but they do not test this.

## Setup

- **Market.** Mini-Ibovespa futures, on an index of the 66 most liquid Brazilian stocks. By the FIA 2018 report this is the third most traded equity-index derivative worldwide: 706m contracts, against 445m for E-mini S&P 500 futures. A day trade means buying and selling the same quantity of the same asset on the same day.
- **Entrants.** 2012 is used only for screening. A 2013 entrant has no day trades in 2012, a 2014 entrant none in 2012–13, and so on. "New" therefore means new to this dataset, and prior trading in other assets is not ruled out. The sample is the 19,646 entrants of 2013–2015. The 53,246 entrants of 2016–17 (2.7× as many) are dropped so that everyone included can be followed for at least two years.
- **Profit.** Daily US\$ profit per person, gross and **net of exchange and brokerage fees**. Taxes, platform costs and course fees are excluded, so net profit **overstates** take-home income. The paper gives no fee schedule, no BRL→USD conversion rule, and no capital or margin base. All results are **dollar P&L, not returns**.
- **Persistence groups (number of active trading days):**

| Days traded | 1 | 2–50 | 51–100 | 101–200 | 201–300 | >300 |
|---|---:|---:|---:|---:|---:|---:|
| Individuals | 1,111 | 9,978 | 3,100 | 2,738 | 1,168 | 1,551 |
| Share | 5.7% | 50.8% | 15.8% | 13.9% | 5.9% | 7.9% |
| Positive gross profit (Fig. 1, read off) | ≈35% | ≈22% | ≈17% | ≈14.5% | ≈13.5% | ≈11.5% |
| Positive net profit (Fig. 1, read off) | ≈30% | ≈15.5% | ≈9% | ≈7% | ≈5.5% | 3.0% (47/1,551) |

  Only the >300 net figure (47 traders) is reported as a number; the others are read from the plot. The figure shows 95% confidence bands, but their construction is not stated.

- **Learning regressions (persistent group, $N=714{,}637$ investor-days, so about 461 active days per trader on average):**
$$\pi_{id}=a_i+b\,\text{seq}_{id}+u_{id},\qquad \pi_{id}=a_i+c_1\,\text{first third}_{id}+c_3\,\text{last third}_{id}+u_{id},$$
  Here $\text{seq}$ counts the trader's own active days (1, 2, …). The dummies mark the first and last thirds of each trader's days, with the middle third as the base. Both specifications have trader fixed effects and SEs clustered by investor. Learning would show up as $b>0$, or as $c_3>0$ with $c_1<0$. The paper is inconsistent about the cutoff: "at least 300 days" in the text and Table 1, "more than 300" in the grouping and abstract.

## Main results

**Table 1 (daily profit in US\$; clustered SE in parentheses).**

| | (1) Gross | (2) Gross | (3) Net | (4) Net |
|---|---:|---:|---:|---:|
| seq | 0.005 (0.011) | | −0.019* (0.011) | |
| first third | | −0.533 (2.490) | | 1.742 (2.757) |
| last third | | −0.120 (3.396) | | −5.769 (3.596) |
| constant | −29.47*** (2.72) | −28.07*** (1.53) | −44.99*** (2.85) | −48.45*** (1.63) |
| $R^2$ | 1.32% | 1.32% | 2.04% | 2.04% |

- **No improvement with experience.** The gross experience slope is zero. The net slope is slightly negative (about −2 cents per extra day, $t\approx-1.7$). In the tercile specification, the net last-third coefficient is −5.8 with $t\approx-1.6$, so if anything traders do worse later.
- **The constants are informative, although the paper never discusses them.** Column 2 gives the middle-third mean, so gross P&L averages roughly **−US\$28/day** before fees. Column 4 puts net P&L at about **−US\$48 to −50/day**. Implied fees are about US\$20 per active day. The authors don't decompose this, but persistent traders on average **lose money before costs**: fees deepen the losses but do not create them. On top of that, only about 11.5% are gross-profitable.
- **Gross flat, net falling.** This suggests that **fees per day rise with experience**, presumably as traders scale up contracts or round trips. Volume is not reported, so this cannot be checked. $R^2$ is identical within each pair of columns, so the experience variables add essentially nothing; fit comes from the fixed effects.
- **Winners (Fig. 2).** The 47 net-profitable persistent traders are mostly clustered between US\$0 and 40/day. The eight above the teller line have daily standard deviations of **US\$632–3,308**, so a typical day's swing is ten or more times the mean.
- **Wage benchmarks (fn. 6).** Minimum wage: US\$3,965.96/yr (2013–17 average). Teller: US\$13,648.86/yr, the 2016 union–bank floor, including legal benefits. The paper doesn't state how these become US\$16 and US\$54 per day; it looks like division by about 250.

## Robustness / caveats

- **Selection on survival.** Persistence is chosen after entry. Losses, liquidity constraints or loss of interest drive exit, so the slope across groups in Fig. 1 is not causal. It still refutes the claim that persisting selects a profitable group.
- **No risk or capital normalization.** P&L is in dollars, with no information on margin posted, contracts traded or account equity. Dollar profit can trend with position size, so "no learning in dollar profit" is not "no learning in return per contract". Learning is never measured per unit of risk or volume.
- **Calendar effects.** There are no time fixed effects, so market conditions over 2013–17 load on seq within each entry cohort.
- **Rich-list luck.** The paper presents the top trader as unimpressive, but does not test whether the 47 winners differ from what chance would produce. As a rough check (my calculation, assuming about 460 days): US\$310 / (2,560/√460) gives $t\approx2.6$. Under a zero-mean null, the maximum $t$ across 1,551 traders would typically be around 3. **Even the best trader is consistent with luck.** Per-trader day counts are not reported, so this is only indicative.
- **Thin evidence.** One table and two figures. There is no split by entry cohort, no robustness to the 300-day cutoff, no distribution of cumulative losses, and nothing on the 18,095 non-persistent entrants beyond Fig. 1.

## Critique

- The headline result (97% of persistent traders lose) is robust and easy to believe. The more striking and under-reported fact is the **negative gross mean**. This is a market where retail day traders are, on average, the losing side before costs. That fits either adverse selection against faster or informed counterparties, or noise trading with a negative edge (bid–ask crossing). The data cannot separate the two.
- The roulette analogy is apt only partly. In roulette, the falling share of winners comes mechanically from a fixed negative mean plus √T scaling. The same mechanism (mean about −US\$50/day, SD large) explains Fig. 1 without any trader-level heterogeneity, so Fig. 1 alone does not show that *nobody* has skill. It shows that skill is too rare or too small to offset costs.
- The learning test has low power for detecting skill improvements on the scale of fees. The clustered SE on last third (about US\$3.6) means improvements of a few dollars a day cannot be ruled out. They would still be far too small to turn a −US\$50/day mean positive.
- The policy framing (Zingales "watchdog" epigraph, course providers) is advocacy, but the numbers support it. The paper never examines course takers specifically; there is no data on who took a course. So the claim about courses is an inference from the population as a whole.

## Relevance for practice

- **For retail-flow analysis.** Brazilian mini-index futures retail flow is a large, persistent, negative-gross-alpha population, so it is "dumb money" in a strict sense. Its counterparties (market makers, HFT) collect roughly that gross loss. This is useful context for debates on retail-flow internalization and PFOF.
- **For evaluating "track records".** With thousands of traders, a handful of US\$100–300/day averages with SD in the thousands is exactly what chance produces. Any claimed retail or prop record should be judged on $t$-stats after adjusting for the number of candidates (deflated Sharpe logic), not on raw average P&L.
- **Cross-reference.** Contrast with Coval–Hirshleifer–Shumway, [Can Individual Investors Beat the Market?](<Can Individual Investors Beat the Market? (RetailInvesting_2021.pdf).md>), which reports persistent skill among a subset of US discount-brokerage clients using early-1990s data. Barber–Lee–Liu–Odean (2014) and Barber et al. (2019, "Learning, fast or slow") are the closest comparisons; earlier, more favourable day-trader studies (Linnainmaa 2003/2005, Jordan–Diltz 2003, Choe–Eom 2009, Ryu 2012, Kuo–Lin 2013) do not split one-off from regular traders.
