# Paper trading report

Updated 2026-12-09 12:22 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,530 | +14.27% | 0 | - | 236 |
| benchmark | 226,423 | +13.21% | 0 | - | 237 |
| intramonth | 217,367 | +8.68% | 0 | - | 235 |
| oracle | 216,560 | +8.28% | 1 | 0% | 279 |
| random_hold | 213,211 | +6.61% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,698 | +5.85% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,474 | +4.24% | 3 | 67% | 414 |
| intraweek | 207,866 | +3.93% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,761 | +2.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,971 | -0.51% | 1 | 100% | 255 |
| snake_abs_conv | 198,784 | -0.61% | 1 | 100% | 255 |
| snake_viper_wild | 196,641 | -1.68% | 19 | 42% | 3,269 |
| snake_anaconda | 192,127 | -3.94% | 3 | 33% | 374 |
| snake_viper_tick | 192,058 | -3.97% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,603 | -13.70% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,380 (-4.31%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +874 | +0.43% |
| snake_abs_exit_conv | +823 | +0.40% |
| intraweek | +729 | +0.35% |
| snake_abs_exit | +668 | +0.32% |
| random_hold | +649 | +0.31% |
| snake_abs_conv | +416 | +0.21% |
| snake_abs | +411 | +0.21% |
| snake_viper_wild | +381 | +0.19% |
| snake_viper_tick | +380 | +0.20% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_anaconda | -156 | -0.08% |
| intramonth | -169 | -0.08% |
| unified | -270 | -0.12% |
| benchmark | -298 | -0.13% |
| oracle | -934 | -0.43% |
| gold | -1,085 | -0.62% |

Average per day so far: unified Rs +571, benchmark Rs +528, intramonth Rs +347, oracle Rs +331, random_hold Rs +264, snake_abs_exit Rs +249, snake_abs_exit_conv Rs +180, intraweek Rs +157, benchmark_smallcap Rs +125, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -21, snake_abs_conv Rs -26, snake_viper_wild Rs -80, snake_anaconda Rs -175, snake_viper_tick Rs -204, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.