# Paper trading report

Updated 2026-12-09 14:37 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,631 | +14.31% | 0 | - | 236 |
| benchmark | 226,323 | +13.16% | 0 | - | 237 |
| intramonth | 217,589 | +8.79% | 0 | - | 235 |
| oracle | 216,445 | +8.22% | 1 | 0% | 279 |
| random_hold | 212,982 | +6.49% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,434 | +5.72% | 2 | 50% | 345 |
| intraweek | 208,408 | +4.20% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,972 | +3.99% | 3 | 67% | 414 |
| benchmark_smallcap | 206,019 | +3.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,657 | -0.17% | 1 | 100% | 255 |
| snake_abs_conv | 199,492 | -0.25% | 1 | 100% | 255 |
| snake_viper_wild | 195,233 | -2.38% | 19 | 42% | 3,269 |
| snake_anaconda | 192,109 | -3.95% | 3 | 33% | 374 |
| snake_viper_tick | 190,686 | -4.66% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,425 | -13.29% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,411 (-4.29%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,271 | +0.61% |
| benchmark_smallcap | +1,132 | +0.55% |
| snake_abs_conv | +1,124 | +0.57% |
| snake_abs | +1,097 | +0.55% |
| random_hold | +421 | +0.20% |
| snake_abs_exit | +405 | +0.19% |
| snake_abs_exit_conv | +320 | +0.15% |
| intramonth | +52 | +0.02% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -169 | -0.07% |
| snake_anaconda | -174 | -0.09% |
| gold | -263 | -0.15% |
| benchmark | -398 | -0.17% |
| snake_viper_tick | -992 | -0.52% |
| snake_viper_wild | -1,027 | -0.52% |
| oracle | -1,048 | -0.48% |

Average per day so far: unified Rs +573, benchmark Rs +526, intramonth Rs +352, oracle Rs +329, random_hold Rs +260, snake_abs_exit Rs +243, snake_abs_exit_conv Rs +170, intraweek Rs +168, benchmark_smallcap Rs +131, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -7, snake_abs_conv Rs -11, snake_viper_wild Rs -114, snake_anaconda Rs -175, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -239, snake Rs -248, gold Rs -532

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.