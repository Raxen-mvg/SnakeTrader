# Paper trading report

Updated 2026-11-30 12:43 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,882 | +12.94% | 0 | - | 236 |
| benchmark | 225,742 | +12.87% | 0 | - | 237 |
| intramonth | 213,103 | +6.55% | 0 | - | 235 |
| oracle | 212,377 | +6.19% | 0 | - | 233 |
| random_hold | 210,719 | +5.36% | 14 | 71% | 1,093 |
| intraweek | 207,297 | +3.65% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,310 | +2.65% | 2 | 50% | 345 |
| snake_abs_exit | 204,668 | +2.33% | 2 | 50% | 345 |
| nifty_calls | 204,027 | +2.01% | 3 | 33% | 231 |
| benchmark_smallcap | 203,093 | +1.55% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,252 | -0.37% | 1 | 100% | 255 |
| snake_abs_conv | 199,071 | -0.47% | 1 | 100% | 255 |
| snake_viper_wild | 195,779 | -2.11% | 17 | 47% | 2,973 |
| snake_anaconda | 192,088 | -3.96% | 3 | 33% | 374 |
| snake_viper_tick | 191,146 | -4.43% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,331 | -15.33% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,595 (-5.20%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,924 | +1.52% |
| unified | +2,416 | +1.08% |
| benchmark | +2,303 | +1.03% |
| nifty_calls | +2,191 | +1.09% |
| intramonth | +1,942 | +0.92% |
| benchmark_smallcap | +1,648 | +0.82% |
| snake_viper_tick | +1,568 | +0.83% |
| oracle | +777 | +0.37% |
| snake_abs_exit | +375 | +0.18% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -443 | -0.22% |
| snake_abs | -451 | -0.23% |
| intraweek | -598 | -0.29% |
| random_hold | -647 | -0.31% |
| snake_anaconda | -936 | -0.48% |
| snake_abs_exit_conv | -1,225 | -0.59% |
| gold | -1,299 | -0.76% |

Average per day so far: unified Rs +602, benchmark Rs +599, intramonth Rs +305, oracle Rs +288, random_hold Rs +249, intraweek Rs +170, snake_abs_exit_conv Rs +133, snake_abs_exit Rs +117, nifty_calls Rs +94, benchmark_smallcap Rs +79, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -18, snake_abs_conv Rs -23, snake_viper_wild Rs -121, snake_anaconda Rs -208, snake_nonews Rs -270, snake_viper_tick Rs -277, snake Rs -289, gold Rs -713

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.