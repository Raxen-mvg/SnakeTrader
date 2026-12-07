# Paper trading report

Updated 2026-12-07 13:22 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,645 | +14.32% | 0 | - | 236 |
| benchmark | 225,008 | +12.50% | 0 | - | 237 |
| oracle | 217,262 | +8.63% | 0 | - | 233 |
| intramonth | 217,083 | +8.54% | 0 | - | 235 |
| random_hold | 212,602 | +6.30% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,711 | +5.36% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,226 | +4.11% | 3 | 67% | 414 |
| intraweek | 207,253 | +3.63% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,315 | +2.16% | 0 | - | 237 |
| snake_abs | 200,090 | +0.04% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,904 | -0.05% | 1 | 100% | 255 |
| snake_viper_wild | 193,938 | -3.03% | 19 | 42% | 3,269 |
| snake_anaconda | 192,842 | -3.58% | 3 | 33% | 374 |
| snake_viper_tick | 189,479 | -5.26% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,737 | -13.13% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,197 (-4.40%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,113 | +3.03% |
| oracle | +4,007 | +1.88% |
| random_hold | +1,635 | +0.78% |
| unified | +1,478 | +0.65% |
| intramonth | +995 | +0.46% |
| benchmark_smallcap | +527 | +0.26% |
| benchmark | +84 | +0.04% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -429 | -0.21% |
| snake_anaconda | -794 | -0.41% |
| snake_abs_conv | -1,500 | -0.74% |
| snake_abs | -1,503 | -0.74% |
| snake_abs_exit | -2,102 | -0.99% |
| snake_abs_exit_conv | -2,394 | -1.14% |
| snake_viper_tick | -4,170 | -2.15% |
| snake_viper_wild | -4,300 | -2.17% |

Average per day so far: unified Rs +597, benchmark Rs +521, oracle Rs +360, intramonth Rs +356, random_hold Rs +263, snake_abs_exit Rs +238, snake_abs_exit_conv Rs +183, intraweek Rs +151, benchmark_smallcap Rs +98, snake_abs Rs +2, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs_conv Rs -2, snake_viper_wild Rs -152, snake_anaconda Rs -166, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, snake_viper_tick Rs -284, gold Rs -547

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.