# Paper trading report

Updated 2026-12-01 11:52 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,993 | +13.00% | 0 | - | 236 |
| benchmark | 225,841 | +12.92% | 0 | - | 237 |
| intramonth | 212,989 | +6.49% | 0 | - | 235 |
| oracle | 212,648 | +6.32% | 0 | - | 233 |
| random_hold | 211,310 | +5.66% | 15 | 73% | 1,219 |
| intraweek | 208,410 | +4.21% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,276 | +3.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,798 | +3.40% | 3 | 67% | 385 |
| benchmark_smallcap | 204,349 | +2.17% | 0 | - | 237 |
| nifty_calls | 200,936 | +0.47% | 3 | 33% | 231 |
| snake_abs | 200,247 | +0.12% | 1 | 100% | 255 |
| snake_abs_conv | 200,051 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,755 | -0.12% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,050 | -2.48% | 16 | 44% | 2,768 |
| snake_anaconda | 192,205 | -3.90% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,326 | -16.34% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,320 (-5.34%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,125 | +2.11% |
| snake_viper_tick | +4,057 | +2.12% |
| snake_abs_exit | +3,277 | +1.61% |
| snake_abs_exit_conv | +1,615 | +0.79% |
| snake_abs | +1,399 | +0.70% |
| snake_abs_conv | +1,388 | +0.70% |
| benchmark_smallcap | +1,211 | +0.60% |
| snake_anaconda | +795 | +0.41% |
| random_hold | +771 | +0.37% |
| intraweek | +666 | +0.32% |
| oracle | +51 | +0.02% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -173 | -0.08% |
| intramonth | -411 | -0.19% |
| benchmark | -689 | -0.30% |
| gold | -1,069 | -0.64% |
| nifty_calls | -6,580 | -3.17% |

Average per day so far: unified Rs +591, benchmark Rs +587, intramonth Rs +295, oracle Rs +287, random_hold Rs +257, intraweek Rs +191, snake_abs_exit Rs +177, snake_abs_exit_conv Rs +166, benchmark_smallcap Rs +109, nifty_calls Rs +21, snake_abs Rs +6, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -7, snake_viper_tick Rs -150, snake_anaconda Rs -200, snake_nonews Rs -264, snake Rs -282, gold Rs -743

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.