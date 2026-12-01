# Paper trading report

Updated 2026-12-01 10:17 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,660 | +13.33% | 0 | - | 237 |
| unified | 226,657 | +13.33% | 0 | - | 236 |
| intramonth | 213,795 | +6.90% | 0 | - | 235 |
| oracle | 213,073 | +6.54% | 0 | - | 233 |
| random_hold | 211,198 | +5.60% | 15 | 73% | 1,219 |
| intraweek | 208,345 | +4.17% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,414 | +3.21% | 3 | 67% | 385 |
| snake_abs_exit | 206,365 | +3.18% | 2 | 50% | 345 |
| nifty_calls | 205,667 | +2.83% | 3 | 33% | 231 |
| benchmark_smallcap | 204,865 | +2.43% | 0 | - | 237 |
| snake_abs | 200,050 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,865 | -0.07% | 1 | 100% | 255 |
| snake_viper_wild | 199,225 | -0.39% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,532 | -2.73% | 16 | 44% | 2,768 |
| snake_anaconda | 192,195 | -3.90% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,506 | -16.25% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,028 (-4.99%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,595 | +1.84% |
| snake_viper_tick | +3,540 | +1.85% |
| snake_abs_exit | +2,366 | +1.16% |
| benchmark_smallcap | +1,726 | +0.85% |
| snake_abs_exit_conv | +1,231 | +0.60% |
| snake_abs_conv | +1,203 | +0.60% |
| snake_abs | +1,202 | +0.60% |
| snake_anaconda | +785 | +0.41% |
| random_hold | +659 | +0.31% |
| intraweek | +601 | +0.29% |
| unified | +491 | +0.22% |
| oracle | +477 | +0.22% |
| intramonth | +395 | +0.18% |
| benchmark | +130 | +0.06% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -888 | -0.53% |
| nifty_calls | -1,849 | -0.89% |

Average per day so far: benchmark Rs +606, unified Rs +606, intramonth Rs +314, oracle Rs +297, random_hold Rs +255, intraweek Rs +190, snake_abs_exit_conv Rs +156, snake_abs_exit Rs +155, nifty_calls Rs +129, benchmark_smallcap Rs +122, snake_abs Rs +1, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -3, snake_viper_wild Rs -22, snake_viper_tick Rs -166, snake_anaconda Rs -200, snake_nonews Rs -264, snake Rs -282, gold Rs -738

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.