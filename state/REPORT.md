# Paper trading report

Updated 2026-12-04 12:40 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,159 | +13.58% | 0 | - | 236 |
| benchmark | 224,610 | +12.30% | 0 | - | 237 |
| intramonth | 215,893 | +7.95% | 0 | - | 235 |
| oracle | 212,748 | +6.37% | 0 | - | 233 |
| snake_abs_exit | 212,679 | +6.34% | 2 | 50% | 345 |
| random_hold | 211,952 | +5.98% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,103 | +5.05% | 3 | 67% | 414 |
| intraweek | 208,191 | +4.10% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,880 | +1.44% | 0 | - | 237 |
| snake_abs | 200,788 | +0.39% | 1 | 100% | 255 |
| snake_abs_conv | 200,604 | +0.30% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,877 | -0.56% | 19 | 42% | 3,269 |
| snake_viper_tick | 194,242 | -2.88% | 18 | 39% | 3,056 |
| snake_anaconda | 193,097 | -3.45% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,854 | -15.57% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,501 (-5.25%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,363 | +2.10% |
| snake_abs_exit_conv | +2,668 | +1.29% |
| snake_anaconda | +1,210 | +0.63% |
| random_hold | +1,001 | +0.47% |
| oracle | +757 | +0.36% |
| benchmark | +650 | +0.29% |
| snake_abs_conv | +633 | +0.32% |
| snake_abs | +613 | +0.31% |
| intraweek | +389 | +0.19% |
| unified | +318 | +0.14% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -134 | -0.06% |
| benchmark_smallcap | -1,424 | -0.70% |
| gold | -1,529 | -0.90% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,287 | -1.66% |
| snake_viper_wild | -3,391 | -1.68% |

Average per day so far: unified Rs +578, benchmark Rs +524, intramonth Rs +338, snake_abs_exit Rs +288, oracle Rs +271, random_hold Rs +254, snake_abs_exit_conv Rs +230, intraweek Rs +174, benchmark_smallcap Rs +67, snake_abs Rs +18, snake_abs_conv Rs +14, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -29, snake_viper_tick Rs -160, snake_anaconda Rs -164, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -663

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.