# Paper trading report

Updated 2026-12-01 11:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,264 | +13.13% | 0 | - | 236 |
| benchmark | 225,948 | +12.97% | 0 | - | 237 |
| intramonth | 213,241 | +6.62% | 0 | - | 235 |
| oracle | 212,709 | +6.35% | 0 | - | 233 |
| random_hold | 211,163 | +5.58% | 15 | 73% | 1,219 |
| intraweek | 208,280 | +4.14% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,383 | +3.69% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,900 | +3.45% | 3 | 67% | 385 |
| benchmark_smallcap | 204,483 | +2.24% | 0 | - | 237 |
| nifty_calls | 201,889 | +0.94% | 3 | 33% | 231 |
| snake_abs | 200,373 | +0.19% | 1 | 100% | 255 |
| snake_abs_conv | 200,176 | +0.09% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,592 | -0.20% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,890 | -2.56% | 16 | 44% | 2,768 |
| snake_anaconda | 192,279 | -3.86% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,947 | -16.53% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,483 (-5.26%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,962 | +2.02% |
| snake_viper_tick | +3,897 | +2.04% |
| snake_abs_exit | +3,384 | +1.66% |
| snake_abs_exit_conv | +1,717 | +0.84% |
| snake_abs | +1,525 | +0.77% |
| snake_abs_conv | +1,514 | +0.76% |
| benchmark_smallcap | +1,345 | +0.66% |
| snake_anaconda | +869 | +0.45% |
| random_hold | +623 | +0.30% |
| intraweek | +536 | +0.26% |
| oracle | +112 | +0.05% |
| unified | +98 | +0.04% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -158 | -0.07% |
| benchmark | -581 | -0.26% |
| gold | -1,447 | -0.86% |
| nifty_calls | -5,628 | -2.71% |

Average per day so far: unified Rs +597, benchmark Rs +590, intramonth Rs +301, oracle Rs +289, random_hold Rs +254, intraweek Rs +188, snake_abs_exit Rs +180, snake_abs_exit_conv Rs +168, benchmark_smallcap Rs +112, nifty_calls Rs +43, snake_abs Rs +9, snake_abs_conv Rs +4, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -11, snake_viper_tick Rs -155, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -751

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.