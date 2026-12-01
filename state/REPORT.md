# Paper trading report

Updated 2026-12-01 10:21 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,612 | +13.31% | 0 | - | 236 |
| benchmark | 226,538 | +13.27% | 0 | - | 237 |
| intramonth | 213,697 | +6.85% | 0 | - | 235 |
| oracle | 212,887 | +6.44% | 0 | - | 233 |
| random_hold | 211,143 | +5.57% | 15 | 73% | 1,219 |
| intraweek | 208,253 | +4.13% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,365 | +3.18% | 3 | 67% | 385 |
| snake_abs_exit | 206,226 | +3.11% | 2 | 50% | 345 |
| benchmark_smallcap | 204,876 | +2.44% | 0 | - | 237 |
| nifty_calls | 204,812 | +2.41% | 3 | 33% | 231 |
| snake_abs | 200,149 | +0.07% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,963 | -0.02% | 1 | 100% | 255 |
| snake_viper_wild | 198,672 | -0.66% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,999 | -3.00% | 16 | 44% | 2,768 |
| snake_anaconda | 192,105 | -3.95% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,473 | -16.26% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,889 (-5.06%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,042 | +1.55% |
| snake_viper_tick | +3,006 | +1.57% |
| snake_abs_exit | +2,227 | +1.09% |
| benchmark_smallcap | +1,738 | +0.85% |
| snake_abs | +1,301 | +0.65% |
| snake_abs_conv | +1,301 | +0.66% |
| snake_abs_exit_conv | +1,182 | +0.58% |
| snake_anaconda | +695 | +0.36% |
| random_hold | +603 | +0.29% |
| intraweek | +510 | +0.24% |
| unified | +446 | +0.20% |
| intramonth | +297 | +0.14% |
| oracle | +291 | +0.14% |
| benchmark | +8 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -921 | -0.55% |
| nifty_calls | -2,704 | -1.30% |

Average per day so far: unified Rs +605, benchmark Rs +603, intramonth Rs +311, oracle Rs +293, random_hold Rs +253, intraweek Rs +188, snake_abs_exit_conv Rs +155, snake_abs_exit Rs +152, benchmark_smallcap Rs +122, nifty_calls Rs +109, snake_abs Rs +4, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -1, snake_viper_wild Rs -37, snake_viper_tick Rs -182, snake_anaconda Rs -202, snake_nonews Rs -264, snake Rs -282, gold Rs -739

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.