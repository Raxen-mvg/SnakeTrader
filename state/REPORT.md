# Paper trading report

Updated 2026-11-30 15:01 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,323 | +13.16% | 0 | - | 237 |
| unified | 225,535 | +12.77% | 0 | - | 236 |
| intramonth | 212,704 | +6.35% | 0 | - | 235 |
| oracle | 211,932 | +5.97% | 0 | - | 233 |
| random_hold | 210,324 | +5.16% | 14 | 71% | 1,093 |
| intraweek | 206,309 | +3.15% | 45 | 51% | 4,937 |
| nifty_calls | 205,810 | +2.90% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,538 | +2.77% | 2 | 50% | 345 |
| snake_abs_exit | 204,048 | +2.02% | 2 | 50% | 345 |
| benchmark_smallcap | 203,329 | +1.66% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,976 | -0.51% | 1 | 100% | 255 |
| snake_abs_conv | 198,794 | -0.60% | 1 | 100% | 255 |
| snake_viper_wild | 195,271 | -2.37% | 17 | 47% | 2,973 |
| snake_anaconda | 191,500 | -4.25% | 3 | 33% | 374 |
| snake_viper_tick | 190,644 | -4.68% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,641 | -15.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,267 (-5.37%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +3,974 | +1.97% |
| benchmark | +2,884 | +1.29% |
| snake_viper_wild | +2,416 | +1.25% |
| unified | +2,070 | +0.93% |
| benchmark_smallcap | +1,883 | +0.94% |
| intramonth | +1,543 | +0.73% |
| snake_viper_tick | +1,066 | +0.56% |
| oracle | +331 | +0.16% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -245 | -0.12% |
| snake_abs_conv | -720 | -0.36% |
| snake_abs | -728 | -0.36% |
| snake_abs_exit_conv | -997 | -0.48% |
| random_hold | -1,042 | -0.49% |
| snake_anaconda | -1,525 | -0.79% |
| intraweek | -1,586 | -0.76% |
| gold | -1,989 | -1.17% |

Average per day so far: benchmark Rs +612, unified Rs +594, intramonth Rs +295, oracle Rs +277, random_hold Rs +240, intraweek Rs +147, snake_abs_exit_conv Rs +138, nifty_calls Rs +135, snake_abs_exit Rs +101, benchmark_smallcap Rs +85, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -25, snake_abs_conv Rs -30, snake_viper_wild Rs -135, snake_anaconda Rs -224, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -292, gold Rs -729

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.