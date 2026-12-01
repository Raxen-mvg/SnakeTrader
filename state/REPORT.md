# Paper trading report

Updated 2026-12-01 12:19 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,759 | +13.38% | 0 | - | 237 |
| unified | 226,170 | +13.09% | 0 | - | 236 |
| intramonth | 213,148 | +6.57% | 0 | - | 235 |
| oracle | 212,824 | +6.41% | 0 | - | 233 |
| random_hold | 211,353 | +5.68% | 15 | 73% | 1,219 |
| intraweek | 208,570 | +4.29% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,313 | +3.66% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,860 | +3.43% | 3 | 67% | 385 |
| nifty_calls | 206,003 | +3.00% | 3 | 33% | 231 |
| benchmark_smallcap | 204,517 | +2.26% | 0 | - | 237 |
| snake_abs | 200,252 | +0.13% | 1 | 100% | 255 |
| snake_abs_conv | 200,057 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,949 | -0.03% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,237 | -2.38% | 16 | 44% | 2,768 |
| snake_anaconda | 192,320 | -3.84% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,572 | -16.21% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,857 (-5.07%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,319 | +2.21% |
| snake_viper_tick | +4,245 | +2.22% |
| snake_abs_exit | +3,314 | +1.62% |
| snake_abs_exit_conv | +1,678 | +0.82% |
| snake_abs | +1,405 | +0.71% |
| snake_abs_conv | +1,395 | +0.70% |
| benchmark_smallcap | +1,379 | +0.68% |
| snake_anaconda | +910 | +0.47% |
| intraweek | +827 | +0.40% |
| random_hold | +814 | +0.39% |
| benchmark | +229 | +0.10% |
| oracle | +228 | +0.11% |
| unified | +4 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -252 | -0.12% |
| gold | -822 | -0.49% |
| nifty_calls | -1,513 | -0.73% |

Average per day so far: benchmark Rs +608, unified Rs +595, intramonth Rs +299, oracle Rs +291, random_hold Rs +258, intraweek Rs +195, snake_abs_exit Rs +178, snake_abs_exit_conv Rs +167, nifty_calls Rs +136, benchmark_smallcap Rs +113, snake_abs Rs +6, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -1, snake_viper_tick Rs -144, snake_anaconda Rs -197, snake_nonews Rs -264, snake Rs -282, gold Rs -737

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.