# Paper trading report

Updated 2026-11-30 10:18 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,444 | +13.22% | 0 | - | 236 |
| benchmark | 225,046 | +12.52% | 0 | - | 237 |
| intramonth | 213,685 | +6.84% | 0 | - | 235 |
| oracle | 212,988 | +6.49% | 0 | - | 233 |
| random_hold | 211,779 | +5.89% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 209,302 | +4.65% | 2 | 50% | 345 |
| intraweek | 208,430 | +4.21% | 45 | 51% | 4,937 |
| snake_abs_exit | 208,071 | +4.04% | 2 | 50% | 345 |
| benchmark_smallcap | 203,351 | +1.68% | 0 | - | 237 |
| snake_abs | 202,670 | +1.33% | 1 | 100% | 255 |
| snake_abs_conv | 202,532 | +1.27% | 1 | 100% | 255 |
| nifty_calls | 200,712 | +0.36% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 195,848 | -2.08% | 17 | 47% | 2,973 |
| snake_anaconda | 195,234 | -2.38% | 3 | 33% | 374 |
| snake_viper_tick | 191,203 | -4.40% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,268 | -14.87% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,561 (-4.72%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,777 | +1.85% |
| snake_abs_conv | +3,019 | +1.51% |
| snake_viper_wild | +2,992 | +1.55% |
| unified | +2,978 | +1.33% |
| snake_abs | +2,966 | +1.49% |
| snake_abs_exit_conv | +2,767 | +1.34% |
| intramonth | +2,524 | +1.20% |
| snake_anaconda | +2,210 | +1.15% |
| benchmark_smallcap | +1,906 | +0.95% |
| snake_viper_tick | +1,625 | +0.86% |
| benchmark | +1,606 | +0.72% |
| oracle | +1,388 | +0.66% |
| intraweek | +535 | +0.26% |
| random_hold | +413 | +0.20% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -362 | -0.21% |
| nifty_calls | -1,124 | -0.56% |

Average per day so far: unified Rs +615, benchmark Rs +582, intramonth Rs +318, oracle Rs +302, random_hold Rs +274, snake_abs_exit_conv Rs +233, snake_abs_exit Rs +202, intraweek Rs +196, benchmark_smallcap Rs +86, snake_abs Rs +65, snake_abs_conv Rs +63, nifty_calls Rs +17, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -119, snake_anaconda Rs -125, snake_nonews Rs -270, snake_viper_tick Rs -275, snake Rs -289, gold Rs -691

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.