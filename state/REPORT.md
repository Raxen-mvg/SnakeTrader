# Paper trading report

Updated 2026-12-09 11:52 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,562 | +14.28% | 0 | - | 236 |
| benchmark | 226,706 | +13.35% | 0 | - | 237 |
| intramonth | 217,468 | +8.73% | 0 | - | 235 |
| oracle | 216,471 | +8.24% | 1 | 0% | 279 |
| random_hold | 212,731 | +6.37% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,649 | +5.82% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,432 | +4.22% | 3 | 67% | 414 |
| intraweek | 207,558 | +3.78% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,806 | +2.90% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,922 | -0.54% | 1 | 100% | 255 |
| snake_abs_conv | 198,732 | -0.63% | 1 | 100% | 255 |
| snake_viper_wild | 196,709 | -1.65% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,117 | -3.94% | 18 | 39% | 3,056 |
| snake_anaconda | 192,075 | -3.96% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,669 | -13.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,327 (-4.34%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +919 | +0.45% |
| snake_abs_exit_conv | +780 | +0.38% |
| snake_abs_exit | +619 | +0.29% |
| snake_viper_wild | +449 | +0.23% |
| snake_viper_tick | +439 | +0.23% |
| intraweek | +421 | +0.20% |
| snake_abs_conv | +363 | +0.18% |
| snake_abs | +362 | +0.18% |
| random_hold | +169 | +0.08% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark | -15 | -0.01% |
| intramonth | -68 | -0.03% |
| snake_anaconda | -208 | -0.11% |
| unified | -238 | -0.10% |
| gold | -1,019 | -0.59% |
| oracle | -1,023 | -0.47% |

Average per day so far: unified Rs +571, benchmark Rs +534, intramonth Rs +349, oracle Rs +329, random_hold Rs +255, snake_abs_exit Rs +248, snake_abs_exit_conv Rs +179, intraweek Rs +151, benchmark_smallcap Rs +126, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -22, snake_abs_conv Rs -27, snake_viper_wild Rs -78, snake_anaconda Rs -176, snake_viper_tick Rs -202, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, gold Rs -547

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.