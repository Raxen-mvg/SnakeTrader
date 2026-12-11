# Paper trading report

Updated 2026-12-11 14:58 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,499 | +13.25% | 0 | - | 237 |
| unified | 222,400 | +11.20% | 0 | - | 236 |
| oracle | 215,525 | +7.76% | 1 | 0% | 279 |
| random_hold | 212,925 | +6.46% | 16 | 69% | 1,247 |
| intramonth | 212,695 | +6.35% | 0 | - | 235 |
| snake_abs_exit | 210,761 | +5.38% | 2 | 50% | 345 |
| intraweek | 207,855 | +3.93% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,385 | +3.69% | 3 | 67% | 414 |
| benchmark_smallcap | 204,035 | +2.02% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,910 | -0.55% | 1 | 100% | 255 |
| snake_abs_conv | 198,744 | -0.63% | 1 | 100% | 255 |
| snake_anaconda | 192,521 | -3.74% | 3 | 33% | 374 |
| snake_viper_wild | 190,997 | -4.50% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,587 | -6.71% | 18 | 39% | 3,056 |
| gold | 171,534 | -14.23% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,656 (-5.67%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +1,955 | +1.03% |
| snake_viper_tick | +1,890 | +1.02% |
| benchmark | +1,492 | +0.66% |
| intraweek | +1,122 | +0.54% |
| random_hold | +373 | +0.18% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -555 | -0.26% |
| benchmark_smallcap | -594 | -0.29% |
| snake_abs_exit_conv | -739 | -0.35% |
| snake_anaconda | -1,215 | -0.63% |
| oracle | -1,472 | -0.68% |
| snake_abs | -1,530 | -0.76% |
| snake_abs_conv | -1,538 | -0.77% |
| gold | -1,841 | -1.06% |
| unified | -3,547 | -1.57% |
| intramonth | -3,818 | -1.76% |

Average per day so far: benchmark Rs +510, unified Rs +431, oracle Rs +299, random_hold Rs +249, intramonth Rs +244, snake_abs_exit Rs +220, intraweek Rs +151, snake_abs_exit_conv Rs +151, benchmark_smallcap Rs +84, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -22, snake_abs_conv Rs -26, snake_anaconda Rs -159, nifty_calls Rs -203, snake_viper_wild Rs -205, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -327, gold Rs -547

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.