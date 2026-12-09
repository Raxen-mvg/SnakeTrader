# Paper trading report

Updated 2026-12-09 11:55 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,450 | +14.22% | 0 | - | 236 |
| benchmark | 226,775 | +13.39% | 0 | - | 237 |
| intramonth | 217,328 | +8.66% | 0 | - | 235 |
| oracle | 216,330 | +8.16% | 1 | 0% | 279 |
| random_hold | 212,689 | +6.34% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,754 | +5.88% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,143 | +4.07% | 3 | 67% | 414 |
| intraweek | 207,576 | +3.79% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,683 | +2.84% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,011 | -0.49% | 1 | 100% | 255 |
| snake_abs_conv | 198,820 | -0.59% | 1 | 100% | 255 |
| snake_viper_wild | 195,482 | -2.26% | 19 | 42% | 3,269 |
| snake_anaconda | 192,132 | -3.93% | 3 | 33% | 374 |
| snake_viper_tick | 190,911 | -4.54% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,636 | -13.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,225 (-4.39%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +796 | +0.39% |
| snake_abs_exit | +724 | +0.34% |
| snake_abs_exit_conv | +491 | +0.24% |
| snake_abs_conv | +452 | +0.23% |
| snake_abs | +451 | +0.23% |
| intraweek | +439 | +0.21% |
| random_hold | +127 | +0.06% |
| benchmark | +54 | +0.02% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_anaconda | -151 | -0.08% |
| intramonth | -208 | -0.10% |
| unified | -350 | -0.15% |
| snake_viper_tick | -767 | -0.40% |
| snake_viper_wild | -778 | -0.40% |
| gold | -1,052 | -0.61% |
| oracle | -1,164 | -0.54% |

Average per day so far: unified Rs +569, benchmark Rs +535, intramonth Rs +347, oracle Rs +327, random_hold Rs +254, snake_abs_exit Rs +250, snake_abs_exit_conv Rs +173, intraweek Rs +152, benchmark_smallcap Rs +124, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -21, snake_abs_conv Rs -25, snake_viper_wild Rs -108, snake_anaconda Rs -175, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -233, snake Rs -248, gold Rs -547

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.