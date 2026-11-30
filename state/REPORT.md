# Paper trading report

Updated 2026-11-30 14:34 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,163 | +13.08% | 0 | - | 237 |
| unified | 225,876 | +12.94% | 0 | - | 236 |
| intramonth | 213,053 | +6.53% | 0 | - | 235 |
| oracle | 212,937 | +6.47% | 0 | - | 233 |
| random_hold | 210,623 | +5.31% | 14 | 71% | 1,093 |
| intraweek | 206,850 | +3.42% | 45 | 51% | 4,937 |
| nifty_calls | 205,389 | +2.69% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,246 | +2.62% | 2 | 50% | 345 |
| snake_abs_exit | 204,286 | +2.14% | 2 | 50% | 345 |
| benchmark_smallcap | 203,362 | +1.68% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,016 | -0.49% | 1 | 100% | 255 |
| snake_abs_conv | 198,831 | -0.58% | 1 | 100% | 255 |
| snake_viper_wild | 196,472 | -1.76% | 17 | 47% | 2,973 |
| snake_viper_tick | 191,803 | -4.10% | 16 | 44% | 2,768 |
| snake_anaconda | 191,715 | -4.14% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,706 | -15.65% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,628 (-5.19%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,617 | +1.88% |
| nifty_calls | +3,553 | +1.76% |
| benchmark | +2,723 | +1.22% |
| unified | +2,411 | +1.08% |
| snake_viper_tick | +2,225 | +1.17% |
| benchmark_smallcap | +1,917 | +0.95% |
| intramonth | +1,892 | +0.90% |
| oracle | +1,337 | +0.63% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -7 | -0.00% |
| snake_abs_conv | -683 | -0.34% |
| snake_abs | -688 | -0.34% |
| random_hold | -743 | -0.35% |
| intraweek | -1,046 | -0.50% |
| snake_abs_exit_conv | -1,289 | -0.62% |
| snake_anaconda | -1,309 | -0.68% |
| gold | -1,923 | -1.13% |

Average per day so far: benchmark Rs +608, unified Rs +602, intramonth Rs +304, oracle Rs +301, random_hold Rs +247, intraweek Rs +159, snake_abs_exit_conv Rs +131, nifty_calls Rs +125, snake_abs_exit Rs +107, benchmark_smallcap Rs +86, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -24, snake_abs_conv Rs -29, snake_viper_wild Rs -101, snake_anaconda Rs -218, snake_viper_tick Rs -256, snake_nonews Rs -270, snake Rs -289, gold Rs -728

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.