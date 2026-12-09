# Paper trading report

Updated 2026-12-09 13:01 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,760 | +14.38% | 0 | - | 236 |
| benchmark | 226,553 | +13.28% | 0 | - | 237 |
| intramonth | 217,776 | +8.89% | 0 | - | 235 |
| oracle | 216,211 | +8.11% | 1 | 0% | 279 |
| random_hold | 213,101 | +6.55% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,722 | +5.36% | 2 | 50% | 345 |
| intraweek | 208,291 | +4.14% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,237 | +3.62% | 3 | 67% | 414 |
| benchmark_smallcap | 206,053 | +3.03% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,238 | -0.88% | 1 | 100% | 255 |
| snake_abs_conv | 198,047 | -0.98% | 1 | 100% | 255 |
| snake_viper_wild | 194,923 | -2.54% | 19 | 42% | 3,269 |
| snake_anaconda | 191,222 | -4.39% | 3 | 33% | 374 |
| snake_viper_tick | 190,383 | -4.81% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,718 | -13.64% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,433 (-4.28%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +1,166 | +0.57% |
| intraweek | +1,154 | +0.56% |
| random_hold | +539 | +0.25% |
| intramonth | +239 | +0.11% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| unified | -40 | -0.02% |
| benchmark | -168 | -0.07% |
| snake_abs_exit | -308 | -0.15% |
| snake_abs_conv | -321 | -0.16% |
| snake_abs | -322 | -0.16% |
| snake_abs_exit_conv | -415 | -0.20% |
| gold | -970 | -0.56% |
| snake_anaconda | -1,061 | -0.55% |
| oracle | -1,282 | -0.59% |
| snake_viper_tick | -1,295 | -0.68% |
| snake_viper_wild | -1,337 | -0.68% |

Average per day so far: unified Rs +575, benchmark Rs +531, intramonth Rs +356, oracle Rs +324, random_hold Rs +262, snake_abs_exit Rs +228, intraweek Rs +166, snake_abs_exit_conv Rs +154, benchmark_smallcap Rs +132, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -37, snake_abs_conv Rs -42, snake_viper_wild Rs -121, snake_anaconda Rs -195, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -247, snake Rs -248, gold Rs -546

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.