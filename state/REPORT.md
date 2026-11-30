# Paper trading report

Updated 2026-11-30 09:31 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,354 | +13.18% | 0 | - | 236 |
| benchmark | 225,344 | +12.67% | 0 | - | 237 |
| oracle | 213,916 | +6.96% | 0 | - | 233 |
| intramonth | 213,632 | +6.82% | 0 | - | 235 |
| random_hold | 210,733 | +5.37% | 14 | 71% | 1,093 |
| intraweek | 207,620 | +3.81% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 207,374 | +3.69% | 2 | 50% | 345 |
| snake_abs_exit | 206,595 | +3.30% | 2 | 50% | 345 |
| benchmark_smallcap | 203,587 | +1.79% | 0 | - | 237 |
| nifty_calls | 201,745 | +0.87% | 3 | 33% | 231 |
| snake_abs | 201,671 | +0.83% | 1 | 100% | 255 |
| snake_abs_conv | 201,482 | +0.74% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,027 | -1.49% | 16 | 50% | 2,827 |
| snake_anaconda | 194,691 | -2.65% | 3 | 33% | 374 |
| snake_viper_tick | 193,675 | -3.16% | 15 | 47% | 2,625 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,939 | -15.03% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,345 (-4.83%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,172 | +2.16% |
| snake_viper_tick | +4,097 | +2.16% |
| unified | +2,888 | +1.29% |
| intramonth | +2,470 | +1.17% |
| oracle | +2,316 | +1.09% |
| snake_abs_exit | +2,301 | +1.13% |
| benchmark_smallcap | +2,141 | +1.06% |
| snake_abs_conv | +1,969 | +0.99% |
| snake_abs | +1,967 | +0.98% |
| benchmark | +1,905 | +0.85% |
| snake_anaconda | +1,666 | +0.86% |
| snake_abs_exit_conv | +839 | +0.41% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | -90 | -0.04% |
| intraweek | -275 | -0.13% |
| random_hold | -633 | -0.30% |
| gold | -690 | -0.41% |

Average per day so far: unified Rs +613, benchmark Rs +589, oracle Rs +324, intramonth Rs +317, random_hold Rs +250, snake_abs_exit_conv Rs +184, intraweek Rs +177, snake_abs_exit Rs +165, benchmark_smallcap Rs +92, snake_abs Rs +41, nifty_calls Rs +41, snake_abs_conv Rs +37, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -85, snake_anaconda Rs -140, snake_viper_tick Rs -198, snake_nonews Rs -270, snake Rs -289, gold Rs -699

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.