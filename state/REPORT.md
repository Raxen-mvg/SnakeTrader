# Paper trading report

Updated 2026-12-01 09:35 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 227,035 | +13.52% | 0 | - | 237 |
| unified | 226,351 | +13.18% | 0 | - | 236 |
| intramonth | 213,496 | +6.75% | 0 | - | 235 |
| oracle | 212,910 | +6.46% | 0 | - | 233 |
| random_hold | 211,080 | +5.54% | 15 | 73% | 1,219 |
| nifty_calls | 208,426 | +4.21% | 3 | 33% | 231 |
| intraweek | 207,807 | +3.90% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,667 | +3.33% | 3 | 67% | 385 |
| snake_abs_exit | 206,273 | +3.14% | 2 | 50% | 345 |
| benchmark_smallcap | 204,652 | +2.33% | 0 | - | 237 |
| snake_abs | 200,482 | +0.24% | 1 | 100% | 255 |
| snake_abs_conv | 200,302 | +0.15% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,548 | -0.73% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,877 | -3.06% | 16 | 44% | 2,768 |
| snake_anaconda | 192,859 | -3.57% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,947 | -16.53% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,073 (-4.96%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,917 | +1.49% |
| snake_viper_tick | +2,884 | +1.51% |
| snake_abs_exit | +2,274 | +1.11% |
| snake_abs_conv | +1,639 | +0.82% |
| snake_abs | +1,634 | +0.82% |
| benchmark_smallcap | +1,513 | +0.74% |
| snake_abs_exit_conv | +1,484 | +0.72% |
| snake_anaconda | +1,449 | +0.76% |
| nifty_calls | +910 | +0.44% |
| random_hold | +541 | +0.26% |
| benchmark | +505 | +0.22% |
| oracle | +313 | +0.15% |
| unified | +185 | +0.08% |
| intramonth | +96 | +0.04% |
| intraweek | +63 | +0.03% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -1,447 | -0.86% |

Average per day so far: benchmark Rs +614, unified Rs +599, intramonth Rs +307, oracle Rs +293, random_hold Rs +252, nifty_calls Rs +192, intraweek Rs +177, snake_abs_exit_conv Rs +163, snake_abs_exit Rs +153, benchmark_smallcap Rs +116, snake_abs Rs +11, snake_abs_conv Rs +7, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -40, snake_anaconda Rs -183, snake_viper_tick Rs -186, snake_nonews Rs -264, snake Rs -282, gold Rs -751

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.