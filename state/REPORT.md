# Paper trading report

Updated 2026-12-01 10:00 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,782 | +13.39% | 0 | - | 237 |
| unified | 226,444 | +13.22% | 0 | - | 236 |
| intramonth | 213,699 | +6.85% | 0 | - | 235 |
| oracle | 212,799 | +6.40% | 0 | - | 233 |
| random_hold | 211,306 | +5.65% | 15 | 73% | 1,219 |
| intraweek | 208,345 | +4.17% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,601 | +3.30% | 3 | 67% | 385 |
| snake_abs_exit | 206,428 | +3.21% | 2 | 50% | 345 |
| nifty_calls | 205,444 | +2.72% | 3 | 33% | 231 |
| benchmark_smallcap | 204,943 | +2.47% | 0 | - | 237 |
| snake_abs | 200,407 | +0.20% | 1 | 100% | 255 |
| snake_abs_conv | 200,215 | +0.11% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,162 | -0.42% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,478 | -2.76% | 16 | 44% | 2,768 |
| snake_anaconda | 192,667 | -3.67% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,832 | -16.58% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,943 (-5.03%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,532 | +1.80% |
| snake_viper_tick | +3,486 | +1.82% |
| snake_abs_exit | +2,430 | +1.19% |
| benchmark_smallcap | +1,805 | +0.89% |
| snake_abs | +1,559 | +0.78% |
| snake_abs_conv | +1,552 | +0.78% |
| snake_abs_exit_conv | +1,418 | +0.69% |
| snake_anaconda | +1,257 | +0.66% |
| random_hold | +767 | +0.36% |
| intraweek | +601 | +0.29% |
| intramonth | +300 | +0.14% |
| unified | +278 | +0.12% |
| benchmark | +252 | +0.11% |
| oracle | +203 | +0.10% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -1,562 | -0.93% |
| nifty_calls | -2,072 | -1.00% |

Average per day so far: benchmark Rs +609, unified Rs +601, intramonth Rs +311, oracle Rs +291, random_hold Rs +257, intraweek Rs +190, snake_abs_exit_conv Rs +161, snake_abs_exit Rs +157, nifty_calls Rs +124, benchmark_smallcap Rs +124, snake_abs Rs +10, snake_abs_conv Rs +5, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -23, snake_viper_tick Rs -167, snake_anaconda Rs -188, snake_nonews Rs -264, snake Rs -282, gold Rs -754

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.