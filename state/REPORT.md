# Paper trading report

Updated 2026-12-09 14:25 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,278 | +14.14% | 0 | - | 236 |
| benchmark | 226,063 | +13.03% | 0 | - | 237 |
| intramonth | 217,296 | +8.65% | 0 | - | 235 |
| oracle | 215,942 | +7.97% | 1 | 0% | 279 |
| random_hold | 212,903 | +6.45% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,966 | +5.48% | 2 | 50% | 345 |
| intraweek | 208,199 | +4.10% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,798 | +3.90% | 3 | 67% | 414 |
| benchmark_smallcap | 205,829 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,552 | -0.72% | 1 | 100% | 255 |
| snake_abs_conv | 198,388 | -0.81% | 1 | 100% | 255 |
| snake_viper_wild | 195,956 | -2.02% | 19 | 42% | 3,269 |
| snake_anaconda | 191,530 | -4.24% | 3 | 33% | 374 |
| snake_viper_tick | 191,401 | -4.30% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,227 | -13.39% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,152 (-4.42%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,063 | +0.51% |
| benchmark_smallcap | +942 | +0.46% |
| random_hold | +342 | +0.16% |
| snake_abs_exit_conv | +146 | +0.07% |
| snake_abs_conv | +20 | +0.01% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_abs | -8 | -0.00% |
| snake_abs_exit | -64 | -0.03% |
| intramonth | -240 | -0.11% |
| snake_viper_tick | -277 | -0.14% |
| snake_viper_wild | -304 | -0.15% |
| gold | -460 | -0.27% |
| unified | -522 | -0.23% |
| benchmark | -658 | -0.29% |
| snake_anaconda | -753 | -0.39% |
| oracle | -1,552 | -0.71% |

Average per day so far: unified Rs +566, benchmark Rs +521, intramonth Rs +346, oracle Rs +319, random_hold Rs +258, snake_abs_exit Rs +233, snake_abs_exit_conv Rs +166, intraweek Rs +164, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -30, snake_abs_conv Rs -34, snake_viper_wild Rs -96, snake_anaconda Rs -188, nifty_calls Rs -211, snake_viper_tick Rs -220, snake_nonews Rs -231, snake Rs -248, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.