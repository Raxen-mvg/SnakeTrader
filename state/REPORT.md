# Paper trading report

Updated 2026-12-01 10:50 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,394 | +13.20% | 0 | - | 236 |
| benchmark | 226,040 | +13.02% | 0 | - | 237 |
| intramonth | 213,713 | +6.86% | 0 | - | 235 |
| oracle | 213,054 | +6.53% | 0 | - | 233 |
| random_hold | 211,208 | +5.60% | 15 | 73% | 1,219 |
| intraweek | 208,265 | +4.13% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,504 | +3.25% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,407 | +3.20% | 3 | 67% | 385 |
| benchmark_smallcap | 204,741 | +2.37% | 0 | - | 237 |
| nifty_calls | 202,194 | +1.10% | 3 | 33% | 231 |
| snake_abs | 200,173 | +0.09% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,978 | -0.01% | 1 | 100% | 255 |
| snake_viper_wild | 199,728 | -0.14% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,021 | -2.49% | 16 | 44% | 2,768 |
| snake_anaconda | 192,135 | -3.93% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,030 | -16.48% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,667 (-5.17%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,098 | +2.10% |
| snake_viper_tick | +4,029 | +2.11% |
| snake_abs_exit | +2,505 | +1.23% |
| benchmark_smallcap | +1,603 | +0.79% |
| snake_abs | +1,326 | +0.67% |
| snake_abs_conv | +1,316 | +0.66% |
| snake_abs_exit_conv | +1,225 | +0.60% |
| snake_anaconda | +725 | +0.38% |
| random_hold | +669 | +0.32% |
| intraweek | +521 | +0.25% |
| oracle | +458 | +0.21% |
| intramonth | +313 | +0.15% |
| unified | +228 | +0.10% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -490 | -0.22% |
| gold | -1,365 | -0.81% |
| nifty_calls | -5,323 | -2.56% |

Average per day so far: unified Rs +600, benchmark Rs +592, intramonth Rs +312, oracle Rs +297, random_hold Rs +255, intraweek Rs +188, snake_abs_exit Rs +159, snake_abs_exit_conv Rs +156, benchmark_smallcap Rs +119, nifty_calls Rs +50, snake_abs Rs +4, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -1, snake_viper_wild Rs -8, snake_viper_tick Rs -151, snake_anaconda Rs -202, snake_nonews Rs -264, snake Rs -282, gold Rs -749

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.