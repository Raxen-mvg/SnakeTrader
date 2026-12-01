# Paper trading report

Updated 2026-12-01 14:58 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,410 | +13.71% | 0 | - | 236 |
| benchmark | 226,622 | +13.31% | 0 | - | 237 |
| intramonth | 214,589 | +7.29% | 0 | - | 235 |
| oracle | 212,998 | +6.50% | 0 | - | 233 |
| random_hold | 211,973 | +5.99% | 15 | 73% | 1,219 |
| intraweek | 209,083 | +4.54% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,703 | +3.85% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,070 | +3.54% | 3 | 67% | 385 |
| benchmark_smallcap | 204,876 | +2.44% | 0 | - | 237 |
| nifty_calls | 204,318 | +2.16% | 3 | 33% | 231 |
| snake_abs | 200,709 | +0.35% | 1 | 100% | 255 |
| snake_abs_conv | 200,509 | +0.25% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,857 | -0.07% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,142 | -2.43% | 16 | 44% | 2,768 |
| snake_anaconda | 192,486 | -3.76% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,838 | -15.58% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,336 (-4.83%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,227 | +2.16% |
| snake_viper_tick | +4,150 | +2.17% |
| snake_abs_exit | +3,704 | +1.82% |
| snake_abs_exit_conv | +1,887 | +0.92% |
| snake_abs | +1,862 | +0.94% |
| snake_abs_conv | +1,846 | +0.93% |
| benchmark_smallcap | +1,738 | +0.85% |
| random_hold | +1,434 | +0.68% |
| intraweek | +1,340 | +0.65% |
| unified | +1,244 | +0.55% |
| intramonth | +1,189 | +0.56% |
| snake_anaconda | +1,076 | +0.56% |
| gold | +444 | +0.26% |
| oracle | +402 | +0.19% |
| benchmark | +92 | +0.04% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -3,198 | -1.54% |

Average per day so far: unified Rs +623, benchmark Rs +605, intramonth Rs +332, oracle Rs +295, random_hold Rs +272, intraweek Rs +206, snake_abs_exit Rs +188, snake_abs_exit_conv Rs +172, benchmark_smallcap Rs +122, nifty_calls Rs +98, snake_abs Rs +17, snake_abs_conv Rs +12, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -4, snake_viper_tick Rs -147, snake_anaconda Rs -193, snake_nonews Rs -264, snake Rs -282, gold Rs -708

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.