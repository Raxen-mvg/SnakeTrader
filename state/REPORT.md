# Paper trading report

Updated 2026-11-30 12:10 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,099 | +13.05% | 0 | - | 236 |
| benchmark | 225,673 | +12.84% | 0 | - | 237 |
| intramonth | 213,424 | +6.71% | 0 | - | 235 |
| oracle | 212,221 | +6.11% | 0 | - | 233 |
| random_hold | 210,654 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 206,915 | +3.46% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,411 | +2.71% | 2 | 50% | 345 |
| snake_abs_exit | 205,007 | +2.50% | 2 | 50% | 345 |
| nifty_calls | 203,511 | +1.76% | 3 | 33% | 231 |
| benchmark_smallcap | 203,172 | +1.59% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,489 | -0.26% | 1 | 100% | 255 |
| snake_abs_conv | 199,305 | -0.35% | 1 | 100% | 255 |
| snake_viper_wild | 196,108 | -1.95% | 17 | 47% | 2,973 |
| snake_anaconda | 192,260 | -3.87% | 3 | 33% | 374 |
| snake_viper_tick | 191,469 | -4.27% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,052 | -15.47% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,644 (-5.18%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,253 | +1.69% |
| unified | +2,634 | +1.18% |
| intramonth | +2,262 | +1.07% |
| benchmark | +2,234 | +1.00% |
| snake_viper_tick | +1,891 | +1.00% |
| benchmark_smallcap | +1,726 | +0.86% |
| nifty_calls | +1,675 | +0.83% |
| snake_abs_exit | +714 | +0.35% |
| oracle | +621 | +0.29% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -209 | -0.10% |
| snake_abs | -215 | -0.11% |
| random_hold | -712 | -0.34% |
| snake_anaconda | -764 | -0.40% |
| intraweek | -981 | -0.47% |
| snake_abs_exit_conv | -1,124 | -0.54% |
| gold | -1,578 | -0.93% |

Average per day so far: unified Rs +607, benchmark Rs +597, intramonth Rs +312, oracle Rs +284, random_hold Rs +248, intraweek Rs +161, snake_abs_exit_conv Rs +135, snake_abs_exit Rs +125, nifty_calls Rs +82, benchmark_smallcap Rs +81, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -12, snake_abs_conv Rs -17, snake_viper_wild Rs -111, snake_anaconda Rs -204, snake_viper_tick Rs -267, snake_nonews Rs -270, snake Rs -289, gold Rs -720

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.