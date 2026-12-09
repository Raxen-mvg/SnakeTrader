# Paper trading report

Updated 2026-12-09 12:07 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,538 | +14.27% | 0 | - | 236 |
| benchmark | 226,499 | +13.25% | 0 | - | 237 |
| intramonth | 217,394 | +8.70% | 0 | - | 235 |
| oracle | 216,402 | +8.20% | 1 | 0% | 279 |
| random_hold | 212,888 | +6.44% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,167 | +5.58% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,644 | +3.82% | 3 | 67% | 414 |
| intraweek | 207,636 | +3.82% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,829 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,587 | -0.71% | 1 | 100% | 255 |
| snake_abs_conv | 198,393 | -0.80% | 1 | 100% | 255 |
| snake_viper_wild | 195,240 | -2.38% | 19 | 42% | 3,269 |
| snake_anaconda | 191,603 | -4.20% | 3 | 33% | 374 |
| snake_viper_tick | 190,687 | -4.66% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,586 | -13.71% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,300 (-4.35%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +942 | +0.46% |
| intraweek | +500 | +0.24% |
| random_hold | +326 | +0.15% |
| snake_abs_exit | +137 | +0.07% |
| snake_abs | +27 | +0.01% |
| snake_abs_conv | +24 | +0.01% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_exit_conv | -8 | -0.00% |
| intramonth | -143 | -0.07% |
| benchmark | -222 | -0.10% |
| unified | -262 | -0.12% |
| snake_anaconda | -680 | -0.35% |
| snake_viper_tick | -991 | -0.52% |
| snake_viper_wild | -1,020 | -0.52% |
| oracle | -1,092 | -0.50% |
| gold | -1,101 | -0.63% |

Average per day so far: unified Rs +571, benchmark Rs +530, intramonth Rs +348, oracle Rs +328, random_hold Rs +258, snake_abs_exit Rs +238, snake_abs_exit_conv Rs +163, intraweek Rs +153, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -29, snake_abs_conv Rs -34, snake_viper_wild Rs -113, snake_anaconda Rs -187, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -239, snake Rs -248, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.