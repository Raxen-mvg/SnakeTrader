# Paper trading report

Updated 2026-11-30 11:36 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,264 | +13.13% | 0 | - | 236 |
| benchmark | 225,428 | +12.71% | 0 | - | 237 |
| intramonth | 213,649 | +6.82% | 0 | - | 235 |
| oracle | 212,611 | +6.31% | 0 | - | 233 |
| random_hold | 210,379 | +5.19% | 14 | 71% | 1,093 |
| intraweek | 206,872 | +3.44% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,201 | +3.10% | 2 | 50% | 345 |
| snake_abs_exit | 205,672 | +2.84% | 2 | 50% | 345 |
| benchmark_smallcap | 203,149 | +1.57% | 0 | - | 237 |
| nifty_calls | 202,388 | +1.19% | 3 | 33% | 231 |
| snake_abs | 200,203 | +0.10% | 1 | 100% | 255 |
| snake_abs_conv | 200,020 | +0.01% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 195,923 | -2.04% | 17 | 47% | 2,973 |
| snake_anaconda | 192,828 | -3.59% | 3 | 33% | 374 |
| snake_viper_tick | 191,288 | -4.36% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,627 | -15.19% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,805 (-5.10%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,068 | +1.59% |
| unified | +2,799 | +1.25% |
| intramonth | +2,487 | +1.18% |
| benchmark | +1,989 | +0.89% |
| snake_viper_tick | +1,710 | +0.90% |
| benchmark_smallcap | +1,704 | +0.85% |
| snake_abs_exit | +1,378 | +0.68% |
| oracle | +1,011 | +0.48% |
| nifty_calls | +552 | +0.27% |
| snake_abs_conv | +507 | +0.25% |
| snake_abs | +499 | +0.25% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -197 | -0.10% |
| snake_abs_exit_conv | -334 | -0.16% |
| random_hold | -987 | -0.47% |
| gold | -1,003 | -0.59% |
| intraweek | -1,023 | -0.49% |

Average per day so far: unified Rs +611, benchmark Rs +591, intramonth Rs +317, oracle Rs +293, random_hold Rs +241, intraweek Rs +160, snake_abs_exit_conv Rs +155, snake_abs_exit Rs +142, benchmark_smallcap Rs +81, nifty_calls Rs +56, snake_abs Rs +5, snake_abs_conv Rs +0, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -116, snake_anaconda Rs -189, snake_nonews Rs -270, snake_viper_tick Rs -272, snake Rs -289, gold Rs -706

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.