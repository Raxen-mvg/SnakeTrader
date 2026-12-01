# Paper trading report

Updated 2026-12-01 14:34 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,614 | +13.31% | 0 | - | 237 |
| unified | 226,370 | +13.19% | 0 | - | 236 |
| intramonth | 213,344 | +6.67% | 0 | - | 235 |
| oracle | 211,865 | +5.93% | 0 | - | 233 |
| random_hold | 211,195 | +5.60% | 15 | 73% | 1,219 |
| intraweek | 208,054 | +4.03% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,551 | +3.77% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,979 | +3.49% | 3 | 67% | 385 |
| benchmark_smallcap | 204,708 | +2.35% | 0 | - | 237 |
| nifty_calls | 203,528 | +1.76% | 3 | 33% | 231 |
| snake_abs | 200,674 | +0.34% | 1 | 100% | 255 |
| snake_abs_conv | 200,473 | +0.24% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,433 | -0.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,769 | -3.12% | 16 | 44% | 2,768 |
| snake_anaconda | 192,175 | -3.91% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,575 | -15.71% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,530 (-5.24%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,552 | +1.74% |
| snake_viper_wild | +2,803 | +1.43% |
| snake_viper_tick | +2,776 | +1.45% |
| snake_abs | +1,826 | +0.92% |
| snake_abs_conv | +1,811 | +0.91% |
| snake_abs_exit_conv | +1,797 | +0.88% |
| benchmark_smallcap | +1,569 | +0.77% |
| snake_anaconda | +765 | +0.40% |
| random_hold | +656 | +0.31% |
| intraweek | +311 | +0.15% |
| unified | +204 | +0.09% |
| gold | +181 | +0.11% |
| benchmark | +84 | +0.04% |
| statarb | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -56 | -0.03% |
| oracle | -732 | -0.34% |
| nifty_calls | -3,988 | -1.92% |

Average per day so far: benchmark Rs +605, unified Rs +599, intramonth Rs +303, oracle Rs +270, random_hold Rs +254, snake_abs_exit Rs +184, intraweek Rs +183, snake_abs_exit_conv Rs +170, benchmark_smallcap Rs +118, nifty_calls Rs +80, snake_abs Rs +16, snake_abs_conv Rs +12, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -44, snake_viper_tick Rs -189, snake_anaconda Rs -201, snake_nonews Rs -264, snake Rs -282, gold Rs -714

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.