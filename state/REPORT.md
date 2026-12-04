# Paper trading report

Updated 2026-12-04 15:28 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,338 | +13.67% | 0 | - | 236 |
| benchmark | 224,709 | +12.36% | 0 | - | 237 |
| intramonth | 216,335 | +8.17% | 0 | - | 235 |
| oracle | 213,267 | +6.63% | 0 | - | 233 |
| snake_abs_exit | 212,824 | +6.41% | 2 | 50% | 345 |
| random_hold | 211,184 | +5.59% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,463 | +5.23% | 3 | 67% | 414 |
| intraweek | 207,859 | +3.93% | 45 | 51% | 4,937 |
| benchmark_smallcap | 204,035 | +2.02% | 0 | - | 237 |
| snake_abs | 201,766 | +0.88% | 1 | 100% | 255 |
| snake_abs_conv | 201,579 | +0.79% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,402 | -1.30% | 19 | 42% | 3,269 |
| snake_anaconda | 193,650 | -3.17% | 3 | 33% | 374 |
| snake_viper_tick | 192,833 | -3.58% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,591 | -15.70% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,757 (-5.12%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,508 | +2.16% |
| snake_abs_exit_conv | +3,027 | +1.46% |
| snake_anaconda | +1,763 | +0.92% |
| snake_abs_conv | +1,608 | +0.80% |
| snake_abs | +1,591 | +0.80% |
| oracle | +1,277 | +0.60% |
| benchmark | +750 | +0.34% |
| unified | +497 | +0.22% |
| intramonth | +308 | +0.14% |
| random_hold | +232 | +0.11% |
| intraweek | +56 | +0.03% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -269 | -0.13% |
| gold | -1,792 | -1.05% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,696 | -2.38% |
| snake_viper_wild | -4,866 | -2.41% |

Average per day so far: unified Rs +582, benchmark Rs +526, intramonth Rs +348, snake_abs_exit Rs +291, oracle Rs +282, random_hold Rs +238, snake_abs_exit_conv Rs +238, intraweek Rs +167, benchmark_smallcap Rs +94, snake_abs Rs +39, snake_abs_conv Rs +36, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -67, snake_anaconda Rs -151, snake_viper_tick Rs -199, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -668

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.