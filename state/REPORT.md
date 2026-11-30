# Paper trading report

Updated 2026-11-30 14:37 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,132 | +13.07% | 0 | - | 237 |
| unified | 225,913 | +12.96% | 0 | - | 236 |
| intramonth | 213,118 | +6.56% | 0 | - | 235 |
| oracle | 212,954 | +6.48% | 0 | - | 233 |
| random_hold | 210,597 | +5.30% | 14 | 71% | 1,093 |
| intraweek | 206,974 | +3.49% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,176 | +2.59% | 2 | 50% | 345 |
| nifty_calls | 205,025 | +2.51% | 3 | 33% | 231 |
| snake_abs_exit | 204,182 | +2.09% | 2 | 50% | 345 |
| benchmark_smallcap | 203,351 | +1.68% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,985 | -0.51% | 1 | 100% | 255 |
| snake_abs_conv | 198,800 | -0.60% | 1 | 100% | 255 |
| snake_viper_wild | 196,472 | -1.76% | 17 | 47% | 2,973 |
| snake_viper_tick | 191,803 | -4.10% | 16 | 44% | 2,768 |
| snake_anaconda | 191,685 | -4.16% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,624 | -15.69% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,642 (-5.18%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,617 | +1.88% |
| nifty_calls | +3,189 | +1.58% |
| benchmark | +2,693 | +1.21% |
| unified | +2,447 | +1.09% |
| snake_viper_tick | +2,225 | +1.17% |
| intramonth | +1,957 | +0.93% |
| benchmark_smallcap | +1,906 | +0.95% |
| oracle | +1,354 | +0.64% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -111 | -0.06% |
| snake_abs_conv | -713 | -0.36% |
| snake_abs | -719 | -0.36% |
| random_hold | -769 | -0.36% |
| intraweek | -921 | -0.44% |
| snake_anaconda | -1,340 | -0.69% |
| snake_abs_exit_conv | -1,359 | -0.66% |
| gold | -2,006 | -1.18% |

Average per day so far: benchmark Rs +608, unified Rs +603, intramonth Rs +305, oracle Rs +301, random_hold Rs +246, intraweek Rs +162, snake_abs_exit_conv Rs +129, nifty_calls Rs +117, snake_abs_exit Rs +105, benchmark_smallcap Rs +86, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -25, snake_abs_conv Rs -30, snake_viper_wild Rs -101, snake_anaconda Rs -219, snake_viper_tick Rs -256, snake_nonews Rs -270, snake Rs -289, gold Rs -730

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.