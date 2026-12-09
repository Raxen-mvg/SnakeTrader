# Paper trading report

Updated 2026-12-09 12:43 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,639 | +14.32% | 0 | - | 236 |
| benchmark | 226,813 | +13.41% | 0 | - | 237 |
| intramonth | 217,479 | +8.74% | 0 | - | 235 |
| oracle | 216,245 | +8.12% | 1 | 0% | 279 |
| random_hold | 213,202 | +6.60% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,224 | +5.61% | 2 | 50% | 345 |
| intraweek | 208,344 | +4.17% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,742 | +3.87% | 3 | 67% | 414 |
| benchmark_smallcap | 205,907 | +2.95% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,714 | -0.64% | 1 | 100% | 255 |
| snake_abs_conv | 198,521 | -0.74% | 1 | 100% | 255 |
| snake_viper_wild | 194,652 | -2.67% | 19 | 42% | 3,269 |
| snake_anaconda | 191,761 | -4.12% | 3 | 33% | 374 |
| snake_viper_tick | 190,121 | -4.94% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,603 | -13.70% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,365 (-4.32%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,207 | +0.58% |
| benchmark_smallcap | +1,020 | +0.50% |
| random_hold | +640 | +0.30% |
| snake_abs_exit | +194 | +0.09% |
| snake_abs | +154 | +0.08% |
| snake_abs_conv | +153 | +0.08% |
| benchmark | +92 | +0.04% |
| snake_abs_exit_conv | +91 | +0.04% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intramonth | -57 | -0.03% |
| unified | -161 | -0.07% |
| snake_anaconda | -522 | -0.27% |
| gold | -1,085 | -0.62% |
| oracle | -1,249 | -0.57% |
| snake_viper_tick | -1,557 | -0.81% |
| snake_viper_wild | -1,608 | -0.82% |

Average per day so far: unified Rs +573, benchmark Rs +536, intramonth Rs +350, oracle Rs +325, random_hold Rs +264, snake_abs_exit Rs +239, intraweek Rs +167, snake_abs_exit_conv Rs +165, benchmark_smallcap Rs +128, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -27, snake_abs_conv Rs -31, snake_viper_wild Rs -127, snake_anaconda Rs -183, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -253, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.