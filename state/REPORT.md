# Paper trading report

Updated 2026-12-04 13:28 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,149 | +13.57% | 0 | - | 236 |
| benchmark | 224,648 | +12.32% | 0 | - | 237 |
| intramonth | 215,811 | +7.91% | 0 | - | 235 |
| snake_abs_exit | 213,984 | +6.99% | 2 | 50% | 345 |
| oracle | 212,897 | +6.45% | 0 | - | 233 |
| random_hold | 211,629 | +5.81% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 211,273 | +5.64% | 3 | 67% | 414 |
| intraweek | 207,754 | +3.88% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,925 | +1.46% | 0 | - | 237 |
| snake_abs | 202,315 | +1.16% | 1 | 100% | 255 |
| snake_abs_conv | 202,136 | +1.07% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,991 | -1.00% | 19 | 42% | 3,269 |
| snake_anaconda | 194,894 | -2.55% | 3 | 33% | 374 |
| snake_viper_tick | 193,381 | -3.31% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,509 | -15.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,518 (-5.24%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,668 | +2.72% |
| snake_abs_exit_conv | +3,837 | +1.85% |
| snake_anaconda | +3,007 | +1.57% |
| snake_abs_conv | +2,165 | +1.08% |
| snake_abs | +2,140 | +1.07% |
| oracle | +907 | +0.43% |
| benchmark | +689 | +0.31% |
| random_hold | +677 | +0.32% |
| unified | +308 | +0.14% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -48 | -0.02% |
| intramonth | -216 | -0.10% |
| benchmark_smallcap | -1,379 | -0.68% |
| gold | -1,874 | -1.10% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,149 | -2.10% |
| snake_viper_wild | -4,277 | -2.11% |

Average per day so far: unified Rs +578, benchmark Rs +524, intramonth Rs +336, snake_abs_exit Rs +318, oracle Rs +274, snake_abs_exit_conv Rs +256, random_hold Rs +247, intraweek Rs +165, benchmark_smallcap Rs +68, snake_abs Rs +51, snake_abs_conv Rs +49, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -52, snake_anaconda Rs -122, snake_viper_tick Rs -184, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -670

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.