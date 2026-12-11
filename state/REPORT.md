# Paper trading report

Updated 2026-12-11 15:19 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,499 | +13.25% | 0 | - | 237 |
| unified | 222,389 | +11.19% | 0 | - | 236 |
| oracle | 215,436 | +7.72% | 1 | 0% | 279 |
| random_hold | 212,880 | +6.44% | 16 | 69% | 1,247 |
| intramonth | 212,316 | +6.16% | 0 | - | 235 |
| snake_abs_exit | 210,430 | +5.21% | 2 | 50% | 345 |
| intraweek | 207,904 | +3.95% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,553 | +3.28% | 3 | 67% | 414 |
| benchmark_smallcap | 204,091 | +2.05% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,190 | -0.91% | 1 | 100% | 255 |
| snake_abs_conv | 198,030 | -0.98% | 1 | 100% | 255 |
| snake_anaconda | 192,342 | -3.83% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_viper_wild | 189,325 | -5.34% | 19 | 42% | 3,269 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 184,945 | -7.53% | 18 | 39% | 3,056 |
| gold | 171,879 | -14.06% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,560 (-5.72%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,492 | +0.66% |
| intraweek | +1,171 | +0.57% |
| random_hold | +329 | +0.15% |
| snake_viper_wild | +283 | +0.15% |
| snake_viper_tick | +247 | +0.13% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -538 | -0.26% |
| snake_abs_exit | -886 | -0.42% |
| snake_anaconda | -1,394 | -0.72% |
| gold | -1,496 | -0.86% |
| oracle | -1,561 | -0.72% |
| snake_abs_exit_conv | -1,571 | -0.76% |
| snake_abs | -2,250 | -1.12% |
| snake_abs_conv | -2,251 | -1.12% |
| unified | -3,559 | -1.57% |
| intramonth | -4,198 | -1.94% |

Average per day so far: benchmark Rs +510, unified Rs +431, oracle Rs +297, random_hold Rs +248, intramonth Rs +237, snake_abs_exit Rs +213, intraweek Rs +152, snake_abs_exit_conv Rs +134, benchmark_smallcap Rs +85, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -36, snake_abs_conv Rs -40, snake_anaconda Rs -163, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_wild Rs -243, snake_viper_tick Rs -367, gold Rs -541

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.