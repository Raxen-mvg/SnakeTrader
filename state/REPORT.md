# Paper trading report

Updated 2026-12-01 10:43 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,331 | +13.16% | 0 | - | 237 |
| unified | 226,233 | +13.12% | 0 | - | 236 |
| intramonth | 213,522 | +6.76% | 0 | - | 235 |
| oracle | 212,737 | +6.37% | 0 | - | 233 |
| random_hold | 211,063 | +5.53% | 15 | 73% | 1,219 |
| intraweek | 208,199 | +4.10% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,613 | +3.31% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,478 | +3.24% | 3 | 67% | 385 |
| benchmark_smallcap | 204,820 | +2.41% | 0 | - | 237 |
| nifty_calls | 203,427 | +1.71% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,974 | -0.01% | 1 | 100% | 255 |
| snake_abs_conv | 199,786 | -0.11% | 1 | 100% | 255 |
| snake_viper_wild | 198,629 | -0.69% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,959 | -3.02% | 16 | 44% | 2,768 |
| snake_anaconda | 191,974 | -4.01% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,145 | -16.43% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,646 (-5.18%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,999 | +1.53% |
| snake_viper_tick | +2,967 | +1.55% |
| snake_abs_exit | +2,614 | +1.28% |
| benchmark_smallcap | +1,681 | +0.83% |
| snake_abs_exit_conv | +1,295 | +0.63% |
| snake_abs | +1,126 | +0.57% |
| snake_abs_conv | +1,124 | +0.57% |
| snake_anaconda | +564 | +0.29% |
| random_hold | +524 | +0.25% |
| intraweek | +455 | +0.22% |
| oracle | +141 | +0.07% |
| intramonth | +123 | +0.06% |
| unified | +67 | +0.03% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -199 | -0.09% |
| gold | -1,249 | -0.74% |
| nifty_calls | -4,089 | -1.97% |

Average per day so far: benchmark Rs +598, unified Rs +596, intramonth Rs +307, oracle Rs +289, random_hold Rs +251, intraweek Rs +186, snake_abs_exit Rs +161, snake_abs_exit_conv Rs +158, benchmark_smallcap Rs +120, nifty_calls Rs +78, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -1, snake_abs_conv Rs -5, snake_viper_wild Rs -38, snake_viper_tick Rs -183, snake_anaconda Rs -206, snake_nonews Rs -264, snake Rs -282, gold Rs -747

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.