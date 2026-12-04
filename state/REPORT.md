# Paper trading report

Updated 2026-12-04 12:07 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,341 | +13.17% | 0 | - | 236 |
| benchmark | 224,503 | +12.25% | 0 | - | 237 |
| intramonth | 215,524 | +7.76% | 0 | - | 235 |
| oracle | 212,494 | +6.25% | 0 | - | 233 |
| snake_abs_exit | 212,375 | +6.19% | 2 | 50% | 345 |
| random_hold | 211,836 | +5.92% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,897 | +4.95% | 3 | 67% | 414 |
| intraweek | 208,047 | +4.02% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,802 | +1.40% | 0 | - | 237 |
| snake_abs | 200,505 | +0.25% | 1 | 100% | 255 |
| snake_abs_conv | 200,314 | +0.16% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,395 | -0.30% | 19 | 42% | 3,269 |
| snake_viper_tick | 194,749 | -2.62% | 18 | 39% | 3,056 |
| snake_anaconda | 192,766 | -3.62% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,233 | -15.38% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,198 (-5.40%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,059 | +1.95% |
| snake_abs_exit_conv | +2,461 | +1.19% |
| random_hold | +885 | +0.42% |
| snake_anaconda | +878 | +0.46% |
| benchmark | +543 | +0.24% |
| oracle | +504 | +0.24% |
| snake_abs_conv | +343 | +0.17% |
| snake_abs | +330 | +0.17% |
| intraweek | +245 | +0.12% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -500 | -0.22% |
| intramonth | -503 | -0.23% |
| gold | -1,151 | -0.68% |
| benchmark_smallcap | -1,502 | -0.73% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -2,780 | -1.41% |
| snake_viper_wild | -2,873 | -1.42% |

Average per day so far: unified Rs +560, benchmark Rs +521, intramonth Rs +330, snake_abs_exit Rs +281, oracle Rs +266, random_hold Rs +252, snake_abs_exit_conv Rs +225, intraweek Rs +171, benchmark_smallcap Rs +65, snake_abs Rs +11, snake_abs_conv Rs +7, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -16, snake_viper_tick Rs -146, snake_anaconda Rs -172, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -655

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.