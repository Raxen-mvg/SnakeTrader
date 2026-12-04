# Paper trading report

Updated 2026-12-04 12:13 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,672 | +13.34% | 0 | - | 236 |
| benchmark | 224,365 | +12.18% | 0 | - | 237 |
| intramonth | 215,813 | +7.91% | 0 | - | 235 |
| oracle | 212,386 | +6.19% | 0 | - | 233 |
| snake_abs_exit | 212,202 | +6.10% | 2 | 50% | 345 |
| random_hold | 211,898 | +5.95% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,431 | +4.71% | 3 | 67% | 414 |
| intraweek | 208,229 | +4.11% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,701 | +1.35% | 0 | - | 237 |
| snake_abs | 200,493 | +0.25% | 1 | 100% | 255 |
| snake_abs_conv | 200,302 | +0.15% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,962 | -1.02% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,349 | -3.33% | 18 | 39% | 3,056 |
| snake_anaconda | 192,621 | -3.69% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,085 | -15.46% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,277 (-5.36%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,886 | +1.86% |
| snake_abs_exit_conv | +1,995 | +0.96% |
| random_hold | +946 | +0.45% |
| snake_anaconda | +734 | +0.38% |
| intraweek | +426 | +0.20% |
| benchmark | +405 | +0.18% |
| oracle | +396 | +0.19% |
| snake_abs_conv | +330 | +0.17% |
| snake_abs | +318 | +0.16% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -169 | -0.07% |
| intramonth | -214 | -0.10% |
| gold | -1,299 | -0.76% |
| benchmark_smallcap | -1,603 | -0.79% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,181 | -2.12% |
| snake_viper_wild | -4,305 | -2.13% |

Average per day so far: unified Rs +567, benchmark Rs +518, intramonth Rs +336, snake_abs_exit Rs +277, oracle Rs +264, random_hold Rs +253, snake_abs_exit_conv Rs +214, intraweek Rs +175, benchmark_smallcap Rs +63, snake_abs Rs +11, snake_abs_conv Rs +7, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -52, snake_anaconda Rs -176, snake_viper_tick Rs -185, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -658

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.