# Paper trading report

Updated 2026-11-30 10:35 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,668 | +13.33% | 0 | - | 236 |
| benchmark | 225,336 | +12.67% | 0 | - | 237 |
| intramonth | 214,220 | +7.11% | 0 | - | 235 |
| oracle | 212,893 | +6.45% | 0 | - | 233 |
| random_hold | 210,862 | +5.43% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 210,566 | +5.28% | 2 | 50% | 345 |
| snake_abs_exit | 209,600 | +4.80% | 2 | 50% | 345 |
| intraweek | 207,328 | +3.66% | 45 | 51% | 4,937 |
| snake_abs | 203,797 | +1.90% | 1 | 100% | 255 |
| snake_abs_conv | 203,662 | +1.83% | 1 | 100% | 255 |
| benchmark_smallcap | 203,396 | +1.70% | 0 | - | 237 |
| nifty_calls | 201,891 | +0.95% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,891 | -1.05% | 17 | 47% | 2,973 |
| snake_anaconda | 196,606 | -1.70% | 3 | 33% | 374 |
| snake_viper_tick | 193,215 | -3.39% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,268 | -14.87% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,603 (-4.70%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,306 | +2.60% |
| snake_viper_wild | +5,036 | +2.61% |
| snake_abs_conv | +4,149 | +2.08% |
| snake_abs | +4,093 | +2.05% |
| snake_abs_exit_conv | +4,031 | +1.95% |
| snake_viper_tick | +3,637 | +1.92% |
| snake_anaconda | +3,582 | +1.86% |
| unified | +3,202 | +1.43% |
| intramonth | +3,059 | +1.45% |
| benchmark_smallcap | +1,951 | +0.97% |
| benchmark | +1,897 | +0.85% |
| oracle | +1,293 | +0.61% |
| nifty_calls | +55 | +0.03% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -362 | -0.21% |
| random_hold | -504 | -0.24% |
| intraweek | -568 | -0.27% |

Average per day so far: unified Rs +620, benchmark Rs +589, intramonth Rs +331, oracle Rs +300, snake_abs_exit_conv Rs +264, random_hold Rs +253, snake_abs_exit Rs +240, intraweek Rs +170, snake_abs Rs +93, snake_abs_conv Rs +92, benchmark_smallcap Rs +87, nifty_calls Rs +44, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -60, snake_anaconda Rs -89, snake_viper_tick Rs -212, snake_nonews Rs -270, snake Rs -289, gold Rs -691

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.