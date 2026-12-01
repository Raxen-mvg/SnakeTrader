# Paper trading report

Updated 2026-12-01 12:55 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,000 | +13.00% | 0 | - | 236 |
| benchmark | 225,964 | +12.98% | 0 | - | 237 |
| intramonth | 213,085 | +6.54% | 0 | - | 235 |
| oracle | 212,189 | +6.09% | 0 | - | 233 |
| random_hold | 211,701 | +5.85% | 15 | 73% | 1,219 |
| intraweek | 208,909 | +4.46% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,135 | +3.57% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,582 | +3.29% | 3 | 67% | 385 |
| benchmark_smallcap | 204,596 | +2.30% | 0 | - | 237 |
| nifty_calls | 201,514 | +0.76% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,965 | -0.02% | 1 | 100% | 255 |
| snake_abs_conv | 199,769 | -0.12% | 1 | 100% | 255 |
| snake_viper_wild | 198,533 | -0.73% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,868 | -3.07% | 16 | 44% | 2,768 |
| snake_anaconda | 191,814 | -4.09% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,671 | -16.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,405 (-5.30%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,136 | +1.54% |
| snake_viper_wild | +2,903 | +1.48% |
| snake_viper_tick | +2,876 | +1.51% |
| benchmark_smallcap | +1,457 | +0.72% |
| snake_abs_exit_conv | +1,400 | +0.68% |
| intraweek | +1,166 | +0.56% |
| random_hold | +1,162 | +0.55% |
| snake_abs | +1,117 | +0.56% |
| snake_abs_conv | +1,107 | +0.56% |
| snake_anaconda | +404 | +0.21% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| unified | -166 | -0.07% |
| intramonth | -315 | -0.15% |
| oracle | -408 | -0.19% |
| benchmark | -566 | -0.25% |
| gold | -723 | -0.43% |
| nifty_calls | -6,002 | -2.89% |

Average per day so far: unified Rs +591, benchmark Rs +590, intramonth Rs +297, oracle Rs +277, random_hold Rs +266, intraweek Rs +202, snake_abs_exit Rs +174, snake_abs_exit_conv Rs +161, benchmark_smallcap Rs +115, nifty_calls Rs +34, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -1, snake_abs_conv Rs -6, snake_viper_wild Rs -41, snake_viper_tick Rs -186, snake_anaconda Rs -210, snake_nonews Rs -264, snake Rs -282, gold Rs -735

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.