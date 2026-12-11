# Paper trading report

Updated 2026-12-11 15:30 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,469 | +13.23% | 0 | - | 237 |
| unified | 222,141 | +11.07% | 0 | - | 236 |
| oracle | 216,147 | +8.07% | 1 | 0% | 279 |
| random_hold | 212,737 | +6.37% | 16 | 69% | 1,247 |
| intramonth | 212,249 | +6.12% | 0 | - | 235 |
| snake_abs_exit | 210,349 | +5.17% | 2 | 50% | 345 |
| intraweek | 208,045 | +4.02% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,500 | +3.25% | 3 | 67% | 414 |
| benchmark_smallcap | 204,024 | +2.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,081 | -0.96% | 1 | 100% | 255 |
| snake_abs_conv | 197,920 | -1.04% | 1 | 100% | 255 |
| snake_anaconda | 192,661 | -3.67% | 3 | 33% | 374 |
| snake_viper_wild | 189,543 | -5.23% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,157 | -7.42% | 18 | 39% | 3,056 |
| gold | 171,600 | -14.20% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,578 (-5.71%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,461 | +0.65% |
| intraweek | +1,311 | +0.63% |
| snake_viper_wild | +501 | +0.27% |
| snake_viper_tick | +459 | +0.25% |
| random_hold | +185 | +0.09% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -605 | -0.30% |
| oracle | -850 | -0.39% |
| snake_abs_exit | -968 | -0.46% |
| snake_anaconda | -1,075 | -0.56% |
| snake_abs_exit_conv | -1,624 | -0.78% |
| gold | -1,776 | -1.02% |
| snake_abs | -2,359 | -1.18% |
| snake_abs_conv | -2,361 | -1.18% |
| unified | -3,806 | -1.69% |
| intramonth | -4,264 | -1.97% |

Average per day so far: benchmark Rs +509, unified Rs +426, oracle Rs +311, random_hold Rs +245, intramonth Rs +236, snake_abs_exit Rs +211, intraweek Rs +155, snake_abs_exit_conv Rs +133, benchmark_smallcap Rs +84, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -38, snake_abs_conv Rs -42, snake_anaconda Rs -156, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -238, snake Rs -238, snake_viper_tick Rs -362, gold Rs -546

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.