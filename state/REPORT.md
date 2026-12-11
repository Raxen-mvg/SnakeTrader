# Paper trading report

Updated 2026-12-11 15:13 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,423 | +13.21% | 0 | - | 237 |
| unified | 222,470 | +11.23% | 0 | - | 236 |
| oracle | 215,513 | +7.76% | 1 | 0% | 279 |
| random_hold | 212,739 | +6.37% | 16 | 69% | 1,247 |
| intramonth | 212,512 | +6.26% | 0 | - | 235 |
| snake_abs_exit | 210,623 | +5.31% | 2 | 50% | 345 |
| intraweek | 207,794 | +3.90% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,806 | +3.40% | 3 | 67% | 414 |
| benchmark_smallcap | 204,035 | +2.02% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,396 | -0.80% | 1 | 100% | 255 |
| snake_abs_conv | 198,236 | -0.88% | 1 | 100% | 255 |
| snake_anaconda | 192,455 | -3.77% | 3 | 33% | 374 |
| snake_viper_wild | 189,835 | -5.08% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,440 | -7.28% | 18 | 39% | 3,056 |
| gold | 171,534 | -14.23% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,597 (-5.70%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,415 | +0.63% |
| intraweek | +1,061 | +0.51% |
| snake_viper_wild | +793 | +0.42% |
| snake_viper_tick | +743 | +0.40% |
| random_hold | +188 | +0.09% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -594 | -0.29% |
| snake_abs_exit | -694 | -0.33% |
| snake_anaconda | -1,280 | -0.66% |
| snake_abs_exit_conv | -1,318 | -0.63% |
| oracle | -1,485 | -0.68% |
| gold | -1,841 | -1.06% |
| snake_abs | -2,044 | -1.02% |
| snake_abs_conv | -2,045 | -1.02% |
| unified | -3,478 | -1.54% |
| intramonth | -4,002 | -1.85% |

Average per day so far: benchmark Rs +508, unified Rs +432, oracle Rs +298, random_hold Rs +245, intramonth Rs +241, snake_abs_exit Rs +217, intraweek Rs +150, snake_abs_exit_conv Rs +139, benchmark_smallcap Rs +84, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -32, snake_abs_conv Rs -36, snake_anaconda Rs -161, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -231, snake Rs -238, snake_viper_tick Rs -355, gold Rs -547

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.