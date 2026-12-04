# Paper trading report

Updated 2026-12-04 12:16 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,649 | +13.32% | 0 | - | 236 |
| benchmark | 224,510 | +12.26% | 0 | - | 237 |
| intramonth | 215,772 | +7.89% | 0 | - | 235 |
| oracle | 212,384 | +6.19% | 0 | - | 233 |
| snake_abs_exit | 212,313 | +6.16% | 2 | 50% | 345 |
| random_hold | 211,921 | +5.96% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,496 | +4.75% | 3 | 67% | 414 |
| intraweek | 208,246 | +4.12% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,858 | +1.43% | 0 | - | 237 |
| snake_abs | 200,519 | +0.26% | 1 | 100% | 255 |
| snake_abs_conv | 200,329 | +0.16% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,095 | -0.95% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,475 | -3.26% | 18 | 39% | 3,056 |
| snake_anaconda | 192,649 | -3.68% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,183 | -15.41% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,296 (-5.35%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,997 | +1.92% |
| snake_abs_exit_conv | +2,060 | +0.99% |
| random_hold | +969 | +0.46% |
| snake_anaconda | +761 | +0.40% |
| benchmark | +551 | +0.25% |
| intraweek | +443 | +0.21% |
| oracle | +393 | +0.19% |
| snake_abs_conv | +358 | +0.18% |
| snake_abs | +344 | +0.17% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -192 | -0.09% |
| intramonth | -255 | -0.12% |
| gold | -1,200 | -0.70% |
| benchmark_smallcap | -1,446 | -0.71% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,055 | -2.05% |
| snake_viper_wild | -4,172 | -2.06% |

Average per day so far: unified Rs +567, benchmark Rs +521, intramonth Rs +336, snake_abs_exit Rs +280, oracle Rs +263, random_hold Rs +254, snake_abs_exit_conv Rs +216, intraweek Rs +175, benchmark_smallcap Rs +66, snake_abs Rs +12, snake_abs_conv Rs +7, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -49, snake_anaconda Rs -175, snake_viper_tick Rs -181, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -656

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.