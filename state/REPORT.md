# Paper trading report

Updated 2026-12-09 11:49 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,592 | +14.30% | 0 | - | 236 |
| benchmark | 226,668 | +13.33% | 0 | - | 237 |
| intramonth | 217,508 | +8.75% | 0 | - | 235 |
| oracle | 216,428 | +8.21% | 1 | 0% | 279 |
| random_hold | 212,679 | +6.34% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,672 | +5.84% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,518 | +4.26% | 3 | 67% | 414 |
| intraweek | 207,503 | +3.75% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,817 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,882 | -0.56% | 1 | 100% | 255 |
| snake_abs_conv | 198,691 | -0.66% | 1 | 100% | 255 |
| snake_viper_wild | 197,049 | -1.48% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,450 | -3.77% | 18 | 39% | 3,056 |
| snake_anaconda | 192,037 | -3.98% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,504 | -13.75% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,330 (-4.33%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +930 | +0.45% |
| snake_abs_exit_conv | +866 | +0.42% |
| snake_viper_wild | +790 | +0.40% |
| snake_viper_tick | +772 | +0.40% |
| snake_abs_exit | +642 | +0.30% |
| intraweek | +366 | +0.18% |
| snake_abs_conv | +322 | +0.16% |
| snake_abs | +322 | +0.16% |
| random_hold | +117 | +0.06% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -29 | -0.01% |
| benchmark | -54 | -0.02% |
| unified | -208 | -0.09% |
| snake_anaconda | -246 | -0.13% |
| oracle | -1,065 | -0.49% |
| gold | -1,184 | -0.68% |

Average per day so far: unified Rs +572, benchmark Rs +533, intramonth Rs +350, oracle Rs +329, random_hold Rs +254, snake_abs_exit Rs +248, snake_abs_exit_conv Rs +181, intraweek Rs +150, benchmark_smallcap Rs +126, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -23, snake_abs_conv Rs -28, snake_viper_wild Rs -70, snake_anaconda Rs -177, snake_viper_tick Rs -194, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, gold Rs -550

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.