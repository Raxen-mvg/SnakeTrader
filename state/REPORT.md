# Paper trading report

Updated 2026-11-30 12:19 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,843 | +12.92% | 0 | - | 236 |
| benchmark | 225,734 | +12.87% | 0 | - | 237 |
| intramonth | 213,186 | +6.59% | 0 | - | 235 |
| oracle | 212,176 | +6.09% | 0 | - | 233 |
| random_hold | 210,740 | +5.37% | 14 | 71% | 1,093 |
| intraweek | 207,085 | +3.54% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,706 | +2.85% | 2 | 50% | 345 |
| snake_abs_exit | 205,355 | +2.68% | 2 | 50% | 345 |
| nifty_calls | 203,787 | +1.89% | 3 | 33% | 231 |
| benchmark_smallcap | 203,082 | +1.54% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,707 | -0.15% | 1 | 100% | 255 |
| snake_abs_conv | 199,528 | -0.24% | 1 | 100% | 255 |
| snake_viper_wild | 196,060 | -1.97% | 17 | 47% | 2,973 |
| snake_anaconda | 192,478 | -3.76% | 3 | 33% | 374 |
| snake_viper_tick | 191,422 | -4.29% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,183 | -15.41% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,613 (-5.19%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,205 | +1.66% |
| unified | +2,378 | +1.06% |
| benchmark | +2,295 | +1.03% |
| intramonth | +2,024 | +0.96% |
| nifty_calls | +1,951 | +0.97% |
| snake_viper_tick | +1,844 | +0.97% |
| benchmark_smallcap | +1,637 | +0.81% |
| snake_abs_exit | +1,061 | +0.52% |
| oracle | +576 | +0.27% |
| snake_abs_conv | +14 | +0.01% |
| snake_abs | +3 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -547 | -0.28% |
| random_hold | -626 | -0.30% |
| intraweek | -810 | -0.39% |
| snake_abs_exit_conv | -830 | -0.40% |
| gold | -1,447 | -0.85% |

Average per day so far: unified Rs +601, benchmark Rs +598, intramonth Rs +307, oracle Rs +283, random_hold Rs +250, intraweek Rs +165, snake_abs_exit_conv Rs +143, snake_abs_exit Rs +134, nifty_calls Rs +88, benchmark_smallcap Rs +79, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -7, snake_abs_conv Rs -12, snake_viper_wild Rs -113, snake_anaconda Rs -198, snake_viper_tick Rs -268, snake_nonews Rs -270, snake Rs -289, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.