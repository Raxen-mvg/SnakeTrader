# Paper trading report

Updated 2026-11-30 14:16 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,316 | +13.16% | 0 | - | 237 |
| unified | 225,714 | +12.86% | 0 | - | 236 |
| intramonth | 212,846 | +6.42% | 0 | - | 235 |
| oracle | 212,526 | +6.26% | 0 | - | 233 |
| random_hold | 210,554 | +5.28% | 14 | 71% | 1,093 |
| intraweek | 207,191 | +3.60% | 45 | 51% | 4,937 |
| nifty_calls | 206,421 | +3.21% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,572 | +2.79% | 2 | 50% | 345 |
| snake_abs_exit | 204,572 | +2.29% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,433 | -0.28% | 1 | 100% | 255 |
| snake_abs_conv | 199,248 | -0.38% | 1 | 100% | 255 |
| snake_viper_wild | 195,654 | -2.17% | 17 | 47% | 2,973 |
| snake_anaconda | 191,935 | -4.03% | 3 | 33% | 374 |
| snake_viper_tick | 191,015 | -4.49% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,641 | -15.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,551 (-5.22%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,585 | +2.27% |
| benchmark | +2,876 | +1.29% |
| snake_viper_wild | +2,799 | +1.45% |
| unified | +2,248 | +1.01% |
| benchmark_smallcap | +1,850 | +0.92% |
| intramonth | +1,685 | +0.80% |
| snake_viper_tick | +1,437 | +0.76% |
| oracle | +926 | +0.44% |
| snake_abs_exit | +278 | +0.14% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -265 | -0.13% |
| snake_abs | -271 | -0.14% |
| intraweek | -704 | -0.34% |
| random_hold | -812 | -0.38% |
| snake_abs_exit_conv | -963 | -0.47% |
| snake_anaconda | -1,090 | -0.56% |
| gold | -1,989 | -1.17% |

Average per day so far: benchmark Rs +612, unified Rs +598, intramonth Rs +299, oracle Rs +291, random_hold Rs +245, intraweek Rs +167, nifty_calls Rs +149, snake_abs_exit_conv Rs +139, snake_abs_exit Rs +114, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -14, snake_abs_conv Rs -19, snake_viper_wild Rs -124, snake_anaconda Rs -212, snake_nonews Rs -270, snake_viper_tick Rs -281, snake Rs -289, gold Rs -729

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.