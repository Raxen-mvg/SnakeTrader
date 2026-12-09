# Paper trading report

Updated 2026-12-09 13:25 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,813 | +14.41% | 0 | - | 236 |
| benchmark | 226,254 | +13.13% | 0 | - | 237 |
| intramonth | 217,508 | +8.75% | 0 | - | 235 |
| oracle | 216,236 | +8.12% | 1 | 0% | 279 |
| random_hold | 213,072 | +6.54% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,497 | +5.25% | 2 | 50% | 345 |
| intraweek | 208,342 | +4.17% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,218 | +3.61% | 3 | 67% | 414 |
| benchmark_smallcap | 205,817 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,036 | -0.98% | 1 | 100% | 255 |
| snake_abs_conv | 197,844 | -1.08% | 1 | 100% | 255 |
| snake_viper_wild | 195,651 | -2.17% | 19 | 42% | 3,269 |
| snake_viper_tick | 191,099 | -4.45% | 18 | 39% | 3,056 |
| snake_anaconda | 191,068 | -4.47% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,310 | -13.35% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,359 (-4.32%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,206 | +0.58% |
| benchmark_smallcap | +930 | +0.45% |
| random_hold | +510 | +0.24% |
| unified | +13 | +0.01% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -29 | -0.01% |
| gold | -378 | -0.22% |
| snake_abs_exit_conv | -434 | -0.21% |
| benchmark | -467 | -0.21% |
| snake_abs | -524 | -0.26% |
| snake_abs_conv | -524 | -0.26% |
| snake_abs_exit | -533 | -0.25% |
| snake_viper_tick | -579 | -0.30% |
| snake_viper_wild | -609 | -0.31% |
| snake_anaconda | -1,215 | -0.63% |
| oracle | -1,258 | -0.58% |

Average per day so far: unified Rs +576, benchmark Rs +525, intramonth Rs +350, oracle Rs +325, random_hold Rs +261, snake_abs_exit Rs +223, intraweek Rs +167, snake_abs_exit_conv Rs +154, benchmark_smallcap Rs +126, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -41, snake_abs_conv Rs -46, snake_viper_wild Rs -104, snake_anaconda Rs -198, nifty_calls Rs -211, snake_viper_tick Rs -228, snake_nonews Rs -231, snake Rs -248, gold Rs -534

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.