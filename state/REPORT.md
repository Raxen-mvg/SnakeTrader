# Paper trading report

Updated 2026-12-11 13:55 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,017 | +13.01% | 0 | - | 237 |
| unified | 222,725 | +11.36% | 0 | - | 236 |
| oracle | 216,286 | +8.14% | 1 | 0% | 279 |
| intramonth | 213,267 | +6.63% | 0 | - | 235 |
| random_hold | 212,689 | +6.34% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,003 | +5.50% | 2 | 50% | 345 |
| intraweek | 207,859 | +3.93% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,550 | +3.77% | 3 | 67% | 414 |
| benchmark_smallcap | 203,878 | +1.94% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,468 | -0.27% | 1 | 100% | 255 |
| snake_abs_conv | 199,290 | -0.35% | 1 | 100% | 255 |
| snake_anaconda | 192,857 | -3.57% | 3 | 33% | 374 |
| snake_viper_wild | 191,341 | -4.33% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,915 | -6.54% | 18 | 39% | 3,056 |
| gold | 170,778 | -14.61% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,899 (-5.55%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,299 | +1.22% |
| snake_viper_tick | +2,217 | +1.20% |
| intraweek | +1,125 | +0.54% |
| benchmark | +1,010 | +0.45% |
| random_hold | +137 | +0.07% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -314 | -0.15% |
| snake_abs_exit_conv | -573 | -0.28% |
| oracle | -712 | -0.33% |
| benchmark_smallcap | -751 | -0.37% |
| snake_anaconda | -879 | -0.45% |
| snake_abs | -972 | -0.48% |
| snake_abs_conv | -991 | -0.49% |
| gold | -2,598 | -1.50% |
| unified | -3,223 | -1.43% |
| intramonth | -3,247 | -1.50% |

Average per day so far: benchmark Rs +500, unified Rs +437, oracle Rs +313, intramonth Rs +255, random_hold Rs +244, snake_abs_exit Rs +225, snake_abs_exit_conv Rs +154, intraweek Rs +151, benchmark_smallcap Rs +81, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -11, snake_abs_conv Rs -14, snake_anaconda Rs -152, snake_viper_wild Rs -197, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -319, gold Rs -562

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.