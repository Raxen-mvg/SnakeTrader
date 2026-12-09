# Paper trading report

Updated 2026-12-09 14:40 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,468 | +14.23% | 0 | - | 236 |
| benchmark | 226,645 | +13.32% | 0 | - | 237 |
| intramonth | 217,453 | +8.73% | 0 | - | 235 |
| oracle | 216,787 | +8.39% | 1 | 0% | 279 |
| random_hold | 213,015 | +6.51% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,162 | +5.58% | 2 | 50% | 345 |
| intraweek | 208,453 | +4.23% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,631 | +3.82% | 3 | 67% | 414 |
| benchmark_smallcap | 206,019 | +3.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,274 | -0.36% | 1 | 100% | 255 |
| snake_abs_conv | 199,106 | -0.45% | 1 | 100% | 255 |
| snake_viper_wild | 195,030 | -2.48% | 19 | 42% | 3,269 |
| snake_anaconda | 192,048 | -3.98% | 3 | 33% | 374 |
| snake_viper_tick | 190,488 | -4.76% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,523 | -13.24% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,407 (-4.30%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,317 | +0.64% |
| benchmark_smallcap | +1,132 | +0.55% |
| snake_abs_conv | +737 | +0.37% |
| snake_abs | +714 | +0.36% |
| random_hold | +453 | +0.21% |
| snake_abs_exit | +132 | +0.06% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_exit_conv | -21 | -0.01% |
| benchmark | -77 | -0.03% |
| intramonth | -83 | -0.04% |
| gold | -164 | -0.10% |
| snake_anaconda | -235 | -0.12% |
| unified | -332 | -0.14% |
| oracle | -707 | -0.33% |
| snake_viper_tick | -1,190 | -0.62% |
| snake_viper_wild | -1,229 | -0.63% |

Average per day so far: unified Rs +569, benchmark Rs +533, intramonth Rs +349, oracle Rs +336, random_hold Rs +260, snake_abs_exit Rs +237, intraweek Rs +169, snake_abs_exit_conv Rs +162, benchmark_smallcap Rs +131, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -15, snake_abs_conv Rs -19, snake_viper_wild Rs -118, snake_anaconda Rs -177, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -244, snake Rs -248, gold Rs -530

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.