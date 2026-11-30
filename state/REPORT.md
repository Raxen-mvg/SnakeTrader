# Paper trading report

Updated 2026-11-30 10:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,649 | +13.32% | 0 | - | 236 |
| benchmark | 225,275 | +12.64% | 0 | - | 237 |
| intramonth | 213,850 | +6.92% | 0 | - | 235 |
| oracle | 213,038 | +6.52% | 0 | - | 233 |
| random_hold | 211,676 | +5.84% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 210,265 | +5.13% | 2 | 50% | 345 |
| snake_abs_exit | 209,166 | +4.58% | 2 | 50% | 345 |
| intraweek | 208,476 | +4.24% | 45 | 51% | 4,937 |
| snake_abs | 203,285 | +1.64% | 1 | 100% | 255 |
| benchmark_smallcap | 203,250 | +1.62% | 0 | - | 237 |
| snake_abs_conv | 203,153 | +1.58% | 1 | 100% | 255 |
| nifty_calls | 201,588 | +0.79% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,701 | -1.15% | 17 | 47% | 2,973 |
| snake_anaconda | 196,164 | -1.92% | 3 | 33% | 374 |
| snake_viper_tick | 193,018 | -3.49% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,071 | -14.96% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,711 (-4.64%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,872 | +2.38% |
| snake_viper_wild | +4,846 | +2.51% |
| snake_abs_exit_conv | +3,730 | +1.81% |
| snake_abs_conv | +3,639 | +1.82% |
| snake_abs | +3,582 | +1.79% |
| snake_viper_tick | +3,440 | +1.81% |
| unified | +3,184 | +1.43% |
| snake_anaconda | +3,140 | +1.63% |
| intramonth | +2,689 | +1.27% |
| benchmark | +1,836 | +0.82% |
| benchmark_smallcap | +1,805 | +0.90% |
| oracle | +1,438 | +0.68% |
| intraweek | +580 | +0.28% |
| random_hold | +310 | +0.15% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -248 | -0.12% |
| gold | -559 | -0.33% |

Average per day so far: unified Rs +620, benchmark Rs +588, intramonth Rs +322, oracle Rs +303, random_hold Rs +272, snake_abs_exit_conv Rs +257, snake_abs_exit Rs +229, intraweek Rs +197, benchmark_smallcap Rs +83, snake_abs Rs +80, snake_abs_conv Rs +79, nifty_calls Rs +37, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -66, snake_anaconda Rs -101, snake_viper_tick Rs -218, snake_nonews Rs -270, snake Rs -289, gold Rs -696

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.