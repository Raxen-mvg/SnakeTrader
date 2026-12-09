# Paper trading report

Updated 2026-12-09 13:07 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,626 | +14.31% | 0 | - | 236 |
| benchmark | 226,423 | +13.21% | 0 | - | 237 |
| intramonth | 217,551 | +8.78% | 0 | - | 235 |
| oracle | 216,042 | +8.02% | 1 | 0% | 279 |
| random_hold | 213,060 | +6.53% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,712 | +5.36% | 2 | 50% | 345 |
| intraweek | 208,151 | +4.08% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,239 | +3.62% | 3 | 67% | 414 |
| benchmark_smallcap | 206,053 | +3.03% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,239 | -0.88% | 1 | 100% | 255 |
| snake_abs_conv | 198,051 | -0.97% | 1 | 100% | 255 |
| snake_viper_wild | 194,936 | -2.53% | 19 | 42% | 3,269 |
| snake_anaconda | 191,227 | -4.39% | 3 | 33% | 374 |
| snake_viper_tick | 190,396 | -4.80% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,849 | -13.57% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,330 (-4.34%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +1,166 | +0.57% |
| intraweek | +1,014 | +0.49% |
| random_hold | +498 | +0.23% |
| intramonth | +14 | +0.01% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| unified | -174 | -0.08% |
| benchmark | -298 | -0.13% |
| snake_abs_conv | -317 | -0.16% |
| snake_abs_exit | -318 | -0.15% |
| snake_abs | -321 | -0.16% |
| snake_abs_exit_conv | -413 | -0.20% |
| gold | -838 | -0.48% |
| snake_anaconda | -1,056 | -0.55% |
| snake_viper_tick | -1,282 | -0.67% |
| snake_viper_wild | -1,324 | -0.68% |
| oracle | -1,451 | -0.67% |

Average per day so far: unified Rs +573, benchmark Rs +528, intramonth Rs +351, oracle Rs +321, random_hold Rs +261, snake_abs_exit Rs +228, intraweek Rs +163, snake_abs_exit_conv Rs +154, benchmark_smallcap Rs +132, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -37, snake_abs_conv Rs -41, snake_viper_wild Rs -121, snake_anaconda Rs -195, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -246, snake Rs -248, gold Rs -543

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.