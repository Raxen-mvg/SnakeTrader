# Paper trading report

Updated 2026-12-09 13:37 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,600 | +14.30% | 0 | - | 236 |
| benchmark | 226,056 | +13.03% | 0 | - | 237 |
| intramonth | 217,310 | +8.65% | 0 | - | 235 |
| oracle | 216,030 | +8.02% | 1 | 0% | 279 |
| random_hold | 213,058 | +6.53% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,042 | +5.02% | 2 | 50% | 345 |
| intraweek | 208,349 | +4.17% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,605 | +3.30% | 3 | 67% | 414 |
| benchmark_smallcap | 205,582 | +2.79% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,693 | -1.15% | 1 | 100% | 255 |
| snake_abs_conv | 197,503 | -1.25% | 1 | 100% | 255 |
| snake_viper_wild | 194,865 | -2.57% | 19 | 42% | 3,269 |
| snake_anaconda | 190,651 | -4.67% | 3 | 33% | 374 |
| snake_viper_tick | 190,330 | -4.83% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,882 | -13.56% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,190 (-4.41%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,213 | +0.59% |
| benchmark_smallcap | +695 | +0.34% |
| random_hold | +496 | +0.23% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| unified | -200 | -0.09% |
| intramonth | -227 | -0.10% |
| benchmark | -666 | -0.29% |
| gold | -806 | -0.46% |
| snake_abs_conv | -866 | -0.44% |
| snake_abs | -867 | -0.44% |
| snake_abs_exit | -987 | -0.47% |
| snake_abs_exit_conv | -1,047 | -0.50% |
| snake_viper_tick | -1,348 | -0.70% |
| snake_viper_wild | -1,395 | -0.71% |
| oracle | -1,464 | -0.67% |
| snake_anaconda | -1,632 | -0.85% |

Average per day so far: unified Rs +572, benchmark Rs +521, intramonth Rs +346, oracle Rs +321, random_hold Rs +261, snake_abs_exit Rs +214, intraweek Rs +167, snake_abs_exit_conv Rs +141, benchmark_smallcap Rs +121, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -48, snake_abs_conv Rs -53, snake_viper_wild Rs -122, snake_anaconda Rs -208, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -248, gold Rs -542

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.