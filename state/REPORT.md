# Paper trading report

Updated 2026-11-30 15:22 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,530 | +13.27% | 0 | - | 237 |
| unified | 226,104 | +13.05% | 0 | - | 236 |
| intramonth | 213,386 | +6.69% | 0 | - | 235 |
| oracle | 212,449 | +6.22% | 0 | - | 233 |
| random_hold | 210,644 | +5.32% | 14 | 71% | 1,093 |
| intraweek | 208,004 | +4.00% | 45 | 51% | 4,937 |
| nifty_calls | 207,516 | +3.76% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,230 | +2.62% | 2 | 50% | 345 |
| snake_abs_exit | 204,164 | +2.08% | 2 | 50% | 345 |
| benchmark_smallcap | 202,679 | +1.34% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,139 | -0.43% | 1 | 100% | 255 |
| snake_abs_conv | 198,956 | -0.52% | 1 | 100% | 255 |
| snake_viper_wild | 195,348 | -2.33% | 17 | 47% | 2,973 |
| snake_anaconda | 191,603 | -4.20% | 3 | 33% | 374 |
| snake_viper_tick | 190,719 | -4.64% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,328 | -15.84% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,650 (-5.17%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,680 | +2.81% |
| benchmark | +3,091 | +1.38% |
| unified | +2,639 | +1.18% |
| snake_viper_wild | +2,493 | +1.29% |
| intramonth | +2,224 | +1.05% |
| benchmark_smallcap | +1,233 | +0.61% |
| snake_viper_tick | +1,141 | +0.60% |
| oracle | +849 | +0.40% |
| intraweek | +109 | +0.05% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -129 | -0.06% |
| snake_abs_conv | -557 | -0.28% |
| snake_abs | -565 | -0.28% |
| random_hold | -722 | -0.34% |
| snake_abs_exit_conv | -1,305 | -0.63% |
| snake_anaconda | -1,422 | -0.74% |
| gold | -2,302 | -1.35% |

Average per day so far: benchmark Rs +617, unified Rs +607, intramonth Rs +311, oracle Rs +290, random_hold Rs +248, intraweek Rs +186, nifty_calls Rs +175, snake_abs_exit_conv Rs +131, snake_abs_exit Rs +104, benchmark_smallcap Rs +69, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -21, snake_abs_conv Rs -26, snake_viper_wild Rs -133, snake_anaconda Rs -221, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -290, gold Rs -737

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.