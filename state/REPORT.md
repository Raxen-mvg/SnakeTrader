# Paper trading report

Updated 2026-11-30 14:49 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,300 | +13.15% | 0 | - | 237 |
| unified | 226,196 | +13.10% | 0 | - | 236 |
| intramonth | 213,404 | +6.70% | 0 | - | 235 |
| oracle | 213,096 | +6.55% | 0 | - | 233 |
| random_hold | 210,662 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 207,085 | +3.54% | 45 | 51% | 4,937 |
| nifty_calls | 206,134 | +3.07% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,310 | +2.65% | 2 | 50% | 345 |
| snake_abs_exit | 204,163 | +2.08% | 2 | 50% | 345 |
| benchmark_smallcap | 203,531 | +1.76% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,025 | -0.49% | 1 | 100% | 255 |
| snake_abs_conv | 198,840 | -0.58% | 1 | 100% | 255 |
| snake_viper_wild | 196,664 | -1.67% | 17 | 47% | 2,973 |
| snake_viper_tick | 191,991 | -4.00% | 16 | 44% | 2,768 |
| snake_anaconda | 191,729 | -4.14% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,641 | -15.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,790 (-5.10%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,298 | +2.13% |
| snake_viper_wild | +3,809 | +1.98% |
| benchmark | +2,861 | +1.28% |
| unified | +2,730 | +1.22% |
| snake_viper_tick | +2,413 | +1.27% |
| intramonth | +2,242 | +1.06% |
| benchmark_smallcap | +2,085 | +1.03% |
| oracle | +1,496 | +0.71% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -130 | -0.06% |
| snake_abs_conv | -673 | -0.34% |
| snake_abs | -678 | -0.34% |
| random_hold | -704 | -0.33% |
| intraweek | -811 | -0.39% |
| snake_abs_exit_conv | -1,225 | -0.59% |
| snake_anaconda | -1,296 | -0.67% |
| gold | -1,989 | -1.17% |

Average per day so far: benchmark Rs +612, unified Rs +609, intramonth Rs +312, oracle Rs +305, random_hold Rs +248, intraweek Rs +165, nifty_calls Rs +143, snake_abs_exit_conv Rs +133, snake_abs_exit Rs +104, benchmark_smallcap Rs +91, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -24, snake_abs_conv Rs -29, snake_viper_wild Rs -95, snake_anaconda Rs -218, snake_viper_tick Rs -250, snake_nonews Rs -270, snake Rs -289, gold Rs -729

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.