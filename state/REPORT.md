# Paper trading report

Updated 2026-12-04 12:46 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,188 | +13.59% | 0 | - | 236 |
| benchmark | 224,510 | +12.26% | 0 | - | 237 |
| intramonth | 215,875 | +7.94% | 0 | - | 235 |
| oracle | 212,751 | +6.38% | 0 | - | 233 |
| snake_abs_exit | 212,746 | +6.37% | 2 | 50% | 345 |
| random_hold | 211,853 | +5.93% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,136 | +5.07% | 3 | 67% | 414 |
| intraweek | 208,068 | +4.03% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,847 | +1.42% | 0 | - | 237 |
| snake_abs | 200,840 | +0.42% | 1 | 100% | 255 |
| snake_abs_conv | 200,657 | +0.33% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,522 | -0.74% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,896 | -3.05% | 18 | 39% | 3,056 |
| snake_anaconda | 193,172 | -3.41% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,772 | -15.61% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,484 (-5.26%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,430 | +2.13% |
| snake_abs_exit_conv | +2,700 | +1.30% |
| snake_anaconda | +1,285 | +0.67% |
| random_hold | +901 | +0.43% |
| oracle | +761 | +0.36% |
| snake_abs_conv | +686 | +0.34% |
| snake_abs | +665 | +0.33% |
| benchmark | +551 | +0.25% |
| unified | +347 | +0.15% |
| intraweek | +266 | +0.13% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -152 | -0.07% |
| benchmark_smallcap | -1,457 | -0.71% |
| gold | -1,611 | -0.95% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,633 | -1.84% |
| snake_viper_wild | -3,745 | -1.85% |

Average per day so far: unified Rs +578, benchmark Rs +521, intramonth Rs +338, snake_abs_exit Rs +290, oracle Rs +271, random_hold Rs +252, snake_abs_exit_conv Rs +230, intraweek Rs +172, benchmark_smallcap Rs +66, snake_abs Rs +19, snake_abs_conv Rs +15, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -38, snake_anaconda Rs -163, snake_viper_tick Rs -170, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -664

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.