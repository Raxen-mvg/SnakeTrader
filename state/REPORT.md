# Paper trading report

Updated 2026-12-04 15:22 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,165 | +13.58% | 0 | - | 236 |
| benchmark | 224,908 | +12.45% | 0 | - | 237 |
| intramonth | 216,103 | +8.05% | 0 | - | 235 |
| oracle | 213,028 | +6.51% | 0 | - | 233 |
| snake_abs_exit | 212,758 | +6.38% | 2 | 50% | 345 |
| random_hold | 211,160 | +5.58% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,691 | +5.34% | 3 | 67% | 414 |
| intraweek | 207,827 | +3.91% | 45 | 51% | 4,937 |
| benchmark_smallcap | 204,091 | +2.05% | 0 | - | 237 |
| snake_abs | 201,675 | +0.84% | 1 | 100% | 255 |
| snake_abs_conv | 201,488 | +0.74% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,343 | -0.83% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,758 | -3.12% | 18 | 39% | 3,056 |
| snake_anaconda | 193,572 | -3.21% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,526 | -15.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,653 (-5.17%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,442 | +2.13% |
| snake_abs_exit_conv | +3,255 | +1.57% |
| snake_anaconda | +1,684 | +0.88% |
| snake_abs_conv | +1,517 | +0.76% |
| snake_abs | +1,500 | +0.75% |
| oracle | +1,038 | +0.49% |
| benchmark | +949 | +0.42% |
| unified | +323 | +0.14% |
| random_hold | +208 | +0.10% |
| intramonth | +76 | +0.04% |
| intraweek | +24 | +0.01% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -213 | -0.10% |
| gold | -1,858 | -1.09% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,772 | -1.91% |
| snake_viper_wild | -3,924 | -1.94% |

Average per day so far: unified Rs +578, benchmark Rs +530, intramonth Rs +343, snake_abs_exit Rs +290, oracle Rs +277, snake_abs_exit_conv Rs +243, random_hold Rs +237, intraweek Rs +167, benchmark_smallcap Rs +95, snake_abs Rs +37, snake_abs_conv Rs +34, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -42, snake_anaconda Rs -153, snake_viper_tick Rs -173, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -670

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.