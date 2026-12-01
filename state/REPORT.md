# Paper trading report

Updated 2026-12-01 12:49 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,247 | +13.12% | 0 | - | 237 |
| unified | 226,117 | +13.06% | 0 | - | 236 |
| intramonth | 213,140 | +6.57% | 0 | - | 235 |
| oracle | 212,608 | +6.30% | 0 | - | 233 |
| random_hold | 211,527 | +5.76% | 15 | 73% | 1,219 |
| intraweek | 208,792 | +4.40% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,452 | +3.73% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,923 | +3.46% | 3 | 67% | 385 |
| benchmark_smallcap | 204,618 | +2.31% | 0 | - | 237 |
| nifty_calls | 202,936 | +1.47% | 3 | 33% | 231 |
| snake_abs | 200,264 | +0.13% | 1 | 100% | 255 |
| snake_viper_wild | 200,165 | +0.08% | 17 | 47% | 2,973 |
| snake_abs_conv | 200,069 | +0.04% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 195,449 | -2.28% | 16 | 44% | 2,768 |
| snake_anaconda | 192,341 | -3.83% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,506 | -16.25% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,605 (-5.20%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,535 | +2.32% |
| snake_viper_tick | +4,456 | +2.33% |
| snake_abs_exit | +3,453 | +1.69% |
| snake_abs_exit_conv | +1,741 | +0.85% |
| benchmark_smallcap | +1,480 | +0.73% |
| snake_abs | +1,417 | +0.71% |
| snake_abs_conv | +1,407 | +0.71% |
| intraweek | +1,049 | +0.51% |
| random_hold | +988 | +0.47% |
| snake_anaconda | +931 | +0.49% |
| oracle | +12 | +0.01% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -49 | -0.02% |
| intramonth | -260 | -0.12% |
| benchmark | -283 | -0.12% |
| gold | -888 | -0.53% |
| nifty_calls | -4,581 | -2.21% |

Average per day so far: benchmark Rs +597, unified Rs +594, intramonth Rs +299, oracle Rs +287, random_hold Rs +262, intraweek Rs +200, snake_abs_exit Rs +182, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +115, nifty_calls Rs +67, snake_abs Rs +6, snake_viper_wild Rs +5, snake_abs_conv Rs +2, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_tick Rs -138, snake_anaconda Rs -196, snake_nonews Rs -264, snake Rs -282, gold Rs -738

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.