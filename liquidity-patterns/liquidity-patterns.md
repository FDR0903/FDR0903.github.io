# Liquidity surfaces: expected patterns, surprises, and the value of waiting



Exploratory findings. Snapshot: 16 December 2026, 23:40, Casablanca time. The report reuses historical observed execution data and sealed regression results. No execution simulations or new cost models enter the report.



## Main findings



- **An exceptional auction/resumption episode dominates the pooled cost variation.** Independently checked WDAY observations account for 90.3% of buy cost variation and 92.7% of sell cost variation remaining after the pooled fixed effects. The extreme negative costs occur immediately after trading resumes. The report preserves the original estimates and reports a separate influence check; the extreme costs should not be read as ordinary strategic execution opportunities.

- **The amount saved by waiting varies greatly across assets and quantities.** On the same starts across three quantities, the median ticker’s mean buy cost reduction from a ten-minute deadline to a sixty-minute deadline is 1.198 basis points at 0.01% of usual daily volume and 1.734 basis points at 0.963%. The larger-quantity waiting gain exceeds the smaller-quantity waiting gain for 96.7% of the 180 tickers with a common sample.

- **Larger quantities do not always have higher per-share minimum costs.** At a ten-minute deadline, a larger adjacent quantity has a lower cost in 24.1% of the 64,679,730 supported buy comparisons. Whole recorded executions create different feasible combinations for different exact quantities.

- **The original “spread matters mainly for large orders” pattern does not hold uniformly across assets.** The full-history individual and pooled results contain many small-quantity associations. The original three-asset examples do not establish a universal quantity threshold.

- **Statistical evidence and economic explanation differ.** Nearly every available-cell pooled spread slope is positive and passes a 5% false-discovery-rate check, but spread explains little remaining cost variation. Requiring identical complete-surface observations weakens the spread results sharply.

- **Spread strongly describes long-run differences between assets, even when within-asset associations are weak.** Across the 180 tickers with the three-quantity common sample, the rank correlation between typical spread and mean ten-minute buy cost at the largest displayed quantity is 0.975. The pooled fixed effects remove persistent asset and daily levels, so the pooled regression answers a different question.



## What the surface describes



A liquidity surface reports the cheapest observed way to execute an exact quantity before a deadline, separately for buys and sells. Every selected execution is a whole recorded visible execution group. The selected execution groups keep chronological order. The minimization may skip execution groups and may finish before the deadline.

The cost of each execution is measured relative to the midpoint immediately before that execution group. The surface uses the volume-weighted mean of those execution costs in basis points. The child-midpoint benchmark removes the direct contribution of directional midpoint drift between the programme start and later executions.

The child-midpoint cost excludes midpoint movements during the programme and includes no penalty for waiting or execution risk. A reduction in child-midpoint cost therefore need not reduce the investor’s cost relative to the programme-start price.

**The minimum uses knowledge of future recorded executions.** A real investor at the programme start does not know the future execution path. The surface therefore measures a historical opportunity to execute cheaply with hindsight. The surface does not establish an implementable trading strategy, and the surface does not estimate the effect that a new investor’s order would have caused.

The strategic dimension concerns the opportunity to wait for cheaper aggressive executions and to choose among recorded executions. The strategic dimension concerns execution opportunity rather than a demonstrated ability to forecast future price changes. The stored minimum cost does not identify the winning execution times, the winning number of children, or the winning completion time.



### An important source-data warning



The full outcome scan finds 6,023 negative raw cell observations. Negative observations are preserved. The negative observations occur in ITIC (minimum -6.670 basis points), WDAY (minimum -3,830.940 basis points). A negative surface cost means that the selected programme has a favourable average relative to the selected executions’ individual recorded pre-execution midpoints. A negative surface average does not mean that every selected execution has a negative cost.

For example, the prepared WDAY execution history on 13 August 2026 includes recorded sells at $300 against a pre-child midpoint of $216.905. The cost calculation reproduces approximately −3,830.94 basis points. Independent checks reproduce the raw messages, book states, prephysical quote join and cost arithmetic. On 13 August 2026, all 743 negative eligible WDAY child executions occur within 1.908 milliseconds after trading resumes. On 9 April 2025, the single negative ITIC child execution occurs about 40.3 microseconds after trading resumes. Auction/cross messages precede the checked resumption states. [LOBSTER’s event definitions](https://php.lobsterdata.com/info/DataStructure.php) identify the auction and trading-status records.

The extreme negative observations are auction/resumption source-context flags, not evidence that an investor can reliably obtain such savings. The checked observations should not be described as ordinary price improvement. The current saved regressions include the original outcomes. No clipping, outcome deletion, or silent data correction enters the report. The separate leave-WDAY-out sensitivity below measures influence rather than declaring a corrected dataset. An event-aware eligibility rule would require a separately specified and validated construction change.



## More time: how valuable is waiting?



For a fixed quantity, side and start, every execution combination available before ten minutes remains available before sixty minutes. A longer deadline therefore cannot raise the historical minimum. The direction of the horizon slope follows from the definition. The empirical questions concern the size of the cost reduction, the assets receiving the largest reduction, and the deadlines after which further reductions become small.

The waiting comparison below uses exactly the same starts for all three displayed quantities and both deadlines within each ticker and side. Cross-ticker comparisons give each ticker equal weight. The displayed value is the median across tickers of each ticker’s mean cost or mean cost reduction. The displayed value is not an execution-volume-weighted market average.



| Side / quantity | Tickers with common starts | Median mean cost: 10 min | Median mean cost: 60 min | Median mean reduction |
| --- | --- | --- | --- | --- |
| Buy / 0.01% | 180 | 2.205 | 0.915 | 1.198 |
| Buy / 0.108% | 180 | 1.824 | 0.805 | 0.997 |
| Buy / 0.963% | 180 | 2.926 | 1.155 | 1.734 |
| Sell / 0.01% | 180 | 2.213 | 0.897 | 1.298 |
| Sell / 0.108% | 180 | 1.898 | 0.825 | 1.055 |
| Sell / 0.963% | 180 | 2.870 | 1.177 | 1.784 |

All cost values in the table are basis points. The exact share quantity changes across dates because each quantity is a fixed fraction of the preceding twenty completed sessions’ mean visible Nasdaq volume. The three grid fractions are the nearest existing grid points to 0.01%, 0.1%, and 1% of that volume. The actual fractions appear in the table.



![Cost versus quantity on a common start sample. Each ticker contributes a mean; the curves report the median ticker mean.](patterns-assets/initial/cost_quantity_deadlines.png)



![Cost reduction from a ten-minute deadline to a sixty-minute deadline, by fixed asset volume group. Each bar reports a median across ticker means.](patterns-assets/initial/waiting_by_volume_group.png)



The volume groups classify sixty-five tickers each. The paired waiting-gain bars have fifty contributing low-volume tickers, sixty-five mid-volume tickers and sixty-five high-volume tickers on each side. The other low-volume tickers lack a common observed sample across all three displayed quantities and both deadlines. The volume groups rank each ticker’s median lagged average daily visible Nasdaq share volume across eligible dates. The volume groups describe trading activity on the observed venue. The volume groups do not measure market capitalization, float, sector, or verified tick-size class.



### Does the benefit become smaller at longer deadlines?



The next chart uses every deadline. Each quantity keeps the same observed starts across all eleven deadlines inside each ticker. Different quantity curves can use different starts, so the earlier endpoint chart supplies the stricter same-start comparison across quantities.



![Minimum cost across all deadlines. Each quantity uses an unchanged within-ticker observation sample across deadlines. Different quantities can have different supported starts.](patterns-assets/initial/all_deadline_curves.png)

A downward horizon curve is mechanical, but a shrinking benefit from an additional five minutes is not imposed. The next table compares the first extra five minutes, from ten to fifteen minutes, with the last extra five minutes, from fifty-five to sixty minutes. Each ticker’s two increments use exactly the same observed starts.



| Side / quantity | Tickers | Median mean gain: 10→15 min | Median mean gain: 55→60 min | First gain larger: ticker share |
| --- | --- | --- | --- | --- |
| Buy / 0.01% | 180 | 0.436 | 0.054 | 100.0% |
| Buy / 0.108% | 189 | 0.436 | 0.044 | 98.4% |
| Buy / 0.963% | 192 | 0.462 | 0.060 | 97.9% |
| Sell / 0.01% | 180 | 0.438 | 0.055 | 99.4% |
| Sell / 0.108% | 188 | 0.434 | 0.047 | 99.5% |
| Sell / 0.963% | 192 | 0.463 | 0.061 | 95.8% |

The table reports basis points. The table describes improvements in the minimum available cost. The table does not identify when a particular winning programme finishes.



## Quantity slopes and exact-quantity feasibility



A larger quantity need not have a higher minimum per-share cost. A 200-share recorded execution cannot be split into a 100-share execution under the current rules. A very cheap 200-share recorded execution can therefore help the 200-share minimum while remaining unavailable for the 100-share minimum. Different exact quantities do not produce nested choice sets.

The strict same-start comparison also shows a non-monotone quantity pattern across tickers. At the ten-minute deadline, the intermediate quantity of 0.108% ADV has a lower mean buy cost than the smallest quantity of 0.01% ADV for 80.0% of 180 tickers. The very small quantity is therefore often harder to assemble cheaply under the whole-execution rule than an intermediate quantity. The comparison is consistent with indivisibility mattering, but the comparison alone does not prove the exact mechanism.

The following chart compares adjacent quantities at the same ticker, date, start, side and horizon. The chart reports how often the larger quantity has a lower cost. Every comparison requires both costs to be observed. The chart uses no extrapolated cells and imposes no positive quantity slope.



![Frequency of lower costs at the larger of two adjacent quantities. Each heatmap value is the median ticker frequency on paired observed starts.](patterns-assets/initial/quantity_reversals.png)



| Side / horizon | Supported adjacent-quantity comparisons | Larger quantity cheaper: pooled share | Median ticker share |
| --- | --- | --- | --- |
| Sell / 10 min | 65,518,401 | 23.9% | 26.5% |
| Sell / 60 min | 121,482,908 | 20.8% | 21.7% |
| Buy / 10 min | 64,679,730 | 24.1% | 26.4% |
| Buy / 60 min | 121,888,402 | 20.8% | 21.6% |



The pooled frequency weights every supported comparison equally. The median ticker frequency gives every ticker equal rank. The two summaries can differ because tickers have different numbers of available costs. A reversal is counted whenever the decrease exceeds 0.000000001 basis points, so the reversal frequency includes economically very small differences. The same-start quantity-cost table above reports actual cost magnitudes for the broader quantity comparison.



Relative quantities that round to zero shares remain unavailable. The missing-cost decomposition below separates that arithmetic issue from missing costs at a positive exact quantity.



| Requested grid fraction | Zero-share share of scheduled starts | Positive-target coverage: 10 min | Positive-target coverage: 60 min |
| --- | --- | --- | --- |
| 0.01% | 10.7% | 65.6% | 92.7% |
| 0.108% | 4.4% | 59.0% | 89.1% |
| 0.963% | 1.4% | 25.9% | 84.3% |
| 2% | 0.8% | 9.8% | 76.0% |



The coverage table counts buy starts. A positive target can still have no admissible exact combination of eligible recorded executions. The coverage table does not establish market-wide inability to execute. The observed-data restriction, whole-execution restriction, exact-quantity restriction, and quote-validity rules all matter.



## How the surface relates to standard measures



Spread is the time-average quoted bid–ask spread over the preceding twenty seconds, in basis points. Relative trading activity is executed visible shares during the preceding sixty seconds divided by the preceding twenty completed sessions’ mean daily visible Nasdaq share volume, expressed as percent of usual daily volume per minute. Relative trading activity measures how busy recent trading has been compared with the ticker’s usual daily trading.

Depth is the time-average displayed ask shares for buys or displayed bid shares for sells over the preceding twenty seconds. Depth at the best price uses one book level. Depth across five levels sums five consecutive actual book levels. Both depth regressors divide depth by lagged average daily volume and express the ratio in percent. Midpoint volatility is the square root of summed squared one-second log-midpoint returns over the preceding five minutes, expressed in basis points. All standard measures use data strictly before the surface start.

Every individual-ticker regression keeps the relative quantity fraction and horizon fixed, or uses a fixed complete basket of relative-quantity and horizon cells. The exact share quantity changes across dates as lagged daily volume changes. Every individual-ticker regression includes trading-date and exact five-minute-clock fixed effects. Standard errors allow observations from the same trading date to be dependent. The regressions describe conditional historical associations. The regressions do not prove causal effects or validate a real-time execution strategy.



The snapshot contains complete activity profiles for 195 tickers, complete volatility profiles for 195 tickers, complete best-price depth profiles for 16 tickers, and complete five-level depth profiles for 14 tickers. The depth cohort is incomplete and can be unrepresentative. Each displayed sealed family is checked, but the upstream full-measure audit remains a separate completion gate. The report will refresh automatically after the remaining depth work and the complete independent audit finish.



The table below concerns whole-surface regressions. “Positive” and “negative” count estimated slope signs. A positive activity slope can reflect order pressure, whereas activity can also enlarge the set of cheap future executions. Neither activity direction is imposed. A negative depth slope is intuitive, but the depth definition and the execution minimum measure different aspects of liquidity.



| Measure / side | Estimable tickers | Positive slopes | Negative slopes | Median partial R² |
| --- | --- | --- | --- | --- |
| Depth across five levels / Sell | 13 | 7 | 6 | 0.015% |
| Depth across five levels / Buy | 13 | 4 | 9 | 0.039% |
| Depth at the best price / Sell | 15 | 5 | 10 | 0.039% |
| Depth at the best price / Buy | 15 | 2 | 13 | 0.017% |
| Spread / Sell | 173 | 155 | 18 | 0.838% |
| Spread / Buy | 174 | 153 | 21 | 0.574% |
| Relative trading activity / Sell | 173 | 32 | 141 | 0.261% |
| Relative trading activity / Buy | 174 | 35 | 139 | 0.219% |
| Midpoint volatility / Sell | 173 | 90 | 83 | 0.240% |
| Midpoint volatility / Buy | 174 | 94 | 80 | 0.301% |



Slope signs alone do not establish statistical evidence. The downloadable cell table reports false-discovery-rate q values within each ticker, side, measure and window. Aggregate p values are exploratory and are not jointly adjusted across every ticker, basket and measure. Raw slopes have different units across the measures and should not be compared as effect-size rankings.



### How the associations vary across the surface



Activity slopes are predominantly negative at separate quantity–deadline cells: busier recent trading generally accompanies a lower later minimum cost under the recorded-execution definition. Volatility slopes show more mixed signs. The volatility estimates tend to be more positive at short deadlines and more negative at long deadlines. The quantity and deadline cells have different available observations, so the sign pattern is a candidate finding rather than a clean same-observation test of patience.



![Share of estimable tickers with a positive coefficient at each fixed quantity and deadline. Blue means more negative estimates; red means more positive estimates. Sign counts include statistically uncertain slopes and cell samples differ.](patterns-assets/initial/cell_signs_activity_volatility.png)



| Measure / side / region | Estimable ticker–cells | Positive slopes | FDR-positive slopes | FDR-negative slopes |
| --- | --- | --- | --- | --- |
| Relative trading activity / Sell / Large quantity, long horizon | 16,095 | 5.9% | 70 | 10,373 |
| Relative trading activity / Sell / Large quantity, short horizon | 19,263 | 6.1% | 51 | 12,771 |
| Relative trading activity / Sell / Small quantity, long horizon | 12,009 | 7.5% | 57 | 6,862 |
| Relative trading activity / Sell / Small quantity, short horizon | 14,361 | 6.0% | 60 | 9,134 |
| Relative trading activity / Buy / Large quantity, long horizon | 16,130 | 5.8% | 38 | 10,774 |
| Relative trading activity / Buy / Large quantity, short horizon | 19,265 | 6.4% | 79 | 13,097 |
| Relative trading activity / Buy / Small quantity, long horizon | 11,975 | 7.4% | 28 | 7,298 |
| Relative trading activity / Buy / Small quantity, short horizon | 14,329 | 6.6% | 51 | 9,342 |
| Midpoint volatility / Sell / Large quantity, long horizon | 16,101 | 41.7% | 1,678 | 1,909 |
| Midpoint volatility / Sell / Large quantity, short horizon | 19,315 | 55.4% | 2,392 | 1,485 |
| Midpoint volatility / Sell / Small quantity, long horizon | 12,019 | 44.8% | 1,321 | 1,548 |
| Midpoint volatility / Sell / Small quantity, short horizon | 14,374 | 55.4% | 1,973 | 1,315 |
| Midpoint volatility / Buy / Large quantity, long horizon | 16,155 | 43.8% | 1,657 | 1,915 |
| Midpoint volatility / Buy / Large quantity, short horizon | 19,351 | 54.1% | 2,259 | 1,673 |
| Midpoint volatility / Buy / Small quantity, long horizon | 11,979 | 44.1% | 1,287 | 1,654 |
| Midpoint volatility / Buy / Small quantity, short horizon | 14,332 | 52.3% | 1,888 | 1,504 |

The FDR counts use the existing separate 330-cell families for every ticker, side, measure and window. The FDR counts do not control every exploratory comparison across all tickers together. A possible strategic interpretation is that volatile conditions can be costly for urgent execution but can provide more future cheap execution opportunities when the deadline is longer. The current sign map does not establish that mechanism. A paired waiting-gain regression on identical observations would test the mechanism more directly.





### Compare each measure with spread on the same observations



For each alternative measure, the existing pipeline re-estimates the preceding-twenty-second spread regression on exactly the observations used for the alternative measure. Partial R² measures the share of cost variation explained after removing date and clock effects. The comparison below uses identical cost observations within each measure-versus-spread pair.



![Whole-surface explanatory power. Each selected measure is compared with spread on identical observations. The depth cohorts may be smaller.](patterns-assets/initial/measure_vs_matched_spread.png)



| Measure / side | Matched tickers | Median measure partial R² | Median matched-spread partial R² | Tickers with higher measure R² |
| --- | --- | --- | --- | --- |
| Depth across five levels / Sell | 13 | 0.015% | 3.784% | 0/13 |
| Depth across five levels / Buy | 13 | 0.039% | 2.506% | 0/13 |
| Depth at the best price / Sell | 15 | 0.039% | 2.423% | 0/15 |
| Depth at the best price / Buy | 15 | 0.017% | 2.196% | 0/15 |
| Relative trading activity / Sell | 173 | 0.261% | 1.546% | 23/173 |
| Relative trading activity / Buy | 174 | 0.219% | 1.316% | 30/174 |
| Midpoint volatility / Sell | 173 | 0.240% | 1.546% | 26/173 |
| Midpoint volatility / Buy | 174 | 0.301% | 1.316% | 34/174 |



The table compares each alternative with spread on a matched sample. The table does not rank all alternative measures on one common sample. A comparison between activity and depth would require a further intersection of observation support. A regression adding activity or depth alongside spread would answer whether the additional measure explains information beyond spread; the current separate regressions do not answer that incremental-information question.



### Opening observations affect the comparison



The activity and volatility features require the complete preceding window to lie inside regular trading hours. The 09:30 surface start therefore has no preceding regular-session activity or volatility value. The original spread history can include the preceding pre-open quotes. The matched spread regressions exclude starts without the alternative measure and then reapply the fixed-effect singleton checks. The matched regressions can therefore differ appreciably from the original full spread regressions.



| Ticker / side | Original starts | Matched starts | Original spread partial R² | Matched spread partial R² |
| --- | --- | --- | --- | --- |
| AMZN / Buy | 2,824 | 2,466 | 0.597% | 7.085% |
| AMZN / Sell | 2,846 | 2,521 | 1.323% | 5.987% |
| GOOGL / Buy | 3,000 | 2,674 | 1.084% | 5.454% |
| GOOGL / Sell | 3,293 | 2,971 | 2.355% | 5.186% |
| ORCL / Buy | 3,856 | 3,626 | 0.056% | 2.656% |
| ORCL / Sell | 3,715 | 3,498 | 0.371% | 3.784% |

The table uses the activity-sixty-second matched spread sample. The examples show a sample-definition sensitivity, not evidence that omitting the opening observations provides a universally correct specification. The opening state and the regular-session state can represent different economic settings.



## Does a prior measure describe the benefit of waiting?



The following chart studies a different outcome: the reduction in minimum cost when the deadline moves from ten minutes to sixty minutes. For each ticker, the comparison keeps the quantity fixed and requires both deadline costs plus the selected prior measure and spread. The prior measure is centered around the mean prior measure for the same date. The lowest and highest quarters of the centered prior measure define the low and high groups. The chart compares the mean waiting gain between the high and low groups, then reports the median difference across tickers.



![High-minus-low prior-condition difference in waiting gains. This within-date stratification is descriptive and does not remove clock effects.](patterns-assets/initial/waiting_and_prior_conditions.png)



| Prior measure / side | Tickers | Median high-minus-low waiting gain, bps | High group has larger waiting gain |
| --- | --- | --- | --- |
| Spread / Buy | 191 | 0.834 | 95.8% |
| Spread / Sell | 190 | 0.913 | 96.8% |
| Relative trading activity / Buy | 185 | -0.064 | 25.4% |
| Relative trading activity / Sell | 185 | -0.072 | 18.4% |
| Midpoint volatility / Buy | 191 | 0.639 | 95.8% |
| Midpoint volatility / Sell | 190 | 0.692 | 95.3% |

The numerical table uses the largest displayed relative quantity. Wider prior spreads and higher prior volatility generally accompany a larger observed benefit from additional time in the descriptive comparison. Higher prior activity generally accompanies a smaller observed waiting benefit. One possible explanation is that cheap execution opportunities arrive sooner when trading is already busy. The descriptive comparison does not establish that explanation.



The waiting-gain chart is a descriptive comparison. The waiting-gain chart does not remove time-of-day effects. A next regression can use the waiting gain as the outcome and retain date and clock fixed effects. Such a regression would ask whether the currently observed measure describes the future opportunity to benefit from patience, rather than only the future minimum cost level.



## Across-asset differences



The volume-group waiting chart already shows how waiting gains differ across assets with different usual visible trading volumes. The following rank correlations compare ticker properties with the ticker’s mean buy cost and mean waiting gain at the largest of the three displayed relative quantities. The comparisons use the same three-quantity start sample inside each ticker. Each correlation gives one observation to each ticker. The price property is the median of daily median valid prestart midpoints on twenty evenly spaced eligible dates for each ticker. The price property uses observed quotes rather than an assumed tick-size assignment.



| Ticker property | Outcome | Tickers | Rank correlation |
| --- | --- | --- | --- |
| Usual visible daily share volume | Ten-to-sixty-minute mean waiting gain | 180 | -0.463 |
| Median prior spread | Ten-to-sixty-minute mean waiting gain | 180 | 0.978 |
| Median prior volatility | Ten-to-sixty-minute mean waiting gain | 180 | 0.674 |
| Usual visible daily share volume | Ten-minute mean cost | 180 | -0.619 |
| Median prior spread | Ten-minute mean cost | 180 | 0.975 |
| Median prior volatility | Ten-minute mean cost | 180 | 0.566 |
| Typical sampled midpoint price | Ten-to-sixty-minute mean waiting gain | 180 | -0.081 |
| Typical sampled midpoint price | Ten-minute mean cost | 180 | -0.023 |



The rank correlations are descriptive. Different tickers share market-wide dates and shocks. The nominal screening p values in the supporting file do not provide dependence-robust cross-asset inference. The report does not make significance claims from those screening p values. Bps costs also depend on the price scale, and the current comparison does not assign verified legal tick-size classes or claim a market-cap effect.



## Buy–sell differences and time-of-day patterns



Buy–sell comparisons require both sides to have observed ten-minute and sixty-minute costs at the same quantity and start. A permanent direction of the buy–sell difference is not imposed. The following values summarize paired buy and sell costs at the largest displayed relative quantity.



| Deadline | Tickers with paired sides | Median mean buy minus sell cost | Median mean absolute side gap |
| --- | --- | --- | --- |
| 10 minutes | 188 | -0.011 | 1.203 |
| 60 minutes | 188 | -0.002 | 0.482 |



A small average signed side difference can coexist with a large absolute side gap. Buy and sell minima are optimized separately. Paired buy and sell comparisons do not identify one shared optimal execution path.

The supporting intraday table compares 10:00, 12:00 and 14:55 New York time on exactly the same dates inside each ticker, side and quantity. Dates without all three observed clock values remain outside that clock comparison. Early-close days without an afternoon start are not treated as failed executions. The clock comparison is descriptive; the individual and pooled regressions separately control recurring clock patterns.



| Side / start clock | Tickers | Median same-date count | Median mean ten-minute cost, bps | Median mean waiting gain, bps |
| --- | --- | --- | --- | --- |
| Buy / 10:00 | 172 | 40 | 3.297 | 2.054 |
| Buy / 12:00 | 172 | 40 | 2.597 | 1.451 |
| Buy / 14:55 | 172 | 40 | 2.087 | 1.520 |
| Sell / 10:00 | 174 | 43 | 3.510 | 2.382 |
| Sell / 12:00 | 174 | 43 | 2.808 | 1.574 |
| Sell / 14:55 | 174 | 43 | 2.068 | 1.502 |

The table uses the largest displayed relative quantity. On the supported same-date samples, ten-minute costs are generally lower at 14:55 than at noon, and lower at noon than at 10:00. The comparison stops before the final market minutes; the table is not a test of the full opening-to-closing spread pattern. Each ticker’s underlying day sample is conditional on observed costs at all three clocks.

The supporting subperiod table repeats the paired waiting comparison separately in 2025 and 2026. A positive waiting gain in both periods is not an independent empirical validation of the horizon-slope sign, because horizon nesting imposes the sign. The useful robustness questions concern waiting-gain magnitude and relative asset rankings across periods.



## Pooled spread results: a strong sample-selection warning



The pooled regression combines tickers at the same relative quantity and horizon. The pooled regression includes ticker-by-date and ticker-by-clock fixed effects. Each ticker receives equal total weight in the actual regression sample. Standard errors allow dependence within ticker and within actual date. The pooled regressions currently use spread; the separate alternative-measure regressions are individual-ticker regressions.

The completed pooled whole-surface regression explains only 0.024% of remaining buy-cost variation and 0.049% of remaining sell-cost variation with the preceding-twenty-second spread. The buy slope is approximately 0.00155 cost basis points per spread basis point. The sell slope is approximately 0.00249. A statistically detectable slope can therefore correspond to little explained variation.



### Exceptional source events strongly affect the pooled R²



A separate influence diagnostic reproduces the saved pooled whole-surface regressions with the unchanged estimator and decomposes the cost variation remaining after fixed effects. The WDAY contribution is 90.32% for buys and 92.66% for sells. The WDAY episode on 13 August 2026 alone contributes 87.12% of buy variation and 89.65% of sell variation, from only six buy starts and four sell starts in the complete-basket regression samples. Overlapping windows repeatedly expose the minimum to the same unusual event.



| Side / sample | Spread slope | Partial R² | Starts |
| --- | --- | --- | --- |
| Buy / Original sample | 0.001550 | 0.0239% | 365,572 |
| Buy / Exploratory: WDAY excluded | 0.001520 | 0.2366% | 363,150 |
| Sell / Original sample | 0.002493 | 0.0489% | 378,496 |
| Sell / Exploratory: WDAY excluded | 0.002417 | 0.6254% | 375,723 |

Removing WDAY in the separate influence check changes the slope only modestly while raising partial R² by roughly an order of magnitude. The remaining explained variation is still below one percent. Equal total weight per ticker does not equalize the variance of each ticker’s outcome, so one ticker with exceptional costs can dominate the pooled denominator. The extreme source context therefore materially affects the R² interpretation. The leave-WDAY-out calculation was selected after the source-QA flag and is exploratory. The leave-WDAY-out calculation is not a cleaned baseline and does not establish which source observations should be excluded.

Using each cell’s own available observations, all 330 pooled buy slopes and all 330 pooled sell slopes are positive. A 5% false-discovery-rate check retains 328 buy cells and 327 sell cells. A separate same-observation exercise requires a complete surface for both sides and then applies the fixed-effect checks. The same-observation exercise retains 157,327 starts from 166 tickers. No cell passes the 5% false-discovery-rate cutoff in that same-observation exercise.



![Spread explanatory power using each cell’s available observations versus the identical complete-surface observation sample.](patterns-assets/initial/spread_support_sensitivity.png)



The same-observation comparison changes the sample, sample size, market states and potentially the target population. The same-observation comparison does not prove that composition alone causes the available-cell association. The absence of significant same-observation slopes does not prove a zero relationship in the population. The global 95%-coverage core contains no cells; the analysis does not silently lower that threshold.

The pooled small/short regional mean has a higher partial R² than the pooled large/short regional mean: 0.510% versus 0.184% for buys, and 0.256% versus 0.152% for sells. Across individual tickers, the median small/short partial R² also exceeds the median large/short partial R². Regional samples differ, so the regional comparison is not a formal interaction test on one common sample.



## Expected patterns, surprises, and interpretations



| Question | Observed result | Interpretation limit |
| --- | --- | --- |
| Does more time reduce minimum cost? | Yes; the amount of the reduction differs by quantity and asset. | The sign follows from nested choice sets. Historical hindsight is required. |
| Does a larger quantity always cost more per share? | No; paired adjacent-quantity reversals occur. | Whole executions and exact targets give non-nested quantity choices. |
| Does spread explain mainly the large-order part? | No universal pattern; the all-asset small-region results can be stronger. | Region support differs and the original three assets were not representative of every asset. |
| Do many significant spread slopes mean strong explanatory power? | No; available pooled slopes are mostly significant with low partial R². | Large samples can detect economically small associations. |
| Do the spread results survive identical complete-surface support? | The estimated strength falls sharply and no cell passes the FDR cutoff. | The smaller selected support also changes uncertainty and the population represented. |
| Should higher activity always lower costs? | No sign restriction; the individual results show asset-dependent slopes. | Activity can represent pressure, replenishment, and more candidate executions. |
| Does shallow depth automatically mean high hindsight cost? | The depth regression examines that association directly. | Starting visible depth can differ from future replenishment and the hindsight candidate set. |
| Does a flat horizon segment identify the actual completion time? | No winning path is stored in the current surface summaries. | A cost plateau shows no further observed improvement in the minimum, not a typical completion time. |



## Most useful next tests for strategic execution



- Regress the paired ten-to-sixty-minute cost reduction on preceding spread, activity, depth and volatility, with the same date and clock controls. The outcome would directly describe the value of additional time.

- Specify an event-aware treatment of auction and resumption execution records, validate the treatment against original messages and book states, and show the resulting sensitivity before interpreting extreme minima as available trading opportunities.

- Add the standard measures jointly on one common observation sample. The joint regressions would ask whether depth, activity or volatility explains future execution opportunity beyond spread.

- Reconstruct winning execution combinations on a small predeclared sample. The reconstruction could report completion time, child count, concentration and waiting intervals. The current cost-only summaries cannot provide those path statistics.

- Compare the hindsight minimum with a predeclared feasible execution rule evaluated on recorded executions, while keeping quantity, data support and information timing explicit. Such a comparison would distinguish the hindsight opportunity from the performance of a rule available at the programme start.



## Data, coverage and supporting files



The native source covers 195 delivered tickers and 80,907 ticker–date records from 2 January 2025 through 16 September 2026. The delivered universe includes equities and exchange-traded funds; the delivered universe is not a random sample of all listed equities. The normalized regression input contains 75,988 eligible ticker–dates and 5,070,496 possible starts from 3 February 2025 through 16 September 2026. Individual ticker date ranges can end earlier. Every start is scheduled five minutes apart. Deadlines run from ten to sixty minutes in five-minute increments. The latest scheduled start is sixty minutes before the session close.

The thirty normalized quantity fractions run from 0.01% to 2% of the preceding twenty completed sessions’ mean visible Nasdaq daily execution volume. Exact quantities use the existing half-up integer rounding. Zero-share targets remain unavailable. Regression outcomes are original child-midpoint costs in basis points. No per-surface minimum shift, interpolated cost or spline estimate enters the empirical results.

The individual-day surface viewer uses a separate native share grid that stays fixed within a ticker across dates. The empirical comparisons in the present report use the normalized regression quantity grid so that relative size is comparable across tickers. Both grids use the same recorded-execution minimum definition. The normalized grid is recomputed at exact integer targets; the normalized costs are not interpolated from the native grid.

Every empirical description is exploratory. The report reuses saved regressions rather than performing a new broad search for significant specifications. Cell q values belong to the existing within-ticker, side, measure and window families; the report does not interpret those q values as controlling every statement across the entire investigation. The paired waiting and shape descriptions report effect sizes and support rather than treating millions of overlapping starts as independent observations.

The [methodology note](/coauthor-note/) gives the detailed construction and regression equations. The individual regression tool and pooled regression tool remain available in the private research viewer.

Supporting files: [finding tables](patterns-data/summary-tables.zip), [machine-readable analysis manifest](patterns-data/analysis-manifest.json), and [independent audit receipt](patterns-data/independent-receipt.json). The full rebuildable analysis tables remain on the server under the dated liquidity-patterns analysis folder. No execution tape is exported.

