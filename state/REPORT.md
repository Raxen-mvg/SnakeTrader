# Paper trading report

Updated 2026-11-30 14:46 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,191 | +13.10% | 0 | - | 236 |
| benchmark | 226,170 | +13.09% | 0 | - | 237 |
| intramonth | 213,338 | +6.67% | 0 | - | 235 |
| oracle | 213,014 | +6.51% | 0 | - | 233 |
| random_hold | 210,669 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 207,039 | +3.52% | 45 | 51% | 4,937 |
| nifty_calls | 205,633 | +2.82% | 3 | 33% | 231 |
| snake_abs_exit_conv | 204,996 | +2.50% | 2 | 50% | 345 |
| snake_abs_exit | 204,082 | +2.04% | 2 | 50% | 345 |
| benchmark_smallcap | 203,497 | +1.75% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,921 | -0.54% | 1 | 100% | 255 |
| snake_abs_conv | 198,736 | -0.63% | 1 | 100% | 255 |
| snake_viper_wild | 196,611 | -1.70% | 17 | 47% | 2,973 |
| snake_viper_tick | 191,940 | -4.03% | 16 | 44% | 2,768 |
| snake_anaconda | 191,625 | -4.19% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,608 | -15.70% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,742 (-5.13%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +3,797 | +1.88% |
| snake_viper_wild | +3,756 | +1.95% |
| benchmark | +2,731 | +1.22% |
| unified | +2,725 | +1.22% |
| snake_viper_tick | +2,362 | +1.25% |
| intramonth | +2,176 | +1.03% |
| benchmark_smallcap | +2,051 | +1.02% |
| oracle | +1,414 | +0.67% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -211 | -0.10% |
| random_hold | -697 | -0.33% |
| snake_abs_conv | -777 | -0.39% |
| snake_abs | -783 | -0.39% |
| intraweek | -857 | -0.41% |
| snake_anaconda | -1,399 | -0.72% |
| snake_abs_exit_conv | -1,539 | -0.74% |
| gold | -2,022 | -1.19% |

Average per day so far: unified Rs +609, benchmark Rs +609, intramonth Rs +310, oracle Rs +303, random_hold Rs +248, intraweek Rs +164, nifty_calls Rs +131, snake_abs_exit_conv Rs +125, snake_abs_exit Rs +102, benchmark_smallcap Rs +90, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -26, snake_abs_conv Rs -32, snake_viper_wild Rs -97, snake_anaconda Rs -220, snake_viper_tick Rs -252, snake_nonews Rs -270, snake Rs -289, gold Rs -730

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.