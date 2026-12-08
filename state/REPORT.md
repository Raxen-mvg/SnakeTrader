# Paper trading report

Updated 2026-12-08 14:10 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,880 | +14.44% | 0 | - | 236 |
| benchmark | 227,127 | +13.56% | 0 | - | 237 |
| oracle | 217,660 | +8.83% | 0 | - | 233 |
| intramonth | 217,545 | +8.77% | 0 | - | 235 |
| random_hold | 212,581 | +6.29% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,305 | +5.65% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,663 | +3.83% | 3 | 67% | 414 |
| intraweek | 207,061 | +3.53% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,235 | +2.62% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,650 | -0.68% | 1 | 100% | 255 |
| snake_abs_conv | 198,462 | -0.77% | 1 | 100% | 255 |
| snake_viper_wild | 196,401 | -1.80% | 19 | 42% | 3,269 |
| snake_anaconda | 192,489 | -3.75% | 3 | 33% | 374 |
| snake_viper_tick | 191,806 | -4.10% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,852 | -13.07% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,506 (-4.25%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,316 | +0.58% |
| benchmark_smallcap | +717 | +0.35% |
| snake_abs_exit | +539 | +0.26% |
| intramonth | +415 | +0.19% |
| oracle | +406 | +0.19% |
| unified | +273 | +0.12% |
| snake_anaconda | +241 | +0.12% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_viper_wild | -205 | -0.10% |
| snake_viper_tick | -257 | -0.13% |
| random_hold | -332 | -0.16% |
| snake_abs_conv | -351 | -0.18% |
| snake_abs | -355 | -0.18% |
| intraweek | -490 | -0.24% |
| gold | -592 | -0.34% |
| snake_abs_exit_conv | -732 | -0.35% |

Average per day so far: unified Rs +589, benchmark Rs +554, oracle Rs +360, intramonth Rs +358, random_hold Rs +257, snake_abs_exit Rs +246, snake_abs_exit_conv Rs +167, intraweek Rs +144, benchmark_smallcap Rs +116, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -29, snake_abs_conv Rs -33, snake_viper_wild Rs -88, snake_anaconda Rs -171, nifty_calls Rs -215, snake_viper_tick Rs -216, snake_nonews Rs -236, snake Rs -253, gold Rs -534

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.