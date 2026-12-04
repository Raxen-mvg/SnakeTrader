# Paper trading report

Updated 2026-12-04 14:55 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,970 | +13.48% | 0 | - | 236 |
| benchmark | 224,931 | +12.47% | 0 | - | 237 |
| intramonth | 215,774 | +7.89% | 0 | - | 235 |
| oracle | 212,955 | +6.48% | 0 | - | 233 |
| snake_abs_exit | 212,885 | +6.44% | 2 | 50% | 345 |
| random_hold | 211,032 | +5.52% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,134 | +5.07% | 3 | 67% | 414 |
| intraweek | 207,391 | +3.70% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,587 | +1.79% | 0 | - | 237 |
| snake_abs | 201,489 | +0.74% | 1 | 100% | 255 |
| snake_abs_conv | 201,299 | +0.65% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,378 | -1.31% | 19 | 42% | 3,269 |
| snake_anaconda | 193,488 | -3.26% | 3 | 33% | 374 |
| snake_viper_tick | 192,790 | -3.60% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,674 | -15.66% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,437 (-5.28%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,569 | +2.19% |
| snake_abs_exit_conv | +2,698 | +1.30% |
| snake_anaconda | +1,601 | +0.83% |
| snake_abs_conv | +1,328 | +0.66% |
| snake_abs | +1,313 | +0.66% |
| benchmark | +972 | +0.43% |
| oracle | +965 | +0.46% |
| unified | +129 | +0.06% |
| random_hold | +80 | +0.04% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -252 | -0.12% |
| intraweek | -411 | -0.20% |
| benchmark_smallcap | -717 | -0.35% |
| gold | -1,710 | -1.00% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,740 | -2.40% |
| snake_viper_wild | -4,889 | -2.42% |

Average per day so far: unified Rs +574, benchmark Rs +530, intramonth Rs +336, snake_abs_exit Rs +293, oracle Rs +276, random_hold Rs +235, snake_abs_exit_conv Rs +230, intraweek Rs +157, benchmark_smallcap Rs +83, snake_abs Rs +33, snake_abs_conv Rs +30, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -67, snake_anaconda Rs -155, snake_viper_tick Rs -200, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.