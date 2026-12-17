# Liquidity surfaces and the information in the spread

**Note for the coauthors · Results saved on 17 December 2026 at 00:01, Casablanca time**

The project asks a simple question: how much does the observed cost of trading depend on the quantity and the time allowed for execution? A liquidity surface records one cost for every quantity and deadline. A second question asks how much the spread observed before trading explains the liquidity surface.

The completed pooled regressions show positive associations between preceding spread and average surface costs. The spread nevertheless explains less than 1% of the cost variation remaining after date and clock effects in every pooled whole-surface or pooled regional regression reported below. The completed sample does not support a universal claim that spread is more informative for large quantities than for small quantities.

The liquidity surface uses recorded executions and recorded order books. The liquidity surface does not simulate executions. The current liquidity surface is a **minimum observed cost with hindsight**. An investor would not know the cheapest sequence of future executions when the investor starts trading.

The regression results below use the completed full-history sample. The earlier charts for one day or three stocks over one month answer a narrower question and use different regression specifications. The completed full-history results should not be read as a confirmation of every pattern in the earlier charts.

# 1. How we define a liquidity surface

## Recorded executions and the cost of one execution

Fix one ticker, one trading date and one side: buy or sell. The source is the Nasdaq order book and execution history supplied by LOBSTER. The source does not cover every trading venue.

An **execution group** combines consecutive recorded visible executions with the same timestamp and the same trading direction. An execution group can include executions at more than one price. We retain the full execution group. We never take a fraction of an execution group. The execution groups are not identified parent orders submitted by one investor.

For execution group j, let q_j be the number of shares, and let p_j be the volume-weighted execution price in dollars per share. Let a_j and b_j be the best ask and best bid immediately before the first recorded execution in execution group j. The midpoint m_j and execution cost k_j are:

```math
m_j=\frac{a_j+b_j}{2},\qquad
k_j=10{,}000\,s\,\frac{p_j-m_j}{m_j}.
```

The index j identifies an execution group. The side s equals +1 for a buy and −1 for a sell. The multiplication by 10,000 expresses the execution cost in basis points. One basis point is 0.01%. A buy above the midpoint has positive cost. A sell below the midpoint also has positive cost.

The midpoint in the formula is the midpoint immediately before **each execution group**, rather than the midpoint at the start of the full programme. We call the resulting benchmark the **child midpoint**. The child-midpoint benchmark measures execution prices relative to the local quoted midpoint and largely removes price movements between execution groups. Fees and rebates are not included.

## The minimum cost before a deadline

Let t be the programme start, Q the required number of shares, and τ the time allowed for execution. Consider only execution groups on the chosen side that start at or after t and finish at or before t + τ.

For each eligible execution group j, the variable z_j equals one when the execution group is selected and zero when the execution group is skipped. The symbol z represents the choices for all eligible execution groups. The surface cost is:

```math
C_s(t,Q,\tau)
=\min_{z}\left\{\frac{1}{Q}\sum_j z_jq_jk_j\right\},
\qquad
\sum_j z_jq_j=Q,\qquad z_j\in\{0,1\}.
```

The function C_s is the liquidity surface for the chosen ticker, date and side s. The sum adds the costs of the selected execution groups, weighted by the selected numbers of shares. The division by Q gives an average cost in basis points. The minimum chooses the cheapest eligible combination. The exact-quantity condition requires the selected execution groups to add to exactly Q shares.

The selected execution groups appear in recorded chronological order. The selected execution groups can finish well before the deadline. The selected execution groups do not need to follow a regular schedule. There is no requirement to trade near the deadline, to trade a fixed number of times per hour, or to follow TWAP.

**Example.** Suppose the target is 300 shares within ten minutes. The recorded buy execution groups contain 100 shares at a cost of 0.4 basis points, 200 shares at a cost of 0.6 basis points, and 300 shares at a cost of 0.8 basis points. Suppose all three execution groups finish within ten minutes. The first two execution groups give a cost of (100 × 0.4 + 200 × 0.6) / 300 = 0.533 basis points. The single 300-share execution group gives a cost of 0.8 basis points. The surface records 0.533 basis points. The execution times can be the second and fifth minutes; no execution near the tenth minute is required. The example illustrates the definition and is not a result from the data.

An exact quantity can be unavailable even when enough shares trade before the deadline. For example, execution groups of 100 and 200 shares cannot produce exactly 250 shares without splitting an execution group. A cell with no exact eligible combination remains missing. A missing cell does not automatically mean that a real investor could not trade the requested quantity.

## What the slopes mean

For a fixed quantity, a longer deadline includes every eligible combination from a shorter deadline and may add cheaper combinations. The minimum cost therefore cannot increase when the deadline increases, provided the shorter-deadline cell is available. The decreasing horizon slope follows from the minimum-cost definition; the decreasing horizon slope is not separate empirical evidence.

A larger quantity changes the exact-quantity condition. A cheap large execution group can make a larger quantity cheaper per share than a smaller quantity. The minimum-cost definition does **not** guarantee an increasing cost with quantity. We do not impose an increasing quantity slope, change costs to obtain an increasing quantity slope, or fill missing observations before regression.

The minimum selects executions that already happened. The minimum does not describe the additional market impact of a new order inserted into the recorded market. The liquidity surface is therefore a historical description of observed execution opportunities, rather than a trading strategy or a causal estimate of market impact.

# 2. How we compute the liquidity surfaces

## Assets, dates, clock times and quantities

| Sample | Coverage |
| --- | ---: |
| Source history | 195 tickers; 80,907 ticker–dates; 2 January 2025 to 16 September 2026 |
| Regression input history | 75,988 eligible ticker–dates; 407 actual dates; 3 February 2025 to 16 September 2026 |
| Regression start times | 5,070,496 ticker–date–start observations before cell-specific availability checks |
| Surface grid | Up to 30 quantities × 11 horizons, separately for buys and sells |

The construction uses every delivered ticker and date that passes the source checks. The set contains equities and exchange-traded funds. Coverage varies by ticker. The regression sample starts later than the source sample because the volume normalization requires twenty preceding completed exchange sessions.

Programme starts occur every five minutes in New York time. On a normal trading day, programme starts run from 09:30 through 15:00. The last programme start leaves room for the longest deadline before the 16:00 close. Early-close days use the actual earlier close.

Every surface has the same eleven horizons: **10, 15, 20, 25, 30, 35, 40, 45, 50, 55 and 60 minutes**. The five-minute frequency refers to programme start times. The horizons are measured in minutes, not seconds.

The 3D surface viewer uses a share-quantity grid fixed within each ticker across all dates. The largest quantity equals the largest eligible observed one-hour same-side volume across the ticker's dates and five-minute programme starts. The grid normally has thirty quantities from 200 shares to the largest quantity. A ticker with a maximum below 200 shares uses smaller positive whole-share quantities. The largest quantity is a historical display limit; the largest quantity is not an amount guaranteed to be feasible at every start.

The regression heatmaps use a separate quantity grid so that quantities are comparable across tickers. Let A_d be the average daily number of visible Nasdaq shares executed during regular trading hours over the twenty exchange sessions immediately before date d. We count both execution directions once and require all twenty preceding sessions. The current day's eventual volume never enters A_d.

For a chosen relative quantity ρ, the regression quantity is:

```math
Q_d(\rho)=\operatorname{round}(\rho A_d).
```

The symbol Q_d is the requested number of shares on date d. The symbol ρ is a fraction of the preceding average daily volume A_d. The rounding operation chooses the nearest whole share, with a half share rounded upward. A quantity rounded to zero is unavailable. The regression grid contains thirty logarithmically spaced fractions from **0.01% to 2% of A_d**. For example, a relative quantity of 0.1% means 1,000 shares when A_d is one million shares, and 5,000 shares when A_d is five million shares.

The regression quantity is fixed in relative-volume terms, rather than fixed in shares across dates or tickers. Costs and spreads in basis points make price levels more comparable. Relative quantities make trading sizes more comparable. Fixed effects do not replace either normalization.

## Computation and display

The computation starts from the recorded execution groups and the order book immediately before every execution group. An exact discrete search keeps the cheapest attainable cost at every whole-share quantity. Each execution group can be selected at most once. The search adds execution groups in finishing-time order and records the minima at each deadline. The search avoids listing every possible combination, but the minimum is the same minimum as in the formula above.

The programme-start-midpoint benchmark is also available in the 3D viewer. The programme-start-midpoint benchmark compares all execution prices with the midpoint strictly before the programme start and therefore includes price movements during the programme. The programme-start-midpoint minimum and the child-midpoint minimum are optimized separately. The cheapest combination under one benchmark need not be the cheapest combination under the other benchmark. **All regression results in the note use the child-midpoint benchmark.**

For easier viewing, the 3D viewer subtracts each displayed surface's lowest observed cost so that the displayed minimum is zero. Optional pale spline estimates fill some missing display cells. The regressions use the original observed costs, before the display subtraction and without spline estimates.

# 3. Individual-ticker regressions

## The preceding spread and the regression model

The main predictor is the full quoted spread in basis points: 10,000 × (ask − bid) / midpoint. The predictor is averaged over the **preceding** one, five or twenty seconds. The average gives each quote the weight of the time for which the quote was in effect. The interval ends immediately before the programme starts. No future spread enters the current regression tools. The results shown below use the preceding twenty seconds.

For one ticker, one side, one relative quantity ρ and one horizon τ, we estimate:

```math
c_{d,t}(\rho,\tau)
=\alpha+\delta_d+\gamma_t+\beta S_{d,t,L}
+\varepsilon_{d,t}.
```

The outcome c is the raw child-midpoint surface cost in basis points. The index d identifies the actual trading date. The index t identifies an exact five-minute New York start time, such as 10:00. The symbol L is the preceding-spread window in seconds. The variable S is the average preceding spread in basis points. The coefficient α is a constant. The date fixed effect δ_d allows a different average cost on every actual date. The clock fixed effect γ_t allows a different average cost at every start time. The coefficient β measures the association between the preceding spread and surface cost after the date and clock effects are removed. The error ε is the remaining unexplained cost.

We use ordinary least squares: the regression chooses the spread slope and fixed effects that minimize the sum of squared cost errors. The current full-history baseline uses no spread cutoff and does not remove outliers.

The date effect is an effect for each actual calendar date, rather than an effect for the first, second or third day of a month. The clock effect accounts for regular patterns such as higher costs near the open. The regression compares deviations from usual date and clock patterns.

We run a separate regression for each of the 330 quantity–horizon cells and for each side. An observed cell enters a cell regression even if another cell is missing at the same start. Each cell regression keeps the cell's relative quantity and horizon fixed, but different cells can have different available start times.

We also calculate one whole-surface mean and four regional means. The regions use a fixed division: **small quantities are at most 0.1% of preceding average daily volume; large quantities exceed 0.1%; short horizons are 10–35 minutes; long horizons are 40–60 minutes**. The division differs from the original 3,000-share division used in the early AMZN exercise.

For the whole surface or a region, we average the predeclared cells with equal weights. A mean enters the regression only when **every cell in the whole surface or region is observed** at that start. The cells therefore remain the same whenever the mean is observed. The start times and trading dates contributing to different regions can still differ.

The tools also offer a smaller set of cells selected using availability alone. For each cell, we first calculate the available fraction of starts within each ticker. We then average the ticker fractions with equal ticker weights. A cell must reach at least 95% on both sides. No cell meets the rule across the full pooled sample. The resulting global common-cell results are unavailable. We retain the rule and do not lower the threshold or replace the missing common-cell results with changing available-cell averages.

Uncertainty allows observations within the same trading date to be related. The reported standard errors are clustered by trading date. A start that cannot contribute to identification of the fixed effects is removed. The number of observations counts programme start times, rather than individual executions.

## How to read the results

The slope β is measured in cost basis points per one spread basis point. A slope of 0.005 means that a one-basis-point wider preceding spread is associated with a 0.005-basis-point higher cost, after the fixed effects. A positive slope does not establish that the spread causes higher execution cost.

The t statistic is the slope divided by the standard error. A larger absolute t statistic means stronger evidence against a zero slope under the stated inference assumptions. The reported **partial R²** is the fraction of cost variation explained by the spread after the date and clock effects are removed. The partial R² does not count the cost variation already explained by the fixed effects. A statistically significant slope can have a very small partial R².

The heatmaps also report p values and Benjamini–Hochberg false-discovery-rate q values. The adjustment accounts for testing many cells together, separately for each ticker, side and spread window. A small q value concerns statistical evidence across the cell family, rather than the economic size of the association.

The following table shows the whole-surface regressions for AMZN, GOOGL and ORCL. The examples cover eligible dates from 3 February 2025 to 10 September 2026. Each ticker has 26,893 possible starts before missing-cost and regression checks. The whole-surface requirement leaves far fewer starts.

| Ticker / side | β | t | Partial R² (%) | Starts used |
| --- | ---: | ---: | ---: | ---: |
| AMZN / Buy | 0.000457 | 2.25 | 0.597 | 2,824 |
| AMZN / Sell | 0.000761 | 4.36 | 1.323 | 2,846 |
| GOOGL / Buy | 0.000790 | 2.98 | 1.084 | 3,000 |
| GOOGL / Sell | 0.001041 | 4.35 | 2.355 | 3,293 |
| ORCL / Buy | -0.000218 | -0.30 | 0.056 | 3,856 |
| ORCL / Sell | 0.000596 | 0.81 | 0.371 | 3,715 |

Slope units are cost basis points per spread basis point. Standard errors allow dependence within each trading date. The table reports partial R² in percent, rather than as a fraction.

AMZN and GOOGL have positive whole-surface associations on both sides. ORCL has no clear whole-surface association: the buy t statistic is −0.30 and the sell t statistic is 0.81. The regional results also differ across tickers:

| Ticker / side | Small, short | Small, long | Large, short | Large, long |
| --- | ---: | ---: | ---: | ---: |
| AMZN / Buy | 0.129 | 0.006 | 0.747 | 0.748 |
| AMZN / Sell | 0.104 | 0.007 | 1.702 | 0.524 |
| GOOGL / Buy | 0.923 | 0.197 | 1.277 | 2.482 |
| GOOGL / Sell | 1.391 | 0.306 | 2.463 | 3.080 |
| ORCL / Buy | 0.826 | 0.437 | 0.004 | 0.508 |
| ORCL / Sell | 0.874 | 0.121 | 0.748 | 0.604 |

Every number in the regional table is a partial R² in percent. For AMZN buys, large/short costs have a higher partial R² than small/short costs, but the large/short regression uses 2,824 starts and the small/short regression uses 26,188 starts. For ORCL buys, small/short costs have a partial R² of 0.826%, while large/short costs have a partial R² of only 0.004%. Differences in available starts prevent a clean comparison of regions without an additional same-observation check.

Across all 195 tickers, the whole-surface regression is estimable for 174 buy samples and 173 sell samples. The spread slope is positive for 153 of the 174 buy samples and 155 of the 173 sell samples. The median partial R² among estimable whole-surface regressions is 0.574% for buys and 0.838% for sells. A completed ticker report can contain unavailable regressions when exact quantities leave too few usable observations.

# 4. Pooled multi-asset regressions

## The pooled regression model

The pooled regression combines tickers at a fixed relative quantity, horizon and side. The pooled regression also uses the whole-surface mean and the same four regional means. The pooled regression is:

```math
c_{i,d,t}(\rho,\tau)
=\alpha+\delta_{i,d}+\gamma_{i,t}
+\beta S_{i,d,t,L}+\varepsilon_{i,d,t}.
```

The new index i identifies the ticker. The outcome c and preceding spread S remain measured in basis points. The relative quantity ρ and horizon τ remain fixed within each regression. The fixed effect δ_{i,d} gives every ticker on every actual trading date a separate average cost. The fixed effect γ_{i,t} gives every ticker at every five-minute clock time a separate usual cost. The error ε is the remaining unexplained cost. The coefficient β is one common spread slope across the included tickers.

The pooled fixed effects are stronger than adding separate ticker, date and clock effects. For example, the pooled model allows AMZN and ORCL to have different average costs on the same date and different usual cost patterns at 10:00. The ticker-by-date effect also absorbs any variable that is constant within a ticker's date, including the level of the preceding average daily volume. A separate daily-volume fixed effect is therefore unnecessary in the current specification. The quantity normalization still matters because changing the requested quantity changes the economic question.

Each included ticker receives the same total regression weight within the actual regression sample. A ticker with more available starts therefore does not receive more total weight merely because the ticker has more observations. The precise weight is proportional to one divided by the ticker's number of included starts. The pooled regression minimizes the weighted sum of squared cost errors. Tickers can differ across cells and regions because exact quantities are not always available.

Standard errors allow observations to be related within a ticker and within an actual trading date. The two-way cluster calculation adds the ticker and date components and subtracts the overlapping ticker–date component. The calculation uses the actual fixed-effect rank and finite-sample corrections. A slope with unavailable clustered inference is labelled unavailable rather than assigned an invented standard error.

The pooled model does not assume that ticker fixed effects remove every difference between securities. Relative tick size, hidden liquidity and differences in spread sensitivity can remain. The common slope is a summary association across the included securities. The completed pooled regressions use spread alone as the liquidity predictor; the new activity, depth and volatility predictors are currently part of the individual-ticker extension.

## Pooled results and the same-observation check

The table uses the preceding twenty-second spread, the complete predeclared cells for every average, equal total ticker weights, and the ticker-by-date and ticker-by-clock fixed effects described above. All ten displayed slopes are positive.

| Side / region | β | t | Partial R² (%) | Starts used | Tickers |
| --- | ---: | ---: | ---: | ---: | ---: |
| Buy / Whole surface | 0.001550 | 2.94 | 0.024 | 365,572 | 175 |
| Buy / Small, short | 0.005003 | 4.88 | 0.510 | 2,242,999 | 179 |
| Buy / Small, long | 0.001648 | 5.70 | 0.036 | 3,769,763 | 179 |
| Buy / Large, short | 0.003493 | 3.41 | 0.184 | 415,516 | 180 |
| Buy / Large, long | 0.001751 | 4.76 | 0.077 | 2,863,712 | 186 |
| Sell / Whole surface | 0.002493 | 4.43 | 0.049 | 378,496 | 175 |
| Sell / Small, short | 0.004225 | 4.52 | 0.256 | 2,270,868 | 178 |
| Sell / Small, long | 0.001445 | 2.85 | 0.014 | 3,757,462 | 179 |
| Sell / Large, short | 0.003161 | 4.20 | 0.152 | 429,611 | 178 |
| Sell / Large, long | 0.001360 | 4.95 | 0.068 | 2,934,921 | 185 |

The spread explains 0.024% of remaining whole-surface cost variation for buys and 0.049% for sells. Small/short regional means have a higher partial R² than large/short regional means in the pooled table: 0.510% versus 0.184% for buys, and 0.256% versus 0.152% for sells. The results therefore do not show a universal large-quantity pattern. The regions have different samples, so the table is not a formal test that one regional slope exceeds another regional slope.

Availability matters substantially. The buy whole-surface regression retains about 7.2% of the 5,070,496 eligible starts, while the buy small/long regression retains about 74.3%. Every displayed pooled regional regression has 404 contributing dates, but the contributing tickers and starts differ. The whole-surface result describes the market states where every requested quantity and deadline can be constructed.

At each separate cell, using the cell's own available observations, all 330 pooled slopes are positive on both sides. After the 5% false-discovery-rate adjustment, 328 buy cells and 327 sell cells show evidence of a positive slope. Strong statistical evidence can coexist with low explained variation. The adjustment for the 330 cell tests does not adjust all regional or individual-ticker comparisons together.

The tools contain a second pooled cell exercise that uses the same complete-surface start times for all 330 cells and both sides. The exercise has 165,299 candidate starts before missing-spread and fixed-effect checks. The exercise helps separate differences across cells from differences in available observations. The exercise is a demanding selected sample, rather than a representative replacement for every observed market state. The same-observation cell exercise is different from the 95%-availability common-cell rule described above.

With the preceding twenty-second spread, the same-observation exercise retains **157,327 starts from 166 tickers** after missing-spread and fixed-effect checks. The same retained starts enter every cell on both sides. Explained variation falls sharply: the median cell partial R² in the large/short region falls from 0.413% to 0.0074% for buys and from 0.450% to 0.0166% for sells. No cell remains below a 5% false-discovery-rate q-value cutoff on either side.

The same-observation check shows that the apparent strength of the spread association depends on sample selection. The same-observation check does not prove that changing composition explains the whole association, and the absence of statistically significant cells does not prove a zero population association. A smaller and highly selected sample can change both the estimated relationship and the uncertainty.

The completed regressions describe historical associations. The preceding spread is observable before the programme start, but the minimum surface cost uses future recorded executions and a choice made with hindsight. The results are not an out-of-sample forecasting test, a causal spread effect or evidence that an investor could implement the minimum-cost combination in real time.

# Current extensions

The individual-ticker tool is being extended beyond spread. Each liquidity measure uses information strictly before the programme start and enters a separate regression with the same cost definition and fixed effects.

| Liquidity measure | Calculation | Available preceding windows |
| --- | --- | --- |
| Relative trading activity | Visible shares executed in the preceding window, divided by preceding twenty-session average daily volume, multiplied by 100 and by 60 divided by the window length in seconds. Units: percent of usual daily volume per minute. | 1, 5, 20, 60 or 300 seconds. |
| Depth at the best price | Time-average displayed shares at the best ask for buys or best bid for sells, divided by preceding average daily volume and multiplied by 100. | 1, 5 or 20 seconds. |
| Depth across five price levels | Time-average sum of displayed shares at the five nearest ask prices for buys or bid prices for sells, divided by preceding average daily volume and multiplied by 100. | 1, 5 or 20 seconds. |
| Midpoint volatility | Square root of the sum of squared one-second log midpoint returns, multiplied by 10,000. Units: basis points over the chosen window, without annualization. | 60 or 300 seconds. |

Relative trading activity is not volume divided by shares outstanding. For example, 2,000 shares in twenty seconds against a preceding average of one million shares per day gives 100 × (2,000 / 1,000,000) × (60 / 20) = 0.6% of usual daily volume per minute. A rate of 0.6% per minute describes recent trading intensity relative to the ticker's usual visible daily trading volume.

Depth uses displayed shares on the side an investor would consume. A buy consumes asks; a sell consumes bids. Five-level depth is unavailable when five recorded levels are unavailable. An unchanged valid midpoint gives zero volatility; missing quote coverage does not give zero volatility. The activity, depth and volatility windows must fit fully within the same regular trading session.

Alternative-measure comparisons with spread use the same observed start times for each comparison. Raw slopes across different measures have different units and should not be compared directly. At the frozen snapshot, activity and volatility reports are complete for all 195 tickers. Depth construction and depth regressions are still progressing. The note's numerical results above report the completed spread regressions.

A separate tool for monthly average liquidity surfaces has been built and tested on a small sample. The full calculation is scheduled after the alternative-measure construction and final independent checks. The monthly tool will average observed raw costs across trading days while keeping ticker, New York clock time, side, share quantity and horizon fixed. The monthly tool will report the contributing day count and pointwise 95% Student-t confidence intervals for each mean. The conventional intervals assume approximately independent days; persistence across days can make the conventional intervals too narrow. Monthly surface averages are different from the regression results in the note.

# Main interpretation

The liquidity surface adds information about quantity and deadlines that a single spread cannot describe. The completed regressions ask how much of the remaining cost variation the preceding spread explains after date and clock effects. A positive slope with a small partial R² means that the spread and surface cost move together on average, while much of the surface-cost variation remains unexplained by the spread.

The most important limitations are the observed Nasdaq venue coverage, the hindsight minimum, exact whole-execution quantities and changing availability across cells. The preceding spread removes future-spread information from the predictor. The preceding spread does not remove the hindsight choice from the outcome.

# Assets in the source history

The 195 ticker labels in the delivered source history are:

AAPL, ABBV, ABG, ACN, ADI, ADP, AGX, AIT, AIZ, AJG, ALAB, ALG, ALL, ALX, AMG, AMGN, AMZN, AN, APD, APPF, AVAV, BA, BAP, BIO, BLK, BR, BURL, CB, CBOE, CHTR, CI, CLH, CLS, CME, COF, COOP, COR, COST, CRAI, CRBN, CRM, CRS, CSW, CTAS, DASH, DAVE, DKS, DRI, DUOL, DY, ECL, EFX, ESE, ESS, EXP, EXPE, FDN, FDX, FERG, FLUT, FNGG, FNV, FSLR, FTEC, GE, GHC, GOOG, GOOGL, GRMN, GWRE, GWW, HIFS, HII, HLI, HLT, HON, HUM, IBM, IBP, IT, ITA, ITIC, ITW, IVE, IWD, IWM, IWY, JBL, KLAC, LECO, LEU, LFUS, LH, LHX, LIAM, LIAU, LIBD, LNG, LOPE, LOW, MANH, MAR, MGC, MMC, MMTM, MORN, MPWR, MSGS, MTUM, NDSN, NET, NEU, NOW, NPO, NSC, NVMI, NXPI, NXST, OIH, ORCL, OSIS, PAC, PAYC, PEN, PGR, PKG, PNC, POWL, PRI, PSA, PTC, PTL, QQQM, QTEC, RDDT, RH, RMD, RNR, RS, RSG, RTH, RXI, SAM, SAP, SITM, SNOW, SOXX, SPXL, STE, STX, SXI, TEL, TILT, TMUS, TPL, TRV, TSM, TTWO, UFPT, UNP, URI, VAW, VB, VBK, VBR, VDC, VEEV, VHT, VIG, VIS, VLU, VMC, VO, VONE, VOT, VRSK, VRSN, VST, VTHR, VTWG, VXF, WAT, WCC, WDAY, WDFC, WING, WM, WST, WTS, WWD, XAR, XLK, XLY, XNTK, ZS.
