# Paper trading report

Updated 2026-11-30 11:33 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,253 | +13.13% | 0 | - | 236 |
| benchmark | 225,497 | +12.75% | 0 | - | 237 |
| intramonth | 213,524 | +6.76% | 0 | - | 235 |
| oracle | 212,681 | +6.34% | 0 | - | 233 |
| random_hold | 210,412 | +5.21% | 14 | 71% | 1,093 |
| intraweek | 206,880 | +3.44% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,960 | +2.98% | 2 | 50% | 345 |
| snake_abs_exit | 205,418 | +2.71% | 2 | 50% | 345 |
| benchmark_smallcap | 203,250 | +1.62% | 0 | - | 237 |
| nifty_calls | 202,368 | +1.18% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,957 | -0.02% | 1 | 100% | 255 |
| snake_abs_conv | 199,771 | -0.11% | 1 | 100% | 255 |
| snake_viper_wild | 196,322 | -1.84% | 17 | 47% | 2,973 |
| snake_anaconda | 192,659 | -3.67% | 3 | 33% | 374 |
| snake_viper_tick | 191,673 | -4.16% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,479 | -15.26% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,783 (-5.11%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,467 | +1.80% |
| unified | +2,787 | +1.25% |
| intramonth | +2,362 | +1.12% |
| snake_viper_tick | +2,096 | +1.10% |
| benchmark | +2,058 | +0.92% |
| benchmark_smallcap | +1,805 | +0.90% |
| snake_abs_exit | +1,124 | +0.55% |
| oracle | +1,081 | +0.51% |
| nifty_calls | +532 | +0.26% |
| snake_abs_conv | +258 | +0.13% |
| snake_abs | +253 | +0.13% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -365 | -0.19% |
| snake_abs_exit_conv | -575 | -0.28% |
| random_hold | -953 | -0.45% |
| intraweek | -1,016 | -0.49% |
| gold | -1,151 | -0.67% |

Average per day so far: unified Rs +611, benchmark Rs +593, intramonth Rs +315, oracle Rs +295, random_hold Rs +242, intraweek Rs +160, snake_abs_exit_conv Rs +149, snake_abs_exit Rs +135, benchmark_smallcap Rs +83, nifty_calls Rs +55, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -1, snake_abs_conv Rs -6, snake_viper_wild Rs -105, snake_anaconda Rs -193, snake_viper_tick Rs -260, snake_nonews Rs -270, snake Rs -289, gold Rs -710

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.