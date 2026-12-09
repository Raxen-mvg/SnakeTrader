# Paper trading report

Updated 2026-12-09 13:43 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,415 | +14.21% | 0 | - | 236 |
| benchmark | 225,994 | +13.00% | 0 | - | 237 |
| intramonth | 217,129 | +8.56% | 0 | - | 235 |
| oracle | 215,869 | +7.93% | 1 | 0% | 279 |
| random_hold | 212,941 | +6.47% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,556 | +4.78% | 2 | 50% | 345 |
| intraweek | 208,313 | +4.16% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,497 | +3.25% | 3 | 67% | 414 |
| benchmark_smallcap | 205,739 | +2.87% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,097 | -1.45% | 1 | 100% | 255 |
| snake_abs_conv | 196,906 | -1.55% | 1 | 100% | 255 |
| snake_viper_wild | 196,298 | -1.85% | 19 | 42% | 3,269 |
| snake_viper_tick | 191,736 | -4.13% | 18 | 39% | 3,056 |
| snake_anaconda | 190,095 | -4.95% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,784 | -13.61% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,094 (-4.45%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,177 | +0.57% |
| benchmark_smallcap | +852 | +0.42% |
| random_hold | +379 | +0.18% |
| snake_viper_tick | +58 | +0.03% |
| snake_viper_wild | +38 | +0.02% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| unified | -385 | -0.17% |
| intramonth | -407 | -0.19% |
| benchmark | -727 | -0.32% |
| gold | -904 | -0.52% |
| snake_abs_exit_conv | -1,154 | -0.56% |
| snake_abs_conv | -1,462 | -0.74% |
| snake_abs | -1,463 | -0.74% |
| snake_abs_exit | -1,474 | -0.70% |
| oracle | -1,624 | -0.75% |
| snake_anaconda | -2,188 | -1.14% |

Average per day so far: unified Rs +568, benchmark Rs +520, intramonth Rs +343, oracle Rs +317, random_hold Rs +259, snake_abs_exit Rs +203, intraweek Rs +166, snake_abs_exit_conv Rs +138, benchmark_smallcap Rs +125, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -60, snake_abs_conv Rs -66, snake_viper_wild Rs -88, nifty_calls Rs -211, snake_viper_tick Rs -212, snake_anaconda Rs -220, snake_nonews Rs -231, snake Rs -248, gold Rs -544

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.