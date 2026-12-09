# Paper trading report

Updated 2026-12-09 14:04 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,457 | +14.23% | 0 | - | 236 |
| benchmark | 226,155 | +13.08% | 0 | - | 237 |
| intramonth | 217,289 | +8.64% | 0 | - | 235 |
| oracle | 216,132 | +8.07% | 1 | 0% | 279 |
| random_hold | 213,015 | +6.51% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,285 | +5.14% | 2 | 50% | 345 |
| intraweek | 208,363 | +4.18% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,185 | +3.59% | 3 | 67% | 414 |
| benchmark_smallcap | 205,829 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,925 | -1.04% | 1 | 100% | 255 |
| snake_abs_conv | 197,747 | -1.13% | 1 | 100% | 255 |
| snake_viper_wild | 196,090 | -1.96% | 19 | 42% | 3,269 |
| snake_viper_tick | 191,534 | -4.23% | 18 | 39% | 3,056 |
| snake_anaconda | 190,893 | -4.55% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,997 | -13.50% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,218 (-4.39%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,227 | +0.59% |
| benchmark_smallcap | +942 | +0.46% |
| random_hold | +453 | +0.21% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_viper_tick | -144 | -0.07% |
| snake_viper_wild | -170 | -0.09% |
| intramonth | -247 | -0.11% |
| unified | -343 | -0.15% |
| snake_abs_exit_conv | -467 | -0.23% |
| benchmark | -566 | -0.25% |
| snake_abs_conv | -622 | -0.31% |
| snake_abs | -635 | -0.32% |
| gold | -690 | -0.40% |
| snake_abs_exit | -745 | -0.35% |
| oracle | -1,362 | -0.63% |
| snake_anaconda | -1,390 | -0.72% |

Average per day so far: unified Rs +569, benchmark Rs +523, intramonth Rs +346, oracle Rs +323, random_hold Rs +260, snake_abs_exit Rs +219, intraweek Rs +167, snake_abs_exit_conv Rs +153, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -43, snake_abs_conv Rs -48, snake_viper_wild Rs -93, snake_anaconda Rs -202, nifty_calls Rs -211, snake_viper_tick Rs -217, snake_nonews Rs -231, snake Rs -248, gold Rs -540

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.