# Paper trading report

Updated 2026-12-08 13:52 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,830 | +14.41% | 0 | - | 236 |
| benchmark | 227,226 | +13.61% | 0 | - | 237 |
| oracle | 217,522 | +8.76% | 0 | - | 233 |
| intramonth | 217,477 | +8.74% | 0 | - | 235 |
| random_hold | 212,349 | +6.17% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,334 | +5.67% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,124 | +4.06% | 3 | 67% | 414 |
| intraweek | 206,973 | +3.49% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,335 | +2.67% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,921 | -0.54% | 1 | 100% | 255 |
| snake_abs_conv | 198,726 | -0.64% | 1 | 100% | 255 |
| snake_viper_wild | 197,815 | -1.09% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,195 | -3.40% | 18 | 39% | 3,056 |
| snake_anaconda | 192,397 | -3.80% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,934 | -13.03% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,429 (-4.29%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,415 | +0.63% |
| snake_viper_wild | +1,208 | +0.61% |
| snake_viper_tick | +1,132 | +0.59% |
| benchmark_smallcap | +818 | +0.40% |
| snake_abs_exit | +568 | +0.27% |
| intramonth | +347 | +0.16% |
| oracle | +268 | +0.12% |
| unified | +223 | +0.10% |
| snake_anaconda | +148 | +0.08% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs | -84 | -0.04% |
| snake_abs_conv | -87 | -0.04% |
| snake_abs_exit_conv | -271 | -0.13% |
| gold | -510 | -0.29% |
| random_hold | -564 | -0.27% |
| intraweek | -577 | -0.28% |

Average per day so far: unified Rs +588, benchmark Rs +556, oracle Rs +358, intramonth Rs +357, random_hold Rs +252, snake_abs_exit Rs +246, snake_abs_exit_conv Rs +177, intraweek Rs +142, benchmark_smallcap Rs +119, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -23, snake_abs_conv Rs -28, snake_viper_wild Rs -53, snake_anaconda Rs -173, snake_viper_tick Rs -179, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -532

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.