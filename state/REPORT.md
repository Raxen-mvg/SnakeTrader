# Paper trading report

Updated 2026-11-30 15:04 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,331 | +13.16% | 0 | - | 237 |
| unified | 225,982 | +12.99% | 0 | - | 236 |
| intramonth | 213,194 | +6.60% | 0 | - | 235 |
| oracle | 212,056 | +6.03% | 0 | - | 233 |
| random_hold | 210,092 | +5.05% | 14 | 71% | 1,093 |
| intraweek | 206,389 | +3.19% | 45 | 51% | 4,937 |
| nifty_calls | 206,273 | +3.14% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,203 | +2.60% | 2 | 50% | 345 |
| snake_abs_exit | 203,954 | +1.98% | 2 | 50% | 345 |
| benchmark_smallcap | 203,116 | +1.56% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,871 | -0.56% | 1 | 100% | 255 |
| snake_abs_conv | 198,686 | -0.66% | 1 | 100% | 255 |
| snake_viper_wild | 195,271 | -2.37% | 17 | 47% | 2,973 |
| snake_anaconda | 191,411 | -4.29% | 3 | 33% | 374 |
| snake_viper_tick | 190,644 | -4.68% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,493 | -15.75% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,359 (-5.32%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,437 | +2.20% |
| benchmark | +2,892 | +1.29% |
| unified | +2,516 | +1.13% |
| snake_viper_wild | +2,416 | +1.25% |
| intramonth | +2,033 | +0.96% |
| benchmark_smallcap | +1,670 | +0.83% |
| snake_viper_tick | +1,066 | +0.56% |
| oracle | +456 | +0.22% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -340 | -0.17% |
| snake_abs_conv | -827 | -0.41% |
| snake_abs | -832 | -0.42% |
| random_hold | -1,274 | -0.60% |
| snake_abs_exit_conv | -1,332 | -0.65% |
| intraweek | -1,506 | -0.72% |
| snake_anaconda | -1,613 | -0.84% |
| gold | -2,137 | -1.25% |

Average per day so far: benchmark Rs +612, unified Rs +604, intramonth Rs +307, oracle Rs +280, random_hold Rs +235, intraweek Rs +149, nifty_calls Rs +146, snake_abs_exit_conv Rs +130, snake_abs_exit Rs +99, benchmark_smallcap Rs +80, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -28, snake_abs_conv Rs -33, snake_viper_wild Rs -135, snake_anaconda Rs -226, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -292, gold Rs -733

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.