# Paper trading report

Updated 2026-11-30 14:07 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,232 | +13.12% | 0 | - | 237 |
| unified | 225,745 | +12.87% | 0 | - | 236 |
| intramonth | 212,892 | +6.45% | 0 | - | 235 |
| oracle | 212,576 | +6.29% | 0 | - | 233 |
| random_hold | 210,591 | +5.29% | 14 | 71% | 1,093 |
| intraweek | 207,265 | +3.63% | 45 | 51% | 4,937 |
| nifty_calls | 206,467 | +3.23% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,429 | +2.71% | 2 | 50% | 345 |
| snake_abs_exit | 204,437 | +2.22% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,309 | -0.35% | 1 | 100% | 255 |
| snake_abs_conv | 199,119 | -0.44% | 1 | 100% | 255 |
| snake_viper_wild | 195,687 | -2.16% | 17 | 47% | 2,973 |
| snake_anaconda | 191,805 | -4.10% | 3 | 33% | 374 |
| snake_viper_tick | 191,048 | -4.48% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,674 | -15.66% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,565 (-5.22%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,631 | +2.29% |
| snake_viper_wild | +2,832 | +1.47% |
| benchmark | +2,792 | +1.25% |
| unified | +2,280 | +1.02% |
| benchmark_smallcap | +1,850 | +0.92% |
| intramonth | +1,731 | +0.82% |
| snake_viper_tick | +1,470 | +0.78% |
| oracle | +976 | +0.46% |
| snake_abs_exit | +143 | +0.07% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -394 | -0.20% |
| snake_abs | -395 | -0.20% |
| intraweek | -631 | -0.30% |
| random_hold | -775 | -0.37% |
| snake_abs_exit_conv | -1,106 | -0.54% |
| snake_anaconda | -1,219 | -0.63% |
| gold | -1,956 | -1.15% |

Average per day so far: benchmark Rs +610, unified Rs +599, intramonth Rs +300, oracle Rs +292, random_hold Rs +246, intraweek Rs +169, nifty_calls Rs +150, snake_abs_exit_conv Rs +136, snake_abs_exit Rs +111, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -17, snake_abs_conv Rs -22, snake_viper_wild Rs -123, snake_anaconda Rs -216, snake_nonews Rs -270, snake_viper_tick Rs -280, snake Rs -289, gold Rs -729

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.