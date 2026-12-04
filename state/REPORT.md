# Paper trading report

Updated 2026-12-04 15:16 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,234 | +13.62% | 0 | - | 236 |
| benchmark | 225,053 | +12.53% | 0 | - | 237 |
| intramonth | 216,136 | +8.07% | 0 | - | 235 |
| oracle | 213,036 | +6.52% | 0 | - | 233 |
| snake_abs_exit | 212,973 | +6.49% | 2 | 50% | 345 |
| random_hold | 211,059 | +5.53% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,513 | +5.26% | 3 | 67% | 414 |
| intraweek | 207,780 | +3.89% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,968 | +1.98% | 0 | - | 237 |
| snake_abs | 201,854 | +0.93% | 1 | 100% | 255 |
| snake_abs_conv | 201,669 | +0.83% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,121 | -1.44% | 19 | 42% | 3,269 |
| snake_anaconda | 193,784 | -3.11% | 3 | 33% | 374 |
| snake_viper_tick | 192,556 | -3.72% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,657 | -15.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,642 (-5.18%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,657 | +2.24% |
| snake_abs_exit_conv | +3,077 | +1.48% |
| snake_anaconda | +1,897 | +0.99% |
| snake_abs_conv | +1,698 | +0.85% |
| snake_abs | +1,679 | +0.84% |
| benchmark | +1,094 | +0.49% |
| oracle | +1,046 | +0.49% |
| unified | +393 | +0.17% |
| intramonth | +110 | +0.05% |
| random_hold | +108 | +0.05% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -23 | -0.01% |
| benchmark_smallcap | -336 | -0.17% |
| gold | -1,726 | -1.01% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,973 | -2.52% |
| snake_viper_wild | -5,147 | -2.54% |

Average per day so far: unified Rs +579, benchmark Rs +533, intramonth Rs +343, snake_abs_exit Rs +295, oracle Rs +277, snake_abs_exit_conv Rs +239, random_hold Rs +235, intraweek Rs +166, benchmark_smallcap Rs +92, snake_abs Rs +41, snake_abs_conv Rs +38, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -74, snake_anaconda Rs -148, snake_viper_tick Rs -207, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.