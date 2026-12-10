# Revisiting Stylized Facts for Modern Stock Markets

Ethan Ratliff-Crain, Colin M. Van Oort, James Bagrow, Matthew T. K. Koehler, and Brian F. Tivnan. Supplied November 15, 2023 manuscript, arXiv:2311.07738v1. Source: [StylizedFacts_Ratliff_2023.pdf](../../Finance/StylizedFacts_Ratliff_2023.pdf). Nineteen pages including Appendix A read in full. Section 3 gives construction, Sections 4.1–4.8 tests, and Table 1 summarizes results. This is the supplied preprint, not a claim about any subsequent publication version.

## Why this matters

Agent-based models are often judged by whether they reproduce a checklist of return properties. But Cont's original eleven stylized facts synthesized different assets, periods, and clocks. Requiring all eleven from every single-stock simulation may impose a benchmark that real individual stocks do not meet.

The contribution is testing the whole list on the same convenience sample in a modern fragmented US market, while comparing clock time with trade time. Eight facts receive support somewhere in the design, timescale asymmetry receives weak support, and gain/loss asymmetry and the leverage effect do not receive consistent support. Those are sample-specific findings, not a proof that the latter effects never exist or that market regulation caused their absence.

## Sample and observer perspective

The ten stocks are AAPL, AMZN, BRK.B, JNJ, JPM, MSFT, NVDA, TSLA, V, and XOM, five Nasdaq-listed and five NYSE-listed. The sample is October 18, 2018–March 19, 2019, 103 trading days. Selection is explicitly convenient and highly liquid rather than representative of the entire stock market.

Thesys supplies consolidated NMS trades observed from Carteret, New Jersey, the same provider then serving the SEC's MIDAS system. Reporting and transmission latency mean the recorded order is an observer's view, not a definitive globally synchronized execution sequence. Off-exchange trades are included, with different reporting behavior. Approximately 30% of trades occur away from exchanges in the broad description.

Appendix Table 6 gives AAPL 26,039,956 trades and 3,325,011,400 shares. TRF prints are 28.5511% of its trade count but 41.7987% of shares. This difference illustrates why volume clocks and trade clocks should not be equated.

## Return construction and benchmark

Restrict to regular 09:30–16:00 Eastern hours, remove opening/closing auctions using flags, and calculate log returns from the last trade in each sampling interval. In empty clock-time intervals carry the last price forward, yielding zero return. Use only returns whose endpoints lie within the same day; drop incomplete terminal intervals. Event-time aggregation uses successive blocks of trades instead of fixed elapsed duration.

Thus $r_{d,k}(\Delta)=\log P_{d,k}(\Delta)-\log P_{d,k-1}(\Delta)$. No overnight return is included in the tested return series. The treatment of lagged correlation pairs straddling day boundaries after concatenation is not fully specified and must be declared in a replication. Clock-time forward filling creates a sampling effect absent from a pure event clock.

The null comparator consists of 100 generated paths, each with 103 days and 250,000 uniformly timed trades per day. Trade-level log increments are iid Gaussian, written $N(0,0.000696)$. The manuscript does not make the scale argument's variance-versus-standard-deviation convention explicit. It compares empirical statistics with the simulated white-noise range and consistency across stocks. This is a diagnostic benchmark, not a fully specified familywise hypothesis-testing procedure.

## Facts 1–2 and 4: return dependence and tails

Linear ACF is $C(\tau,\Delta)=\operatorname{Corr}(r_t(\Delta),r_{t+\tau}(\Delta))$. For one-minute returns, dependence becomes difficult to distinguish from white noise after roughly eight or nine minutes. Trade-level first-lag correlations are about -0.25 to -0.5, consistent with bid–ask bounce. Later signs differ across stocks and magnitudes are below about 0.02 after ten trades. Very large samples can still put small values outside the Gaussian simulation range. Small linear correlation does not prove full unpredictability, independence, or absence of nonlinear signals.

Excess kurtosis is $K=E[(r-E r)^4]/\sigma^4-3$. At one minute it is roughly 10–1,000 across stocks; at individual trades roughly 100 to over one million. Kurtosis mostly declines with aggregation. JNJ is an important exception in clock time, remaining exceptionally heavy-tailed even at sixty minutes. Event-time aggregation is more nearly monotonic; beyond about 2,500 trades, kurtosis approaches or falls below one.

These results support non-Gaussian return distributions and aggregation toward normal-like fourth moments. They do not estimate a Pareto exponent, prove a power-law tail, or establish an exact limiting distribution. High kurtosis alone also does not uniquely identify the entire shape or central peak. Finite-sample extreme observations can dominate fourth moments, especially in a short calendar window.

## Fact 7: daily normalization and a printed inconsistency

The paper normalizes returns within each day by a daily mean and a daily scale, then recomputes kurtosis. The displayed formula divides by $\sigma(T,\Delta)$ but defines that symbol as the mean squared deviation without a square root. Standard deviation normalization would use

$
\widehat r_{d,k}=\frac{r_{d,k}-\bar r_d}{\sqrt{n_d^{-1}\sum_j(r_{d,j}-\bar r_d)^2}}.
$

Dividing by variance instead changes the relative weights assigned to days and can change pooled kurtosis. The PDF alone does not establish which the code actually used; this ambiguity must remain visible rather than silently treating the printed expression as correct. Figure 4 shows reduced but persistent excess kurtosis at fine scales, reaching Gaussian-benchmark levels at clock intervals around fifteen minutes and above.

This normalization uses the full day's observations, including observations later than an individual return. It is a retrospective decomposition, not a real-time volatility forecast. It is also not a fitted GARCH residual test, although both address mixtures of changing volatility.

## Facts 3 and 9: asymmetries not consistently observed

Gain/loss asymmetry is examined through skewness and the signs of returns exceeding quantiles of absolute magnitude. One-minute skews include AAPL +0.32, AMZN -0.21, TSLA -0.24, and JNJ +1.32. Signs are mixed, and extreme gains outnumber extreme losses for more than half the stocks at many thresholds. This does not test every possible drawdown or first-passage definition of asymmetry. Individual-stock intraday findings cannot automatically refute index-level crash asymmetry.

Leverage is measured as $L(\tau)=\operatorname{Corr}(r_t,r_{t+\tau}^2)$. The expected pattern is negative return followed by elevated volatility, with weaker reverse-lag influence. The observed sign and magnitude vary across stocks and clocks; some show $L(-1)\approx-L(1)$. The study therefore finds no general shared leverage pattern in its sample. It does not claim that financial leverage has no economic effect, or that lower-frequency index returns lack a leverage association.

## Facts 5–6 and 8: clustering and intermittency

Absolute-return ACF is $C_{abs}(\tau)=\operatorname{Corr}(|r_t|,|r_{t+\tau}|)$. For one-minute returns it remains above white-noise comparisons through the 300 tested lags. In trade time it can plateau for over 1,000 trades and then decline or show a cutoff; some stocks remain above 0.01 around 3,000 lags. The event-time shape better supports the qualitative slow-decay claim. No universal fitted exponent or formal test proving asymptotic long memory is supplied. A log-log curve over finitely many lags is not sufficient by itself.

Intermittency is additionally tested using counts of returns above each stock's 99th percentile of absolute return. Count extreme one-minute returns within thirty-minute bins, and extreme trade returns within one-minute bins. Define Fano factor $F=\operatorname{Var}(N)/E[N]$. A homogeneous Poisson count has $F=1$.

Reported one-minute-return Fano factors run from BRK.B 1.98 to JNJ 3.76. Trade-return factors are much larger: AAPL 311.38, MSFT 126.51, and BRK.B 15.79. Appendix A reports the corresponding extreme thresholds, interarrival kurtosis, and more precise values; AAPL's cutoffs are approximately 0.0003 for trades and 0.0028 for one-minute returns.

Overdispersion supports bursts, but varying intraday intensity and heterogeneous trade rates can also make a constant-rate Poisson comparator inappropriate. The result does not uniquely establish a particular stochastic cascade or self-exciting process.

## Facts 10–11: volume and cross-scale dependence

In clock time, correlate share volume with lagged absolute return. The relationship is positive and persists over positive and negative lags; trade counts give similar results. At the single-trade clock, volume means shares per trade, and dependence is mainly contemporaneous or at one trade, with little further lag signal. Changing clocks changes the variable being conditioned on, not merely its units. Table 2's mean trades per minute range from about 100 for BRK.B to 648 for AAPL.

For timescale asymmetry, compare the average fine absolute return within a coarse block with the absolute coarse-block log return. Main settings are one-minute versus thirty-minute blocks, and individual trades versus 1,000-trade blocks. Compute lagged cross-correlations and compare $A(-\tau)$ with $A(\tau)$. The PDF's notation is compressed; a reconstruction should explicitly define the within-block average and use nonoverlapping coarse indices.

The dominant relation is synchronous. There is a small, consistent clock-time difference at one coarse lag, but it is near white-noise magnitudes for some stocks, disappears or varies at further lags, is inconsistent in trade time, and is not consistent when using ten-minute coarse blocks. Hence only weak support for directional cross-scale asymmetry. Lag asymmetry alone does not prove causal information flow.

## Data limitations and use as a model benchmark

Appendix A notes that NYSE Chicago auction flags present in direct feeds are absent for corresponding SIP records. Removing every intraday cross from one feed but not the other would create artificial differences. Open/close auctions can be removed cleanly; not every intraday auction can. Some noisy results may arise from off-exchange reporting, and no complete exchange-only robustness exercise is reported.

Exact replication requires the proprietary trade records, flag filters, timestamp choice, stale/corrected-trade handling, aggregation grids, moment-estimator conventions, missing-bin rules, and random seeds. There is no multiyear holdout, representative random-stock sample, fitted tail-index uncertainty, or multiplicity-corrected conclusion for each of the eleven facts.

The important result is methodological: choose the target asset, period, clock, and statistic before demanding that a model reproduce a universal checklist. Eight broadly supported properties remain useful empirical targets, but their clock dependence and the two missing asymmetries should shape validation. The paper tests financial time-series descriptions; it does not establish an exploitable return forecast or prove that failure to reject a feature in ten liquid stocks represents the entire modern market.
