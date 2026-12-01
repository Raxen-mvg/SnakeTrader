# Paper trading report

Updated 2026-12-01 14:04 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,339 | +13.17% | 0 | - | 236 |
| benchmark | 226,117 | +13.06% | 0 | - | 237 |
| intramonth | 213,329 | +6.66% | 0 | - | 235 |
| oracle | 212,183 | +6.09% | 0 | - | 233 |
| random_hold | 211,175 | +5.59% | 15 | 73% | 1,219 |
| intraweek | 208,327 | +4.16% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,654 | +3.83% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,112 | +3.56% | 3 | 67% | 385 |
| benchmark_smallcap | 204,483 | +2.24% | 0 | - | 237 |
| nifty_calls | 201,321 | +0.66% | 3 | 33% | 231 |
| snake_abs | 200,682 | +0.34% | 1 | 100% | 255 |
| snake_abs_conv | 200,485 | +0.24% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,881 | -0.06% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,169 | -2.42% | 16 | 44% | 2,768 |
| snake_anaconda | 192,567 | -3.72% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,164 | -15.92% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,391 (-5.30%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,251 | +2.17% |
| snake_viper_tick | +4,176 | +2.19% |
| snake_abs_exit | +3,655 | +1.79% |
| snake_abs_exit_conv | +1,929 | +0.94% |
| snake_abs | +1,834 | +0.92% |
| snake_abs_conv | +1,823 | +0.92% |
| benchmark_smallcap | +1,345 | +0.66% |
| snake_anaconda | +1,157 | +0.60% |
| random_hold | +636 | +0.30% |
| intraweek | +584 | +0.28% |
| unified | +173 | +0.08% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -71 | -0.03% |
| gold | -230 | -0.14% |
| benchmark | -413 | -0.18% |
| oracle | -414 | -0.20% |
| nifty_calls | -6,195 | -2.98% |

Average per day so far: unified Rs +599, benchmark Rs +594, intramonth Rs +303, oracle Rs +277, random_hold Rs +254, intraweek Rs +189, snake_abs_exit Rs +187, snake_abs_exit_conv Rs +173, benchmark_smallcap Rs +112, nifty_calls Rs +30, snake_abs Rs +16, snake_abs_conv Rs +12, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -3, snake_viper_tick Rs -146, snake_anaconda Rs -191, snake_nonews Rs -264, snake Rs -282, gold Rs -724

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.