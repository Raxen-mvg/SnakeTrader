# Paper trading report

Updated 2026-11-30 12:13 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,060 | +13.03% | 0 | - | 236 |
| benchmark | 225,773 | +12.89% | 0 | - | 237 |
| intramonth | 213,327 | +6.66% | 0 | - | 235 |
| oracle | 212,167 | +6.08% | 0 | - | 233 |
| random_hold | 210,703 | +5.35% | 14 | 71% | 1,093 |
| intraweek | 206,963 | +3.48% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,580 | +2.79% | 2 | 50% | 345 |
| snake_abs_exit | 205,209 | +2.60% | 2 | 50% | 345 |
| nifty_calls | 204,006 | +2.00% | 3 | 33% | 231 |
| benchmark_smallcap | 203,217 | +1.61% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,589 | -0.20% | 1 | 100% | 255 |
| snake_abs_conv | 199,405 | -0.30% | 1 | 100% | 255 |
| snake_viper_wild | 196,123 | -1.94% | 17 | 47% | 2,973 |
| snake_anaconda | 192,358 | -3.82% | 3 | 33% | 374 |
| snake_viper_tick | 191,483 | -4.26% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,117 | -15.44% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,647 (-5.18%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,267 | +1.69% |
| unified | +2,595 | +1.16% |
| benchmark | +2,333 | +1.04% |
| nifty_calls | +2,170 | +1.07% |
| intramonth | +2,166 | +1.03% |
| snake_viper_tick | +1,905 | +1.00% |
| benchmark_smallcap | +1,771 | +0.88% |
| snake_abs_exit | +916 | +0.45% |
| oracle | +567 | +0.27% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -108 | -0.05% |
| snake_abs | -115 | -0.06% |
| random_hold | -663 | -0.31% |
| snake_anaconda | -667 | -0.34% |
| intraweek | -932 | -0.45% |
| snake_abs_exit_conv | -955 | -0.46% |
| gold | -1,512 | -0.89% |

Average per day so far: unified Rs +606, benchmark Rs +599, intramonth Rs +310, oracle Rs +283, random_hold Rs +249, intraweek Rs +162, snake_abs_exit_conv Rs +139, snake_abs_exit Rs +130, nifty_calls Rs +93, benchmark_smallcap Rs +82, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -10, snake_abs_conv Rs -15, snake_viper_wild Rs -111, snake_anaconda Rs -201, snake_viper_tick Rs -266, snake_nonews Rs -270, snake Rs -289, gold Rs -718

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.