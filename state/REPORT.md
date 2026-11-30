# Paper trading report

Updated 2026-11-30 13:07 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,109 | +13.05% | 0 | - | 237 |
| unified | 225,581 | +12.79% | 0 | - | 236 |
| intramonth | 212,794 | +6.40% | 0 | - | 235 |
| oracle | 212,152 | +6.08% | 0 | - | 233 |
| random_hold | 210,709 | +5.36% | 14 | 71% | 1,093 |
| intraweek | 207,280 | +3.64% | 45 | 51% | 4,937 |
| nifty_calls | 205,248 | +2.62% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,088 | +2.54% | 2 | 50% | 345 |
| snake_abs_exit | 204,257 | +2.13% | 2 | 50% | 345 |
| benchmark_smallcap | 203,194 | +1.60% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,790 | -0.60% | 1 | 100% | 255 |
| snake_abs_conv | 198,606 | -0.70% | 1 | 100% | 255 |
| snake_viper_wild | 195,068 | -2.47% | 17 | 47% | 2,973 |
| snake_anaconda | 191,609 | -4.20% | 3 | 33% | 374 |
| snake_viper_tick | 190,450 | -4.78% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,183 | -15.41% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,425 (-5.29%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +3,412 | +1.69% |
| benchmark | +2,670 | +1.20% |
| snake_viper_wild | +2,213 | +1.15% |
| unified | +2,116 | +0.95% |
| benchmark_smallcap | +1,749 | +0.87% |
| intramonth | +1,633 | +0.77% |
| snake_viper_tick | +872 | +0.46% |
| oracle | +552 | +0.26% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -37 | -0.02% |
| intraweek | -615 | -0.30% |
| random_hold | -656 | -0.31% |
| snake_abs_conv | -907 | -0.46% |
| snake_abs | -914 | -0.46% |
| snake_anaconda | -1,416 | -0.73% |
| snake_abs_exit_conv | -1,447 | -0.70% |
| gold | -1,447 | -0.85% |

Average per day so far: benchmark Rs +607, unified Rs +595, intramonth Rs +298, oracle Rs +283, random_hold Rs +249, intraweek Rs +169, snake_abs_exit_conv Rs +127, nifty_calls Rs +122, snake_abs_exit Rs +106, benchmark_smallcap Rs +82, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -30, snake_abs_conv Rs -35, snake_viper_wild Rs -141, snake_anaconda Rs -221, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -298, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.