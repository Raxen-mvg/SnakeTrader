# Paper trading report

Updated 2026-12-08 15:16 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,855 | +14.43% | 0 | - | 236 |
| benchmark | 226,798 | +13.40% | 0 | - | 237 |
| intramonth | 217,568 | +8.78% | 0 | - | 235 |
| oracle | 217,420 | +8.71% | 1 | 0% | 279 |
| random_hold | 212,698 | +6.35% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,356 | +5.68% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,668 | +3.83% | 3 | 67% | 414 |
| intraweek | 206,785 | +3.39% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,954 | +2.48% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,797 | -0.60% | 1 | 100% | 255 |
| snake_abs_conv | 198,606 | -0.70% | 1 | 100% | 255 |
| snake_viper_wild | 195,884 | -2.06% | 19 | 42% | 3,269 |
| snake_anaconda | 192,519 | -3.74% | 3 | 33% | 374 |
| snake_viper_tick | 191,300 | -4.35% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,622 | -13.19% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,442 (-4.28%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +987 | +0.44% |
| snake_abs_exit | +591 | +0.28% |
| intramonth | +439 | +0.20% |
| benchmark_smallcap | +437 | +0.21% |
| snake_anaconda | +270 | +0.14% |
| unified | +249 | +0.11% |
| oracle | +166 | +0.08% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_conv | -207 | -0.10% |
| snake_abs | -208 | -0.10% |
| random_hold | -215 | -0.10% |
| snake_viper_wild | -723 | -0.37% |
| snake_abs_exit_conv | -727 | -0.35% |
| snake_viper_tick | -763 | -0.40% |
| intraweek | -765 | -0.37% |
| gold | -822 | -0.47% |

Average per day so far: unified Rs +589, benchmark Rs +547, intramonth Rs +359, oracle Rs +356, random_hold Rs +259, snake_abs_exit Rs +247, snake_abs_exit_conv Rs +167, intraweek Rs +138, benchmark_smallcap Rs +110, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -26, snake_abs_conv Rs -30, snake_viper_wild Rs -100, snake_anaconda Rs -170, nifty_calls Rs -215, snake_viper_tick Rs -229, snake_nonews Rs -236, snake Rs -253, gold Rs -538

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.