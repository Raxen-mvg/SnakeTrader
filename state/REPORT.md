# Paper trading report

Updated 2026-11-30 14:04 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,308 | +13.15% | 0 | - | 237 |
| unified | 225,726 | +12.86% | 0 | - | 236 |
| intramonth | 212,860 | +6.43% | 0 | - | 235 |
| oracle | 212,562 | +6.28% | 0 | - | 233 |
| random_hold | 210,686 | +5.34% | 14 | 71% | 1,093 |
| intraweek | 207,360 | +3.68% | 45 | 51% | 4,937 |
| nifty_calls | 206,396 | +3.20% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,663 | +2.83% | 2 | 50% | 345 |
| snake_abs_exit | 204,644 | +2.32% | 2 | 50% | 345 |
| benchmark_smallcap | 203,250 | +1.62% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,496 | -0.25% | 1 | 100% | 255 |
| snake_abs_conv | 199,310 | -0.34% | 1 | 100% | 255 |
| snake_viper_wild | 195,687 | -2.16% | 17 | 47% | 2,973 |
| snake_anaconda | 191,994 | -4.00% | 3 | 33% | 374 |
| snake_viper_tick | 191,048 | -4.48% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,805 | -15.60% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,597 (-5.20%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,560 | +2.26% |
| benchmark | +2,869 | +1.28% |
| snake_viper_wild | +2,832 | +1.47% |
| unified | +2,261 | +1.01% |
| benchmark_smallcap | +1,805 | +0.90% |
| intramonth | +1,699 | +0.81% |
| snake_viper_tick | +1,470 | +0.78% |
| oracle | +962 | +0.46% |
| snake_abs_exit | +350 | +0.17% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -203 | -0.10% |
| snake_abs | -208 | -0.10% |
| intraweek | -535 | -0.26% |
| random_hold | -679 | -0.32% |
| snake_abs_exit_conv | -872 | -0.42% |
| snake_anaconda | -1,030 | -0.53% |
| gold | -1,825 | -1.07% |

Average per day so far: benchmark Rs +612, unified Rs +598, intramonth Rs +299, oracle Rs +292, random_hold Rs +249, intraweek Rs +171, nifty_calls Rs +149, snake_abs_exit_conv Rs +142, snake_abs_exit Rs +116, benchmark_smallcap Rs +83, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -12, snake_abs_conv Rs -17, snake_viper_wild Rs -123, snake_anaconda Rs -211, snake_nonews Rs -270, snake_viper_tick Rs -280, snake Rs -289, gold Rs -725

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.