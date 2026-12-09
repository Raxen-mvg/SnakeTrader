# Paper trading report

Updated 2026-12-09 13:34 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,649 | +14.32% | 0 | - | 236 |
| benchmark | 226,056 | +13.03% | 0 | - | 237 |
| intramonth | 217,363 | +8.68% | 0 | - | 235 |
| oracle | 216,140 | +8.07% | 1 | 0% | 279 |
| random_hold | 213,094 | +6.55% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,045 | +5.02% | 2 | 50% | 345 |
| intraweek | 208,265 | +4.13% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,643 | +3.32% | 3 | 67% | 414 |
| benchmark_smallcap | 205,604 | +2.80% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,752 | -1.12% | 1 | 100% | 255 |
| snake_abs_conv | 197,562 | -1.22% | 1 | 100% | 255 |
| snake_viper_wild | 194,760 | -2.62% | 19 | 42% | 3,269 |
| snake_anaconda | 190,709 | -4.64% | 3 | 33% | 374 |
| snake_viper_tick | 190,230 | -4.88% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,899 | -13.55% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,236 (-4.38%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,128 | +0.55% |
| benchmark_smallcap | +717 | +0.35% |
| random_hold | +532 | +0.25% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| unified | -151 | -0.07% |
| intramonth | -174 | -0.08% |
| benchmark | -666 | -0.29% |
| gold | -789 | -0.45% |
| snake_abs_conv | -807 | -0.41% |
| snake_abs | -808 | -0.41% |
| snake_abs_exit | -985 | -0.47% |
| snake_abs_exit_conv | -1,009 | -0.49% |
| oracle | -1,354 | -0.62% |
| snake_viper_tick | -1,448 | -0.76% |
| snake_viper_wild | -1,499 | -0.76% |
| snake_anaconda | -1,574 | -0.82% |

Average per day so far: unified Rs +573, benchmark Rs +521, intramonth Rs +347, oracle Rs +323, random_hold Rs +262, snake_abs_exit Rs +214, intraweek Rs +165, snake_abs_exit_conv Rs +141, benchmark_smallcap Rs +122, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -47, snake_abs_conv Rs -52, snake_viper_wild Rs -125, snake_anaconda Rs -206, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -251, gold Rs -542

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.