# Paper trading report

Updated 2026-12-08 15:22 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,564 | +14.28% | 0 | - | 236 |
| benchmark | 226,767 | +13.38% | 0 | - | 237 |
| intramonth | 217,319 | +8.66% | 0 | - | 235 |
| oracle | 217,315 | +8.66% | 1 | 0% | 279 |
| random_hold | 212,425 | +6.21% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,209 | +5.61% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,909 | +3.95% | 3 | 67% | 414 |
| intraweek | 206,689 | +3.35% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,932 | +2.47% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,691 | -0.65% | 1 | 100% | 255 |
| snake_abs_conv | 198,501 | -0.75% | 1 | 100% | 255 |
| snake_viper_wild | 196,888 | -1.56% | 19 | 42% | 3,269 |
| snake_anaconda | 192,407 | -3.80% | 3 | 33% | 374 |
| snake_viper_tick | 192,290 | -3.85% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,819 | -13.09% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,266 (-4.37%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +956 | +0.42% |
| snake_abs_exit | +444 | +0.21% |
| benchmark_smallcap | +415 | +0.20% |
| snake_viper_wild | +281 | +0.14% |
| snake_viper_tick | +227 | +0.12% |
| intramonth | +190 | +0.09% |
| snake_anaconda | +158 | +0.08% |
| oracle | +61 | +0.03% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -43 | -0.02% |
| snake_abs_conv | -312 | -0.16% |
| snake_abs | -313 | -0.16% |
| snake_abs_exit_conv | -487 | -0.23% |
| random_hold | -488 | -0.23% |
| gold | -625 | -0.36% |
| intraweek | -861 | -0.41% |

Average per day so far: unified Rs +583, benchmark Rs +546, intramonth Rs +353, oracle Rs +353, random_hold Rs +254, snake_abs_exit Rs +244, snake_abs_exit_conv Rs +172, intraweek Rs +137, benchmark_smallcap Rs +110, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -28, snake_abs_conv Rs -33, snake_viper_wild Rs -76, snake_anaconda Rs -173, snake_viper_tick Rs -203, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -534

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.