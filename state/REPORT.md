# Paper trading report

Updated 2026-11-30 12:22 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,885 | +12.94% | 0 | - | 236 |
| benchmark | 225,734 | +12.87% | 0 | - | 237 |
| intramonth | 213,187 | +6.59% | 0 | - | 235 |
| oracle | 212,191 | +6.10% | 0 | - | 233 |
| random_hold | 210,840 | +5.42% | 14 | 71% | 1,093 |
| intraweek | 207,058 | +3.53% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,841 | +2.92% | 2 | 50% | 345 |
| snake_abs_exit | 205,361 | +2.68% | 2 | 50% | 345 |
| nifty_calls | 203,748 | +1.87% | 3 | 33% | 231 |
| benchmark_smallcap | 203,239 | +1.62% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,741 | -0.13% | 1 | 100% | 255 |
| snake_abs_conv | 199,562 | -0.22% | 1 | 100% | 255 |
| snake_viper_wild | 196,060 | -1.97% | 17 | 47% | 2,973 |
| snake_anaconda | 192,511 | -3.75% | 3 | 33% | 374 |
| snake_viper_tick | 191,422 | -4.29% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,085 | -15.46% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,656 (-5.17%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,205 | +1.66% |
| unified | +2,420 | +1.08% |
| benchmark | +2,295 | +1.03% |
| intramonth | +2,025 | +0.96% |
| nifty_calls | +1,912 | +0.95% |
| snake_viper_tick | +1,844 | +0.97% |
| benchmark_smallcap | +1,794 | +0.89% |
| snake_abs_exit | +1,068 | +0.52% |
| oracle | +591 | +0.28% |
| snake_abs_conv | +49 | +0.02% |
| snake_abs | +37 | +0.02% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -514 | -0.27% |
| random_hold | -526 | -0.25% |
| snake_abs_exit_conv | -694 | -0.34% |
| intraweek | -837 | -0.40% |
| gold | -1,545 | -0.91% |

Average per day so far: unified Rs +602, benchmark Rs +598, intramonth Rs +307, oracle Rs +284, random_hold Rs +252, intraweek Rs +164, snake_abs_exit_conv Rs +146, snake_abs_exit Rs +134, nifty_calls Rs +87, benchmark_smallcap Rs +83, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -6, snake_abs_conv Rs -11, snake_viper_wild Rs -113, snake_anaconda Rs -197, snake_viper_tick Rs -268, snake_nonews Rs -270, snake Rs -289, gold Rs -719

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.