# Paper trading report

Updated 2026-12-09 13:04 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,728 | +14.36% | 0 | - | 236 |
| benchmark | 226,614 | +13.31% | 0 | - | 237 |
| intramonth | 217,718 | +8.86% | 0 | - | 235 |
| oracle | 216,255 | +8.13% | 1 | 0% | 279 |
| random_hold | 213,125 | +6.56% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,975 | +5.49% | 2 | 50% | 345 |
| intraweek | 208,285 | +4.14% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,497 | +3.75% | 3 | 67% | 414 |
| benchmark_smallcap | 206,053 | +3.03% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,497 | -0.75% | 1 | 100% | 255 |
| snake_abs_conv | 198,310 | -0.84% | 1 | 100% | 255 |
| snake_viper_wild | 194,935 | -2.53% | 19 | 42% | 3,269 |
| snake_anaconda | 191,509 | -4.25% | 3 | 33% | 374 |
| snake_viper_tick | 190,395 | -4.80% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,636 | -13.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,434 (-4.28%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +1,166 | +0.57% |
| intraweek | +1,148 | +0.55% |
| random_hold | +563 | +0.27% |
| intramonth | +182 | +0.08% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_exit | -55 | -0.03% |
| snake_abs_conv | -58 | -0.03% |
| snake_abs | -63 | -0.03% |
| unified | -72 | -0.03% |
| benchmark | -107 | -0.05% |
| snake_abs_exit_conv | -154 | -0.07% |
| snake_anaconda | -774 | -0.40% |
| gold | -1,052 | -0.61% |
| oracle | -1,238 | -0.57% |
| snake_viper_tick | -1,282 | -0.67% |
| snake_viper_wild | -1,325 | -0.68% |

Average per day so far: unified Rs +575, benchmark Rs +532, intramonth Rs +354, oracle Rs +325, random_hold Rs +262, snake_abs_exit Rs +234, intraweek Rs +166, snake_abs_exit_conv Rs +160, benchmark_smallcap Rs +132, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -31, snake_abs_conv Rs -36, snake_viper_wild Rs -121, snake_anaconda Rs -189, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -246, snake Rs -248, gold Rs -547

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.