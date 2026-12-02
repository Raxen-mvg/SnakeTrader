# Paper trading report

Updated 2026-12-02 15:30 IST. Model picks as of 2026-11-30. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,615 | +13.81% | 0 | - | 236 |
| benchmark | 223,937 | +11.97% | 0 | - | 237 |
| intramonth | 216,103 | +8.05% | 0 | - | 235 |
| oracle | 214,504 | +7.25% | 0 | - | 233 |
| random_hold | 213,471 | +6.74% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,884 | +4.94% | 2 | 50% | 345 |
| intraweek | 209,792 | +4.90% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 209,053 | +4.53% | 3 | 67% | 385 |
| snake_viper_wild | 204,655 | +2.33% | 17 | 47% | 2,973 |
| benchmark_smallcap | 204,046 | +2.02% | 0 | - | 237 |
| snake_abs | 202,203 | +1.10% | 1 | 100% | 255 |
| snake_abs_conv | 202,026 | +1.01% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 199,851 | -0.07% | 16 | 44% | 2,768 |
| snake_anaconda | 194,087 | -2.96% | 3 | 33% | 374 |
| nifty_calls | 191,790 | -4.11% | 3 | 33% | 231 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,065 | -15.97% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,475 (-4.76%).

Profit on 2026-12-02:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,561 | +2.28% |
| snake_viper_tick | +4,479 | +2.29% |
| intramonth | +2,180 | +1.02% |
| snake_abs_exit | +1,819 | +0.87% |
| snake_abs_exit_conv | +1,754 | +0.85% |
| oracle | +1,645 | +0.77% |
| snake_anaconda | +1,436 | +0.75% |
| snake_abs_conv | +1,097 | +0.55% |
| random_hold | +1,092 | +0.51% |
| snake_abs | +1,070 | +0.53% |
| intraweek | +1,031 | +0.49% |
| unified | +834 | +0.37% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -641 | -0.38% |
| benchmark_smallcap | -953 | -0.47% |
| benchmark | -2,953 | -1.30% |
| nifty_calls | -14,294 | -6.94% |

Average per day so far: unified Rs +614, benchmark Rs +532, intramonth Rs +358, oracle Rs +322, random_hold Rs +299, snake_abs_exit Rs +235, intraweek Rs +218, snake_abs_exit_conv Rs +216, snake_viper_wild Rs +126, benchmark_smallcap Rs +99, snake_abs Rs +51, snake_abs_conv Rs +48, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_tick Rs -4, snake_anaconda Rs -148, nifty_calls Rs -182, snake_nonews Rs -258, snake Rs -276, gold Rs -710

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.