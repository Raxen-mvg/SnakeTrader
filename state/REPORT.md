# Paper trading report

Updated 2026-11-30 12:31 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,056 | +13.03% | 0 | - | 236 |
| benchmark | 225,811 | +12.90% | 0 | - | 237 |
| intramonth | 213,282 | +6.64% | 0 | - | 235 |
| oracle | 212,392 | +6.20% | 0 | - | 233 |
| random_hold | 210,927 | +5.46% | 14 | 71% | 1,093 |
| intraweek | 207,604 | +3.80% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,642 | +2.82% | 2 | 50% | 345 |
| snake_abs_exit | 205,168 | +2.58% | 2 | 50% | 345 |
| nifty_calls | 203,868 | +1.93% | 3 | 33% | 231 |
| benchmark_smallcap | 203,149 | +1.57% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,678 | -0.16% | 1 | 100% | 255 |
| snake_abs_conv | 199,498 | -0.25% | 1 | 100% | 255 |
| snake_viper_wild | 195,836 | -2.08% | 17 | 47% | 2,973 |
| snake_anaconda | 192,440 | -3.78% | 3 | 33% | 374 |
| snake_viper_tick | 191,202 | -4.40% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,101 | -15.45% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,757 (-5.12%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,981 | +1.55% |
| unified | +2,591 | +1.16% |
| benchmark | +2,372 | +1.06% |
| intramonth | +2,120 | +1.00% |
| nifty_calls | +2,033 | +1.01% |
| benchmark_smallcap | +1,704 | +0.85% |
| snake_viper_tick | +1,625 | +0.86% |
| snake_abs_exit | +874 | +0.43% |
| oracle | +792 | +0.37% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -16 | -0.01% |
| snake_abs | -26 | -0.01% |
| intraweek | -291 | -0.14% |
| random_hold | -439 | -0.21% |
| snake_anaconda | -584 | -0.30% |
| snake_abs_exit_conv | -893 | -0.43% |
| gold | -1,529 | -0.90% |

Average per day so far: unified Rs +606, benchmark Rs +600, intramonth Rs +309, oracle Rs +288, random_hold Rs +254, intraweek Rs +177, snake_abs_exit_conv Rs +141, snake_abs_exit Rs +129, nifty_calls Rs +90, benchmark_smallcap Rs +81, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -8, snake_abs_conv Rs -13, snake_viper_wild Rs -119, snake_anaconda Rs -199, snake_nonews Rs -270, snake_viper_tick Rs -275, snake Rs -289, gold Rs -719

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.