# Paper trading report

Updated 2026-11-30 09:38 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,958 | +12.98% | 0 | - | 236 |
| benchmark | 225,467 | +12.73% | 0 | - | 237 |
| oracle | 213,349 | +6.67% | 0 | - | 233 |
| intramonth | 213,247 | +6.62% | 0 | - | 235 |
| random_hold | 211,098 | +5.55% | 14 | 71% | 1,093 |
| intraweek | 207,762 | +3.88% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 207,033 | +3.52% | 2 | 50% | 345 |
| snake_abs_exit | 206,288 | +3.14% | 2 | 50% | 345 |
| benchmark_smallcap | 203,755 | +1.88% | 0 | - | 237 |
| nifty_calls | 202,487 | +1.24% | 3 | 33% | 231 |
| snake_abs | 201,232 | +0.62% | 1 | 100% | 255 |
| snake_abs_conv | 201,047 | +0.52% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,687 | -1.66% | 17 | 47% | 2,973 |
| snake_anaconda | 194,325 | -2.84% | 3 | 33% | 374 |
| snake_viper_tick | 192,025 | -3.99% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,087 | -14.96% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,170 (-4.92%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,832 | +1.99% |
| unified | +2,493 | +1.12% |
| snake_viper_tick | +2,447 | +1.29% |
| benchmark_smallcap | +2,309 | +1.15% |
| intramonth | +2,085 | +0.99% |
| benchmark | +2,027 | +0.91% |
| snake_abs_exit | +1,994 | +0.98% |
| oracle | +1,749 | +0.83% |
| snake_abs_conv | +1,534 | +0.77% |
| snake_abs | +1,528 | +0.77% |
| snake_anaconda | +1,301 | +0.67% |
| nifty_calls | +651 | +0.32% |
| snake_abs_exit_conv | +498 | +0.24% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -133 | -0.06% |
| random_hold | -267 | -0.13% |
| gold | -543 | -0.32% |

Average per day so far: unified Rs +604, benchmark Rs +592, oracle Rs +310, intramonth Rs +308, random_hold Rs +258, intraweek Rs +181, snake_abs_exit_conv Rs +176, snake_abs_exit Rs +157, benchmark_smallcap Rs +96, nifty_calls Rs +58, snake_abs Rs +30, snake_abs_conv Rs +26, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -95, snake_anaconda Rs -149, snake_viper_tick Rs -249, snake_nonews Rs -270, snake Rs -289, gold Rs -696

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.