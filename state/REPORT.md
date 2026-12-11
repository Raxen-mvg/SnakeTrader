# Paper trading report

Updated 2026-12-11 15:01 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,492 | +13.25% | 0 | - | 237 |
| unified | 222,237 | +11.12% | 0 | - | 236 |
| oracle | 215,978 | +7.99% | 1 | 0% | 279 |
| random_hold | 212,927 | +6.46% | 16 | 69% | 1,247 |
| intramonth | 212,564 | +6.28% | 0 | - | 235 |
| snake_abs_exit | 210,513 | +5.26% | 2 | 50% | 345 |
| intraweek | 207,673 | +3.84% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,786 | +3.39% | 3 | 67% | 414 |
| benchmark_smallcap | 204,046 | +2.02% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,614 | -0.69% | 1 | 100% | 255 |
| snake_abs_conv | 198,448 | -0.78% | 1 | 100% | 255 |
| snake_anaconda | 192,625 | -3.69% | 3 | 33% | 374 |
| snake_viper_wild | 189,809 | -5.10% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,419 | -7.29% | 18 | 39% | 3,056 |
| gold | 171,616 | -14.19% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,672 (-5.66%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,484 | +0.66% |
| intraweek | +940 | +0.46% |
| snake_viper_wild | +767 | +0.41% |
| snake_viper_tick | +721 | +0.39% |
| random_hold | +376 | +0.18% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -583 | -0.28% |
| snake_abs_exit | -803 | -0.38% |
| oracle | -1,019 | -0.47% |
| snake_anaconda | -1,111 | -0.57% |
| snake_abs_exit_conv | -1,338 | -0.64% |
| gold | -1,759 | -1.01% |
| snake_abs | -1,826 | -0.91% |
| snake_abs_conv | -1,834 | -0.92% |
| unified | -3,711 | -1.64% |
| intramonth | -3,950 | -1.82% |

Average per day so far: benchmark Rs +509, unified Rs +428, oracle Rs +307, random_hold Rs +249, intramonth Rs +242, snake_abs_exit Rs +215, intraweek Rs +148, snake_abs_exit_conv Rs +138, benchmark_smallcap Rs +84, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -28, snake_abs_conv Rs -32, snake_anaconda Rs -157, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -232, snake Rs -238, snake_viper_tick Rs -356, gold Rs -546

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.