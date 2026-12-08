# Paper trading report

Updated 2026-12-08 14:19 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,864 | +14.43% | 0 | - | 236 |
| benchmark | 227,065 | +13.53% | 0 | - | 237 |
| oracle | 217,547 | +8.77% | 0 | - | 233 |
| intramonth | 217,479 | +8.74% | 0 | - | 235 |
| random_hold | 212,548 | +6.27% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,361 | +5.68% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,929 | +3.96% | 3 | 67% | 414 |
| intraweek | 207,117 | +3.56% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,257 | +2.63% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,718 | -0.64% | 1 | 100% | 255 |
| snake_abs_conv | 198,531 | -0.73% | 1 | 100% | 255 |
| snake_viper_wild | 197,073 | -1.46% | 19 | 42% | 3,269 |
| snake_anaconda | 192,556 | -3.72% | 3 | 33% | 374 |
| snake_viper_tick | 192,466 | -3.77% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,606 | -13.20% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,464 (-4.27%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,255 | +0.56% |
| benchmark_smallcap | +740 | +0.36% |
| snake_abs_exit | +596 | +0.28% |
| snake_viper_wild | +466 | +0.24% |
| snake_viper_tick | +403 | +0.21% |
| intramonth | +350 | +0.16% |
| snake_anaconda | +308 | +0.16% |
| oracle | +293 | +0.14% |
| unified | +257 | +0.11% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_conv | -282 | -0.14% |
| snake_abs | -287 | -0.14% |
| random_hold | -365 | -0.17% |
| intraweek | -434 | -0.21% |
| snake_abs_exit_conv | -466 | -0.22% |
| gold | -838 | -0.48% |

Average per day so far: unified Rs +589, benchmark Rs +552, oracle Rs +358, intramonth Rs +357, random_hold Rs +256, snake_abs_exit Rs +247, snake_abs_exit_conv Rs +172, intraweek Rs +145, benchmark_smallcap Rs +117, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -27, snake_abs_conv Rs -32, snake_viper_wild Rs -71, snake_anaconda Rs -169, snake_viper_tick Rs -198, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -539

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.