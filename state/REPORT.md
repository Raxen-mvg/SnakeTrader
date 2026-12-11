# Paper trading report

Updated 2026-12-11 13:28 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,155 | +13.08% | 0 | - | 237 |
| unified | 221,826 | +10.91% | 0 | - | 236 |
| oracle | 215,940 | +7.97% | 1 | 0% | 279 |
| intramonth | 212,901 | +6.45% | 0 | - | 235 |
| random_hold | 212,722 | +6.36% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,107 | +5.55% | 2 | 50% | 345 |
| intraweek | 207,712 | +3.86% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,338 | +3.67% | 3 | 67% | 414 |
| benchmark_smallcap | 203,755 | +1.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,403 | -0.30% | 1 | 100% | 255 |
| snake_abs_conv | 199,226 | -0.39% | 1 | 100% | 255 |
| snake_anaconda | 192,809 | -3.60% | 3 | 33% | 374 |
| snake_viper_wild | 190,698 | -4.65% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,276 | -6.86% | 18 | 39% | 3,056 |
| gold | 170,087 | -14.96% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,580 (-5.71%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +1,656 | +0.88% |
| snake_viper_tick | +1,579 | +0.85% |
| benchmark | +1,148 | +0.51% |
| intraweek | +979 | +0.47% |
| random_hold | +171 | +0.08% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -210 | -0.10% |
| snake_abs_exit_conv | -786 | -0.38% |
| benchmark_smallcap | -874 | -0.43% |
| snake_anaconda | -927 | -0.48% |
| snake_abs | -1,037 | -0.52% |
| snake_abs_conv | -1,055 | -0.53% |
| oracle | -1,057 | -0.49% |
| gold | -3,288 | -1.90% |
| intramonth | -3,613 | -1.67% |
| unified | -4,122 | -1.82% |

Average per day so far: benchmark Rs +503, unified Rs +420, oracle Rs +307, intramonth Rs +248, random_hold Rs +245, snake_abs_exit Rs +227, snake_abs_exit_conv Rs +150, intraweek Rs +148, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -16, snake_anaconda Rs -153, nifty_calls Rs -203, snake_viper_wild Rs -211, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -335, gold Rs -575

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.