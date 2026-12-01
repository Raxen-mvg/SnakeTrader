# Paper trading report

Updated 2026-12-01 10:57 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,434 | +13.22% | 0 | - | 236 |
| benchmark | 226,094 | +13.05% | 0 | - | 237 |
| intramonth | 213,681 | +6.84% | 0 | - | 235 |
| oracle | 212,771 | +6.39% | 0 | - | 233 |
| random_hold | 211,019 | +5.51% | 15 | 73% | 1,219 |
| intraweek | 208,028 | +4.01% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,170 | +3.58% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,074 | +3.54% | 3 | 67% | 385 |
| benchmark_smallcap | 204,753 | +2.38% | 0 | - | 237 |
| nifty_calls | 202,770 | +1.39% | 3 | 33% | 231 |
| snake_abs | 200,820 | +0.41% | 1 | 100% | 255 |
| snake_abs_conv | 200,631 | +0.32% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,687 | -0.66% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,016 | -2.99% | 16 | 44% | 2,768 |
| snake_anaconda | 192,584 | -3.71% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,030 | -16.48% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,657 (-5.17%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,171 | +1.55% |
| snake_viper_wild | +3,057 | +1.56% |
| snake_viper_tick | +3,023 | +1.58% |
| snake_abs | +1,972 | +0.99% |
| snake_abs_conv | +1,968 | +0.99% |
| snake_abs_exit_conv | +1,892 | +0.92% |
| benchmark_smallcap | +1,614 | +0.80% |
| snake_anaconda | +1,174 | +0.61% |
| random_hold | +480 | +0.23% |
| intraweek | +284 | +0.14% |
| intramonth | +281 | +0.13% |
| unified | +268 | +0.12% |
| oracle | +175 | +0.08% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -436 | -0.19% |
| gold | -1,365 | -0.81% |
| nifty_calls | -4,746 | -2.29% |

Average per day so far: unified Rs +601, benchmark Rs +593, intramonth Rs +311, oracle Rs +290, random_hold Rs +250, intraweek Rs +182, snake_abs_exit Rs +175, snake_abs_exit_conv Rs +173, benchmark_smallcap Rs +119, nifty_calls Rs +63, snake_abs Rs +20, snake_abs_conv Rs +15, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -36, snake_viper_tick Rs -181, snake_anaconda Rs -190, snake_nonews Rs -264, snake Rs -282, gold Rs -749

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.