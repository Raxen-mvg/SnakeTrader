# Paper trading report

Updated 2026-11-30 11:43 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,196 | +13.10% | 0 | - | 236 |
| benchmark | 225,428 | +12.71% | 0 | - | 237 |
| intramonth | 213,492 | +6.75% | 0 | - | 235 |
| oracle | 212,471 | +6.24% | 0 | - | 233 |
| random_hold | 210,401 | +5.20% | 14 | 71% | 1,093 |
| intraweek | 206,847 | +3.42% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,597 | +3.30% | 2 | 50% | 345 |
| snake_abs_exit | 206,184 | +3.09% | 2 | 50% | 345 |
| benchmark_smallcap | 203,127 | +1.56% | 0 | - | 237 |
| nifty_calls | 202,155 | +1.08% | 3 | 33% | 231 |
| snake_abs | 200,729 | +0.36% | 1 | 100% | 255 |
| snake_abs_conv | 200,558 | +0.28% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,033 | -1.98% | 17 | 47% | 2,973 |
| snake_anaconda | 193,368 | -3.32% | 3 | 33% | 374 |
| snake_viper_tick | 191,396 | -4.30% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,742 | -15.13% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,809 (-5.10%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,178 | +1.65% |
| unified | +2,731 | +1.22% |
| intramonth | +2,331 | +1.10% |
| benchmark | +1,989 | +0.89% |
| snake_abs_exit | +1,890 | +0.93% |
| snake_viper_tick | +1,819 | +0.96% |
| benchmark_smallcap | +1,682 | +0.83% |
| snake_abs_conv | +1,045 | +0.52% |
| snake_abs | +1,025 | +0.51% |
| oracle | +871 | +0.41% |
| snake_anaconda | +343 | +0.18% |
| nifty_calls | +319 | +0.16% |
| snake_abs_exit_conv | +62 | +0.03% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -888 | -0.52% |
| random_hold | -965 | -0.46% |
| intraweek | -1,048 | -0.50% |

Average per day so far: unified Rs +609, benchmark Rs +591, intramonth Rs +314, oracle Rs +290, random_hold Rs +242, snake_abs_exit_conv Rs +165, intraweek Rs +159, snake_abs_exit Rs +155, benchmark_smallcap Rs +80, nifty_calls Rs +50, snake_abs Rs +18, snake_abs_conv Rs +14, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -113, snake_anaconda Rs -175, snake_viper_tick Rs -269, snake_nonews Rs -270, snake Rs -289, gold Rs -704

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.