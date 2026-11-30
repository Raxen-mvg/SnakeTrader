# Paper trading report

Updated 2026-11-30 10:32 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,636 | +13.32% | 0 | - | 236 |
| benchmark | 225,405 | +12.70% | 0 | - | 237 |
| intramonth | 213,872 | +6.94% | 0 | - | 235 |
| oracle | 212,771 | +6.38% | 0 | - | 233 |
| random_hold | 210,709 | +5.36% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 209,582 | +4.79% | 2 | 50% | 345 |
| snake_abs_exit | 208,513 | +4.26% | 2 | 50% | 345 |
| intraweek | 207,376 | +3.69% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,407 | +1.70% | 0 | - | 237 |
| snake_abs | 202,763 | +1.38% | 1 | 100% | 255 |
| snake_abs_conv | 202,625 | +1.31% | 1 | 100% | 255 |
| nifty_calls | 202,252 | +1.13% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,393 | -1.80% | 17 | 47% | 2,973 |
| snake_anaconda | 195,510 | -2.25% | 3 | 33% | 374 |
| snake_viper_tick | 191,749 | -4.13% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,301 | -14.85% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,381 (-4.81%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,219 | +2.06% |
| snake_viper_wild | +3,538 | +1.83% |
| unified | +3,170 | +1.42% |
| snake_abs_conv | +3,112 | +1.56% |
| snake_abs | +3,059 | +1.53% |
| snake_abs_exit_conv | +3,047 | +1.48% |
| intramonth | +2,711 | +1.28% |
| snake_anaconda | +2,485 | +1.29% |
| snake_viper_tick | +2,171 | +1.15% |
| benchmark | +1,966 | +0.88% |
| benchmark_smallcap | +1,962 | +0.97% |
| oracle | +1,171 | +0.55% |
| nifty_calls | +416 | +0.21% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -329 | -0.19% |
| intraweek | -519 | -0.25% |
| random_hold | -657 | -0.31% |

Average per day so far: unified Rs +619, benchmark Rs +591, intramonth Rs +323, oracle Rs +297, random_hold Rs +249, snake_abs_exit_conv Rs +240, snake_abs_exit Rs +213, intraweek Rs +172, benchmark_smallcap Rs +87, snake_abs Rs +67, snake_abs_conv Rs +66, nifty_calls Rs +52, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -103, snake_anaconda Rs -118, snake_viper_tick Rs -258, snake_nonews Rs -270, snake Rs -289, gold Rs -691

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.