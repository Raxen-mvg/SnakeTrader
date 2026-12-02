# Paper trading report

Updated 2026-12-02 09:19 IST. Model picks as of 2026-11-30. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,990 | +13.99% | 0 | - | 236 |
| benchmark | 224,449 | +12.22% | 0 | - | 237 |
| intramonth | 215,027 | +7.51% | 0 | - | 235 |
| oracle | 213,839 | +6.92% | 0 | - | 233 |
| random_hold | 212,928 | +6.46% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,239 | +5.62% | 2 | 50% | 345 |
| snake_abs_exit_conv | 210,156 | +5.08% | 3 | 67% | 385 |
| intraweek | 209,185 | +4.59% | 45 | 51% | 4,937 |
| snake_viper_wild | 204,974 | +2.49% | 17 | 47% | 2,973 |
| benchmark_smallcap | 204,685 | +2.34% | 0 | - | 237 |
| snake_abs | 203,440 | +1.72% | 1 | 100% | 255 |
| snake_abs_conv | 203,288 | +1.64% | 1 | 100% | 255 |
| snake_viper_tick | 200,155 | +0.08% | 16 | 44% | 2,768 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_anaconda | 195,419 | -2.29% | 3 | 33% | 374 |
| nifty_calls | 192,392 | -3.80% | 3 | 33% | 231 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,553 | -16.72% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,499 (-4.75%).

Profit on 2026-12-02:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,880 | +2.44% |
| snake_viper_tick | +4,783 | +2.45% |
| snake_abs_exit | +3,174 | +1.52% |
| snake_abs_exit_conv | +2,857 | +1.38% |
| snake_anaconda | +2,768 | +1.44% |
| snake_abs_conv | +2,359 | +1.17% |
| snake_abs | +2,308 | +1.15% |
| unified | +1,209 | +0.53% |
| intramonth | +1,103 | +0.52% |
| oracle | +979 | +0.46% |
| random_hold | +550 | +0.26% |
| intraweek | +424 | +0.20% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark_smallcap | -314 | -0.15% |
| gold | -2,154 | -1.28% |
| benchmark | -2,440 | -1.08% |
| nifty_calls | -13,692 | -6.64% |

Average per day so far: unified Rs +622, benchmark Rs +543, intramonth Rs +334, oracle Rs +308, random_hold Rs +287, snake_abs_exit Rs +268, snake_abs_exit_conv Rs +242, intraweek Rs +204, snake_viper_wild Rs +134, benchmark_smallcap Rs +114, snake_abs Rs +80, snake_abs_conv Rs +78, snake_viper_tick Rs +5, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_anaconda Rs -115, nifty_calls Rs -169, snake_nonews Rs -258, snake Rs -276, gold Rs -743

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.