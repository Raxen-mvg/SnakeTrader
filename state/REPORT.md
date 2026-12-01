# Paper trading report

Updated 2026-12-01 12:13 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| unified | 226,052 | +13.03% | 0 | - | 236 |
| intramonth | 213,011 | +6.51% | 0 | - | 235 |
| oracle | 212,803 | +6.40% | 0 | - | 233 |
| random_hold | 211,385 | +5.69% | 15 | 73% | 1,219 |
| intraweek | 208,574 | +4.29% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,430 | +3.71% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,920 | +3.46% | 3 | 67% | 385 |
| benchmark_smallcap | 204,483 | +2.24% | 0 | - | 237 |
| nifty_calls | 202,855 | +1.43% | 3 | 33% | 231 |
| snake_abs | 200,264 | +0.13% | 1 | 100% | 255 |
| snake_abs_conv | 200,069 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,808 | -0.10% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,101 | -2.45% | 16 | 44% | 2,768 |
| snake_anaconda | 192,306 | -3.85% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,342 | -16.33% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,555 (-5.22%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,178 | +2.13% |
| snake_viper_tick | +4,109 | +2.15% |
| snake_abs_exit | +3,431 | +1.68% |
| snake_abs_exit_conv | +1,737 | +0.85% |
| snake_abs | +1,417 | +0.71% |
| snake_abs_conv | +1,406 | +0.71% |
| benchmark_smallcap | +1,345 | +0.66% |
| snake_anaconda | +896 | +0.47% |
| random_hold | +846 | +0.40% |
| intraweek | +831 | +0.40% |
| oracle | +207 | +0.10% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -114 | -0.05% |
| benchmark | -337 | -0.15% |
| intramonth | -389 | -0.18% |
| gold | -1,052 | -0.62% |
| nifty_calls | -4,661 | -2.25% |

Average per day so far: benchmark Rs +595, unified Rs +592, intramonth Rs +296, oracle Rs +291, random_hold Rs +259, intraweek Rs +195, snake_abs_exit Rs +181, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +112, nifty_calls Rs +65, snake_abs Rs +6, snake_abs_conv Rs +2, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -5, snake_viper_tick Rs -148, snake_anaconda Rs -197, snake_nonews Rs -264, snake Rs -282, gold Rs -742

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.