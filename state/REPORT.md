# Paper trading report

Updated 2026-12-01 15:01 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,338 | +13.67% | 0 | - | 236 |
| benchmark | 226,713 | +13.36% | 0 | - | 237 |
| intramonth | 214,541 | +7.27% | 0 | - | 235 |
| oracle | 213,055 | +6.53% | 0 | - | 233 |
| random_hold | 211,949 | +5.97% | 15 | 73% | 1,219 |
| intraweek | 209,119 | +4.56% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,852 | +3.93% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,151 | +3.58% | 3 | 67% | 385 |
| benchmark_smallcap | 204,865 | +2.43% | 0 | - | 237 |
| nifty_calls | 204,344 | +2.17% | 3 | 33% | 231 |
| snake_abs | 200,917 | +0.46% | 1 | 100% | 255 |
| snake_abs_conv | 200,712 | +0.36% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,953 | -0.02% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,236 | -2.38% | 16 | 44% | 2,768 |
| snake_anaconda | 192,519 | -3.74% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,904 | -15.55% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,329 (-4.84%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,323 | +2.21% |
| snake_viper_tick | +4,244 | +2.22% |
| snake_abs_exit | +3,853 | +1.89% |
| snake_abs | +2,069 | +1.04% |
| snake_abs_conv | +2,050 | +1.03% |
| snake_abs_exit_conv | +1,968 | +0.96% |
| benchmark_smallcap | +1,726 | +0.85% |
| random_hold | +1,410 | +0.67% |
| intraweek | +1,375 | +0.66% |
| unified | +1,172 | +0.52% |
| intramonth | +1,141 | +0.54% |
| snake_anaconda | +1,109 | +0.58% |
| gold | +510 | +0.30% |
| oracle | +458 | +0.21% |
| benchmark | +184 | +0.08% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -3,172 | -1.53% |

Average per day so far: unified Rs +621, benchmark Rs +607, intramonth Rs +330, oracle Rs +297, random_hold Rs +272, intraweek Rs +207, snake_abs_exit Rs +192, snake_abs_exit_conv Rs +174, benchmark_smallcap Rs +122, nifty_calls Rs +99, snake_abs Rs +22, snake_abs_conv Rs +17, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -1, snake_viper_tick Rs -144, snake_anaconda Rs -192, snake_nonews Rs -264, snake Rs -282, gold Rs -707

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.