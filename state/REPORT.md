# Paper trading report

Updated 2026-12-01 13:43 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,373 | +13.19% | 0 | - | 236 |
| benchmark | 226,232 | +13.12% | 0 | - | 237 |
| intramonth | 213,377 | +6.69% | 0 | - | 235 |
| oracle | 212,254 | +6.13% | 0 | - | 233 |
| random_hold | 211,645 | +5.82% | 15 | 73% | 1,219 |
| intraweek | 208,662 | +4.33% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,365 | +3.68% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,968 | +3.48% | 3 | 67% | 385 |
| benchmark_smallcap | 204,719 | +2.36% | 0 | - | 237 |
| nifty_calls | 202,492 | +1.25% | 3 | 33% | 231 |
| snake_abs | 200,475 | +0.24% | 1 | 100% | 255 |
| snake_abs_conv | 200,283 | +0.14% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,651 | -0.17% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,946 | -2.53% | 16 | 44% | 2,768 |
| snake_anaconda | 192,517 | -3.74% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,065 | -15.97% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,609 (-5.20%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,021 | +2.06% |
| snake_viper_tick | +3,953 | +2.07% |
| snake_abs_exit | +3,366 | +1.65% |
| snake_abs_exit_conv | +1,786 | +0.87% |
| snake_abs | +1,628 | +0.82% |
| snake_abs_conv | +1,621 | +0.82% |
| benchmark_smallcap | +1,581 | +0.78% |
| snake_anaconda | +1,107 | +0.58% |
| random_hold | +1,106 | +0.53% |
| intraweek | +919 | +0.44% |
| unified | +207 | +0.09% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -23 | -0.01% |
| benchmark | -298 | -0.13% |
| gold | -329 | -0.20% |
| oracle | -342 | -0.16% |
| nifty_calls | -5,024 | -2.42% |

Average per day so far: unified Rs +599, benchmark Rs +596, intramonth Rs +304, oracle Rs +279, random_hold Rs +265, intraweek Rs +197, snake_abs_exit Rs +180, snake_abs_exit_conv Rs +170, benchmark_smallcap Rs +118, nifty_calls Rs +57, snake_abs Rs +11, snake_abs_conv Rs +7, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -10, snake_viper_tick Rs -153, snake_anaconda Rs -192, snake_nonews Rs -264, snake Rs -282, gold Rs -726

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.