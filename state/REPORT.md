# Paper trading report

Updated 2026-11-30 14:40 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,314 | +13.16% | 0 | - | 236 |
| benchmark | 226,124 | +13.06% | 0 | - | 237 |
| intramonth | 213,503 | +6.75% | 0 | - | 235 |
| oracle | 213,139 | +6.57% | 0 | - | 233 |
| random_hold | 210,570 | +5.29% | 14 | 71% | 1,093 |
| intraweek | 207,084 | +3.54% | 45 | 51% | 4,937 |
| nifty_calls | 205,027 | +2.51% | 3 | 33% | 231 |
| snake_abs_exit_conv | 204,775 | +2.39% | 2 | 50% | 345 |
| snake_abs_exit | 203,983 | +1.99% | 2 | 50% | 345 |
| benchmark_smallcap | 203,475 | +1.74% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,786 | -0.61% | 1 | 100% | 255 |
| snake_abs_conv | 198,601 | -0.70% | 1 | 100% | 255 |
| snake_viper_wild | 196,472 | -1.76% | 17 | 47% | 2,973 |
| snake_viper_tick | 191,803 | -4.10% | 16 | 44% | 2,768 |
| snake_anaconda | 191,488 | -4.26% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,657 | -15.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,773 (-5.11%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,617 | +1.88% |
| nifty_calls | +3,191 | +1.58% |
| unified | +2,848 | +1.27% |
| benchmark | +2,685 | +1.20% |
| intramonth | +2,342 | +1.11% |
| snake_viper_tick | +2,225 | +1.17% |
| benchmark_smallcap | +2,029 | +1.01% |
| oracle | +1,539 | +0.73% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -311 | -0.15% |
| random_hold | -796 | -0.38% |
| intraweek | -811 | -0.39% |
| snake_abs_conv | -912 | -0.46% |
| snake_abs | -917 | -0.46% |
| snake_anaconda | -1,537 | -0.80% |
| snake_abs_exit_conv | -1,760 | -0.85% |
| gold | -1,973 | -1.16% |

Average per day so far: unified Rs +612, benchmark Rs +608, intramonth Rs +314, oracle Rs +306, random_hold Rs +246, intraweek Rs +165, snake_abs_exit_conv Rs +119, nifty_calls Rs +117, snake_abs_exit Rs +100, benchmark_smallcap Rs +89, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -30, snake_abs_conv Rs -35, snake_viper_wild Rs -101, snake_anaconda Rs -224, snake_viper_tick Rs -256, snake_nonews Rs -270, snake Rs -289, gold Rs -729

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.