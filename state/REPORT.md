# Paper trading report

Updated 2026-12-04 14:31 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,885 | +13.44% | 0 | - | 236 |
| benchmark | 224,594 | +12.30% | 0 | - | 237 |
| intramonth | 215,548 | +7.77% | 0 | - | 235 |
| snake_abs_exit | 212,562 | +6.28% | 2 | 50% | 345 |
| oracle | 212,507 | +6.25% | 0 | - | 233 |
| random_hold | 210,955 | +5.48% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,053 | +5.03% | 3 | 67% | 414 |
| intraweek | 207,189 | +3.59% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,105 | +1.55% | 0 | - | 237 |
| snake_abs | 201,332 | +0.67% | 1 | 100% | 255 |
| snake_abs_conv | 201,142 | +0.57% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,384 | -1.31% | 19 | 42% | 3,269 |
| snake_anaconda | 193,166 | -3.42% | 3 | 33% | 374 |
| snake_viper_tick | 192,805 | -3.60% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,904 | -15.55% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,213 (-5.39%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,246 | +2.04% |
| snake_abs_exit_conv | +2,617 | +1.26% |
| snake_anaconda | +1,279 | +0.67% |
| snake_abs_conv | +1,171 | +0.59% |
| snake_abs | +1,157 | +0.58% |
| benchmark | +635 | +0.28% |
| oracle | +517 | +0.24% |
| unified | +44 | +0.02% |
| random_hold | +4 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -479 | -0.22% |
| intraweek | -614 | -0.30% |
| benchmark_smallcap | -1,199 | -0.59% |
| gold | -1,480 | -0.87% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,724 | -2.39% |
| snake_viper_wild | -4,884 | -2.41% |

Average per day so far: unified Rs +572, benchmark Rs +523, intramonth Rs +331, snake_abs_exit Rs +286, oracle Rs +266, random_hold Rs +233, snake_abs_exit_conv Rs +228, intraweek Rs +153, benchmark_smallcap Rs +72, snake_abs Rs +30, snake_abs_conv Rs +26, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -67, snake_anaconda Rs -163, snake_viper_tick Rs -200, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -662

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.