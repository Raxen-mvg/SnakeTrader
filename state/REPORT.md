# Paper trading report

Updated 2026-11-30 11:40 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,265 | +13.13% | 0 | - | 236 |
| benchmark | 225,482 | +12.74% | 0 | - | 237 |
| intramonth | 213,522 | +6.76% | 0 | - | 235 |
| oracle | 212,547 | +6.27% | 0 | - | 233 |
| random_hold | 210,363 | +5.18% | 14 | 71% | 1,093 |
| intraweek | 206,806 | +3.40% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,389 | +3.19% | 2 | 50% | 345 |
| snake_abs_exit | 205,823 | +2.91% | 2 | 50% | 345 |
| benchmark_smallcap | 203,306 | +1.65% | 0 | - | 237 |
| nifty_calls | 202,399 | +1.20% | 3 | 33% | 231 |
| snake_abs | 200,375 | +0.19% | 1 | 100% | 255 |
| snake_abs_conv | 200,195 | +0.10% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 195,923 | -2.04% | 17 | 47% | 2,973 |
| snake_anaconda | 193,001 | -3.50% | 3 | 33% | 374 |
| snake_viper_tick | 191,288 | -4.36% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,808 | -15.10% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,804 (-5.10%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,068 | +1.59% |
| unified | +2,799 | +1.25% |
| intramonth | +2,360 | +1.12% |
| benchmark | +2,043 | +0.91% |
| benchmark_smallcap | +1,861 | +0.92% |
| snake_viper_tick | +1,710 | +0.90% |
| snake_abs_exit | +1,529 | +0.75% |
| oracle | +947 | +0.45% |
| snake_abs_conv | +682 | +0.34% |
| snake_abs | +671 | +0.34% |
| nifty_calls | +563 | +0.28% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -23 | -0.01% |
| snake_abs_exit_conv | -146 | -0.07% |
| gold | -822 | -0.48% |
| random_hold | -1,003 | -0.47% |
| intraweek | -1,090 | -0.52% |

Average per day so far: unified Rs +611, benchmark Rs +593, intramonth Rs +314, oracle Rs +292, random_hold Rs +241, snake_abs_exit_conv Rs +160, intraweek Rs +158, snake_abs_exit Rs +146, benchmark_smallcap Rs +85, nifty_calls Rs +56, snake_abs Rs +9, snake_abs_conv Rs +5, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -116, snake_anaconda Rs -184, snake_nonews Rs -270, snake_viper_tick Rs -272, snake Rs -289, gold Rs -702

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.