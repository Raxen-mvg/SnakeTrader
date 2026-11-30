# Paper trading report

Updated 2026-11-30 13:10 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,063 | +13.03% | 0 | - | 237 |
| unified | 225,648 | +12.82% | 0 | - | 236 |
| intramonth | 212,804 | +6.40% | 0 | - | 235 |
| oracle | 212,132 | +6.07% | 0 | - | 233 |
| random_hold | 210,717 | +5.36% | 14 | 71% | 1,093 |
| intraweek | 207,247 | +3.62% | 45 | 51% | 4,937 |
| nifty_calls | 205,400 | +2.70% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,171 | +2.58% | 2 | 50% | 345 |
| snake_abs_exit | 204,294 | +2.15% | 2 | 50% | 345 |
| benchmark_smallcap | 203,194 | +1.60% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,851 | -0.57% | 1 | 100% | 255 |
| snake_abs_conv | 198,667 | -0.67% | 1 | 100% | 255 |
| snake_viper_wild | 195,125 | -2.44% | 17 | 47% | 2,973 |
| snake_anaconda | 191,670 | -4.17% | 3 | 33% | 374 |
| snake_viper_tick | 190,506 | -4.75% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,216 | -15.39% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,440 (-5.28%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +3,564 | +1.77% |
| benchmark | +2,624 | +1.17% |
| snake_viper_wild | +2,270 | +1.18% |
| unified | +2,183 | +0.98% |
| benchmark_smallcap | +1,749 | +0.87% |
| intramonth | +1,642 | +0.78% |
| snake_viper_tick | +928 | +0.49% |
| oracle | +532 | +0.25% |
| snake_abs_exit | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -648 | -0.31% |
| random_hold | -648 | -0.31% |
| snake_abs_conv | -846 | -0.42% |
| snake_abs | -853 | -0.43% |
| snake_anaconda | -1,354 | -0.70% |
| snake_abs_exit_conv | -1,364 | -0.66% |
| gold | -1,414 | -0.83% |

Average per day so far: benchmark Rs +606, unified Rs +596, intramonth Rs +298, oracle Rs +282, random_hold Rs +249, intraweek Rs +169, snake_abs_exit_conv Rs +129, nifty_calls Rs +126, snake_abs_exit Rs +107, benchmark_smallcap Rs +82, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -28, snake_abs_conv Rs -33, snake_viper_wild Rs -139, snake_anaconda Rs -219, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -297, gold Rs -716

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.