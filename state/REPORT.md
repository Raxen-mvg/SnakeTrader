# Paper trading report

Updated 2026-11-30 11:52 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,216 | +13.11% | 0 | - | 236 |
| benchmark | 225,474 | +12.74% | 0 | - | 237 |
| intramonth | 213,598 | +6.80% | 0 | - | 235 |
| oracle | 212,298 | +6.15% | 0 | - | 233 |
| random_hold | 210,504 | +5.25% | 14 | 71% | 1,093 |
| intraweek | 206,722 | +3.36% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,203 | +3.10% | 2 | 50% | 345 |
| snake_abs_exit | 205,640 | +2.82% | 2 | 50% | 345 |
| benchmark_smallcap | 203,127 | +1.56% | 0 | - | 237 |
| nifty_calls | 202,345 | +1.17% | 3 | 33% | 231 |
| snake_abs | 200,175 | +0.09% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,996 | -0.00% | 1 | 100% | 255 |
| snake_viper_wild | 196,038 | -1.98% | 17 | 47% | 2,973 |
| snake_anaconda | 192,927 | -3.54% | 3 | 33% | 374 |
| snake_viper_tick | 191,401 | -4.30% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,594 | -15.20% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,746 (-5.13%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,183 | +1.65% |
| unified | +2,751 | +1.23% |
| intramonth | +2,437 | +1.15% |
| benchmark | +2,035 | +0.91% |
| snake_viper_tick | +1,823 | +0.96% |
| benchmark_smallcap | +1,682 | +0.83% |
| snake_abs_exit | +1,347 | +0.66% |
| oracle | +698 | +0.33% |
| nifty_calls | +509 | +0.25% |
| snake_abs_conv | +483 | +0.24% |
| snake_abs | +471 | +0.24% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -97 | -0.05% |
| snake_abs_exit_conv | -332 | -0.16% |
| random_hold | -862 | -0.41% |
| gold | -1,036 | -0.61% |
| intraweek | -1,174 | -0.56% |

Average per day so far: unified Rs +610, benchmark Rs +592, intramonth Rs +316, oracle Rs +286, random_hold Rs +244, intraweek Rs +156, snake_abs_exit_conv Rs +155, snake_abs_exit Rs +141, benchmark_smallcap Rs +80, nifty_calls Rs +55, snake_abs Rs +4, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -0, snake_viper_wild Rs -113, snake_anaconda Rs -186, snake_viper_tick Rs -269, snake_nonews Rs -270, snake Rs -289, gold Rs -707

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.