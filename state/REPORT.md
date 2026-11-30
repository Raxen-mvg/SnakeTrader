# Paper trading report

Updated 2026-11-30 15:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,805 | +13.40% | 0 | - | 237 |
| unified | 226,275 | +13.14% | 0 | - | 236 |
| intramonth | 213,470 | +6.74% | 0 | - | 235 |
| oracle | 212,672 | +6.34% | 0 | - | 233 |
| random_hold | 210,562 | +5.28% | 14 | 71% | 1,093 |
| intraweek | 207,896 | +3.95% | 45 | 51% | 4,937 |
| nifty_calls | 207,516 | +3.76% | 3 | 33% | 231 |
| snake_abs_exit_conv | 204,585 | +2.29% | 2 | 50% | 345 |
| snake_abs_exit | 203,996 | +2.00% | 2 | 50% | 345 |
| benchmark_smallcap | 202,679 | +1.34% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,688 | -0.66% | 1 | 100% | 255 |
| snake_abs_conv | 198,510 | -0.74% | 1 | 100% | 255 |
| snake_viper_wild | 195,463 | -2.27% | 17 | 47% | 2,973 |
| snake_anaconda | 191,477 | -4.26% | 3 | 33% | 374 |
| snake_viper_tick | 190,832 | -4.58% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,148 | -15.93% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,661 (-5.17%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,680 | +2.81% |
| benchmark | +3,366 | +1.51% |
| unified | +2,810 | +1.26% |
| snake_viper_wild | +2,608 | +1.35% |
| intramonth | +2,309 | +1.09% |
| snake_viper_tick | +1,254 | +0.66% |
| benchmark_smallcap | +1,233 | +0.61% |
| oracle | +1,072 | +0.51% |
| intraweek | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -298 | -0.15% |
| random_hold | -804 | -0.38% |
| snake_abs_conv | -1,004 | -0.50% |
| snake_abs | -1,016 | -0.51% |
| snake_anaconda | -1,547 | -0.80% |
| snake_abs_exit_conv | -1,950 | -0.94% |
| gold | -2,482 | -1.46% |

Average per day so far: benchmark Rs +623, unified Rs +611, intramonth Rs +313, oracle Rs +295, random_hold Rs +246, intraweek Rs +184, nifty_calls Rs +175, snake_abs_exit_conv Rs +115, snake_abs_exit Rs +100, benchmark_smallcap Rs +69, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -32, snake_abs_conv Rs -37, snake_viper_wild Rs -130, snake_anaconda Rs -224, snake_nonews Rs -270, snake_viper_tick Rs -286, snake Rs -289, gold Rs -741

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.