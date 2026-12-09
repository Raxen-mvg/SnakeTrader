# Paper trading report

Updated 2026-12-09 13:16 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,554 | +14.28% | 0 | - | 236 |
| benchmark | 226,262 | +13.13% | 0 | - | 237 |
| intramonth | 217,321 | +8.66% | 0 | - | 235 |
| oracle | 215,897 | +7.95% | 1 | 0% | 279 |
| random_hold | 213,000 | +6.50% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,893 | +5.45% | 2 | 50% | 345 |
| intraweek | 208,126 | +4.06% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,442 | +3.72% | 3 | 67% | 414 |
| benchmark_smallcap | 205,862 | +2.93% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,308 | -0.85% | 1 | 100% | 255 |
| snake_abs_conv | 198,122 | -0.94% | 1 | 100% | 255 |
| snake_viper_wild | 195,397 | -2.30% | 19 | 42% | 3,269 |
| snake_anaconda | 191,298 | -4.35% | 3 | 33% | 374 |
| snake_viper_tick | 190,845 | -4.58% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,899 | -13.55% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,219 (-4.39%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +990 | +0.48% |
| benchmark_smallcap | +975 | +0.48% |
| random_hold | +438 | +0.21% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_abs_exit | -137 | -0.07% |
| snake_abs_exit_conv | -209 | -0.10% |
| intramonth | -216 | -0.10% |
| unified | -246 | -0.11% |
| snake_abs_conv | -246 | -0.12% |
| snake_abs | -252 | -0.13% |
| benchmark | -459 | -0.20% |
| gold | -789 | -0.45% |
| snake_viper_tick | -832 | -0.43% |
| snake_viper_wild | -863 | -0.44% |
| snake_anaconda | -985 | -0.51% |
| oracle | -1,597 | -0.73% |

Average per day so far: unified Rs +571, benchmark Rs +525, intramonth Rs +346, oracle Rs +318, random_hold Rs +260, snake_abs_exit Rs +232, intraweek Rs +163, snake_abs_exit_conv Rs +158, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -35, snake_abs_conv Rs -40, snake_viper_wild Rs -110, snake_anaconda Rs -193, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -235, snake Rs -248, gold Rs -542

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.