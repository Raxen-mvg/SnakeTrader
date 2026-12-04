# Paper trading report

Updated 2026-12-04 14:22 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,009 | +13.51% | 0 | - | 236 |
| benchmark | 224,702 | +12.35% | 0 | - | 237 |
| intramonth | 215,647 | +7.82% | 0 | - | 235 |
| snake_abs_exit | 212,709 | +6.35% | 2 | 50% | 345 |
| oracle | 212,706 | +6.35% | 0 | - | 233 |
| random_hold | 211,226 | +5.61% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,000 | +5.00% | 3 | 67% | 414 |
| intraweek | 207,290 | +3.65% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,250 | +1.62% | 0 | - | 237 |
| snake_abs | 201,407 | +0.70% | 1 | 100% | 255 |
| snake_abs_conv | 201,218 | +0.61% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,899 | -1.55% | 19 | 42% | 3,269 |
| snake_anaconda | 193,318 | -3.34% | 3 | 33% | 374 |
| snake_viper_tick | 192,326 | -3.84% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,657 | -15.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,351 (-5.32%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,393 | +2.11% |
| snake_abs_exit_conv | +2,564 | +1.24% |
| snake_anaconda | +1,430 | +0.74% |
| snake_abs_conv | +1,247 | +0.62% |
| snake_abs | +1,232 | +0.62% |
| benchmark | +742 | +0.33% |
| oracle | +716 | +0.34% |
| random_hold | +275 | +0.13% |
| unified | +168 | +0.07% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -380 | -0.18% |
| intraweek | -513 | -0.25% |
| benchmark_smallcap | -1,054 | -0.52% |
| gold | -1,726 | -1.01% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,204 | -2.63% |
| snake_viper_wild | -5,369 | -2.65% |

Average per day so far: unified Rs +575, benchmark Rs +526, intramonth Rs +333, snake_abs_exit Rs +289, oracle Rs +270, random_hold Rs +239, snake_abs_exit_conv Rs +227, intraweek Rs +155, benchmark_smallcap Rs +76, snake_abs Rs +31, snake_abs_conv Rs +28, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -80, snake_anaconda Rs -159, snake_viper_tick Rs -213, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.