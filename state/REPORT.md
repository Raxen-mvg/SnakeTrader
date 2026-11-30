# Paper trading report

Updated 2026-11-30 15:30 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,530 | +13.27% | 0 | - | 237 |
| unified | 226,166 | +13.08% | 0 | - | 236 |
| intramonth | 213,400 | +6.70% | 0 | - | 235 |
| oracle | 212,597 | +6.30% | 0 | - | 233 |
| random_hold | 210,539 | +5.27% | 14 | 71% | 1,093 |
| intraweek | 207,743 | +3.87% | 45 | 51% | 4,937 |
| nifty_calls | 207,516 | +3.76% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,183 | +2.59% | 2 | 50% | 345 |
| snake_abs_exit | 203,999 | +2.00% | 2 | 50% | 345 |
| benchmark_smallcap | 203,138 | +1.57% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,848 | -0.58% | 1 | 100% | 255 |
| snake_abs_conv | 198,662 | -0.67% | 1 | 100% | 255 |
| snake_viper_wild | 195,630 | -2.19% | 17 | 47% | 2,973 |
| snake_anaconda | 191,410 | -4.29% | 3 | 33% | 374 |
| snake_viper_tick | 190,993 | -4.50% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,394 | -15.80% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,670 (-5.16%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,680 | +2.81% |
| benchmark | +3,091 | +1.38% |
| snake_viper_wild | +2,775 | +1.44% |
| unified | +2,701 | +1.21% |
| intramonth | +2,238 | +1.06% |
| benchmark_smallcap | +1,693 | +0.84% |
| snake_viper_tick | +1,415 | +0.75% |
| oracle | +997 | +0.47% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| intraweek | -152 | -0.07% |
| snake_abs_exit | -295 | -0.14% |
| random_hold | -827 | -0.39% |
| snake_abs_conv | -851 | -0.43% |
| snake_abs | -856 | -0.43% |
| snake_abs_exit_conv | -1,353 | -0.66% |
| snake_anaconda | -1,614 | -0.84% |
| gold | -2,236 | -1.31% |

Average per day so far: benchmark Rs +617, unified Rs +609, intramonth Rs +312, oracle Rs +293, random_hold Rs +245, intraweek Rs +180, nifty_calls Rs +175, snake_abs_exit_conv Rs +130, snake_abs_exit Rs +100, benchmark_smallcap Rs +80, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -28, snake_abs_conv Rs -33, snake_viper_wild Rs -125, snake_anaconda Rs -226, snake_nonews Rs -270, snake_viper_tick Rs -281, snake Rs -289, gold Rs -735

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.